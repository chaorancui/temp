# DSH 插件源安装指南（外网环境）

> 适用场景：可直连公网的 Windows 电脑。  
> 验证与参考资料：DeepSeek Harness Desktop `0.3.0-rc.5`、dshmarket 官方 npm 元数据与上游文档。  
> 文档更新：2026-12-25。

## 1. 先了解：DSH 安装插件源有哪几种方式

在 DSH 里获取插件，先区分“去哪里找”和“装什么”：

| 方式             | 本质                                                | 是否需要安装第三方市场软件 | 入口                                 |
| ---------------- | --------------------------------------------------- | -------------------------- | ------------------------------------ |
| 官方自带可选插件 | 随 DSH 分发、默认关闭的官方组合包                   | 不需要                     | **插件** 页直接打开对应开关          |
| 原生索引源       | 给原生 **发现** 页读取的 JSON 插件目录              | 不需要，只增加数据源       | **插件 → 发现 → 添加/管理索引源**    |
| 第三方市场插件   | 一个完整的 DSH 插件，安装后提供自己的市场界面       | 需要，例如 `dshmarket`     | **插件 → 添加插件**，或让 Agent 安装 |
| 精确安装插件本体 | 知道 npm 包名、Git 地址、压缩包或本地目录后直接安装 | 不需要市场界面             | **插件 → 添加插件**                  |

本文重点讲前两种社区扩展路线：

1. **原生索引源**：把公开目录的 JSON 地址加入 DSH 自带「发现」页。轻量，不增加第三方 Host 代码。本文以 Awesome DSH Plugin 为主，同时介绍 Open Plugin Market 等常见来源。
2. **第三方市场插件**：把 `dshmarket` 安装进 profile，获得功能更丰富的独立「插件市场」标签页。它本身是第三方软件，也可以和原生索引同时使用。

“索引里列出一个插件”不等于“已经安装该插件”。原生索引和 dshmarket 都是浏览入口，具体安装哪个社区插件仍需单独选择并确认来源。

## 2. 常见插件源速览

| 名称                                   | 类型           | 地址或安装目标                                                                                       | 特点                                                                                                   |
| -------------------------------------- | -------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| DSH 官方可选插件                       | 随包提供       | 插件页开关                                                                                           | 不需要第三方源，适合先检查 DSH 是否已自带所需能力                                                      |
| **Awesome DSH Plugin**                 | 原生索引       | `https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json`                                         | 社区目录，规模大、更新活跃；2026-12-25 验证为 9,140 个条目，以 npm 包为主                              |
| **Open Plugin Market（开放插件市场）** | 原生索引       | `https://dshopen.org/index.json`；本项目 Worker 地址 `https://dshopen.polang.workers.dev/index.json` | 偏精选，2026-12-24 验证为 1,803 个插件，其中 1,555 个 npm、248 个固定 Git 提交；中文标题和图标较完整   |
| realguan 的 DSH 插件市场               | 原生索引       | `https://realguan.github.io/dsh-plugin-market/dsh-index.json`                                        | 规模更大，2026-12-24 验证为 16,237 个条目，约 23 MB；包含大量 Git 条目，维护成熟度与质量参差，仅作备选 |
| **dshmarket**                          | 第三方市场插件 | npm `dshmarket@1.88.11`                                                                              | MIT，独立市场界面，功能丰富；上游主要读取 Awesome DSH Plugin 的目录，不是另一个独立插件库              |

补充说明：

- DSH 当前没有内置公共索引源，公共目录由社区维护。以上数量会动态变化，不是安装成功率或安全性的保证。
- Open Plugin Market 主地址和 Worker 地址属于同一社区项目；外网优先使用其 README 给出的主地址，主地址不可达时可试 Worker。
- dshmarket 是**市场客户端**，不是原生 Discover 的索引 URL。安装它主要提升浏览、更新、诊断等体验，并不等于给 DSH 增加一倍独立插件。

## 3. 安装前准备（外网）

1. 确认 DSH Desktop 能正常打开 **插件** 页；当前桌面 profile 为 `desktop`。
2. 外网直连环境不需要为企业 HTTP 代理、TLS 根证书或内网 registry 做额外配置。
3. 若添加原生索引，确认 **实验性插件 → 自定义插件索引** 已开启；开启后会出现 **发现** 标签页。
4. 修改配置前，备份 `%USERPROFILE%\.dsh\profiles\desktop` 下的 `cordis.patch.yml`、`package.json` 等文件。配置或 `.env` 可能包含凭据，不要公开备份内容。
5. 第三方索引中的描述、Star、下载量均由社区提供；第三方市场插件会读写 profile 并管理其他插件，安装前应接受其对应当的信任边界。

## 4. 方式一：添加原生索引源

原生索引只影响「发现」页的数据来源，是风险较小、最容易恢复的方式。

### 4.1 在界面添加 Awesome DSH Plugin

1. 打开 DSH Desktop → **插件 → 发现**。
2. 首次使用时点击 **添加索引源**；已有来源时点击左上角索引菜单 → **管理索引源…**。
3. 粘贴：

   ```text
   https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json
   ```

4. 保存并等待下载校验。外网约 7～8 MB，正常数秒完成。
5. 成功后索引菜单显示 **Awesome DSH Plugin 插件精选**；搜索 `mole`、`memory` 或 `slides` 验证。

如果名称只显示 `cdn.jsdelivr.net` 并提示「无法读取此索引」，说明尚未成功读取，按 4.4 排查。

### 4.2 通过 profile 配置添加 Awesome

配置文件：

```text
C:\Users\<Windows用户名>\.dsh\profiles\desktop\cordis.patch.yml
```

`plugin-market` 配置示例：

```yaml
- id: plugin-market
  name: "@deepseek-ai/dsh-plugin-market"
  config:
    fetchTimeoutMs: 120000
    indexes:
      - https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json
```

如果文件已有 `- id: plugin-market`，只需在它的 `indexes` 中追加，不要新建重复的同名条目。

| 字段             | 含义                                         | 建议                                               |
| ---------------- | -------------------------------------------- | -------------------------------------------------- |
| `indexes`        | 「发现」页索引地址数组                       | 保留已有来源，在末尾追加；界面与 YAML 是同一份配置 |
| `fetchTimeoutMs` | 单次读取索引或详情文档的超时，默认 15,000 ms | Awesome 建议 `120000`，慢网络更稳                  |
| `maxBytes`       | 索引最大字节数，默认 128 MiB                 | 约 8 MB 的 Awesome 无需修改                        |

保存后通常可热重载；若没有出现新来源，完整重启 DSH Desktop。若已有其他来源，合并后类似：

```yaml
- id: plugin-market
  name: "@deepseek-ai/dsh-plugin-market"
  config:
    fetchTimeoutMs: 120000
    indexes:
      - https://example.com/existing-index.json # 原有来源示例
      - https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json
```

### 4.3 添加其他常见索引源

入口与 4.1 完全相同，只是粘贴的 URL 不同；也可以直接把 URL 加入同一个 `indexes` 数组。

- **Open Plugin Market**

  ```text
  https://dshopen.org/index.json
  ```

  如果主地址不可达，可尝试：

  ```text
  https://dshopen.polang.workers.dev/index.json
  ```

- **realguan 的 DSH 插件市场（备选）**

  ```text
  https://realguan.github.io/dsh-plugin-market/dsh-index.json
  ```

  文件较大且条目质量参差，建议 `fetchTimeoutMs` 至少 `120000`，慢网络可设 `180000`。

注意：

- 原生「发现」一次展示当前选中的索引，多个来源通过左上角菜单切换，不是合并成一张去重后的总表。
- 不要同时重复添加同一个 URL；同一社区项目的不同入口也可能包含大量重复条目。
- 若只是某个 CDN 不可达，Awesome 还可尝试同一 npm 包的 `https://unpkg.com/dsh-plugin-catalog/index.json` 或 `https://fastly.jsdelivr.net/npm/dsh-plugin-catalog/index.json`。以实际返回合法 JSON、标题正确为准。

### 4.4 验证原生索引是否成功

页面正常表现：

- 索引名称显示 **Awesome DSH Plugin 插件精选**，不是裸主机名；
- 能搜索到插件卡片，点开卡片可看版本、简介、仓库、来源和兼容性提示。

PowerShell 也可直接检查内容：

```powershell
$index = Invoke-RestMethod -Uri 'https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json'
$index.title.zh
$index.format
$index.plugins.Count
```

正常应得到 `Awesome DSH Plugin 插件精选`、`1`、以及数千到上万不等的数量（2026-12-25 为 9,140）。该命令会下载整份 JSON，慢网络需要等待。

## 5. 方式二：安装第三方市场插件 dshmarket

### 5.1 包信息与定位

截至 2026-12-25 的 npm 稳定版信息：

| 项目     | 值                                                                       |
| -------- | ------------------------------------------------------------------------ |
| 包名     | `dshmarket`（一个词，没有连字符）                                        |
| 稳定版本 | `1.88.11`                                                                |
| 许可证   | MIT                                                                      |
| DSH 范围 | `engines.dsh: >=0.1.0-rc.7`，覆盖 `0.3.0-rc.5`                           |
| 解包大小 | 约 4.65 MB、177 个文件                                                   |
| 上游     | `https://github.com/dsh-market/dsh-market`，主页 `https://dshmarket.com` |

它不是 DSH 官方组件，也不是 Awesome 索引的替代品。安装 dshmarket 不会删除原有原生索引；原生「发现」和第三方「插件市场」可同时存在。

### 5.2 在 DSH 界面安装（推荐）

1. 打开 DSH Desktop → **插件 → 添加插件**。
2. 输入固定版本，避免自动漂移到未验证的新版本：

   ```text
   dshmarket@1.88.11
   ```

3. 选择外网可用的 npm 源（官方 npm 或可用镜像），点击 **安装**。
4. 等待包解析和下载完成。dshmarket 发布的是预构建包；若出现需要放行的未知安装脚本，先核对来源，不要盲目同意。
5. 完成后点击 **立即启用**。
6. 打开或刷新 **插件** 页，在 **已安装** 旁找到新增的 **插件市场** 标签页。Client 热更新生效时很快出现，否则刷新页面或重开 DSH。

### 5.3 让当前 DSH 的 Agent 安装

可在新会话中直接说：

```text
请用当前运行 DSH 的插件管理器，把 dshmarket@1.88.11 安装到当前 desktop profile 并启用。
```

对应插件管理参数：

```yaml
action: install_bundle
target: dshmarket@1.88.11
enabled: true
```

使用运行中 DSH 的插件管理器，不要用可能与 Desktop 版本不一致的全局 `dsh` CLI，也不必手工改 `package.json`。以工具结果的 `application`、`enabled`、版本为准，而不只看日志。

### 5.4 安装后预期状态

profile 的 `package.json` 应记录类似：

```json
{
  "dependencies": { "dshmarket": "1.88.11" },
  "dsh": { "profile": { "bundles": ["…原有组合包…", "dshmarket"] } }
}
```

成功判据：

- 插件管理器结果 `application: applied`、`enabled: true`，没有待放行脚本；
- 运行条目 `include:dsh-market` 为 `enabled: true`、`fiberPhase: active`，插件行 id 为 `dsh-market`；
- 插件页可进入 dshmarket 的 **插件市场**，原生 **发现** 仍在；
- 原有索引和其他插件保留。

DSH/pnpm 可能自动在 profile 的 `pnpm-workspace.yaml` 中记录 `minimumReleaseAgeExclude: [dshmarket@1.88.11]` 这类供应链策略例外；这是针对已固定版本的正常记录，应保留。

### 5.5 体验、隐私与权限

- dshmarket 界面包含目录浏览、搜索、截图、评论、收藏、更新、诊断、主题等；实际可用项取决于版本与网络。
- 它按设计会调用 pnpm、修改 profile、安装或更新其他插件，部分操作可重启宿主，权限明显大于只读索引。
- 上游文档说明默认每天发送匿名使用计数（随机安装 ID、市场版本、DSH 版本、宿主类型、区域及是否打开过市场页）；可在市场设置关闭，或设置 `DSH_MARKET_TELEMETRY=0` / `DO_NOT_TRACK=1`。
- AI 搜索、`/find-plugin`、AI 推荐使用你配置的模型和 token，仅在主动触发时运行。
- 更新提醒默认关闭；体验初期保持稳定版，不切换到 Beta/Dev。

## 6. 验证、排错与回退

### 6.1 原生索引常见问题

| 现象                                      | 原因与处理                                                                                                                                                              |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 名称显示 `cdn.jsdelivr.net`，提示无法读取 | 尚未成功获取索引。确认 URL 无误、外网可达，增大 `fetchTimeoutMs` 后重试                                                                                                 |
| 等待约 10 秒失败，增大超时无效            | 多为连接或 TLS 层问题。纯外网检查 DNS、系统时间、防火墙/安全软件；若机器实际依赖本地 VPN/系统代理，DSH 不会自动读取 Windows 系统代理，需要另外配置 DSH 可识别的代理环境 |
| 浏览器能打开但 DSH 不行                   | 浏览器和 DSH 网络路径不同；以 DSH 实际重试或 Node 检查为准                                                                                                              |
| 刚发布插件却搜不到                        | 索引收录有延迟，且不是实时 npm 搜索；等更新或精确包名直装                                                                                                               |
| 数量/内容不更新                           | 成功读取默认缓存 `cacheTtlMs: 600000`（10 分钟）                                                                                                                        |
| 切到 Awesome 后搜索无结果                 | 左上角索引菜单可能仍选中其他来源；切换后试 `mole`、`memory`、`slides`                                                                                                   |

### 6.2 dshmarket 常见问题

| 现象                      | 原因与处理                                                                  |
| ------------------------- | --------------------------------------------------------------------------- |
| 提示找不到 `dshmarket`    | 拼写或安装源问题。包名是一个词；固定 `dshmarket@1.88.11`，换可用公共 npm 源 |
| 安装脚本待批准            | pnpm 拦截了某个依赖构建；看清包名，只明确放行可信且确有需要的脚本           |
| 安装成功但无新标签        | 确认已启用且运行条目 active；刷新页面或完整重启 DSH                         |
| 市场内部分内容加载慢/空白 | 市场额外访问目录、GitHub 图片等资源；与原生 Awesome 索引是否可读是两条链路  |
| 担心统计                  | 设置关闭或 `DSH_MARKET_TELEMETRY=0` / `DO_NOT_TRACK=1`                      |

### 6.3 回退与卸载

- **移除原生索引**：在 **发现 → 管理索引源…** 删除，或从 `plugin-market.config.indexes` 删除对应 URL。Awesome 可同时删除 `fetchTimeoutMs: 120000` 回到默认；重启或等待配置重载。
- **停用/卸载 dshmarket**：通过插件管理界面或 Agent 对 bundle `dshmarket` 操作，不要手工删除 `node_modules`。
- 移除索引不会卸载任何已经单独安装的插件；卸载 dshmarket 不会自动删除 Awesome 索引或其他社区插件。
- dshmarket 停用后原生「发现」仍可使用；`pnpm-workspace.yaml` 中针对 dshmarket 的排除记录可能保留，无害，是否清理按团队规范。

## 7. 安全提醒

- 原生索引和 dshmarket 都是社区第三方内容或软件，不是 DSH 官方安全背书。
- 索引通常只增加数据解析面；完整市场插件额外增加 Host/Client 代码、网络请求和 profile 写权限，应按需选择，不必为“体验”同时安装多个功能重叠的市场。
- 安装具体社区插件前看包名、版本、仓库、许可证、静态权限提示和安装脚本；优先来源公开、维护活跃、版本可追溯的插件。
- 不要写入真实 API Key、Cookie、Token 或代理密码；不要为图方便全局关闭 TLS 校验。
