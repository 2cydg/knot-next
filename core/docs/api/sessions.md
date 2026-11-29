# Sessions API

## 范围

本分册描述 SSH session 相关接口：

- session 创建、查询、关闭
- session 过滤
- exec
- control
- host key challenge
- auth challenge
- attach WebSocket
- session events WebSocket

## 资源模型

### Session Resource

```json
{
  "id": "ssh_0123456789abcdef",
  "server_ref": "prod",
  "alias": "prod",
  "state": "attached",
  "term": "xterm-256color",
  "rows": 40,
  "cols": 120,
  "env": {
    "LANG": "en_US.UTF-8"
  },
  "forward_agent": false,
  "host_key_policy": "ask",
  "current_dir": "/var/log",
  "cwd_updated_at": "2026-05-15T12:00:00Z",
  "attached": true,
  "started_at": "2026-05-15T12:00:00Z",
  "updated_at": "2026-05-15T12:00:10Z",
  "exited_at": null,
  "exit_code": null,
  "framework_error": "",
  "attach_url": "/v1/sessions/ssh_0123456789abcdef/attach",
  "events_url": "/v1/sessions/ssh_0123456789abcdef/events",
  "host_key_pending": false,
  "auth_pending": false,
  "disconnect_cause": ""
}
```

当前常见 `state`：

- `connecting`
- `connected`
- `attached`
- `detached`
- `host_key_pending`
- `auth_pending`
- `closed`
- `failed`

### Exec

```json
{
  "id": "exec_2",
  "server_ref": "prod",
  "command": "uptime",
  "state": "completed",
  "exit_code": 0,
  "stdout": " ... ",
  "stderr": "",
  "truncated": false,
  "started_at": "2026-05-15T12:00:00Z",
  "completed_at": "2026-05-15T12:00:01Z"
}
```

成功结果省略 `framework_error`、`framework_code` 和 `cleanup_error`。失败及未完成收尾的示例：

```json
{
  "id": "exec_3",
  "server_ref": "prod",
  "command": "sleep 60",
  "state": "failed",
  "exit_code": -1,
  "stdout": "",
  "stderr": "",
  "framework_code": "timeout",
  "framework_error": "context deadline exceeded",
  "cleanup_error": "cleanup_timeout",
  "truncated": false,
  "started_at": "2026-05-15T12:00:00Z",
  "completed_at": "2026-05-15T12:00:06Z"
}
```

exec 的 `id` 用于诊断和关联本次同步调用。目前没有按 exec ID 查询结果的 GET 接口；`GET /v1/sessions/{id}` 查询的是交互 SSH session，客户端应保存同步返回结果。

### Challenge

```json
{
  "session_id": "ssh_0123456789abcdef",
  "type": "host_key",
  "pending": true,
  "prompt": "Do you trust this host key?",
  "fingerprint": "SHA256:...",
  "host": "10.0.0.1",
  "key_type": "ssh-ed25519",
  "risk": "unknown_host",
  "server_alias": "prod",
  "failed_method": "",
  "allowed_methods": [],
  "retry_count": 0,
  "created_at": "2026-05-15T12:00:00Z",
  "updated_at": "2026-05-15T12:00:00Z"
}
```

### Session Event

```json
{
  "type": "session.resized",
  "session_id": "ssh_0123456789abcdef",
  "state": "attached",
  "rows": 40,
  "cols": 120,
  "path": "",
  "exit_code": null,
  "error": "",
  "challenge": null,
  "time": "2026-05-15T12:00:10Z"
}
```

## HTTP 接口

接口清单：

- `GET /v1/sessions`
- `POST /v1/sessions`
- `POST /v1/sessions/exec`
- `GET /v1/sessions/{id}`
- `DELETE /v1/sessions/{id}`
- `POST /v1/sessions/{id}/control`
- `GET /v1/sessions/{id}/challenges/host-key`
- `POST /v1/sessions/{id}/challenges/host-key`
- `GET /v1/sessions/{id}/challenges/auth`
- `POST /v1/sessions/{id}/challenges/auth`

### GET `/v1/sessions`

返回 session 列表。

支持 query：

- `server_ref`
- `alias`
- `state`

过滤规则：

- `server_ref` 同时匹配 `session.server_ref` 和 `session.alias`
- `alias` 只匹配 `session.alias`
- `state` 精确匹配状态

### POST `/v1/sessions`

创建交互式 SSH session。

请求体：

```json
{
  "server_ref": "prod",
  "alias": "prod",
  "term": "xterm-256color",
  "rows": 40,
  "cols": 120,
  "env": {
    "LANG": "en_US.UTF-8"
  },
  "forward_agent": false,
  "host_key_policy": "ask",
  "allow_auth_retry": true
}
```

返回 `201` 和 `Session Resource`。

`host_key_policy` 当前允许值：

- `ask` 或空字符串：遇到未知或变更主机密钥时进入 challenge 流
- `fail`: 直接拒绝未知或不匹配的主机密钥
- `strict`: 严格校验已知主机密钥
- `accept-new`: 自动接受首次见到的主机密钥
- `insecure-skip`: 跳过主机密钥校验

### POST `/v1/sessions/exec`

执行非交互命令。

请求体：

```json
{
  "server_ref": "prod",
  "command": "uptime",
  "timeout_ms": 5000,
  "host_key_policy": "ask"
}
```

返回 `Exec`。

此接口同步返回，不创建异步任务。远端正常退出（包括非零退出码）返回 HTTP 200、`state=completed`；连接或执行框架失败返回 HTTP 200、`state=failed`、`exit_code=-1`。无效参数返回 HTTP 400，服务器引用不存在返回 404，服务正在退出返回 409。

`timeout_ms` 必须为可转换为 Go duration 的非负整数（最大 `9223372036854`）。省略或 0 表示没有总操作期限；HTTP 请求取消/断开和 core shutdown 仍会取消执行。正值从受理 exec 开始计时，覆盖配置读取、连接、channel 创建、命令请求及执行；同步配置文件读取不能在一次系统调用中被强制打断。网络阶段有独立期限，channel 创建最多等待 15 秒，结束时另有最多约 5 秒的收尾预算，因此响应耗时可以略大于 `timeout_ms`。长命令的客户端 HTTP timeout 应相应增加。

可选 `session_key` 指定长期非交互 POSIX shell，同一服务器 ID 和 key 共用，其他服务器或 key 隔离；未提供时沿用单次 exec。key 最多 128 字节，不允许 NUL、回车或换行。同一会话的命令串行执行，等待队列也计入请求超时。会话空闲 30 分钟后关闭；当前命令超时、取消或 shell 中断会关闭会话，后续请求重新创建。执行 `exit` 或破坏 shell 标准流的命令也会结束会话。不能提供交互式标准输入；后台任务的延迟输出可能混入后续结果。服务最多保留 128 个带 key 的会话。

创建命令通道时若确认 SSH 传输已断开，可在发送命令前重连一次。服务端明确拒绝开启通道时直接报告该错误。已启动的带 key shell 失效时，本次请求可返回 `keyed_session_lost`。下一次请求创建新的 shell，原工作目录及环境变量随旧 shell 一起丢失。

取消时尝试发送 `KILL`，随后关闭本次 SSH channel，并等待执行和双流读取完成；不关闭其他会话共享的 SSH client。远端后台进程是否停止取决于服务器，不承诺杀死脱离 SSH channel 的进程。HTTP 已断开时没有结果响应可接收。

命令结果与取消同时可见时，优先返回已经完成并排空输出的命令结果；尚未发布执行结果时取消生效。

每流独立保留前 512 KiB，继续消费超出的字节并设置合并的 `truncated=true`；不在 stdout/stderr 增加截断提示。正常完成时双流已经排空；取消时保留本地实际读到的部分。两流内部顺序保留，不承诺跨流顺序；JSON 字符串不用于无效 UTF-8 的原始二进制传输。

`framework_code` 是稳定机器码，成功时省略；`framework_error` 是脱敏说明，不应据英文文本判定行为：

| `framework_code` | 含义 |
| --- | --- |
| `timeout` | 总期限、连接阶段或 channel 创建期限到期 |
| `canceled` | caller/HTTP 请求取消 |
| `service_shutdown` | core 正在退出 |
| `host_key_verification_failed` | 主机密钥未知、变更或不符合信任策略 |
| `authentication_failed` | 缺少凭据或 SSH 认证被拒绝 |
| `exit_status_missing` | 服务端关闭 channel 但没有报告退出结果 |
| `keyed_session_lost` | 带 key 的 shell 已断开，下一次请求将开始新会话 |
| `ssh_error` | 其他连接、channel 或执行协议错误 |
| `cleanup_timeout` | 没有其他失败原因，但收尾未正常完成 |

`cleanup_error` 成功收尾时省略；`cleanup_timeout` 表示执行/信号/关闭 worker 在预算内未结束，`channel_close_failed` 表示 channel 关闭失败，`channel_open_pending` 表示被取消的 channel open 尚无服务端确认。第三方 SSH 库不能撤回未确认的 open，也不能本地强制结束不回应 channel close 的协议等待。此时调用返回失败或保留取消原因，后台仍跟踪实际 worker 并持有 pool ref，直到迟到 channel 被关闭或共享 transport 退出；core shutdown 等待超限会报告错误。这些字段不表示资源已经回收，完整的极端网络回收验收仍待补齐。

Core 的 `exec.finished` 诊断日志记录已到达的阶段，例如 `jump_dial`、`channel_open` 或 `shell_command`。可用时还记录 `connection_id`、`connection_reused`、`jump_target_server_id` 和 `reconnect_attempted`。

`host_key_policy` 支持省略、`ask`、`fail`、`strict`、`accept-new`、`insecure-skip`；`ask` 在内部规范化为默认策略。exec 没有交互 challenge 通道，未知或变更主机密钥直接失败；客户端应先通过 SSH session challenge 建立信任并配置凭据，再执行 exec。策略文档与 `POST /v1/sessions` 一致，但本同步接口不会等待用户答复。

### GET `/v1/sessions/{id}`

返回单个 session。

### DELETE `/v1/sessions/{id}`

断开 session。

返回断开后的 session 资源。

### POST `/v1/sessions/{id}/control`

发送控制动作。

请求体：

```json
{
  "type": "resize",
  "rows": 40,
  "cols": 120
}
```

支持 `type`：

- `resize`
- `detach`
- `close_stdin`
- `signal`
- `disconnect`

各类型附加字段：

- `resize`: `rows`, `cols`
- `signal`: `signal`

支持的 `signal`：

- `HUP`
- `INT`
- `KILL`
- `TERM`
- `USR1`
- `USR2`

### GET `/v1/sessions/{id}/challenges/host-key`

查询 host key challenge。

没有 pending challenge 时返回：

```json
{
  "session_id": "ssh_0123456789abcdef",
  "type": "host_key",
  "pending": false
}
```

### POST `/v1/sessions/{id}/challenges/host-key`

响应 host key challenge。

请求体：

```json
{
  "accept": true,
  "abort": false,
  "remember": true
}
```

### GET `/v1/sessions/{id}/challenges/auth`

查询 auth challenge。

### POST `/v1/sessions/{id}/challenges/auth`

响应 auth challenge。

请求体：

```json
{
  "password": "secret",
  "key_id": "key_main",
  "remember": true,
  "passphrase": "optional"
}
```

说明：

- `ChallengeResponse` 是通用结构，实际使用字段由 challenge 类型决定

## WebSocket 接口

### GET `/v1/sessions/{id}/attach`

交互式 attach WebSocket。

服务端首批 text frame：

1.

```json
{
  "type": "session.snapshot",
  "session": {}
}
```

2.

```json
{
  "type": "session.attached",
  "session_id": "ssh_0123456789abcdef",
  "state": "attached"
}
```

随后数据流规则：

- 服务端 `binary frame`：stdout/stderr 原始字节流
- 服务端 `text frame`：session 事件，例如 `session.resized`、`session.challenge.resolved`、`session.exit`
- 客户端 `binary frame`：写入 stdin
- 客户端 `text frame`：按 `ControlRequest` JSON 解析，等价于调用 `/control`

控制消息示例：

```json
{
  "type": "resize",
  "rows": 50,
  "cols": 160
}
```

attach 失败时，服务端直接写入 text frame：

```json
{
  "type": "error",
  "code": "ATTACH_FAILED",
  "message": "..."
}
```

服务端在升级 WebSocket **之前**就先校验并占用附着权。因此以下情况直接返回普通 HTTP 错误，不会升级连接：

- session 不存在：`404 NOT_FOUND`
- session 已 `closed`/`failed`、已被其他客户端附着、或 PTY backend 尚未就绪：`409 CONFLICT`

升级之后才发生的失败（例如升级成功后事件订阅失败）才使用上面的 `ATTACH_FAILED` text frame。被拒绝的请求不会留下附着状态，第一个客户端不受影响。

control 失败时，服务端写入：

```json
{
  "type": "error",
  "code": "CONTROL_FAILED",
  "message": "..."
}
```

session 结束时，服务端会额外发送：

```json
{
  "type": "session.exit",
  "session_id": "ssh_0123456789abcdef",
  "exit_code": 0,
  "error": "",
  "disconnect_cause": ""
}
```

字段语义：

- `exit_code`：远端退出码。`0` 是明确的成功；非零保留远端原值（远端被信号终止时为 `128+signum`，例如 `SIGKILL` 为 `137`）；**没有收到 exit-status 时为 `null`**，不能当作成功。
- `error`：框架级失败信息（网络错误、缺少 exit-status 等）。远端正常退出或非零退出时为空。
- `disconnect_cause`：机器可读的结束原因，可能取值 `exit_status_missing`、`network_error`、`client_disconnected`、`pool_disconnected`、`remote_signal`；远端正常退出时为空。连接被对端或连接池销毁时有多种原因同时成立，字段记录最先被观察到的那一个。

`session.exit` 的退出码与同一时刻 `GET /v1/sessions/{id}` 的 `exit_code` 一定一致：两者来自同一个只读结果快照。

attach WebSocket 帧方向总结：

- client -> server binary: stdin bytes
- client -> server text: `ControlRequest`
- server -> client binary: stdout/stderr bytes
- server -> client text: snapshot、事件、错误、exit 附加消息

### GET `/v1/sessions/{id}/events`

订阅 session 事件。

首帧：

```json
{
  "type": "session.snapshot",
  "session": {}
}
```

之后每个 text frame 都是 `session.Event` JSON。

当前常见事件：

- `session.created`
- `session.connected`
- `session.attached`
- `session.detached`
- `session.resized`
- `session.cwd`
- `session.challenge.resolved`
- `session.error`

## 容量、历史与订阅回收

- 活跃 SSH 会话最多 1024 个；connecting、challenge、connected、attached 和 detached 都占用活跃容量。累计创建/关闭次数不影响新建。
- 已释放资源的 closed/failed 历史从 `exited_at` 起保留 10 分钟，最多 1024 条；数量压力先裁剪最旧终态。GET 触发过期清理，进程内每分钟也清理一次。裁剪或重启后 GET 返回 `404 NOT_FOUND`，不能据此推断远端执行成功。
- 关闭结果先提交，连接/附件/output pump 的实际收尾随后完成。仍有 worker 的终态不裁剪；释放中的资源单独限为 1024 个，达到该上限时新建返回 `409 CONFLICT`，避免异常远端导致待释放对象无限累积。关闭调用超时后后台继续持有连接 lease；远端或底层 I/O 长时间阻塞时，该记录可能长期占用待释放额度，直到实际收尾结束。超时不表示引用已经归还。detached 保持活跃，需客户端显式关闭。
- 每个 session 最多 16 个事件订阅（attach 的内部事件订阅也计入），最多 8 个 CWD follower。超限返回 `409 CONFLICT`；取消可重复调用并释放名额。
- session 进入终态时关闭事件/CWD 订阅。对保留终态再次订阅 session events，只发送快照后结束。慢消费者可能丢事件，应使用 GET 确认结果。
- exec 最多 4096 个并发执行/待收尾操作；内部终态历史保留 10 分钟、最多 4096 条。待收尾操作不因历史裁剪丢失诊断结果。

## 常见错误

- `400 INVALID_JSON`
- `400 VALIDATION_FAILED`
- `400 WEBSOCKET_UPGRADE_FAILED`
- `404 NOT_FOUND`
- `409 CONFLICT`
- `500 INTERNAL_ERROR`

## 实现约束

- `attach` 只允许单个客户端附着；重复 attach 在升级前返回 `409 CONFLICT`，且不影响已附着客户端
- `attach` 不区分 stdout/stderr 通道类型，二者都通过 binary frame 输出
- 客户端 binary frame 是 PTY 原始字节，服务端不解释、不改写换行、不做 ANSI/编码处理；允许重新分帧，但字节内容不变。同一流（stdout 或 stderr）内部顺序保持；两个流之间不承诺全局顺序，PTY 合流按真实到达顺序
- 服务端在正常结束时会**先发完已收到的输出字节，再发送唯一的 `session.exit`，随后关闭连接**；客户端可以据此认为 `session.exit` 之后不会再有输出
- 未附着期间产生的输出保存在**有界**缓冲（上限 64 KiB）中，在下一个客户端 attach 时先补发。已发送给前一个 attach 的字节不会重放，因此重新 attach 不会看到重复输出；超过上限时丢弃最旧的字节，并通过 `session.attached` 之后的一个 text frame 告知：
  ```json
  {"type": "session.attach.truncated", "session_id": "ssh_0123456789abcdef", "detail": "pre-attach output exceeded the retained backlog"}
  ```
- 慢客户端不会被无限缓冲：服务端有界队列写满或写入超时后，attach 会被明确结束并关闭连接（客户端此时可能收不到错误帧，因为它已停止读取）。session 本身保持存活并可重新 attach
- 输入写入按 session 串行处理。detach 丢弃旧 attachment 尚未发送的队列；已经进入 SSH 传输层的输入无法撤回，可能在 detach 后送达。远端停止读取时，新 attachment 可建立，但其输入等待同一 backend 写入完成，队列保持有界，不会为每次重新附着新增阻塞写入者。
- disconnect 会先记录资源终态，再释放 backend；关闭超时或失败通过错误响应返回，不能把 `state=closed` 单独当作物理资源全部释放的证明。
- resize 只在 `rows`/`cols` 均处于 1..1000 时下发真实 `window-change`；非法值返回 `400 VALIDATION_FAILED`（HTTP）或 `CONTROL_FAILED`（WS），且不发送到远端。`close_stdin` 可重复发送且幂等；`signal` 成功时不产生额外事件，可通过远端行为观察
- 当前没有独立的 `/cwd/events`；cwd 变化通过 session 事件中的 `path` 体现
- `session.exit` 是 attach WebSocket 的附加消息类型，不属于 `session.Event` 结构
- `session.exit` 在所有输出帧之后由同一个发送队列发出，之后连接关闭；其他 session 事件仍由独立订阅转发，不保证与 `session.exit` 的先后关系（只能假定 `session.exit` 是最后一条消息）

## 客户端建议

- 如果只需要观察状态变化，用 `/events`，不要占用 `/attach`
- 如果已经 attach，就把 resize 和 detach 这类控制消息直接走 attach WebSocket，避免再发额外 HTTP 请求
- 客户端应同时处理 `session.error` 事件和 attach 流中的 `type=error` 消息，这两者来源不同

## 有口令私钥（B07）

`allow_auth_retry=true` 时，缺少 passphrase 进入 `auth_pending`，challenge 带 `failed_method="key"` 和 `passphrase_required=true`；响应可只带 `passphrase`，默认使用当前 key_id。错误口令重新 challenge，正确口令进入真实 signer / SSH 认证。`remember` 不保存 passphrase，仅保存既有允许的 password / key_id 选择。

同步 `POST /v1/sessions/exec` 可传 attempt-only `passphrase`；缺失口令结果为 `framework_code="passphrase_required"`。它不进入 exec 历史、普通 GET、事件或 TOML。SourcePath 在每次建立连接时由 core 读取；文件内容和本次口令参与 pool 身份摘要，避免复用旧身份。

## 候选、CWD 与 Agent（2026-10-08）

session GET/列表新增 `server_id`，在解析真实配置目标后填入，与客户端传入的 `server_ref` 和显示 `alias` 区分。多个会话始终保留独立 `id`、state、`started_at`、`attached`、`current_dir` 和 `cwd_updated_at`；列表按开启时间排序，core 不自动选一个会话。客户端按自身需求展示候选并显式选择 ID。

CWD 仅旁路观察远端 OSC7：`ESC ] 7 ; file://host/absolute/path BEL` 或 `ESC \\` 终结，支持任意分片、URL 编码空格/中文。PTY 字节原样输出；观察不去除控制序列，也不改写换行。非法 URI、含控制字符的目录和超长/未结束序列被忽略；观察缓存上限 4096 字节。远端不发送 OSC7 时，目录保持未知或上次值。core 不自动安装 Bash/Zsh hook、不修改登录文件，客户端不能承诺任意 shell 默认持续跟随。

`forward_agent=true` 明确要求转发成功。没有可用本地 Agent/key、endpoint 冲突或远端拒绝，session 进入 `failed`，`framework_code=agent_forwarding_unavailable`，`forward_agent=false`，错误可经 GET/事件观察。Agent forwarding 在 PTY 申请前完成，失败时不申请远端 PTY，避免客户端关闭转发后重试时，在复用连接上累积 OpenSSH 的登录提示和登录记录。认证 Agent 错误继续进入现有 `AuthError`/可重试 challenge 流程，用户可改用密码或私钥。

Unix 使用请求/dial options 或 `SSH_AUTH_SOCK`；Windows 优先 `SSH_AUTH_SOCK`，默认 `\\.\pipe\openssh-ssh-agent`，named pipe 使用 go-winio context 拨号。认证 Agent 连接在握手结束时关闭；每个远端 Agent 通道拥有独立本地连接，handler 由共享 SSH client 持有，同 client 多会话复用，单会话关闭不破坏其他会话，client/pool 关闭回收连接和 worker。Windows/macOS 原生运行验证留到 CLI 联测。

交互 channel-open、PTY、整个 env 阶段、Agent forwarding、shell 阶段各有 15 秒期限；env 最多 64 项。服务端拒绝可选 env 时发布 `environment_rejected` warning 并继续创建；传输错误、取消或期限耗尽仍导致创建失败。resize/signal/close_stdin 在 backend 未就绪时返回 409，避免虚假确认。Remember 密码切换到 password 并清 key 引用，key 切换清旧密码；只修改认证字段，空凭据和 passphrase-only 不写盘。空 auth response 仅为本次尝试选择 Agent，`remember=true` 不改变已存认证。

## 连接身份与挑战过期

会话 ID 为独立随机短 ID，`connection_id` 在实际取得 lease 后填入；终态仍保留该关联。来源查询及精确连接语义见 [连接资源](connections.md)。

SSH 和 SFTP 的 challenge 增加 `challenge_id`、`expires_at`、`outcome`（pending/accepted/expired/aborted）、`failure_code`。新客户端 POST 必须携带展示的那轮 `challenge_id`。为旧调用保留省略 ID 的当前 pending 应答语义，其跨轮保护有限；ID 不匹配、重复回答或已取消的回答为 409 CONFLICT，不能隐式成功。

后台主机/认证等待默认各 60 秒，与网络阶段期限分开，前端确认框寿命由前端决定。期限到达后为 failed，资源新增 `failure_code` 和 `last_challenge`（无凭据），GET/challenge GET 和事件可查询一致的结果。迟到 POST 分别返回 `409 HOST_KEY_CHALLENGE_EXPIRED` / `409 AUTH_CHALLENGE_EXPIRED`；接受和过期在同一锁内竞争，accepted 不会再被定时器改成 expired。过期/拒绝不写 known_hosts；网络失败、用户取消不会冒充过期。历史裁剪后 404 只表示不可查询。

挑战期限使用服务端内部单调时钟；expires_at 是给前端展示的墙钟时间，NTP 跳变不能延长受理窗口。默认 60 秒；仅服务装配的 Options 可给受控测试设置较短期限，运行中不改全局计时器。

主机确认期间，支持读 deadline 的 TCP/代理 transport 做有界 64 KiB 原文观察，发现 EOF/读错误立即将 pending 挑战标为 aborted + CONNECTION_FAILED，并保留字节供握手续读。观察累计达到 **64 KiB（含恰好满额）** 即退出，不再读取下一字节；它不关闭 disconnected 信号、不伪报连接失败。满额之后发生的 EOF/断开不能在确认等待期间被观察，只能在应答后握手续读时发现，或按挑战等待期限结算。继续观察会要求无界缓存或丢弃握手原文，故保留此有界退化。SSH 跳板 channel 不支持读 deadline 时也保留等待期限边界。未观察到断开不等于证明连接存活，EXPIRED 只证明挑战期限未收到有效回答。auth_pending 属于失败连接后的重新尝试等待，不代表旧 socket 仍存活。

旧磁盘 SourcePath-only key 的认证和连接身份摘要与新导入共用有界读取：仅普通文件、最多 1 MiB，设备/目录/超限文件拒绝。旧相对路径仍按 core 工作目录解析；新 secrets/TOML 导入仍要求绝对路径，不自动改写旧记录。

一旦 accepted 赢得同锁受理，随后 context 取消不会反向丢弃已投递的信任回答；known_hosts 写入仍需成功才能完成连接，磁盘错误会导致连接失败。用户拒绝/取消在资源级和 last_challenge 中保留 CHALLENGE_ABORTED。
