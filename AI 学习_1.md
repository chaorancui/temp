[TOC]

# TODO:

# Attention

1. FlashAttention V1~Vxx
2. SparseAttention (test+image组合)
3. DSA (DeepSeek Attention)
4. MLA ()
5. gated-attention
6.

# Attention Related

## Attention Sink

### 介绍

**Attention Sink（注意力汇/注意力锚点）** 是大语言模型推理与长上下文研究中发现的一种注意力分布现象：即便后续 token 在语义上与起始 token 毫无关联，大量注意力权重仍会高度集中在序列最前面的少数几个 token（通常是序列开头的最初几个 token，如 BOS 或首词）。这一概念由 MIT Han Lab 等在 **StreamingLLM**（_Efficient Streaming Language Models with Attention Sinks_）中系统揭示并利用。

![StreamingLLM 注意力汇聚与 KV 缓存机制，AI 生成](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQe8Wkf_zcWgRPlS0Nhaf_e4lWztaa2cLsLDRycpvjABOT-_M8aAv4W-eA&s=10)

StreamingLLM 注意力汇聚与 KV 缓存机制. 来源：MIT HAN Lab

1. 在什么问题场景下提出的

   主要针对**长文本流式推理（Streaming / Infinite Context Inference）中的 KV Cache 内存爆炸与窗口滑出崩溃问题**：
   - **KV Cache 显存瓶颈**：自回归解码时，历史 token 的 Key 和 Value 缓存在显存中随序列长度线性增长，长对话、持续日志分析或流式 Agent 场景很快会触发显存溢出（OOM）或访存带宽受限。
   - **朴素滑动窗口（Sliding Window）失效**：直观做法是只保留最近 $W$ 个 token 的 KV Cache，丢弃更早的 token。但实验发现，一旦开头的几个 token 被淘汰，后续生成的困惑度（Perplexity, PPL）会瞬间飙升、输出乱码，即便文本长度仍在模型训练长度以内。
   - **重计算（Recomputation）成本过高**：每次窗口滑动都对全部历史重新 Prefill 延迟不可接受，需要一种 $O(1)$ 增量维护 KV Cache 且无需重新训练（或仅需极少微调）的流式推理方案。

2. 原理是什么

   Attention Sink 源自 **Softmax 归一化约束** 与 **自回归因果掩码** 的共同作用：
   1. **Softmax 权重必须求和为 1**：对于当前 query $q$，注意力权重分布为：

      $$\alpha_{i} = \frac{\exp(q^\top k_i / \sqrt{d_k})}{\sum_{j} \exp(q^\top k_j / \sqrt{d_k})}$$

      即便当前 token 与所有历史 token 都没有明显语义关联，Softmax 依然必须把总量为 $1$ 的权重分配出去；若强行分配给无关词，会污染后续的 Value 加权表征。

   2. **初始 Token 的“垃圾桶/锚点”角色**：在因果注意力中，序列开头的几个 token 对绝大多数后续位置都可见。模型在预训练阶段学会把多余的注意力权重“倾倒”到这些早期位置上（相当于吸收冗余注意力质量），从而让注意力输出保持稳定、避免隐藏状态发生剧烈偏移。

   3. **StreamingLLM 的 KV 组织方式**：
      - **保留 Sink Token**：固定保留最初 $S$ 个 token（通常 $1 \sim 4$ 个）的 KV Cache 不被驱逐。
      - **保留近期窗口**：保留紧邻当前位置的最近 $L$ 个 token 的 KV Cache（滚动淘汰中间过期的 token）。
      - **RoPE 位置编码处理**：注意，若直接丢弃中间 token 而不调整位置索引，RoPE 的相对距离会发生变化；StreamingLLM 在缓存中按**缓存内相对位置**（而非原始绝对位置）施加 RoPE，使保留的 sink token 与近期 token 保持稳定的位置偏移关系。

3. 使用之后改善是什么
   - **维持长序列生成稳定性（低 PPL）**：在保留少量 sink token + 近期窗口后，即使序列长度远超常规窗口或达到数百万 token 的流式生成，模型也能保持连贯输出，避免朴素滑动窗口导致的语言退化。
   - **KV Cache 内存与计算复杂度可控**：显存占用稳定在 $O(S + L)$，单步解码注意力访存开销不再随总生成步数无限膨胀，适合长期运行的流式服务。
   - **无需全量重训练即可适配既有模型**：可在现有开源 LLM 上直接启用或仅用少量数据进行轻量对齐，工程落地成本低，同时也可与 **GQA**、**PagedAttention** 或稀疏注意力结合进一步压降显存与延迟。

### 算子适配

适配 **Attention Sink**（典型如 StreamingLLM 模式：固定保留前 $S$ 个 sink token + 滚动保留最近 $L$ 个 token）时，核心挑战在于**缓存内 token 序列不连续**以及**位置编码偏移**。算子层的改动重点落在注意力计算、RoPE 位置映射与 KV Cache 滚动管理上。

1. FlashAttention 算子有什么改动

   FlashAttention 本身做的是分块在线 Softmax 与融合 MatMul，底层数学计算无需推翻，但在**输入接口、寻址/掩码逻辑与位置对齐**上通常需要配合以下改动：
   - **支持非连续/逻辑重排的 KV 视图寻址**：当中间 token 被淘汰后，KV Cache 在物理内存中可能是 `[sink_0..S-1]` 接 `[recent_start..recent_end]`（拼接后逻辑连续），也可能是 Paged/分块非连续布局。算子需正确接收当前有效 `kv_seq_len`（即 $S + L$ 以内），避免越界读取已驱逐区域。
   - **Causal Mask / 窗口边界对齐**：在 Prefill 阶段或 chunked prefill 场景下，如果单次送入的 Q 长度大于 1，算子内的因果掩码（或 sliding window 掩码）必须按**缓存内逻辑索引**计算，确保 sink token 对后续所有 query 可见，且不会把已淘汰的中间位置纳入 softmax 分母。
   - **注意 Sink 与 RoPE 的执行顺序配合**：FlashAttention 通常消费已经施加过位置编码的 `Q`、`K`；若采用“缓存未加 RoPE 的 `K`、每次按缓存内相对位置重算 `K` 的 RoPE”路线，FlashAttention 算子本身可保持标准前向接口，但要确保传入的 `K` 与当前步 `Q` 处于同一套缓存内位置坐标系。
   - **特定架构的 Sink Token / Sink Bias 变体**：部分模型或变体会在注意力 logits 中引入显式 sink 项（或可学习 sink 参数）。若走自定义 fused attention kernel，需在 online softmax 归约阶段把对应 sink 项纳入归一化分母，避免漏算导致权重失真。

2. RoPE 算子有什么改动

   RoPE（旋转位置编码）是 Attention Sink 适配中最关键的算子/计算链路之一，核心原则是：**按“缓存内位置（position within cache）”而非“原始文本绝对位置”计算旋转角**。
   - **改动 `position_ids` 生成与传入逻辑**：
     - 假设原始文本已到第 9 个 token，但缓存里只剩 `[0, 1, 2, 3, 6, 7, 8]`，当前解码第 9 个 token。
     - 若直接用原始绝对位置 `[0, 1, 2, 3, 6, 7, 8, 9]`，sink token 与近期 token 之间的相对距离会随文本增长持续拉大、超出训练分布；改用缓存内连续位置 `[0, 1, 2, 3, 4, 5, 6, 7]` 后，两者相对位置保持稳定。
     - 因此，RoPE 算子（或外层 `cos`/`sin` 查表与 `apply_rotary_pos_emb`）需要支持 **Q 与 K 使用不同的 `position_ids` / 偏移量**（例如解码单步时 `Q` 取当前缓存末尾位置，`K` 对应缓存内各槽位位置）。
   - **Cache 中存储 Pre-RoPE 还是 Post-RoPE 的 `K`**：
     - **推荐存 Pre-RoPE `K`（未旋转的 Key）**：每次滑动窗口淘汰中间 token 后，缓存内剩余 token 的相对位置会发生变化；若缓存里存的是已旋转的 `K`，直接平移后 `K` 的相位已绑定旧位置，无法简单用相对索引修正。存 Pre-RoPE `K` 后，在每次 attention 前对缓存内 `K` 按当前缓存内 `position_ids` 动态施加 RoPE，语义与位置解耦更干净。
     - 若硬件带宽受限、不想每步重算全量 `K` 的 RoPE，则需在窗口滑动时对受影响位置做增量相位旋转补偿，算子复杂度和误差控制要求更高。
   - **长序列外推（RoPE base / scaling）检查**：虽然缓存内位置被压缩在 $S + L$ 范围内，若单次 Prefill 输入很长或位置索引跨度较大，仍需确认 `cos`/`sin` 缓存表长度与缩放参数不会越界。

3. 还有没有别的算子需要改动

   除了 FlashAttention 与 RoPE，完整落地通常还涉及以下算子或图节点改动：
   1. **KV Cache 驱逐/拼接/拷贝算子（`Slice` / `Concat` / `Scatter` / `Paged KV Update`）**
      - 当缓存达到容量上限（`start_size + recent_size`）时，需要把前 `start_size` 个 sink token 与后 `recent_size - num_coming` 个近期 token 拼接并腾出新 token 槽位。
      - 在静态图或图模式推理中，频繁的动态切片与拼接容易触发内存拷贝或图重编译，最好下沉为原地滚动更新（ring/shift）或块表映射更新算子，并注意不同模型 `K`、`V` 的 sequence 维度（如 `[B, H, S, D]` 或 `[B, S, H, D]`）可能不同。
   2. **位置索引与掩码构造算子（`Arange` / `Cumsum` / `Where` / `CreateAttentionMask`）**
      - 用于动态生成缓存内 `q_position_ids`、`k_position_ids` 以及滑动窗口 + sink 可见性掩码。在图算子拼接时，需保证 shape 推导在动态 batch / 动态 `kv_seq_len` 下稳定。
   3. **非 RoPE 位置编码或 Attention Logits 后处理算子（视模型架构而定）**
      - 若目标网络使用 **ALiBi** 等相对偏置，需按缓存内相对距离构造偏置矩阵，而非原始 token 序号；若网络自带 Sink 偏置/门控参数，则需确保对应 `Add` / `Mul` / `Softmax` 融合算子支持额外 sink 维度。
   4. **Prefill 分块与调度相关算子（Chunked Prefill / 逻辑块管理）**
      - 当 Prompt 长度超过 `start_size + recent_size` 时，若走分块 Prefill，需确保分块边界上的 sink 保留策略与最终缓存状态一致，避免首段 sink 被后续分块覆盖。

**总结**：attention sink 的算子适配是一个**以 FlashAttention 的 softmax 改造为核心，以 RoPE 的位置重映射为必要配套，以 KV Cache 淘汰逻辑和 Softmax 替代方案为延伸**的工程体系。

# residual

1. 标准 res 结构
2. mHC (x Hyper-Connection)

# 模型技术

## Qwen3.8-Flash-Next

Qwen3.8-Flash-Next 整体架构：主干为 48 层的 3×GDN + 1×QSA 交替堆叠，所有子层通过 Gated Residual（GR）读写拓宽的残差流；N-gram Embedding 层单独挂载在 Layer 2，其 51B 参数表驻留 host memory、异步预取；顶部为 MTP 模块，投机解码时复用 QSA 索引。

# Engram

在大模型领域，**Engram** 是 DeepSeek 与北京大学在 2026 年 1 月联合提出的一种新型架构模块，其核心思想是为模型引入**条件记忆（Conditional Memory）** 机制，让模型能够**通过“查表”的方式快速获取静态知识**，从而将宝贵的计算资源留给更复杂的推理任务。

## Engram 介绍

**一、Engram 是什么**

Engram 这个词源自神经科学，指记忆在大脑中留下的“痕迹”。在大模型语境下，它被借用过来，指代一种**可扩展的、基于查找的知识检索模块**。

它的工作原理并不复杂：当模型处理输入时，Engram 会从当前位置的局部上下文中提取连续的 N 个词元（即 **N-gram**），然后通过哈希映射，快速在预先构建好的**静态记忆表**中查找对应的向量表示。这个过程是**确定性的 O(1) 查找**，不需要像传统神经网络那样逐层计算。查到的记忆向量会与模型当前动态计算的隐藏状态进行融合，辅助模型理解当前语境。

**二、Engram 要解决什么问题**

Engram 主要针对 Transformer 架构的一个**先天缺陷**：**缺乏原生的知识查表能力**。

标准 Transformer 擅长通过 Attention 和 FFN 进行动态组合与推理，但对于那些**固定的、局部的模式**——比如常见的实体名称（“Alexander the Great”）、固定的代码模板（`for i in range(len(x)):`）或高频短语——它并没有一种直接“取出来”的机制。结果就是，模型不得不消耗多层网络的计算资源，去**从头“重建”这些本来就很固定的局部模式**，这被论文描述为“用昂贵的计算去重建一个静态表”。

**三、Engram 有什么作用**

Engram 的作用可以概括为 **“把查表的工作交给查表，把计算留给推理”**，具体体现在以下几个方面：

1. **提升长上下文性能**：由于局部依赖被委托给了查找机制，注意力机制得以从处理局部细节中解放出来，更专注于全局上下文的建模。实验显示，在长上下文检索任务（Multi-Query NIAH）中，性能从 **84.2 提升至 97.0**。
2. **释放主干网络算力**：通过将局部、静态的模式检索“卸载”给 Engram，主干网络（尤其是早期层）不必再花费大量算力去重建这些固定模式，从而可以将**注意力容量和计算预算集中于真正需要跨句、跨段整合的复杂推理**上。机制分析表明，这能**增强网络的有效深度**。
3. **显著提升任务表现**：在 27B 参数规模下，Engram 模型在多个基准测试上超越了同等参数、同等计算量的纯 MoE 基线，例如 **MMLU +3.4、BBH +5.0、HumanEval +3.0、MATH +2.4**。
4. **实现高效的推理部署**：Engram 的确定性寻址特性支持**运行时预取**，可以将庞大的记忆表（如 100B 参数）**卸载到主机内存**中，而带来的额外开销低于 **3%**，有效降低了 GPU 的显存压力。

## 与 MoE 的关系

Engram 常被拿来与 **MoE（混合专家）** 对比。两者的本质区别在于：

- **MoE 是“条件计算”**：它解决的是“**算得更聪明**”的问题，通过路由机制让不同的 token 激活不同的专家网络，实现计算稀疏化。
- **Engram 是“条件记忆”**：它解决的是“**记得更便宜**”的问题，通过确定性的查找实现存储稀疏化。

两者是**互补**的关系，共同构成了大模型稀疏化的两条不同路径。研究还发现，在固定参数预算下，神经计算（MoE）与静态记忆（Engram）的分配存在一种 **“U 型缩放律”**，找到最优的配比可以超越纯 MoE 架构。

Engram 的核心价值在于承认并补足了 Transformer 在“记忆”与“计算”上的分工失衡，让模型能够更高效地利用其容量，这为下一代稀疏大模型的架构设计提供了一条新的路径。

## 网络结构

![](https://github.com/deepseek-ai/Engram/blob/main/figures/arch.png?raw=true)
