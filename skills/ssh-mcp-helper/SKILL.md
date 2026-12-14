---
name: ssh-mcp-helper
description: Use when 用户希望安装、配置或新增 ssh-mcp-server 的 MCP 连接（如「帮我装一下 ssh-mcp-server」「给 Cursor/Claude Code 配置 SSH MCP」「在已有 MCP 里加一台远程主机」「ssh-mcp-server 的 mcp.json 怎么写」「这台机器在 cloudflared / Cloudflare Access 后面怎么接」）。技能通过逐步问答收集主机、认证、传输模式、cloudflared 接入、命令限制等参数，并把生成的 mcpServers JSON 片段写入对应客户端的配置文件。
---

# ssh-mcp-helper

## 概述

帮助用户通过交互式问答完成 `@fangjunjie/ssh-mcp-server` 的安装预检与 MCP 客户端配置。技能本身**不代替用户输入凭据**，而是逐项确认认证方式、连接参数与安全策略，最终产出可直接写入 MCP 客户端配置文件的 `mcpServers` JSON 片段。

除了标准的直连 / 代理 / SSH config 复用方式外，本改版新增 **cloudflared 接入模式**：当目标 SSH 主机位于 Cloudflare Access / Cloudflare Tunnel 之后（即本机 `~/.ssh/config` 里用 `ProxyCommand cloudflared access ssh` 才能 `ssh` 上去的机器），技能会引导先把 cloudflared 转成本机 TCP 监听端口，再让 ssh-mcp-server 连接该本地端口。

**核心准则：** 所有可枚举的选项（MCP 客户端类型、认证方式、cloudflared 接入方式、传输模式、是/否开关）必须使用 AskUserQuestion 让用户选择；只有不可枚举的输入（host、域名、本地端口、用户名、私钥路径、密码、自定义白名单正则等）才允许自由文本提问。

## 何时使用

- 用户明确要安装/配置/新增 ssh-mcp-server
- 用户提到为 Cursor / Claude Code / Cline / Continue 等客户端添加 SSH MCP
- 用户希望在已有 `mcpServers` 中追加一台 SSH 主机
- 用户问「ssh-mcp-server 的 mcp.json 怎么写」
- 用户的 SSH 主机在 Cloudflare Access / cloudflared 后面（如 `ProxyCommand cloudflared access ssh --hostname %h`）
- 用户问「ssh-mcp-server 怎么连 cloudflared 保护的机器 / Cloudflare Access 后面的服务器」

## 何时不使用

- 用户要修改 ssh-mcp-server 源码 → 直接编辑代码，不进入向导
- 用户只是想跑某条 SSH 命令 → 直接调用已存在的 ssh-mcp-server 工具
- 用户在问 SSH 协议本身的概念 → 解释即可，无需走流程
- 用户想把 **MCP HTTP 端点本身**暴露到公网（方向相反的 cloudflared 隧道）→ 走 Step 5-8 的 HTTP 接入，再按其中的 cloudflared 提示操作

## 工作流程

```dot
digraph ssh_mcp_helper {
    "0. 前置环境检查" [shape=box];
    "1. 选择 MCP 客户端" [shape=box];
    "2. 单台 vs 多台" [shape=diamond];
    "3. 选择认证方式" [shape=box];
    "3A. cloudflared 接入" [shape=box];
    "4. 询问连接参数" [shape=box];
    "5. 询问高级选项" [shape=box];
    "6. 生成 JSON 片段" [shape=box];
    "7. 合并写入配置" [shape=box];
    "8. 提示重启与验证" [shape=doublecircle];

    "0. 前置环境检查" -> "1. 选择 MCP 客户端";
    "1. 选择 MCP 客户端" -> "2. 单台 vs 多台";
    "2. 单台 vs 多台" -> "3. 选择认证方式" [label="单台"];
    "2. 单台 vs 多台" -> "3. 选择认证方式" [label="多台 → 写 ssh-config.json"];
    "3. 选择认证方式" -> "3A. cloudflared 接入" [label="cloudflared"];
    "3A. cloudflared 接入" -> "4. 询问连接参数";
    "3. 选择认证方式" -> "4. 询问连接参数" [label="其他认证方式"];
    "4. 询问连接参数" -> "5. 询问高级选项";
    "5. 询问高级选项" -> "6. 生成 JSON 片段";
    "6. 生成 JSON 片段" -> "7. 合并写入配置";
    "7. 合并写入配置" -> "8. 提示重启与验证";
}
```

### Step 0：前置环境检查
- 运行 `node -v` 与 `npx --version` 确认本机有 Node.js（推荐 v18+）
- 缺失则先提示用户安装 Node.js，再继续后续步骤
- 用户提到 cloudflared / Cloudflare Access 时，额外运行 `cloudflared --version`
  - Windows 常见安装路径 `C:\Program Files (x86)\cloudflared\cloudflared.exe`（已在 PATH 中可直接用 `cloudflared`；路径含空格，命令行里必须整体加引号）
  - 缺失则让用户先安装：https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/downloads/

### Step 1：选择 MCP 客户端（AskUserQuestion 多选一）

| 客户端 | 默认配置位置 |
|---|---|
| Claude Code（全局） | `~/.claude.json` 的 `mcpServers` 字段 |
| Claude Code（项目级） | 项目根 `.mcp.json` |
| Cursor | `~/.cursor/mcp.json` |
| Cline / Continue / 其他 | 让用户提供具体路径 |

### Step 2：单台 vs 多台（AskUserQuestion 二选一）
- **单台**：直接使用命令行参数（`--host` 等）
- **多台**：生成 `ssh-config.json` 并使用 `--config-file`

### Step 3：选择认证方式（AskUserQuestion 多选一）
- `password` — 账号 + 密码
- `privateKey` — 账号 + 私钥；再用 AskUserQuestion 确认是否带 passphrase
- `ssh-config` — 复用 `~/.ssh/config` 中的 Host 别名（只需 `--host <alias>`，可选 `--ssh-config-file`）
- `ssh-agent` — 使用 `--agent` 指向 socket
- `2fa` — 密码 + 私钥 + 键盘交互，追加 `--try-keyboard`
- `cloudflared` — 目标主机在 Cloudflare Access / cloudflared 后面 → **进入 Step 3A**

### Step 3A：cloudflared 接入（Cloudflare Access / Tunnel 保护的 SSH 主机）

**适用场景：** 本机用普通 `ssh` 能连上目标，是因为 `~/.ssh/config` 里配了类似：

```
Host 1
    HostName <access-域名>
    User root
    ProxyCommand "cloudflared" access ssh --hostname %h
```

**关键结论：ssh-mcp-server 基于 node 的 ssh2 库，不支持 `ProxyCommand`。** 直接把 `--host` 指向该域名、或复用这个 Host 别名，都会**绕过 cloudflared 直连 `域名:22`** 而失败（Access 只拦 443/边缘入口，22 通常不通）。正确做法是：**先把 cloudflared 变成本机的一个 TCP 监听端口，再让 ssh-mcp-server 连 `127.0.0.1:<该端口>`**。

1. **前置检查**：`cloudflared --version`（见 Step 0），缺失先让用户安装。

2. **收集参数**：
   - **Access 主机名**（自由文本）：即 ProxyCommand 中 `--hostname` 的值。若用户给的是别名（如 `1`），先读 `~/.ssh/config` 把真实 `HostName` 解析出来
   - **本地监听地址与端口**（自由文本，默认 `127.0.0.1:12222`）：AskUserQuestion 先给默认值，允许用户改端口
   - **Access 认证方式**（AskUserQuestion 三选一）：
     - `sso` — 交互式登录：首次运行 cloudflared 会打开浏览器完成 Access SSO；也可提前执行 `cloudflared access login <域名>` 缓存会话
     - `service-token` — 无头 / 自动化环境：追问 Client ID 与 Client Secret，对应 `--service-token-id` / `--service-token-secret`
     - `已有会话` — 之前登录过，直接复用本机缓存的令牌

3. **生成 cloudflared 启动命令**（独立常驻进程，**必须先于 ssh-mcp-server 启动**）：

   ```bash
   cloudflared access tcp --hostname <access-域名> --url 127.0.0.1:12222
   ```

   服务令牌模式追加：`--service-token-id <id> --service-token-secret <secret>`（secret 只放在本地启动脚本 / 环境文件里，**不要写进 mcp.json、不要提交仓库**）。

   > `--url`（别名 `-L` / `--listener`）是**本机监听地址**，不是远端地址：cloudflared 在这里开监听，把数据经 Cloudflare 边缘转发到受保护的 SSH。日志出现 `Start Websocket listener` 即为就绪。Windows 下 cloudflared 路径含空格，整条命令的可执行文件部分要加引号。

4. **ssh-mcp-server 参数**：`--host 127.0.0.1 --port 12222` + Step 4 收集到的认证参数。注意这里的用户名 / 密码 / 私钥是**目标 SSH 服务的凭据**，不是 Cloudflare Access 的凭据。建议追加 `--pre-connect`，启动阶段就能发现隧道没起来。

5. **顺序与验证**：
   - 先启动 cloudflared → 再启动 ssh-mcp-server（或由客户端拉起）
   - 本地验证：`ssh -p 12222 root@127.0.0.1` 能正常登录
   - MCP 验证：调用 `execute-command "whoami"`

6. **禁止事项**：
   - 不要把 `ProxyCommand` 写进给 ssh-mcp-server 用的 `ssh-config.json`——该字段不会被执行，也不会报错提醒
   - 不要让本地监听绑定 `0.0.0.0`，否则同网段任何人都能绕过 Access 直连你的 SSH 会话

### Step 4：连接参数（自由文本）
- host / port / username（port=22 可省略）
- 按 Step 3 的结果追问密码、私钥路径、passphrase、agent socket 等
- cloudflared 模式下 host/port 固定为本地隧道地址（如 `127.0.0.1:12222`），只追问 SSH 认证信息

### Step 5：高级选项（每项独立用 AskUserQuestion 询问是/否）
1. SOCKS 代理：是 → 追问 `--socksProxy` 字符串
2. 命令白名单：是 → 追问逗号分隔正则（**生产环境强烈建议开启**）
3. 命令黑名单：是 → 追问逗号分隔正则
4. 命令模板：是 → 追问含 `<command>` 占位符的模板
5. 传输模式：默认 `exec`；若用户标记目标为堡垒机/跳板机，改 `shell` 并追问 `--shell-ready-timeout`
6. 路径白名单：是 → 追问 `--allowed-local-paths` / `--allowed-remote-paths`
7. 启动时预连接：是 → 追加 `--pre-connect`
8. MCP 接入方式：默认 `stdio`（客户端拉起进程）。若选 HTTP：
   - 启动命令追加 `--mcp-transport http`，并建议设置 `SSH_MCP_HTTP_TOKEN`（或 `--http-token`）
   - 客户端配置使用 `url` 与可选的 `headers.Authorization`，形式为 `Bearer <token>`
   - 提醒用户先单独启动 ssh-mcp-server 进程，再让客户端连接该 URL
   - 默认只监听 `127.0.0.1:3000`，路径 `/mcp`；监听非本机地址时启动日志会警告，应同时配置令牌
   - 若还想把该 HTTP 端点通过 cloudflared 暴露给外网：先确认 `SSH_MCP_HTTP_TOKEN` 已设置，再运行 `cloudflared tunnel --url http://127.0.0.1:3000`（quick tunnel，域名每次重启变化）或配置命名隧道指向同一地址，客户端 URL 改为隧道域名（如 `https://<域名>/mcp`）

### Step 6：生成 JSON 片段
装配规则：
- stdio：`command` 固定为 `"npx"`，`args` 第一项 `"-y"`，第二项 `"@fangjunjie/ssh-mcp-server"`
- http：客户端片段使用 `url`；有令牌时加上 `headers.Authorization`。另外单独给出启动进程的命令，令牌放在环境变量 `SSH_MCP_HTTP_TOKEN` 中
- **每个命令行参数与值必须是 args 数组中独立的两个元素**，绝不能写成 `"--host 192.168.1.1"`
- 多连接场景：把每个连接写入 `ssh-config.json`（数组或对象格式皆可）。stdio 的客户端配置里放 `--config-file <绝对路径>`；http 则把该参数放进单独的启动命令
- cloudflared 场景：cloudflared **不放进 mcp.json**，它是独立的前置进程；mcp 的 `--host` / `--port` 指向它开出的本地监听地址，cloudflared 启动命令与 mcp 启动命令分开给出

### Step 7：合并写入配置
- 先用 Read 读取目标 JSON 配置文件
- 合并到既存 `mcpServers` 下；若存在同名 key，**先 AskUserQuestion 让用户选择覆盖 / 改名 / 取消**
- 写入前把最终片段展示给用户确认
- 写入后输出该配置文件的绝对路径

### Step 8：收尾
- 提示用户重启对应 MCP 客户端使配置生效
- 给出验证方式：调用 `list-servers`，或对该连接执行 `execute-command "whoami"`
- cloudflared 模式额外提示：保持 cloudflared 进程运行（可做成开机自启脚本 / 系统服务）；它退出后 MCP 调用会报 connection refused

## 速查表

| 场景 | 关键参数 |
|---|---|
| 账号密码 | `--host --port --username --password` |
| 私钥（可带 passphrase） | `--host --port --username --privateKey [--passphrase]` |
| 复用 ssh config 别名 | `--host <alias>` (+可选 `--ssh-config-file`) |
| SOCKS 代理 | `--socksProxy socks://user:pwd@host:port` |
| 堡垒机 / 跳板机 | `--transport-mode shell --shell-ready-timeout 15000` |
| 多连接 | `--config-file /abs/path/ssh-config.json` |
| 2FA / MFA | `--try-keyboard`（搭配密码 + 私钥） |
| 命令白名单 | `--whitelist "^ls(?: [A-Za-z0-9_./-]+)*$,^cat [A-Za-z0-9_./-]+$"` |
| 命令黑名单 | `--blacklist "^rm .*,^shutdown.*"` |
| 命令模板 | `--command-template "su root -c '<command>'"` |
| 路径白名单 | `--allowed-local-paths` / `--allowed-remote-paths` |
| HTTP 接入 | `--mcp-transport http`，客户端改用 `url`；令牌用 `SSH_MCP_HTTP_TOKEN` |
| Cloudflare Access 后的 SSH | 先 `cloudflared access tcp --hostname <域名> --url 127.0.0.1:12222`，再 `--host 127.0.0.1 --port 12222` |
| Access 服务令牌（无头） | cloudflared 命令加 `--service-token-id <id> --service-token-secret <secret>` |
| Access SSO 预登录 | `cloudflared access login <域名>` |
| MCP 端点暴露公网 | `SSH_MCP_HTTP_TOKEN` 必设 + `cloudflared tunnel --url http://127.0.0.1:3000` |

## 常见坑

- ❌ 把 `"--host 192.168.1.1"` 当作一个 args 元素 → ✅ 拆成两个元素 `"--host", "192.168.1.1"`
- ❌ 密码含 `{ } = ,` 等字符却用旧式 `--ssh "name=...,password=..."` → ✅ 改用 `--config-file` 或 JSON 形式 `--ssh`
- ❌ `shell` 模式下还想用 `upload`/`download` → 该模式禁用 SFTP，需切回 `exec`
- ❌ 直接覆盖用户既有 `mcpServers` 中的同名 key → 必须先读后合并，覆盖前显式确认
- ❌ 直连生产环境却未配置 `--whitelist` / `--blacklist` → 必须主动提醒安全风险
- ❌ 把私钥内容粘进配置 → 配置里应填**私钥文件路径**，凭据留在本地
- ❌ cloudflared 场景下 `--host <access域名>` 或复用带 `ProxyCommand` 的别名 → ssh2 不支持 ProxyCommand，会绕过隧道直连 22 端口失败 → ✅ 先 `cloudflared access tcp` 开本地监听，再连 `127.0.0.1:<端口>`
- ❌ 先起 ssh-mcp-server、后起 cloudflared → 连接被拒绝 → ✅ 固定启动顺序并加 `--pre-connect`
- ❌ `--url 0.0.0.0:12222` → 局域网可绕过 Access 直连 SSH 会话 → ✅ 保持 `127.0.0.1`
- ❌ 把 Access 的 service token secret 写进 m.json / 提交仓库 → ✅ 只放本地启动脚本或环境文件
- ❌ cloudflared 进程退出后以为 MCP 还能用 → 后续调用报 connection refused，需重启隧道
- ❌ 把 `cloudflared access tcp` 的 `--url` 写成远端地址或 `tcp://...` → ✅ 它是本机 `host:port` 监听地址

## 输出示例

最简单的账号密码场景产出：

```json
{
  "mcpServers": {
    "ssh-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "@fangjunjie/ssh-mcp-server",
        "--host", "192.168.1.1",
        "--port", "22",
        "--username", "root",
        "--password", "pwd123456",
        "--whitelist", "^ls(?: [A-Za-z0-9_./-]+)*$,^cat [A-Za-z0-9_./-]+$"
      ]
    }
  }
}
```

HTTP 接入时，进程单独启动，客户端只保存 URL：

```json
{
  "mcpServers": {
    "ssh-mcp-server": {
      "url": "http://127.0.0.1:3000/mcp",
      "headers": {
        "Authorization": "Bearer replace-with-a-long-random-token"
      }
    }
  }
}
```

对应启动命令在参数中加上 `--mcp-transport http`，令牌通过 `SSH_MCP_HTTP_TOKEN` 传入。

多连接场景产出 `ssh-config.json` + 简化的客户端配置：

```json
{
  "mcpServers": {
    "ssh-mcp-server": {
      "command": "npx",
      "args": ["-y", "@fangjunjie/ssh-mcp-server", "--config-file", "/abs/path/ssh-config.json"]
    }
  }
}
```

cloudflared（Cloudflare Access 后的 SSH）场景分两步，cloudflared 是独立前置进程，不进 mcp.json。

终端 1（保持运行，首次可能弹浏览器完成 SSO）：

```bash
cloudflared access tcp --hostname ssh.example.com --url 127.0.0.1:12222
```

无头环境改用服务令牌：

```bash
cloudflared access tcp --hostname ssh.example.com --url 127.0.0.1:12222 \
  --service-token-id <client-id> --service-token-secret <client-secret>
```

MCP 客户端配置：

```json
{
  "mcpServers": {
    "ssh-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "@fangjunjie/ssh-mcp-server",
        "--host", "127.0.0.1",
        "--port", "12222",
        "--username", "root",
        "--password", "pwd123456",
        "--pre-connect"
      ]
    }
  }
}
```

验证顺序：`ssh -p 12222 root@127.0.0.1` 通 → MCP `execute-command "whoami"` 通。
