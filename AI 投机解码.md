[TOC]

# **大模型投机解码（Speculative Decoding）技术综述**

投机解码是目前大语言模型推理加速领域非常重要的一类技术。它的核心目标是：

**在不改变模型最终生成结果分布的前提下，减少大模型自回归生成（Autoregressive Decoding）过程中昂贵的计算次数，从而提高 Token 生成速度。**

理解投机解码之前，先看一个问题：为什么大模型生成 Token 会慢？

## **一、为什么需要投机解码？**

### **1. 大模型的自回归生成机制**

假设我们使用一个 70B 参数的大模型生成文本：

```log
输入 Prompt
    |
    v
Transformer
    |
    v
生成 Token 1
    |
    v
将 Token 1 拼接到输入
    |
    v
Transformer
    |
    v
生成 Token 2
    |
    v
将 Token 2 拼接到输入
    |
    v
Transformer
    |
    v
生成 Token 3
```

这是典型的自回归生成，每生成一个 Token，都需要执行一次模型前向计算（这里指一次 Decode Forward）。

其主要问题是：

- 每次只能生成一个 Token，无法直接并行生成后续 Token。
- 大模型参数量巨大，每次 Decode 都需要读取大量模型权重。
- Decode 阶段通常具有明显的 Memory Bound 特征，计算单元可能无法充分利用。

例如，假设生成 100 个 Token，就需要进行约 100 次自回归解码迭代（不考虑 EOS 提前终止）。

### **2. 投机解码的核心思想**

既然大模型每次只能生成一个 Token，那么能不能：

1. 使用一个小模型，先快速预测后面可能出现的多个 Token。
2. 使用大模型一次性验证这些预测结果。
3. 如果预测正确，就一次性接受多个 Token。
4. 如果预测错误，就从错误位置开始修正。

这就是投机解码的基本思想。

![Why Is AI Getting Faster? Six Techniques Behind LLM Inference Acceleration — Lab Grimoire](https://images.openai.com/static-rsc-4/MLrPY6KMO4a1bm0FFhNAQhuahtiCYKXMfvVbk5xhkaepzR-SPJAkRUZn_7t-pqlKiBaZHo5wdTsuwQL8MsTi-WDPx71NZejAEDV73nv9Rwp8c8-FO7bBOHyVNsR8uX722ynuTaY5UpVWlqCiPK1W5UJjL-diQuQjL0z3tqL-SD8?purpose=inline)

[为什么人工智能速度越来越快？LLM推理加速背后的六项技术](https://labgrimoire.com/blog/llm-inference-optimization-six-techniques/?utm_source=chatgpt.com)

举个例子：

假设：

- Draft Model（草稿模型）：1B 参数。
- Target Model（目标模型）：70B 参数。

草稿模型先生成：

```log
The weather today is very nice
```

假设它一次预测了 6 个 Token。

然后将这 6 个 Token 一起交给 70B 模型进行验证。

如果全部正确，那么大模型一次验证就可以接受 6 个 Token，而不是执行 6 次独立的 Decode Forward。

如果第 4 个 Token 错误，则接受前 3 个 Token，并从第 4 个位置开始修正。

这里有一个非常重要的概念：

**投机解码不是简单地让小模型代替大模型，而是让小模型负责猜测，大模型负责验证。**

这样既能利用小模型的速度，又能保持目标模型的生成分布。

## **二、投机解码的基本工作原理**

正式介绍各种方案之前，需要先理解一个统一的框架。实际上，主流投机解码技术大多可以抽象成三个阶段。

## **Speculative Decoding 工作流程**

> [!note] **阶段 1：Draft（草稿生成）**
> 小模型或辅助预测模块生成 K 个候选 Token
> <font color="#2185ff">T1 T2 T3 T4 T5</font>

> [!success] **阶段 2：Verify（目标模型验证）**
> 目标大模型通过一次并行前向计算验证候选序列
> <font color="#00866d">T1 T2 T3</font> <font color=red>T4</font> <font color=gray>T5</font>
> 示例：前三个接受，第四个拒绝

> [!warning] **阶段 3：Commit（结果提交）**
> 保留已接受 Token，并修正第一个不匹配的位置
> <font color="#00866d">T1 T2 T3</font> <font color="#fac875">修正 Token</font>
> 示例：前三个接受，第四个拒绝

### **1. 为什么大模型可以一次验证多个 Token？**

这是投机解码最关键的技术基础。

假设当前已经有上下文：

```log
I love
```

草稿模型生成：

```log
machine learning is interesting
```

现在，目标模型需要验证这几个 Token。

普通 Decode 是：

```log
I love
    -> machine
I love machine
    -> learning
I love machine learning
    -> is
I love machine learning is
    -> interesting
```

需要进行多次串行计算。

投机解码则利用 Transformer 的因果注意力机制（Causal Attention），<font color=blue><b>一次性将整个候选序列输入</b></font>目标模型：

```log
输入序列：
I love machine learning is interesting
```

在一次 Forward 中，目标模型可以并行计算多个位置的输出：

> [!question] TODO: 此处因果掩码要如何设置

| 位置        | 目标模型预测的下一个 Token |
| ----------- | -------------------------- |
| love        | machine                    |
| machine     | learning                   |
| learning    | is                         |
| is          | interesting                |
| interesting | another                    |

注意这里的一个细节：

**Transformer 虽然使用 Causal Mask，但并不意味着所有 Token 必须串行计算。**

Causal Mask 限制的是信息可见性，而不是计算执行顺序。

例如，计算 `learning` 位置时，只能看到：

```log
I love machine learning
```

不能看到后面的 `is interesting`。

因此，多个位置的 Attention、FFN 等计算可以在硬件上并行执行。

这就是为什么目标模型能够用一次 Forward 验证多个候选 Token。

### **2. 验证到底是如何进行的？**

这里需要区分两种情况。

**情况 A：Greedy Decoding**

假设目标模型在每个位置都选择概率最大的 Token：

```
Draft Model:
A B C D E

Target Model:
A B X ...
```

比较结果：

- A：一致，接受。
- B：一致，接受。
- C：不一致，拒绝。
- 后面的 D、E：不能继续接受，因为它们是基于错误的 C 生成的。

最终保留：

```
A B X
```

这里的 X 是目标模型在第一个不一致位置给出的正确 Greedy 结果。

**情况 B：Sampling Decoding**

如果使用 Temperature、Top-K、Top-P 等采样策略，就不能简单比较两个模型生成的 Token 是否相同。

因为草稿模型和目标模型的概率分布可能不同。

经典 Speculative Sampling 使用拒绝采样（Rejection Sampling）保证最终输出分布与目标模型一致。

假设：

- 草稿模型分布为 \(q(x)\)。
- 目标模型分布为 \(p(x)\)。
- 草稿模型采样出了 Token \(x\)。

接受概率为：

\[ P\_{\mathrm{accept}}(x) = \min\left(1,\frac{p(x)}{q(x)}\right) \]

如果拒绝，则从修正分布中重新采样：

\[ p\_{\mathrm{res}}(x) = \frac{\max(0,p(x)-q(x))} {\sum_y \max(0,p(y)-q(y))} \]

这一步非常重要：它使投机解码可以在不改变目标模型采样分布的前提下加速生成。

因此，投机解码有一个重要优势：

**在使用严格的 Speculative Sampling 时，可以做到 Exactness，即保持目标模型原有的生成概率分布，而不只是尽量生成相似的文本。**

## **三、当前主流投机解码技术方案**

从技术发展角度看，我建议把投机解码分成六大类来理解。

它们的核心区别是：**草稿 Token 从哪里来？如何组织候选 Token？又如何验证？**

**投机解码技术路线**

**Draft（候选 Token 生成）**

1. **独立模型**

   Speculative Sampling
   小模型预测

2. **目标模型自身**

   LayerSkip
   浅层网络预测

3. **辅助预测头**

   Medusa / Hydra
   <font color=blue>EAGLE 系列</font>

4. **检索 / 复制**

   PLD / REST
   N-gram

5. **原生多 Token 预测**

   MTP
   模型训练时引入

6. **非自回归草稿**

   <font color=blue>DFlash 等</font>
   块级并行预测

**Verify：目标模型并行验证**

**Commit：接受 Token，更新 KV Cache**

下面逐一介绍。

### **方案一：基于独立小模型的投机解码**

> [!success] 经典方案 Speculative Sampling

这是最早被广泛研究和应用的投机解码方案，也是理解其他方案的基础。

代表论文：

- Fast Inference from Transformers via Speculative Decoding
- Accelerating Large Language Model Decoding with Speculative Sampling

**核心思想：单独训练一个小模型，专门负责预测大模型接下来可能生成的 Token。**

例如：

![Speculative Decoding — A Visual Walkthrough](https://images.openai.com/static-rsc-4/lBupLYhQ2pzxVMhcTfu3OZWZRKaAhjBWLDjZDWpuuvRxMxjEmmVAENjwIWclfN0yRjQTAT3ibBV5ufefUdSjzEDBb8H17V4NyNNeNodi_nnou-NR2RVwcKCfGzfj58olWpLgUYBeCrtp0C7GFWya6c7lu42o9oBsTCif7u4fVSs?purpose=inline)

[推测性解码](https://vizuaraai.github.io/vizuara-ai-daily/speculative-decoding-draft-verify/?utm_source=chatgpt.com)

假设：

| 模型         | 参数量 | 作用           |
| ------------ | ------ | -------------- |
| Draft Model  | 1B     | 生成候选 Token |
| Target Model | 70B    | 验证候选 Token |

运行过程：

1. Draft Model 自回归生成 K 个 Token。
2. 将 K 个 Token 一起送入 Target Model。
3. Target Model 一次 Forward 得到各位置的预测分布。
4. 执行 Greedy 比较或 Speculative Sampling。
5. 接受最长的有效 Token 前缀，拒绝错误 Token。

它的优点：

- 原理简单，容易理解和实现。
- 草稿模型可以独立优化。
- 不需要修改目标大模型的网络结构。
- 适用于不同架构的草稿模型和目标模型。

缺点：

- 需要额外部署一个 Draft Model。
- 额外占用显存和内存带宽。
- 两个模型之间可能存在设备调度和数据传输开销。
- 草稿模型与目标模型差异较大时，Token 接受率会比较低。

**关键优化方向：提高 Draft Model 的预测准确率，同时降低草稿模型的计算开销。**

### **方案二：基于目标模型自身的投机解码**

> [!success] Self-Speculative Decoding

代表技术：

- LayerSkip
- Draft & Verify
- Kangaroo

这类方案解决的是一个问题：

既然已经部署了一个大模型，为什么还要额外部署一个小模型？

能不能直接使用大模型自身的部分网络来完成草稿生成？

#### **2.1 LayerSkip**

Transformer 通常包含几十层甚至上百层。

例如：

```log
Embedding
   |
Layer 1
   |
Layer 2
   |
Layer 3
   |
 ...
   |
Layer 32
   |
LM Head
```

LayerSkip 的核心思想是：

**使用前面一部分 Transformer Layer 生成草稿，再使用完整模型验证。**

例如：

```log
Draft 阶段：

Embedding
   |
Layer 1
   |
Layer 2
   |
 ...
   |
Layer 8
   |
LM Head
   |
生成草稿 Token
```

```log
Verify 阶段：

Embedding
   |
Layer 1
   |
Layer 2
   |
 ...
   |
Layer 32
   |
LM Head
   |
验证草稿 Token
```

为什么前 8 层就可以预测 Token？

因为 Transformer 的中间层已经包含了一定的语义信息，可以通过 LM Head 或辅助预测头映射到词表空间。

但是，中间层预测通常不如完整模型准确。

LayerSkip 会通过特殊的训练策略，让不同深度的网络都具备较好的预测能力。

优点：

- 不需要额外部署独立小模型。
- 可以复用目标模型的权重。
- 减少模型存储和额外部署成本。

缺点：

- 需要训练阶段配合。
- 浅层预测精度可能不足。
- Draft 阶段与 Verify 阶段切换需要管理 KV Cache 和中间状态。

#### **2.2 Kangaroo**

Kangaroo 也是利用目标模型内部结构进行投机预测的一类方法。

其思路是通过引入轻量级的预测模块和模型内部特征复用，减少额外草稿计算，同时提升候选 Token 的接受效率。

你可以先把它理解为：

LayerSkip 更强调使用目标模型的浅层计算路径，而 Kangaroo 探索如何更有效地利用目标模型内部信息进行草稿生成。

### **方案三：基于多预测头的投机解码**

> [!success] Medusa / Hydra

这是另一条非常重要的技术路线。

它的核心思想是：

**不再额外部署一个小模型，而是在目标模型上增加多个预测头，让它们同时预测未来不同位置的 Token。**

#### **3.1 Medusa**

假设普通 Transformer 的最后输出为：

\[ h_t \in \mathbb{R}^{d} \]

传统模型只有一个 LM Head：

\[ P(x\_{t+1}) = \operatorname{Softmax}(W h_t) \]

也就是根据当前位置的隐藏状态，预测下一个 Token。

Medusa 在模型上增加多个预测头：

```log
                Transformer
                     |
                 Hidden State
                     |
          +----------+----------+
          |          |          |
       Head 1     Head 2     Head 3
          |          |          |
       T(t+1)     T(t+2)     T(t+3)
```

例如：

- Head 1：预测下一个 Token。
- Head 2：预测下两个 Token。
- Head 3：预测下三个 Token。

这样就可以并行生成多个候选 Token。

不过，这里存在一个问题：

Head 2 预测第二个 Token 时，并不知道 Head 1 实际生成了什么。

所以它的预测与真正的自回归生成存在差异。

Medusa 通过构造候选 **Token Tree**（候选 Token 树），生成多个可能的 Token 路径，再使用目标模型进行验证。

![LLM Decoding: Balancing Quality and Latency | by Aalok Patwa | Medium](https://images.openai.com/static-rsc-4/6a-ElQ-3ZB4yDRMAV3z5I-HMc1rWPkyGQ4QaJcKO-9B2Rcv-xlUU4MfQiPqUbBU3-zLZeCDk_1wKVfPh3wOdrVm6WVocHHy9Xz0a4tQJ1CG4G899NRcm26ZumPOsPfoXbEEoQtivcPggV1vYYe3wgdqVLKiEaDODqRvQz8fJmLw?purpose=inline)

[medium.com](https://medium.com/%40aalokpatwa/llm-decoding-balancing-quality-and-latency-23632cc0277e?utm_source=chatgpt.com)

例如：

```log
                  当前 Token
                      |
          +-----------+-----------+
          |           |           |
          A           B           C
          |
      +---+---+
      |       |
      D       E
      |
   +--+--+
   |     |
   F     G
```

目标模型可以一次性验证树中的多个候选路径，而不是只验证一条线性序列。

优点：

- 不需要独立的小模型。
- 多个预测头可以并行工作。
- 能够探索多个可能的生成路径。

缺点：

- 需要增加预测头和训练过程。
- 预测头之间的依赖关系处理比较复杂。
- 候选树过大时，会增加验证计算量和 KV Cache 管理开销。

#### **3.2 Hydra**

Hydra 是对 Medusa 的进一步改进。

Medusa 的多个预测头主要是并行预测，不同预测头之间缺少充分的条件依赖。

Hydra 引入了具有顺序依赖关系的预测头：

```
Hidden State
     |
   Head 1
     |
   Token 1
     |
   Head 2 + Token 1
     |
   Token 2
     |
   Head 3 + Token 1 + Token 2
     |
   Token 3
```

这样，后续预测头可以利用前面预测头的结果。

从直觉上讲，这更接近自回归生成的预测过程。

### **方案四：基于隐藏特征预测的投机解码**

> [!success] 重点关注 EAGLE / EAGLE-2 / EAGLE-3

我认为这类方法尤其值得深入研究。

代表技术：

- EAGLE
- EAGLE-2
- EAGLE-3

Medusa 主要预测的是 Token ID，而 EAGLE 的核心思路是预测 Transformer 的隐藏特征（Hidden Features）。

#### **4.1 为什么不直接预测 Token？**

假设目标模型当前产生的隐藏状态是：

\[ h_t \]

普通模型使用 LM Head：

\[ P(x\_{t+1})=\operatorname{Softmax}(W h_t) \]

其中：

- \(h_t\)：隐藏特征。
- \(W\)：LM Head 权重。
- \(P(x\_{t+1})\)：下一个 Token 的概率分布。

如果我们要预测后续多个 Token，直接在 Token 空间预测会遇到一个问题：

Token 是离散的，且下一步的隐藏状态与之前选择的 Token 有复杂的关系。

EAGLE 采取了不同的思路：

**先预测未来的隐藏特征，再通过 LM Head 将隐藏特征映射成 Token。**

大致结构：

```log
Target Model
     |
当前 Hidden Feature
     |
     v
EAGLE Draft Module
     |
预测未来 Hidden Feature
     |
     v
Target LM Head
     |
生成候选 Token
     |
     v
Target Model Verify
```

为什么预测 Hidden Feature 可能更好？

因为隐藏特征包含了比 Token ID 更丰富的语义信息，预测连续的特征空间可以保留更多模型内部信息。

EAGLE 的一个重要特点是利用目标模型的特征来辅助草稿生成，而不是单纯训练一个独立小语言模型。

#### **4.2 EAGLE-2**

EAGLE-2 进一步解决了候选 Token 树如何构建的问题。

不同位置的 Token 预测难度不同：

- 有些位置非常容易预测。
- 有些位置存在很多可能的 Token。
- 有些位置预测错误概率很高。

如果固定使用相同宽度和深度的候选树，就可能浪费大量计算。

EAGLE-2 引入动态候选树（Dynamic Draft Tree）。

例如：

```log
                 Root
                  |
             +----+----+
             |         |
             A         B
             |
          +--+--+
          |     |
          C     D
          |
          E
```

它会根据**预测置信度**等信息动态调整树的结构。

相比固定长度的线性 Draft，能够更灵活地分配候选预测资源。

#### **4.3 EAGLE-3**

EAGLE-3 进一步改进了特征预测机制和训练方法。

它不再简单依赖传统的单层特征预测，而是通过更充分的多层特征利用和训练时的优化，提高草稿预测的质量。

你可以把这一系列理解为：

| 方法    | 核心创新               |
| ------- | ---------------------- |
| EAGLE   | 预测未来隐藏特征       |
| EAGLE-2 | 动态候选 Token 树      |
| EAGLE-3 | 改进特征利用和训练方式 |

EAGLE 系列的重点**不是简单增加预测头，而是改进草稿生成机制本身**。

### **方案五：基于检索和 N-gram 的投机解码**

> [!quote] Training-Free PLD / REST

前面几种方法基本都需要模型预测。

但实际上，有些场景下我们根本不需要使用神经网络预测。

例如：

```log
输入：
The quick brown fox jumps over the lazy dog.

模型正在生成：
The quick brown fox
```

我们发现，当前上下文中已经出现过：

```log
The quick brown fox jumps over the lazy dog.
```

那么可以直接利用历史上下文，预测后续 Token：

```log
jumps over the lazy dog.
```

这就是基于 N-gram 或检索的投机解码。

#### **5.1 N-gram / Prompt Lookup Decoding（PLD）**

基本原理：

1. 在 Prompt 或历史生成 Token 中寻找与当前上下文匹配的 N-gram。
2. 找到匹配片段后，提取其后续 Token。
3. 将这些 Token 作为 Draft。
4. 交给目标模型进行验证。

例如：

```
历史上下文：

A B C D E F G

当前上下文：

A B C

匹配到 A B C
提取后续：

D E F G
```

不需要额外的小模型，草稿生成主要是查找和复制。

#### **5.2 REST**

REST 进一步将检索范围扩展到外部数据存储。

例如：

- 历史生成数据。
- 预先构建的 Token 序列库。
- 特定任务的数据集。

通过检索得到候选 Token，再使用目标模型验证。

优点：

- 几乎不需要额外模型计算。
- 不需要训练 Draft Model。
- 在代码补全、重复文本、固定模板等场景可能非常有效。

缺点：

- 依赖上下文重复程度。
- 对开放式生成、创造性文本不一定有效。
- 检索库构建和查询本身也存在开销。

### **方案六：原生 Multi-Token Prediction（MTP）和块级并行预测**

> [!success] 重要发展方向

这一类需要和 Medusa、EAGLE 区分开。

前面的方法往往是在已经训练好的模型上增加辅助结构，或者使用独立草稿模型。

MTP（Multi-Token Prediction）则可以直接在模型训练阶段引入多 Token 预测目标。

例如，传统语言模型训练：

<!-- prettier-ignore -->
\[ \mathcal{L}_1 = -\log P(x_{t+1}|x_{\leq t}) \]

MTP 会增加预测未来多个 Token 的训练目标：

<!-- prettier-ignore -->
\[ \mathcal{L} = \sum_{i=1}^{K} \lambda_i \left[ -\log P(x_{t+i}|x_{\leq t+i-1}) \right] \]

这里的公式只是说明多 Token 训练目标的基本思想，不代表所有 MTP 架构都使用完全相同的实现。

典型例子是 DeepSeek-V3 的 Multi-Token Prediction 模块。

训练阶段让模型学习预测未来多个 Token，推理阶段可以利用这些预测能力构建投机解码流程。

这里需要注意：

**MTP 不等于一次 Forward 就一定能直接生成 K 个 Token。**

它是一种训练和模型架构机制，是否能够转化为高效推理，还取决于推理时如何组织草稿生成和验证。

另外，近年的研究还出现了基于非自回归模型或块扩散模型的 Draft 方案，例如 DFlash。

这类方法不再严格按照一个 Token 接一个 Token 的方式生成草稿，而是尝试并行预测一整个 Token Block，再交由目标模型验证。

它们的研究重点是降低草稿生成阶段的串行依赖。

## **四、各种方案的横向对比**

前面介绍了六种路线。这里从模型结构、计算开销、训练要求和适用场景几个维度进行对比。

| 技术方案             | Draft 来源            | 是否需要额外训练   | 主要特点             |
| -------------------- | --------------------- | ------------------ | -------------------- |
| Speculative Sampling | 独立小模型            | 通常需要           | 经典 Draft-Verify    |
| LayerSkip            | 目标模型浅层          | 需要配合训练       | 复用原模型           |
| Medusa               | 多个预测头            | 需要               | 多头并行预测         |
| Hydra                | 条件预测头            | 需要               | 预测头之间有依赖     |
| EAGLE                | 隐藏特征预测          | 需要               | 特征级预测           |
| EAGLE-2/3            | 特征预测模块          | 需要               | 动态树、改进特征预测 |
| PLD / REST           | 历史 Token / 检索     | 不需要额外模型训练 | 低成本草稿生成       |
| MTP                  | 原生多 Token 预测模块 | 训练阶段引入       | 模型原生支持         |
| DFlash               | 块级非自回归预测      | 需要               | 并行生成草稿块       |

这里的「需要额外训练」指是否需要针对投机解码训练或调整模型，并不意味着所有方法都需要从头训练目标模型。

### **1. 从计算架构角度比较**

我认为可以从三个核心问题理解不同方案：

| 维度              | 关注的问题                            |
| ----------------- | ------------------------------------- |
| Draft Cost        | 生成 K 个候选 Token 需要多少计算？    |
| Acceptance Rate   | 目标模型能够接受多少个候选 Token？    |
| Verification Cost | 目标模型验证候选 Token 需要多少计算？ |

假设：

- 每轮 Draft 生成 5 个 Token。
- 平均接受 3.5 个 Token。
- 一次目标模型验证耗时 20ms。
- Draft 阶段耗时 3ms。

那么一次投机解码大致可以生成：

\[ 3.5 + 1 = 4.5 \text{ Tokens} \]

这里的 +1 表示拒绝位置由目标模型补出的 Token。

总耗时约为：

\[ T=20+3=23ms \]

平均每个 Token 的耗时：

\[ T\_{\text{token}}=\frac{23}{4.5} \approx 5.11ms \]

如果普通 Decode 每个 Token 需要 20ms，那么理论上：

\[ Speedup=\frac{20}{5.11}\approx 3.91 \]

这是一个简化的理想化示例，实际速度还会受到 KV Cache 更新、树验证、调度、内存访问等开销影响。

### **2. 一个非常重要的认识：预测长度不等于接受长度**

假设 Draft Model 一次生成 8 个 Token：

```
T1 T2 T3 T4 T5 T6 T7 T8
```

目标模型实际只接受了：

```
T1 T2 T3
```

那么本轮有效生成长度只有：

\[ 3+1=4 \]

而不是 8。

因此，评价投机解码不能只看草稿模型能生成多少 Token，还要看：

- 平均接受长度（Average Acceptance Length）。
- Token 接受率（Acceptance Rate）。
- 每轮投机解码耗时。
- 每个有效输出 Token 的实际耗时。

### **3. 为什么不同方法会出现不同的加速效果？**

假设两种方案：

- 方案 A：Draft Cost 很低，但接受率只有 30%。
- 方案 B：Draft Cost 较高，但接受率达到 80%。

方案 B 不一定更快，因为它的草稿阶段可能已经消耗了大量计算资源。

所以投机解码真正要优化的是：

\[ \text{最大化有效 Token 吞吐量} \]

而不是单独最大化接受率。

## **五、投机解码还有哪些重要的技术优化方向？**

除了 Draft 算法本身，还有几个重要的系统级方向。

### **1. Linear Draft vs Tree Draft**

这是候选序列组织方式的区别。

**Linear Draft：线性草稿**

```log
Root
 |
 A
 |
 B
 |
 C
 |
 D
```

一次只生成一条候选路径。

优点是实现简单，验证和 KV Cache 管理也比较直接。

缺点是如果某个位置预测不确定，后续所有 Token 都可能受到影响。

**Tree Draft：树形草稿**

```
          Root
            |
       +----+----+
       |         |
       A         B
       |
    +--+--+
    |     |
    C     D
```

同时探索多条候选路径。

优点是可以覆盖更多可能性，提高找到目标模型认可路径的机会。

缺点是：

- 需要维护树结构。
- Attention Mask 更复杂。
- KV Cache 的分配、复用和回收更复杂。
- 验证计算量可能增加。

EAGLE-2、Medusa、SpecInfer 等技术都涉及候选树或树形验证。

### **2. 动态 Draft 长度**

传统方法可能固定每轮预测 5 个 Token：

```
每轮 Draft 长度 = 5
```

但不同场景的预测难度不同。

例如：

```
简单文本：
The capital of France is Paris.
```

后续 Token 相对容易预测。

而对于复杂代码：

```
template<typename T, typename Allocator>
```

后续内容可能存在多种可能。

因此可以动态调整 Draft 长度：

```
预测置信度高 -> 增加 Draft 长度

预测置信度低 -> 减少 Draft 长度
```

这能够减少无效草稿计算。

### **3. 多个 Draft Model 协同**

还有一些方案会同时使用多个草稿模型：

```
          Target Model
               |
       +-------+-------+
       |       |       |
    Draft A Draft B Draft C
       |       |       |
       +-------+-------+
               |
         Candidate Tree
               |
           Verification
```

不同草稿模型可以有不同的预测能力和计算成本。

系统可以根据当前任务选择合适的草稿来源。

### **4. 与 KV Cache 的结合**

这是实际工程实现中非常关键的一部分。

普通自回归解码：

```
Token 1 -> KV Cache
Token 2 -> KV Cache
Token 3 -> KV Cache
```

投机解码：

```
Draft Token 1
Draft Token 2
Draft Token 3
Draft Token 4
       |
       v
Target Model 一次验证
       |
       v
确定接受哪些 Token
       |
       v
提交对应 KV Cache
```

这里有一个关键问题：

目标模型在验证过程中，可能已经为所有候选 Token 计算了 KV Cache，但最终只接受了其中一部分。

因此必须能够：

- 保留已接受 Token 对应的 KV Cache。
- 丢弃被拒绝 Token 对应的 KV Cache。
- 正确处理候选树中不同分支的 KV Cache。
- 保证下一轮生成的上下文与已接受序列一致。

对于 Ascend NPU 这类硬件加速平台，这部分涉及显存管理、KV Cache 地址管理、Attention Mask、数据搬运和算子调度等问题。

## **六、从大模型推理部署角度，应该如何理解这些技术？**

如果从实际推理系统的角度看，我建议将投机解码拆成四个模块：

## **投机解码推理系统架构**

**1. Draft Engine**

负责生成候选 Token

独立小模型 / EAGLE / Medusa / PLD / MTP

**2. Verification Engine**

负责目标模型并行验证

Causal Attention / Tree Attention / Logits 计算

**3. Acceptance Engine**

负责确定最终接受的 Token

Greedy Matching / Rejection Sampling

**4. State Management**

负责维护推理状态

KV Cache / Position ID / Attention Mask / Token Buffer

这里尤其需要注意，投机解码并不只是增加一个 Draft Model 或增加几个预测头。

它会改变原来 Decode 阶段的执行模式：

| 普通 Decode           | Speculative Decode      |
| --------------------- | ----------------------- |
| 单 Token 计算         | 多 Token 并行验证       |
| 单条序列              | 可能是多条候选路径      |
| 顺序更新 KV Cache     | 批量验证、选择性提交    |
| 单步 LM Head          | 多位置 Logits 计算      |
| 普通 Causal Attention | 可能涉及 Tree Attention |

因此，真正实现投机解码时，往往需要模型结构、算子实现、KV Cache 管理和推理调度共同配合。

## **七、目前应该重点关注哪些技术？**

如果按照技术成熟度、研究价值和工程实现价值来划分，我建议这样理解：

**1. EAGLE 系列**

**重点研究**

特征预测、Draft Tree、动态预测，是目前非常值得关注的一条路线。特别适合研究 Draft 模块和目标模型之间的特征交互。

![投机解码EAGLE精读_eagle: speculative sampling requires rethinking fe-CSDN博客](https://images.openai.com/static-rsc-4/e3xl4IcAkuSMAnh-n0PsVJ7bBg_DTH3yri-l2dgeTuBF6CeSHuASFb7gElgXlmpg3QXxEHuK2eO_-R3Yj73ux7sA_wD83ySg1KOiajgoqROrN4Yc3W7f8R3vBWfUYWPyfAEQzXB_bvqTtM0FokCT5CRq2eQA5d7wzRfHbSa2Vz0?purpose=inline)

**2. Medusa / Hydra**

**重点研究**

适合研究多预测头、并行 Token 预测和 Tree Attention 的实现。

![How Speculative Decoding Boosts vLLM Performance by up to 2.8x | vLLM Blog](https://images.openai.com/static-rsc-4/eL0JhvLFSu-9VbK1uefQrOZWynOf7pKoibq2w9Q2JyF9xT4z0RDNLvt9Kzp2Q_qpTE4KTE-mtsukavJ8Lw46GAzDznMeUubwq8Tf36hwTGXfMa8uRQ7FwAnqiqlxCgAHTEqTen0OU8Vd73pv_CX_FqiBhx7DEI3XXxvRZY1T7bk?purpose=inline)

**3. MTP**

**重点研究**

重点理解模型训练时如何引入多 Token 预测，以及如何将训练能力转化为推理加速能力。

![Understanding DeepSeek-V3 Architecture | by Dewang Sultania | My musings with LLMs | Medium](https://images.openai.com/static-rsc-4/0jVQrssAWCvUfWXNWxOe4iGHO7BkFC8bMZi2jRT1UkgcfwKvANI5wQ7ODBty6rcb3ToJldWB3o-cQNK5a1mhsmYq3Cpe0o_bC17tzPgJhVH8gA8uIWMYMVywDWDvWKOiyODP9N1_7NHggt-mxaLstWUmXgdeGgFYSoAS-DlJHow?purpose=inline)

**4. LayerSkip**

适合研究模型 Early Exit、浅层预测和共享模型权重的实现。

![LayerSkip: faster LLM Inference with Early Exit and Self-speculative decoding | by SACHIN KUMAR | Medium](https://images.openai.com/static-rsc-4/dkXW8aH8WrDGxmwhQPcwAtnd8PS3JvYHeJZ-OTsdnkfqD2sG5LUBLPOkbc7BO8ouDvgUIvqH1K3F2Qs2Jr_GE8Fac6Y39QqC7QoNRvC4peV3H98N9E24cD-nhu3noZN0pp1HXc6BNyZ8pmXpN1Sw4dpiylK27TbkISVtsyeKVFo?purpose=inline)

**5. DFlash 等块级并行 Draft**

新兴方向

重点关注非自回归草稿生成，以及如何减少 Draft 阶段的串行依赖。

![(PDF) DFlash: Block Diffusion for Flash Speculative Decoding](https://images.openai.com/static-rsc-4/_qfYGMSrhI6a7JHhpmPvz5I9iI6A8CTqH_ist5drSPQ1ZhZ-b0MafLVgpnGwzgcyfPq8jEzeeEjdhnAEyrHkrJGuJn2oU9a6ahWExkltfxAS2WCbCZcGR2hgD0SW1lHc9NOi1FpCXIv0lL9hNG9YUYqdyrccUokJo-8tRQLdZck?purpose=inline)

这里的排序是我的学习和技术研究优先级建议，不是性能排名。2026 年的相关综述也已经从 Draft 来源、候选结构、验证正确性和 Runtime 执行等维度对这类方法进行了系统分类。

## **八、建议的学习路线**

如果你是想真正理解这项技术，而不仅仅是知道有哪些论文，我建议分成四个阶段。

1. **第一阶段：理解经典投机解码**

   先掌握：
   - Autoregressive Decoding
   - Draft-Verify
   - Greedy Verification
   - Speculative Sampling
   - Rejection Sampling

   目标：理解为什么一次 Forward 可以接受多个 Token，以及如何保证输出分布不变。

2. **第二阶段：理解不同 Draft 生成机制**

   重点阅读：
   - Speculative Sampling
   - Medusa
   - EAGLE
   - LayerSkip
   - MTP

   目标：理解小模型预测、预测头、隐藏特征预测、浅层预测之间的区别。

3. **第三阶段：理解候选树和验证机制**

   重点学习：
   - Linear Draft
   - Tree Draft
   - Tree Attention
   - Dynamic Draft Tree
   - KV Cache 管理

   目标：理解如何在一次目标模型 Forward 中验证多条候选路径。

4. **第四阶段：研究硬件和推理系统优化**

   重点研究：
   - Draft / Verify 算子融合
   - Attention Mask 构造
   - 多 Token Prefill
   - KV Cache 选择性提交
   - 动态 Draft 长度
   - Memory Bandwidth 和计算资源利用率

   目标：真正理解投机解码在 NPU/GPU 上如何落地，以及如何获得实际性能收益。

### **推荐阅读资料**

下面几篇适合建立完整的知识体系：

| 资料                                                                                                                                                            | 推荐理由                          |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| [Unlocking Efficiency in LLM Inference: A Comprehensive Survey of Speculative Decoding](https://aclanthology.org/2024.findings-acl.456/?utm_source=chatgpt.com) | 入门综述，了解经典技术分类        |
| [Speculative Decoding and Beyond](https://arxiv.org/abs/2502.19732?utm_source=chatgpt.com)                                                                      | 更全面的生成与验证技术综述        |
| [Speculative Decoding Reading List 2026](https://www.iesl.cs.umass.edu/diffusion/reading/2026-06-17-speculative-decoding/?utm_source=chatgpt.com)               | 包含 EAGLE、Medusa、DFlash 等方向 |
| [From Draft-Then-Verify to Systems Co-Design](https://ieeexplore.ieee.org/abstract/document/11719495?utm_source=chatgpt.com)                                    | 2026 年的系统级综述，适合深入研究 |
| [Awesome Speculative Decoding](https://github.com/NeuraLiying/awesome-speculative-decoding?utm_source=chatgpt.com)                                              | 论文和开源实现索引                |

## **九、最后总结：建立一个统一的认识**

我建议你暂时不要把这些技术看成完全独立的算法，而是统一理解为：

\[ \boxed{ \text{Draft} \rightarrow \text{Verify} \rightarrow \text{Accept} \rightarrow \text{Update State} } \]

它们的核心区别在于 Draft 阶段：

- Speculative Sampling：使用独立小模型生成草稿。
- LayerSkip：使用目标模型的浅层生成草稿。
- Medusa：使用多个预测头生成草稿。
- EAGLE：预测未来隐藏特征，再生成草稿 Token。
- PLD：从历史上下文中检索草稿。
- MTP：利用模型训练阶段获得的多 Token 预测能力。
- DFlash：利用块级非自回归方式生成草稿。

**结合 AscendC/NPU 算子开发，我建议后续优先深入 EAGLE 和 Medusa，再研究 Tree Attention 和 KV Cache 管理。**

原因是这几部分能把算法层和硬件执行层联系起来：

1. EAGLE：研究隐藏特征预测和 Draft 模块。
2. Medusa：研究多头并行预测和候选树。
3. Tree Attention：研究如何利用 Attention Mask 实现树形候选验证。
4. KV Cache：研究候选分支的缓存管理和状态提交。

下一步最值得深入的问题是：**为什么 Transformer 能够通过一次 Forward，同时验证一整棵 Token Tree？**

这会涉及 Causal Attention、Tree Attention Mask、Position ID 和 KV Cache，是从理解投机解码原理走向实际算子实现的关键一步。
