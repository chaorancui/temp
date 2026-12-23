# SSH 使用 DeepSeek Harness

> [!NOTE] DeepSeek Harness 软件：
>
> - GitHub：`deepseek-ai/deepseek-harness`，命令名 dsh，当前 `0.2.2-rc.5`（developer preview，会有破坏性变更）
> - 形态：一个 本地 Web UI 服务，默认 `http://127.0.0.1:3080`，浏览器里用
> - 核心依赖：Node.js ≥ 24.9（alpha 版要 ≥26.13.1）
> - 模型：需要 DeepSeek API Key，或任何 OpenAI 兼容的自定义端点

本章节分享针对如下场景：

- 有本地开发机器和远端开发机器，想要在远端部署服务
- 在远端机器上安装 dsh 的 web 服务
- 然后本地机器上使用浏览器访问

## LinuxServer node 更新

1. 看当前版本 & 查最新 LTS

   如果 `node -v` 查看版本不满足，则可以在 <https://nodejs.org/zh-cn/download> 网站确认最新 LTS 版本（当前是 v26.15.0）。

2. 下载二进制包（用国内镜像，比 nodejs.org 快得多）+ 官方校验和

   ```bash
   cd /tmp
   curl -L -o node26.tar.xz https://registry.npmmirror.com/-/binary/node/v26.15.0/node-v26.15.0-linux-x64.tar.xz
   curl -sSfL -o SHASUMS256.txt https://registry.npmmirror.com/-/binary/node/v26.15.0/SHASUMS256.txt
   ```

3. 校验 SHA256（必须与官方一致）

   ```bash
   exp=$(grep 'node-v26.15.0-linux-x64.tar.xz$' SHASUMS256.txt | awk '{print $1}')
   act=$(sha256sum node26.tar.xz | awk '{print $1}')
   [ "$exp" = "$act" ] && echo "SHA256 OK" || echo "校验失败，停止"
   ```

4. 解压安装（不覆盖旧版本，保留回退）

   ```bash
   tar -xJf node26.tar.xz
   rm -rf ~/opt/node26
   mv node-v26.15.0-linux-x64 ~/opt/node26
   ~/opt/node26/bin/node -v
   ~/opt/node26/bin/npm  -v
   ```

5. 改 PATH（把 .bashrc 里的 node24 改成 node26）

   ```bash
   sed -i 's#\$HOME/opt/node24/bin#$HOME/opt/node26/bin#' ~/.bashrc
   grep -n 'opt/node2' ~/.bashrc      # 确认改成了 node26
   ```

6. 生效并验证（新终端 或 手动 source）

   ```bash
   source ~/.bashrc
   command -v node # 应为 ~/opt/node26/bin/node
   node -v # v26.15.0
   npm -v # 11.21.3
   ```

7. 清理

   ```bash
   rm -f /tmp/node26.tar.xz /tmp/SHASUMS256.txt
   ```

## DeepSeek Harness 安装 / 升级

DeepSeek Harness 的 npm 包名是 @deepseek-ai/dsh（命令 dsh），不是 deepseek-harness。

**全局安装最新版（当前 latest = 0.2.2-rc.5）**

```bash
npm install -g @deepseek-ai/dsh
```

**如果想要 alpha 预发布分支：**

```bash
npm install -g @deepseek-ai/dsh@alpha
# 验证
dsh --version     # 0.2.2-rc.5
dsh --help
dsh web           # 启动 Web profile（首次会自动初始化 profile）
```

## 模型配置

### dsh 配置介绍

先说明一点：dsh 没有 config.yml。它使用的是 profile 目录 + cordis.patch.yml 补丁层 + .env 的组合。你这台机器上真正生效的模型配置只有两处。

**一、配置文件在哪里**

1. 本机实际生效的文件

   | 文件                                      | 作用                          |
   | ----------------------------------------- | ----------------------------- |
   | ~/.dsh/profiles/web/cordis.patch.yml      | Web/浏览器端的模型配置（主）  |
   | ~/.dsh/profiles/headless/cordis.patch.yml | Headless/一次性任务的模型配置 |
   | ~/.dsh/.env                               | HAP_GATEWAY_API_KEY（600）    |
   | ~/.dsh/profiles/web/package.json          | 声明该 profile 用哪些 bundle  |
   | ~/.dsh/profiles/web/cordis.yml            | 组合根，永远是 []，不要改     |

   cordis.yml 里平台自己写了注释：

   ```log
   # dsh profile root — an empty entry list. The tree is composed as patches:
   # each bundle in package.json's dsh.profile.bundles, then cordis.patch.yml, then any
   # --patch overlays. Edit cordis.patch.yml, not this file.
   []
   ```

2. 目录结构

   ```log
   ~/.dsh/
   ├── .env                          # 环境变量/密钥（600）
   ├── .credentials.yaml             # dsh 自己的凭据库（我们没用）
   ├── cordis.patch.yml              # 可选：home 级补丁，本机不存在
   ├── sessions/  storages/  run/    # 会话/存储/dshctl 运行目录
   └── profiles/
       ├── web/
       │   ├── package.json          # bundles: dsh-base + dsh-web-app
       │   ├── cordis.yml            # 空根，boot 时重写
       │   └── cordis.patch.yml      # ★ 模型配置
       └── headless/
           ├── package.json          # bundles: dsh-base + dsh-headless
           ├── cordis.yml
           └── cordis.patch.yml      # ★ 模型配置
   ```

3. profile 是怎么选中的
   dsh web 就是 `dsh --profile web` 的简写；dsh headless "任务" 就是 `dsh --profile headless`。
   profile 目录固定为：`$DSH_HOME/profiles/<name>`
   DSH_HOME 默认就是 `~/.dsh`（也可用环境变量覆盖）。

**二、dsh 是怎么把配置拼起来的**

组合顺序（从低到高）：

1. 空根 cordis.yml
2. package.json 里 bundles 的补丁层（按顺序）
   web: dsh-base → dsh-web-app
   headless: dsh-base → dsh-headless
3. profile 的 cordis.patch.yml
4. home 级 $DSH_HOME/cordis.patch.yml（如果存在，优先级更高）
5. --patch 临时覆盖层（可重复）
6. telemetry 开关补丁

两个关键规则：

1. 按 id 打补丁：`- id: llm-pi-ai` 会覆盖 base 里同 id 的那一行。
2. config 是整段替换，不做深合并。所以以后要加 provider，必须把整个 providers 字典重新写全，不能只写新增的那一个。

可以用这条命令直接看合并结果：

```bash
dsh --profile web --dump-config
```

输出里会带来源注释，本机实际是这样的：

```log
# == @deepseek-ai/dsh-base, patched by ~/.dsh/profiles/web/cordis.patch.yml
- id: agent-default-model
  name: '@deepseek-ai/dsh-agent-default-model'
  config:
    provider: hap-gateway
    model: DeepSeek-V4.1-Flash
...
# == @deepseek-ai/dsh-base, patched by ~/.dsh/profiles/web/cordis.patch.yml
- id: llm-pi-ai
  name: '@deepseek-ai/dsh-llm-pi-ai'
  config:
    providers:
      hap-gateway:
        ...
```

而 dsh 出厂默认（--dump-default-config）是：

```log
- id: agent-default-model
  config:
    provider: deepseek-official
    model: deepseek-flash
```

我们的补丁把它改成了 hap-gateway / DeepSeek-V4.1-Flash。

**.env 的优先级：**

继承的 process.env

- 当前工作目录/.env
- ~/.dsh/.env

注意：

- `DSH_*` 开头的变量不允许写在 .env 里（必须 export）。
- `apiKeyEnv`: HAP_GATEWAY_API_KEY 里写的是变量名，不是密钥本身。
- Web profile 的解析顺序是：`.credentials.yaml > 环境变量 > cwd/.env > ~/.dsh/.env`。
- Headless profile 禁用了 credentials 服务，所以直接用启动环境（含 `~/.dsh/.env`）。

**三、配置样例**

1. 最小 OpenAI 兼容 provider

   ```yaml
   - id: llm-pi-ai
     config:
       providers:
         my-gateway:
           apiKeyEnv: GATEWAY_API_KEY
           api: openai-completions
           baseURL: https://gateway.example/v1
           models:
             - id: my-chat
             - id: my-vl
               input: [text, image]

   - id: agent-default-model
     config:
       provider: my-gateway
       model: my-chat
   ```

   api 只支持这 4 种：
   - openai-completions
   - openai-responses
   - anthropic-messages
   - google-generative-ai

   非内置目录里的网关，必须同时给 api、baseURL 和非空 models。

2. 本机 Web 实际配置（token 已打码）
   `~/.dsh/profiles/web/cordis.patch.yml`（49 行）：

   ```yaml
   # 方案A: dsh 直连内部 HAP 网关 (OpenAI 兼容)
   # 注意: 请求还需 X-Codehub-Token 头; apiKey 从 $DSH_HOME/.env 的 HAP_GATEWAY_API_KEY 读取
   - id: llm-pi-ai
     config:
       providers:
         hap-gateway:
           displayName: HAP Gateway (codeagent/opencode)
           apiKeyEnv: HAP_GATEWAY_API_KEY
           api: openai-completions
           baseURL: https://api.maas.hisi.huawei.com/hap-gateway/hisecbiz/api/v1
           headers:
             X-Codehub-Token: <redacted>
           compat:
             supportsDeveloperRole: false
             maxTokensField: max_tokens
             thinkingFormat: deepseek
           models:
             - id: DeepSeek-V4.1-Flash
               name: DeepSeek V4.1 Flash
               contextWindow: 307200
               maxTokens: 65535
             - id: GLM-5.3-NVFP4
               name: GLM-5.3 NVFP4
               contextWindow: 307200
               maxTokens: 65535
             - id: KirinAI-Mini
               name: KirinAI Mini (codeagent auto/small)
               contextWindow: 307200
               maxTokens: 65535
             - id: KirinAI-Deep
               name: KirinAI Deep (codeagent large)
               contextWindow: 307200
               maxTokens: 65535
             - id: KirinAI-VL
               name: KirinAI VL (vision)
               contextWindow: 307200
               maxTokens: 65535
               input: [text, image]
   - id: agent-default-model
     config:
       provider: hap-gateway
       model: DeepSeek-V4.1-Flash
   - id: ui-settings-general
     name: "@deepseek-ai/dsh-client-ui-settings-general"
     config:
       welcomeNoticeVersion: 2026-09-28.1
   ```

   说明：
   - `ui-settings-general` 是 Web 端自动写入的 UI 设置，与模型无关，保留即可。
   - `KirinAI-*` 是网关侧的路由别名（来自 codeagent），不是真正的模型 id；网关能识别就能用。
   - `contextWindow`: 307200、maxTokens: 65535 是配置里声明的能力值，不是网关强制值；按实际模型能力调整。

   Headless 配置与 Web 基本一致，只是少了 ui-settings-general，并且 headless bundle 禁用了 credentials 服务。

3. 字段速查

   provider 常用字段

   | 字段                 | 说明                                     |
   | -------------------- | ---------------------------------------- |
   | apiKeyEnv            | 凭据的变量名，不是密钥                   |
   | displayName          | 模型选择器里的显示名                     |
   | api                  | 协议，见上面 4 种                        |
   | baseURL              | 网关地址                                 |
   | headers              | 额外请求头（本机放 X-Codehub-Token）     |
   | compat               | 兼容开关                                 |
   | models[]             | 模型列表                                 |
   | defaultContextWindow | 未声明时的上下文默认值（默认 1,000,000） |
   | defaultMaxTokens     | 未声明时的输出默认值（默认 128,000）     |
   | defaultInput         | 未声明时的模态默认值（默认 [text]）      |

   完整字段还包括：`modelOverrides、reasoning、thinkingBudgets、cacheRetention、transport、timeoutMs、streamIdleTimeoutMs、maxRequestImageBytes、maxRequestImages、requestImagePixelBudget、retryPolicy` 等。

   model 字段

   | 字段             | 说明                               |
   | ---------------- | ---------------------------------- |
   | id               | 必填，必须和网关返回的模型 id 一致 |
   | name             | 显示名                             |
   | contextWindow    | 上下文窗口                         |
   | maxTokens        | 最大输出                           |
   | input            | [text] 或 [text, image]            |
   | reasoningEfforts | 推理档位映射                       |
   | compat           | 模型级兼容开关，覆盖 provider 级   |

   compat 常用开关

   | 开关                     | 作用                                            |
   | ------------------------ | ----------------------------------------------- |
   | supportsDeveloperRole    | 是否接受 developer 角色；false 时用 system      |
   | maxTokensField           | max_tokens 或 max_completion_tokens             |
   | thinkingFormat           | 思考参数格式，如 deepseek、openai、qwen、zai 等 |
   | supportsReasoningEffort  | 是否支持 reasoning effort                       |
   | supportsUsageInStreaming | 流式响应是否带 usage                            |
   | supportsFinishReason     | 是否返回 finish_reason                          |

**四、我当时是怎么配置的**

按时间顺序：

1. 找网关信息

   从 `~/.config/opencode/opencode.json` 的 hap-gateway-1 拿到：
   - baseURL: https://api.maas.hisi.huawei.com/hap-gateway/hisecbiz/api/v1
   - apiKey
   - X-Codehub-Token

2. 确认可用模型

   用 --noproxy '\*' 访问网关 /models，确认：
   DeepSeek-V4.1-Flash
   GLM-5.3-NVFP4
   KirinAI-Mini
   KirinAI-Deep
   KirinAI-VL

3. 备份原配置  
   原来的 cordis.patch.yml 先备份成：
   cordis.patch.yml.bak-20261210222432

4. 写 llm-pi-ai 补丁  
   在 providers 下新增 hap-gateway：
   - api: openai-completions
   - baseURL 指向 HAP 网关
   - apiKeyEnv: HAP_GATEWAY_API_KEY
   - headers.X-Codehub-Token
   - compat 三个开关（按网关兼容性设置）
   - 5 个模型

5. 写默认模型  
   新增 agent-default-model，把默认模型从出厂的 deepseek-official/deepseek-flash 改成：
   provider: hap-gateway
   model: DeepSeek-V4.1-Flash

6. 写密钥  
   ~/.dsh/.env（600）：
   HAP_GATEWAY_API_KEY=<网关 apiKey>

7. Headless 同步一份  
   保证 dsh --profile headless "任务" 也用同一套网关。

8. 验证
   `dsh --profile headless` "只回复 PONG"
   `dsh --profile headless` "只回复 GLM_OK" # 切 GLM 验证
   `dsh --profile web --dump-config` # 看合并后的树
   结果分别拿到 PONG、GLM_OK、KIRIN_OK；再用 dsh web 起浏览器端。

三个 compat 开关为什么这么设

- supportsDeveloperRole: false：网关不接受 OpenAI 的 developer 角色，用 system 代替。
- maxTokensField: max_tokens：网关认 max_tokens，不认 max_completion_tokens。
- thinkingFormat: deepseek：推理模型按 DeepSeek 的 thinking 参数格式发送。

五、以后怎么改、怎么验证

加一个模型
在 models: 下加一条：

```conf
          - id: 新模型ID
            name: 显示名
            contextWindow: 200000
            maxTokens: 65536
```

Web 端会热加载 cordis.patch.yml；不放心就：

```bash
dshctl restart
```

换默认模型
改 agent-default-model：

```conf
- id: agent-default-model
  config:
    provider: hap-gateway
    model: GLM-5.3-NVFP4
```

加一个新 provider
注意：_config 是整段替换_，所以要把整个 providers 字典重写，不能只加一行。示例：

```conf
providers:
  hap-gateway:
    ...
  another-gateway:
    apiKeyEnv: ANOTHER_KEY
    api: openai-completions
    baseURL: https://another.example/v1
    models:
      - id: another-model
```

验证命令

```bash
dsh --profile web --dump-config        # 看最终合并树
dsh --profile web --dump-default-config # 看出厂默认
dsh --profile headless "只回复 OK"      # 实测调用
dshctl status / url / logs             # Web 服务状态
```

常见坑

- 没有 dsh config 子命令，也没有 --model 启动参数；模型默认值靠 agent-default-model。
- 模型 id 必须和网关 /models 一致，否则会报 500 模型未配置（之前 w3 的 id 就是这样失败的）。
- cordis.patch.yml 必须是顶层 YAML 数组；空文件会导致 boot 失败，要写 []。
- --dump-config-schema 在这个版本会打印 warning 并以非 0 退出，但 JSON 仍会输出；日常用 --dump-config 就够。
- headers 里的 token 不会被 dsh 的凭据系统打码。

### codeagent 中模型

### 有 apikey 的模型

## 访问远程 linux 中 dsh

DeepSeek Harness 的 dsh 是个 Node CLI，它自带 Web UI（在 Linux 上起 HTTP 服务），服务启动之后，再把本地和远端的 ssh 隧道建立，后面就可以在本次的浏览器访问。

> [!NOTE] 推荐方案：Linux 起 Web UI + Linux 创建 SSH 隧道(Win创建也性) + win 浏览器访问。（注：指定的端口，在本地和远端都要空间，18787）

8080 已被别的进程占用，下面统一用 18787 （已确认空闲）。

### 一、手动版命令

（后台运行，可关终端）

**启动：**

1. 启动 dsh web（后台、日志落盘）

   ```bash
   RUN=~/.dsh/run; mkdir -p "$RUN"
   nohup ~/.local/bin/dsh web --host 127.0.0.1 --port 18787 --no-open >"$RUN/dsh-web.log" 2>&1 &
   echo $! >"$RUN/dsh-web.pid"

   # 等它就绪并取带 token 的访问地址
   for i in $(seq 1 30); do grep -q 'dsh web: http' "$RUN/dsh-web.log" && break; sleep 1; done
   grep -oE 'http://127\.0\.0\.1:18787/\?token=[^ ]+' "$RUN/dsh-web.log" | tail -1
   ```

   - 启动后会打印一行带 token 的地址，务必记下：`dsh web: http://127.0.0.1:18787/?token=xxxxxxxxxxxxxxxx`
   - `--host 127.0.0.1`：只绑本机回环（0.0.0.0 会被拒绝），靠隧道访问最安全。
   - `--no-open`：Linux Server 服务器没浏览器，别让它尝试打开。

2. 建立反向隧道（后台）

   **方案一**：建议先配置 `.ssh/config`，能避免反复敲 ssh 裸命令

   ```conf
   Host win-tunnel
       HostName 100.105.165.29
       User cui
       IdentityFile ~/.ssh/id_rsa_ssh_1
       IdentitiesOnly yes
       RemoteForward 18787 127.0.0.1:18787   # 远端端口转发
       ExitOnForwardFailure yes  # 转发监听建立失败时退出
       ServerAliveInterval 30 # 每隔 30 秒发送一次保活消息。
       ServerAliveCountMax 3  # 连续3次未收到响应后断开
   ```

   建立隧道

   ```bash
   nohup ssh -N win-tunnel >"$RUN/dsh-tunnel.log" 2>&1 &
   echo $! >"$RUN/dsh-tunnel.pid"
   ```

   - `-N`：只做转发，不开 shell

   **方案二**：直接使用 ssh 裸命令

   ```bash
   nohup ssh -N -R 18787:127.0.0.1:18787 <user>@<ip> 2>&1 &
   ```

   - `-R`：远端端口转发。

3. 本地浏览器打开

   把第一步打印的地址原样粘进浏览器（含 ?token=）：

   ```bash
   http://127.0.0.1:18787/?token=xxxxxxxxxxxxxxxx
   ```

**停止：**

```bash
kill "$(cat ~/.dsh/run/dsh-tunnel.pid)" 2>/dev/null; rm -f ~/.dsh/run/dsh-tunnel.pid
kill "$(cat ~/.dsh/run/dsh-web.pid)" 2>/dev/null
sleep 2
kill -9 "$(cat ~/.dsh/run/dsh-web.pid)" 2>/dev/null; rm -f ~/.dsh/run/dsh-web.pid
```

**查看状态：**

```bash
ss -ltn | grep 18787
pgrep -af 'dsh web|ssh -N win-tunnel'
grep -oE 'http://127\.0\.0\.1:18787/\?token=[^ ]+' ~/.dsh/run/dsh-web.log | tail -1
```

**说明：**

- nohup ... & + 日志重定向 → 终端可关闭，进程继续跑。
- dsh 收到 SIGTERM 大约 1–2 秒才退，所以停止里先 kill 再兜底 kill -9。
- token 每次启动都会变，重启后重新取地址。

  方案二 Linux 端建 SSH 隧道。

  ```bash
  ssh -N -R 18787:127.0.0.1:18787 <user>@<ip>
  ```

### 二、脚本版命令

**脚本路径**：`~/.local/bin/dshctl`（已 chmod +x，在 PATH 里）

```bash
dshctl start      # 起 dsh + 隧道，并打印 Windows 访问 URL
dshctl status     # 看两个进程 + 端口 + URL
dshctl stop       # 停隧道和 dsh（TERM→等待→KILL）
dshctl restart    # 重启（会换新 token）
dshctl logs       # 看 dsh 日志
dshctl url        # 只打印当前访问 URL
```

可覆盖的参数：DSH_PORT（默认 18787）、DSH_SSH_HOST（默认 win-tunnel）。

**脚本内容**：

```bash
#!/usr/bin/env bash
set -euo pipefail

PORT="${DSH_PORT:-18787}"
HOST="127.0.0.1"
DSH_HOME="${DSH_HOME:-$HOME/.dsh}"
RUN_DIR="$DSH_HOME/run"
DSH_PID="$RUN_DIR/dsh-web.pid"
TUN_PID="$RUN_DIR/dsh-tunnel.pid"
DSH_LOG="$RUN_DIR/dsh-web.log"
TUN_LOG="$RUN_DIR/dsh-tunnel.log"
SSH_HOST="${DSH_SSH_HOST:-win-tunnel}"
DSH_BIN="$(command -v dsh || true)"
[ -n "$DSH_BIN" ] || DSH_BIN="$HOME/.local/bin/dsh"

mkdir -p "$RUN_DIR"

alive() { local p="${1:-}"; [ -n "$p" ] && kill -0 "$p" 2>/dev/null; }
readpid() { local f="$1"; [ -f "$f" ] && cat "$f" 2>/dev/null || true; }
url() { grep -oE "http://$HOST:$PORT/\?token=[^[:space:]]+" "$DSH_LOG" 2>/dev/null | tail -1; }

start_dsh() {
  local pid; pid="$(readpid "$DSH_PID")"
  if alive "$pid"; then echo "dsh web: already running (pid $pid)"; return 0; fi
  : >"$DSH_LOG"
  nohup "$DSH_BIN" web --host "$HOST" --port "$PORT" --no-open </dev/null >>"$DSH_LOG" 2>&1 &
  echo $! >"$DSH_PID"
  local i
  for i in $(seq 1 30); do grep -q "dsh web: http" "$DSH_LOG" && break; sleep 1; done
  if ! grep -q "dsh web: http" "$DSH_LOG"; then
    echo "dsh web: FAILED, see $DSH_LOG"; tail -n 20 "$DSH_LOG"; return 1
  fi
  echo "dsh web: started (pid $(cat "$DSH_PID"))"
}

start_tunnel() {
  local pid; pid="$(readpid "$TUN_PID")"
  if alive "$pid"; then echo "tunnel: already running (pid $pid)"; return 0; fi
  nohup ssh -N "$SSH_HOST" </dev/null >>"$TUN_LOG" 2>&1 &
  echo $! >"$TUN_PID"
  sleep 1
  if ! alive "$(cat "$TUN_PID")"; then
    echo "tunnel: FAILED, see $TUN_LOG"; tail -n 20 "$TUN_LOG"; return 1
  fi
  echo "tunnel: started (pid $(cat "$TUN_PID"))"
}

cmd_start() { start_dsh; start_tunnel; echo; echo "Windows browser URL:"; echo "  $(url)"; }
stop_one() {
  local pid="$1" name="$2" i
  if ! alive "$pid"; then return 0; fi
  kill "$pid" 2>/dev/null || true
  for i in $(seq 1 20); do alive "$pid" || break; sleep 0.5; done
  if alive "$pid"; then kill -9 "$pid" 2>/dev/null || true; sleep 0.5; fi
  if alive "$pid"; then echo "$name: STILL RUNNING (pid $pid)"; else echo "$name: stopped (pid $pid)"; fi
}
cmd_stop() {
  stop_one "$(readpid "$TUN_PID")" "tunnel"; rm -f "$TUN_PID"
  stop_one "$(readpid "$DSH_PID")" "dsh web"; rm -f "$DSH_PID"
}
cmd_status() {
  local dp tp
  dp="$(readpid "$DSH_PID")"; tp="$(readpid "$TUN_PID")"
  if alive "$dp"; then echo "dsh web: running (pid $dp)"; else echo "dsh web: stopped"; fi
  if alive "$tp"; then echo "tunnel : running (pid $tp)"; else echo "tunnel : stopped"; fi
  if ss -ltn 2>/dev/null | grep -q ":$PORT "; then echo "listen : 127.0.0.1:$PORT yes"; else echo "listen : 127.0.0.1:$PORT no"; fi
  echo "url    : $(url)"
}

usage() {
  cat <<EOF
dshctl - 管理 dsh web + 反向 SSH 隧道

用法: $0 <command>

命令:
  start|up        启动 dsh web 和反向隧道
  stop|down       停止隧道和 dsh web
  restart         重启
  status          查看运行状态、监听端口、访问 URL
  url             只输出访问 URL
  logs            查看 dsh web 日志末尾
  help|-h|--help  显示本帮助

当前配置:
  HOST=$HOST  PORT=$PORT  SSH_HOST=$SSH_HOST
  DSH_BIN=$DSH_BIN
  RUN_DIR=$RUN_DIR

说明:
  - 首次启动 dsh 约需 20~25s 才就绪。
  - Windows 浏览器打开: $(url)
  - 自启动钩子在 ~/.bash_profile，停用方法见该文件注释。
EOF
}

case "${1:-help}" in
  start|up) cmd_start ;;
  stop|down) cmd_stop ;;
  restart) cmd_stop; sleep 1; cmd_start ;;
  status) cmd_status ;;
  logs) tail -n 50 "$DSH_LOG" ;;
  url) url ;;
  help|-h|--help) usage ;;
  *) usage >&2; exit 2 ;;
esac
```

**脚本使用**：

- Linux 上 `dshctl start`。dsh(pgid) + 隧道都起来，打印 `http://127.0.0.1:18787/?token=xxxxxxxxxxxxxxxx`
- 复制它打印的 URL 到 Windows 浏览器打开 `http://127.0.0.1:18787/?token=xxxxxxxxxxxxxxxx`
- 用完 dshctl stop。

**脚本开机自启动：**

推荐：`~/.bash_profile` 里加“带防重”的自启动钩子

```bash
# >>> dsh autostart >>>
# 作用: 容器启动(init.sh 的 su - 登录 shell)和每次 SSH 登录时，后台拉起 dsh web + 反向隧道。
# 行为: setsid 独立会话(不随终端退出) + flock 防重复 + 异步(不阻塞登录)。
# 停用: 删除或注释掉本段(到 "# <<< dsh autostart <<<"); 已启动的进程用:
#         ~/.local/bin/dshctl stop
# 查看: ~/.local/bin/dshctl status | url | logs | help
if [ -x "$HOME/.local/bin/dshctl" ]; then
    mkdir -p "$HOME/.dsh/run"
    setsid bash -c 'flock -n 9 && "$HOME/.local/bin/dshctl" start' 9>"$HOME/.dsh/run/autostart.lock" >/dev/null 2>&1 &
fi
# <<< dsh autostart <<<
```

为什么这样写：

- `setsid`：独立会话，退出登录/终端关闭不影响 dsh 和隧道。
- `flock -n`：init.sh 启动时会多次 su -，防并发重复启动。
- `&`：异步，登录不等 dsh 启动（dsh 首次约 20s 才就绪）。
- dshctl 内部用绝对路径找 dsh，不依赖 PATH。
- 日志在 ~/.dsh/run/，排查方便（dshctl logs）。
