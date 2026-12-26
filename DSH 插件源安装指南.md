# DSH 插件源安装指南（外网环境）

> 适用范围：可直连公网、无需企业代理和自定义根证书的 Windows 设备。  
> 阅读目标：先理解 DSH 的插件获取方式，再按步骤配置原生索引源或第三方市场插件。

## 1. 安装方式总览

先区分“从哪里发现插件”和“实际安装什么”：

| 方式 | 本质 | 入口 | 特点 |
| --- | --- | --- | --- |
| 官方自带可选插件 | 随 DSH 分发的官方组合包 | **插件** 页开关 | 无需额外源，应优先检查 |
| 原生索引源 | 给原生 **发现** 页读取的 JSON 目录 | **发现 → 添加/管理索引源** | 轻量，只增加数据源，不增加第三方 Host 代码 |
| 第三方市场插件 | 自带前后端的完整 DSH 插件，如 `dshmarket` | **添加插件**或 Agent | 界面和功能更丰富，但增加第三方运行代码与权限 |
| 精确安装插件本体 | 按 npm 包名、Git 地址、压缩包或本地目录安装 | **添加插件** | 不依赖市场浏览界面，适合已知目标 |

建议顺序：

1. 只想要更多插件选择：先加**原生索引源**。
2. 想要更丰富的浏览、收藏、更新、诊断界面：再把 `dshmarket` 作为可选插件安装。
3. 索引与市场可以并存。索引展示条目不代表已安装插件，也不会自动执行插件代码。

## 2. 常见插件源

| 名称 | 类型 | 地址或安装目标 | 定位 |
| --- | --- | --- | --- |
| DSH 官方可选插件 | 随包提供 | 插件页开关 | 官方能力，先查是否已满足需求 |
| Awesome DSH Plugin | 原生索引 | `https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json` | 社区维护，规模大、更新活跃，以 npm 包为主 |
| Open Plugin Market | 原生索引 | `https://dshopen.org/index.json`；备用 Worker：`https://dshopen.polang.workers.dev/index.json` | 社区精选型目录，中文标题与图标较友好 |
| realguan 的 DSH 插件市场 | 原生索引 | `https://realguan.github.io/dsh-plugin-market/dsh-index.json` | 条目更多、文件较大，含较多 Git 来源；仅作备选 |
| `dshmarket` | 第三方市场插件 | npm 包 `dshmarket` | 独立市场界面，主要读取 Awesome 上游目录，不是原生索引的替代品 |

原则：

- DSH 不内置公共索引源，社区目录的内容、排名和兼容性由第三方维护，不代表官方安全审计。
- Open Plugin Market 的主地址与 Worker 属于同一项目，主地址可用时优先主地址。
- dshmarket 是市场客户端，不会让底层插件数量凭空翻倍；它的价值在管理体验。

## 3. 通用准备

1. 确认 DSH Desktop 正常启动，当前 profile 名称记为 `<profile>`；下文的 `desktop` 是常见示例，不一定是你的 profile。
2. 外网直连无需配置企业代理或自定义根证书。若实际依赖本地 VPN/系统代理，需另外让 DSH 认识该代理；DSH 不会自动读取 Windows 系统代理。
3. 若使用原生索引，在 **插件 → 实验性插件** 中打开 **自定义插件索引**，插件页会出现 **发现**。
4. 修改前备份 profile 的配置与清单。常见位置：

   ```text
   Windows:      %USERPROFILE%\.dsh\profiles\<profile>\
   其他环境:     $DSH_HOME/profiles/<profile>/
   ```

   主要文件包括 `cordis.patch.yml`、`package.json`；`.env` 或配置可能含凭据，备份不要外传。

## 4. 方式一：添加原生索引源

### 4.1 界面操作

1. 打开 **插件 → 发现**。
2. 首次使用点击 **添加索引源**；已有来源时点击左上角索引菜单 → **管理索引源…**。
3. 粘贴 Awesome 地址 `https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json`，保存并等待读取。
4. 在索引菜单选择 **Awesome DSH Plugin 插件精选**，搜索 `mole`、`memory` 或 `slides` 验证卡片与详情。
5. 添加其他原生源的方法相同，替换为第 2 节对应 URL 即可。

### 4.2 配置文件方式

编辑 `<DSH_HOME>/profiles/<profile>/cordis.patch.yml`，在已有 `plugin-market` 条目中维护：

```yaml
- id: plugin-market
  name: "@deepseek-ai/dsh-plugin-market"
  config:
    fetchTimeoutMs: 120000
    indexes:
      - https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json
      # - <其他可信索引 URL>；保留原有来源，不要重复添加同一 URL
```

如果已有 `- id: plugin-market`，只合并 `config`，不要重复创建同名条目。

- `indexes`：要显示的索引地址数组；界面与 YAML 改的是同一份配置。
- `fetchTimeoutMs`：读取索引或详情文档的超时，默认 `15000`；大索引或慢网络建议 `120000`，可酌情到 `180000`。
- `maxBytes`：默认 128 MiB，通常足够。
- 保存后通常可热重载；未出现时完整重启 DSH。多个索引用左上角菜单切换，不会自动合并去重。

Awesome 的 CDN 临时不可达时，可尝试同一 npm 包的公共备份地址：`https://unpkg.com/dsh-plugin-catalog/index.json` 或 `https://fastly.jsdelivr.net/npm/dsh-plugin-catalog/index.json`。以实际返回合法 JSON 且标题正确为准。

### 4.3 验证与排错

成功判据：索引名称显示为可读标题而不是裸域名；能搜索和打开插件卡片；卡片可见版本、来源与兼容信息。

| 现象 | 排查方向 |
| --- | --- |
| 只显示域名并提示无法读取索引 | 尚未成功下载/解析：检查 URL、网络、超时；浏览器或 PowerShell 能打开不代表 DSH 的 Node 网络路径也能打开 |
| 调整超时后仍很快或约 10 秒失败 | 多为连接、DNS、TLS、安全软件或未配置的代理，不是总读取时限不足 |
| 内容/数量暂时不变 | 索引有更新周期，成功结果默认缓存 `cacheTtlMs=600000`（10 分钟） |
| 搜索不到某插件 | 当前选中的可能是另一个索引，或该包尚未被目录收录；索引不是实时 npm 搜索 |
| 想确认 JSON 本身 | 可用 `Invoke-RestMethod <URL>` 或 `curl` 检查 `format=1`、`title`、`plugins` 数量 |

## 5. 方式二：安装第三方市场插件 dshmarket

### 5.1 包信息

- npm 包名：`dshmarket`，一个词，没有连字符；许可证 MIT。
- 建议固定经核对的稳定版本，例如 `dshmarket@1.88.11`，不要直接跟 Beta/Dev 或相似名称的包。
- 上游：`https://github.com/dsh-market/dsh-market`。它是社区第三方插件，不是 DSH 官方组件，也不替代原生索引。

### 5.2 界面安装

1. 打开 **插件 → 添加插件**。
2. 输入固定版本 `dshmarket@1.88.11`，选择可用公共 npm 源，点击安装。
3. 等待安装完成后点击 **立即启用**。
4. 打开或刷新 **插件** 页，在 **已安装** 旁进入新增的 **插件市场**。若页面未更新，刷新或重开 DSH。

### 5.3 通过 Agent 安装

在当前 DSH 对话中说明：

```text
请使用当前运行 DSH 的插件管理器，把 dshmarket@1.88.11 安装到当前 profile 并启用。
```

对应插件管理参数：

```yaml
action: install_bundle
target: dshmarket@1.88.11
enabled: true
```

使用运行中实例的插件管理器，不用版本可能不一致的全局 CLI，也不手改 `node_modules`。以返回的 `application: applied`、`enabled: true` 和预期版本为准。

### 5.4 成功状态与使用边界

- profile 的 `package.json` 中会新增 `dependencies.dshmarket`，并将其加入 `dsh.profile.bundles`。
- 运行条目 `dsh-market` 应为启用且 active；插件页出现 **插件市场**，原生 **发现** 仍存在。
- pnpm 可能自动在 `pnpm-workspace.yaml` 记录固定版本的 `minimumReleaseAgeExclude`，属于正常供应链策略记录。
- dshmarket 会调用 pnpm、写入 profile、管理其他插件；部分操作可重启宿主，权限高于只读索引。
- 默认可能含匿名使用计数及联网获取目录/图片；可在设置关闭或使用项目约定环境变量。AI 搜索、推荐会消耗模型 token，仅在主动触发时运行。
- 保持稳定版；更新或安装其他插件前查看来源、构建脚本与权限提示。

## 6. 维护、卸载与安全

### 6.1 回退与卸载

- **原生索引**：在索引管理界面删除，或从 `plugin-market.config.indexes` 移除对应 URL；不再需要大超时则删除 `fetchTimeoutMs` 恢复默认。移除索引不会卸载已安装插件。
- **dshmarket**：通过插件管理界面或 Agent 对 bundle `dshmarket` 停用/卸载，不手删 `node_modules`。卸载市场不会自动删除原生索引或你另行安装的插件。

### 6.2 常见问题

| 问题 | 处理 |
| --- | --- |
| dshmarket 找不到包 | 核对包名、固定版本及 npm 源 |
| 提示安装脚本待批准 | 先看具体包名；只放行可信且确有需要的脚本，不全局放开 |
| 安装成功但无新标签 | 确认已启用且运行条目 active；刷新页面或重启 DSH |
| 市场部分资源加载失败 | 市场的目录、图片、评论等在线资源受网络影响，与原生索引可用性是两条链路 |

### 6.3 安全原则

- 优先原生索引等低侵入方案；只为明确需求安装高权限市场插件。
- 安装具体社区插件前核对包名、版本、仓库、许可证、权限提示和脚本。
- 不在配置、文档或命令历史留真实密钥；遇到 TLS 问题时信任明确的可信 CA，不全局关闭校验。
