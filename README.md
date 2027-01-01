# AICelery 智序 AI 任务中台

基于 Java 21、Spring Boot、Spring AI、MyBatis 和 MySQL 的异步 AI 任务服务，包含原生静态任务面板。支持提交任务、轮询状态、查看结果和逻辑取消，任务租约与执行记录存储在数据库中。

## 构建与验证

需要 JDK 21 和 Maven。在项目根目录执行：

    mvn -B -ntp verify

现有单元测试使用模拟模型对象，不需要真实模型 Key 或正在运行的数据库。GitHub Actions 使用 Java 21 执行同一验证命令，也支持手动运行。

## 本地配置

将 .env.example 复制为被忽略的 .env，填写本地数据库密码、独立的 MySQL root 密码和强访问码。Docker Compose 会读取 .env 中的数据库密码：

    docker compose up -d mysql

Java / Spring Boot 不会自动加载 .env，需要在启动进程的环境变量或服务的 EnvironmentFile 中设置对应值。PowerShell 示例使用占位值，运行前替换：

    $env:DB_PASSWORD = 'replace-with-a-local-database-password'
    $env:APP_ACCESS_CODE = 'replace-with-a-long-random-access-code'
    $env:DEEPSEEK_ENABLED = 'true'
    $env:DEEPSEEK_API_KEY = 'replace-with-your-provider-key'
    mvn spring-boot:run

默认监听 127.0.0.1:8080，浏览器打开该地址访问任务面板。数据库连接使用 UTC，Flyway 在启动时执行 src/main/resources/db/migration 中的迁移。数据库可通过 DB_URL、DB_USERNAME、DB_PASSWORD 配置，模型配置见 .env.example 和 application-ai.yml。

访问码通过 APP_ACCESS_CODE 注入。空访问码会关闭接口的访问码校验，部署时应提供强访问码。

访问码验证成功后，服务签发有效期为 8 小时的 `cd_site_access` Cookie。轮询任务不会延长有效期。长时间运行的客户端应保存任务 ID，以便会话到期后重新验证并继续查询。

## 提交与查询任务

客户端应先检查 HTTP 状态，再检查响应体的 `code`。任务接口即使返回 HTTP 200，也可能包含业务错误。只有 `code` 为 `0` 时才读取 `data` 中的任务字段。业务错误响应的 `data` 为 `null`，此时可记录 `code` 和 `msg`，避免直接访问 `data.taskId` 导致二次报错。

创建任务时，请在请求体顶层填写 `"type": "ai.generate"`。服务端按原字符串精确匹配，`AI.GENERATE` 或末尾带空格的值都会触发 `UNSUPPORTED_TASK_TYPE`。遇到此错误时，先修正类型再提交。

首次接入时可用 `GET /api/site-access` 检查当前会话。若 `required` 为 `true` 且 `granted` 为 `false`，请向 `POST /api/site-access` 提交包含字符串字段 `code` 的 JSON，保存响应设置的 Cookie，并在后续请求中携带。查询任务收到 HTTP 401 和 `SITE_ACCESS_REQUIRED` 时，重新验证后用原任务 ID 继续查询即可。

`POST /api/v1/tasks` 成功后，服务已保存任务。客户端应保存响应中的 `data.taskId`，使用 `GET /api/v1/tasks/{taskId}` 轮询，直到状态变为 `SUCCEEDED`、`FAILED` 或 `CANCELLED`。

查询时先检查业务码 `code`。若返回 `20006`（任务不存在），请停止轮询，核对任务 ID 是否来自创建响应的 `data.taskId`，并确认提交和查询指向同一环境。`FAILED` 表示已找到任务但执行失败，两种情况应分别处理。

提交前请检查提示词长度。`input.prompt` 必填且不能全为空白，最多 60,000 个 UTF-16 代码单元。`input.systemPrompt` 可省略，最多 10,000 个。接口在去除首尾空白前校验长度，浏览器端可用字符串的 `length` 预检，例如 `"😀".length` 为 2。

轮询时依据 `data.status` 决定是否继续等待。任务进入 `SUCCEEDED` 时，可从 `data.result.text` 读取生成内容，从 `data.result.finishReason` 查看结束原因。执行失败后若仍可重试，任务可能回到 `PENDING`，同时在 `data.error` 保留最近一次错误。

保存任务时，服务对 `input.prompt` 调用 Java 的 `trim()`。例如，`"  写摘要  "` 会保存为 `"写摘要"`。如果首行缩进有意义，可将代码放在提示词内部的代码块中。`input.systemPrompt` 为空白时按未提供处理，有正文时保留原文。

每次成功提交都会生成新的任务 ID。即使沿用相同的 `X-Request-Id`，再次发送创建请求也可能触发第二次模型调用。已取得任务 ID 时，轮询超时后应使用该 ID 重试查询。

提交时，`options.maxOutputTokens` 接受 1–8000 的整数。省略 `options` 或其中的 `maxOutputTokens` 时，服务会将上限 `2000` 随任务保存。DeepSeek 任务可选填 `options.temperature`，范围为 0–2。提交 OpenAI 任务时请省略 `temperature`，有值时服务会返回 `UNSUPPORTED_OPTION`。

查询响应中的 `data.usage` 累计该任务各次执行已上报的 Token 用量。`inputTokens` 和 `outputTokens` 分别统计输入和输出，`totalTokens` 是两者之和。例如两次轮询的总数从 120 增至 150，期间新增的是 30。模型未提供用量的执行不会增加计数，因此总数为 0 也可能表示用量缺失。

## 取消任务

调用 `POST /api/v1/tasks/{taskId}/cancel` 后，先检查响应中的业务码 `code`。成功时 `code` 为 `0`，`data.status` 表示任务的最终状态。待执行或执行中的任务取消成功后返回 `CANCELLED`。如果任务已经进入 `SUCCEEDED`、`FAILED` 或 `CANCELLED`，重复取消会返回已有状态。任务不存在时，业务码为 `20006`。

取消正在执行的任务后，上游模型请求可能继续运行。服务会丢弃该任务随后返回的模型结果。

## 模型路由

排查创建失败时，可直接按响应中的数字业务码定位字段。

| code | 优先核对 |
| --- | --- |
| 20002 | 任务类型 `type` |
| 20003 | 厂商 `provider` 及启用状态 |
| 20004 | 该厂商支持的 `model` |
| 20005 | 模型是否支持传入的 `options` |

创建任务时，服务先检查厂商，再检查模型。收到 `UNSUPPORTED_PROVIDER` 时，核对 `provider` 是否与配置中的厂商名一致，以及该厂商是否已启用。收到 `UNSUPPORTED_MODEL` 时，检查 `model` 是否在该厂商的支持列表中。两个字段都应保留配置中的大小写，并去掉首尾空格。

提交任务时选择的 `provider` 和 `model` 会随任务保存。执行时，工作进程按已保存的厂商名称选择已启用的适配器，模型名称也沿用提交时的值。处理队列积压时，执行实例需要继续启用这些任务所选的厂商。找不到对应适配器时，任务会以不可重试的 `INVALID_TASK_PAYLOAD` 失败。

模型调用成功后，服务按结果正文的 UTF-8 字节数检查 `app.ai.max-result-bytes`，默认上限为 1 MiB（1,048,576 字节）。正好达到上限的正文可以保存。超出上限时，任务以 `RESULT_TOO_LARGE` 失败，调度器不会自动重试。排查中文或含表情的长结果时，应按 UTF-8 编码后的大小估算。

## 调度与租约

`app.ai.request-timeout` 默认值为 `120s`，必须大于零。服务用它设置模型客户端的连接和读取超时。任务排队和重试还会增加总等待时间。调大此值时，请同时核对下方的租约时长，给结果写回留出时间。

`app.scheduler.enabled` 默认开启。设为 `false` 时，该实例会停止领取待执行任务和恢复过期租约，仍可接收新任务并提供状态查询。仅运行 API 的实例可以使用此设置，由共享同一数据库且启用了调度的实例处理队列。

Spring Boot 环境变量可用 `APP_SCHEDULER_ENABLED=false` 关闭该实例的调度；如果所有实例都关闭调度，队列中的任务和过期租约都不会被处理。

默认配置每轮在 800 到 1200 毫秒之间随机等待。调整 `app.scheduler.min-poll-interval` 时，最小值必须至少为 1 毫秒，且不能超过 `app.scheduler.max-poll-interval`。`TASK_CONCURRENCY` 默认为 4，控制每个实例的并发槽位和单次最多领取的任务数。

提交任务时，`priority` 可取 0 到 100，省略时为 0。每轮领取 `PENDING` 任务时，数值大的优先。同一优先级内，最近更新时间较早的任务优先，时间相同再按数据库 ID 升序选择。已在运行的任务会继续执行，因此高优先级任务仍可能需要等待空闲槽位。

`app.scheduler.lease-duration` 默认为 4 分钟，应为模型调用和结果写回留出时间。恢复任务默认每 30 秒检查一次过期租约。恢复时会记录 `LEASE_EXPIRED`。还有剩余执行次数的任务会回到 `PENDING`，次数用尽则进入 `FAILED`。旧工作进程即使随后收到模型结果，也无法用已过期的租约写入结果。

查询任务时，`attemptCount` 从 0 开始，每次工作进程领取任务时加 1。`maxAttempts` 包含首次执行，默认值和上限均为 3，因此默认最多重试两次。一次执行失败后，只有错误可重试且仍有剩余次数，任务才会回到 `PENDING`。否则任务进入 `FAILED`。

## 请求追踪

调用方可以在 HTTP 请求中提供 `X-Request-Id`，用于关联 API 响应和服务端日志。ID 长度为 1 到 128 个字符，只允许 ASCII 字母、数字及 `.`、`_`、`:`、`-`。省略请求头或值不符合规则时，服务端会生成 UUID。排查问题时请记录响应头中的 `X-Request-Id`。

`app.logging.request-body-enabled` 和 `app.logging.response-body-enabled` 默认均为 `false`。前者同时控制 HTTP 请求正文、系统提示词和用户提示词的日志记录，后者同时控制 HTTP 响应正文和模型输出。排查慢任务时，可以先用 `taskId` 查找 `LLM_RESPONSE` 日志中的模型名称和耗时 `costMs`。

## 配置隔离

API Key、数据库密码与访问码通过运行环境提供。仓库仅包含空值或占位值的示例文件。.env、config/、私钥、证书、日志、上传文件、备份和构建产物由 .gitignore 排除。

仅与原服务器目录和旧服务配置绑定的运维脚本保留在本地，公开仓库包含通用的 deploy/start.sh。生产配置可由服务 EnvironmentFile 提供，部署环境需要自行配置反向代理和服务启动。

静态前端位于 src/main/resources/static，后端源码与测试位于 src/main/java、src/test/java。
