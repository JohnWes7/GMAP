# 云端个人 Agent 助手：架构设计 v0.2

> 2026-12-09 · 讨论稿。v0.2 补充了 Durable Functions 的原理与写法（第 3 节）和用户隔离方案（第 6 节）。依据[《多智能体架构全景》](multi-agent-landscape-zh.md)第 5、6 节的建议，结合我们的需求整理。
> 文中涉及的 AWS 和 Google 限制以官方文档为准，正式开发前再核实一遍。

## 1. 目标与定位

做一个**不需要开电脑**的个人 AI 助手：用户在手机或电脑上发指令，后端在云端跑 agent，通过 MCP 等工具替用户处理生活中的事情，例如生成 Excel、整理信息、定时汇总后推送通知。

**和现有产品的区别：**

| | Claude Code 等本地 agent | Claude / ChatGPT 官方云端产品 | 我们 |
|---|---|---|---|
| 要不要开电脑 | 要（循环和 MCP 转发跑在本机） | 不要 | 不要 |
| 模型 | 单一厂商 | 单一厂商 | **BYOK，多模型**（用户填自己的 key） |
| 定时任务、事件触发 | 有限 | 有 | 有 |

核心判断：**本地 agent 之所以要开电脑，是因为“agent 循环 + MCP 客户端”跑在本机。** 把这一层搬到云端，就不需要电脑了。我们的后端就是这一层。

**公开给其他用户使用**，所以从第一天起就要按多租户设计。

## 2. 核心流程：三种触发，一条执行流程

![三种触发，一条执行流程](trigger-flow-zh.png)

> 可编辑的源文件：[trigger-flow-zh.drawio](trigger-flow-zh.drawio)。下面是同一张图的纯文本版本。

```
入口（触发）                    统一的 agent 循环                              出口
────────────────────            ────────────────────────────────────────       ────────────────
1) 用户输入提示词       ─┐
   App 发 REST 请求      │      加载该用户的上下文、key、已连接的服务          ┌─ 流式回复到 App
                         │                                                     │    WebSocket 推送
2) 定时任务             ─┼───→  循环：LLM 决定 → 调用工具 → 结果交回 LLM ──────┼─ 推送通知到手机
   Scheduler 按时触发    │                                                     │    SNS 移动推送
   用户存好的提示词      │      有副作用的操作 → 暂停，推给用户审批            │
                         │      直到 LLM 给出最终答案                          └─ 结果存档
3) Webhook 事件         ─┘                                                          DynamoDB / S3，App 里可查看
   外部服务主动通知
   如新邮件、日历变动
```

不管做什么事，执行流程都一样，**区别只在“从哪进来”和“结果发到哪”**。

### 三种触发的区别

| | 1) 用户输入 | 2) 定时任务 | 3) Webhook 事件 |
|---|---|---|---|
| 来源 | 用户在 App 里输入 | EventBridge Scheduler 按用户设置的时间触发，执行用户事先存好的提示词 | 外部服务主动回调（新邮件、日历变动、GitHub 事件等） |
| 用户在不在场 | 在 | 不在 | 不在 |
| 有副作用的操作 | 当场弹窗审批 | 暂停并推送审批，或按创建任务时的预授权执行 | 默认只读；有副作用的操作一律推送审批 |
| 结果发到哪 | WebSocket 流式回复 | 推送通知 + 存档 | 推送通知 + 存档 |
| 输入可信度 | 用户本人写的 | 用户本人写的（但写于过去） | **不可信**：内容来自外部，可能含提示注入 |

另外还有一种“继续执行”：用户在手机上点了“批准”，挂起的执行从断点恢复。它不是新任务，而是同一次执行的延续。

### 第一阶段只做 1) 和 2)

Webhook 需要逐个服务对接签名校验和订阅管理，放到后面。

## 3. 统一的 agent 循环

主 agent 循环跑在 **Lambda Durable Functions** 上。下面先说明它是什么、和普通 Lambda 有什么区别，再说怎么写。

### 3.1 Lambda Durable Functions 是什么

本质上**还是一个 Lambda 函数**，只是多了一个 SDK（`aws-durable-execution-sdk-python`）和一项 durable 配置，让函数能**暂停、存档、从存档继续**。

| | 普通 Lambda（FIT3184 A2 的写法） | Durable Functions |
|---|---|---|
| 时长 | 单次最长 15 分钟 | 整个执行最长 1 年；每次实际运行仍受函数超时限制，中间可以暂停很多次 |
| 中途失败 | 整个重跑：调过的 LLM 会再调一次，发过的邮件可能再发一次 | 从最后一个检查点继续，已完成的步骤不再执行 |
| 等待（等审批、等 1 小时） | 函数一直开着计费，或自己把状态存进 DynamoDB 再想办法唤醒 | `context.wait` 或 callback：等待期间函数退出，**不计费** |
| 状态 | 自己存 | SDK 自动把每个 step 的结果存成检查点 |
| 写法 | 普通 `handler(event, context)` | handler 加 `@durable_execution`，有副作用的操作包进 `context.step(...)` |
| 调用方式 | 函数名就行 | 必须带版本号、别名或 `$LATEST` |
| Python 版本 | A2 用的 3.12 | 托管运行时是 python3.13 或 3.14 |

### 3.2 核心机制：检查点 + 重放

**“恢复”不是从暂停的那一行接着跑，而是从 handler 第一行重新执行。** 已经完成的 step 不会真的再执行，而是直接返回存档里的结果。

```
第 1 次运行
  step 1：调 LLM          → 执行，结果存档
  step 2：调 MCP 工具      → 执行，结果存档
  遇到“等用户审批”        → 函数退出，之后不计费

…… 2 小时后用户点了“批准”，服务端调用 SendDurableExecutionCallbackSuccess ……

第 2 次运行（从 handler 第一行重新开始）
  step 1：调 LLM          → 不调用，直接返回存档结果
  step 2：调 MCP 工具      → 不调用，直接返回存档结果
  等审批                   → 拿到“批准”，继续往下执行新的步骤
```

**注意：** Durable 的存档是按**每次执行（一个 run）**分开的，不是按用户分的。它不知道“用户”是谁，用户隔离要靠第 6 节的做法。

### 3.3 写法规则（都来自重放机制）

1. **有副作用或结果不确定的操作，一律放进 step**：调 LLM、调 MCP、读写 DynamoDB、取当前时间、生成 UUID 或随机数。放在 step 外面，每次重放都会再执行一遍（重复发邮件、重复消耗用户的 token）。
2. **step 外面的代码必须是确定的**：同样的输入加同样的 step 结果，要走同样的分支。否则执行会报 `NonDeterministicExecutionError`。
3. **用 step 的返回值传递数据**，不要在 step 里面修改外部变量。重放时 step 内部的代码不会运行，那些修改就丢了。
4. **step 的返回值会被存档**：
   - 绝不能返回 API key 或 OAuth token，只在 step 内部解密使用；
   - 每次执行的存档总量上限是 100 MB，最多 3 万个操作；
   - 工具结果很大时（比如一整份文件），存到 S3，step 只返回引用。
5. **callback 的名字要固定**（例如用操作 ID 命名），重放时才能对上。
6. **改代码要小心**：执行过程中函数版本是固定的。改了 step 的顺序或名字，可能让正在等待的执行恢复失败。生产环境用版本号或别名发布。

### 3.4 agent 循环的写法

包名、装饰器、`context.step`、`context.create_callback` 是 AWS 文档里的真实名字；`call_llm`、`ask_user` 等业务函数是我们自己要写的。

```python
from aws_durable_execution_sdk_python import DurableContext, durable_execution, durable_step

@durable_step
def call_llm(step_context, run_id, messages):
    ...  # 在这里解密用户的 key、调 LLM，只返回模型回复，不返回 key

@durable_step
def run_tool(step_context, run_id, call):
    ...  # 调 MCP 或内部工具，返回结果（结果太大就存 S3、返回链接）

@durable_execution
def lambda_handler(event, context: DurableContext):
    run_id = event["run_id"]          # user_id 由 run 记录决定，见第 6 节
    messages = [{"role": "user", "content": event["prompt"]}]

    for turn in range(MAX_TURNS):                              # 硬上限之一
        reply = context.step(call_llm(run_id, messages))       # 重放时直接返回存档，不会再调 LLM
        messages.append(reply["message"])
        if not reply["tool_calls"]:
            return reply

        for call in reply["tool_calls"]:
            if call["irreversible"]:
                cb = context.create_callback(name=f"approve-{call['id']}")   # 名字固定，重放时才能对上
                context.step(ask_user(run_id, call, cb.callback_id))         # 推送审批请求，callback_id 存进 run 记录
                decision = cb.result()                                       # 在这里挂起，等待期间不计费
                if decision != "approve":     # 返回格式以 SDK 文档为准
                    messages.append(rejected(call))
                    continue
            result = context.step(run_tool(run_id, call))
            messages.append(tool_result(call, result))
```

**审批的完整链路：**

1. agent 执行到不可撤销的操作，创建 callback，把 `callback_id` 存进这次 run 的记录，并推送审批请求到用户手机；
2. 用户点“批准”，App 调 `POST /runs/{run_id}/approve`；
3. 一个普通的审批 Lambda 先按第 6.3、6.4 节检查归属和状态，再从 run 记录里读出 `callback_id`，调用 `SendDurableExecutionCallbackSuccess`；
4. 挂起的执行被唤醒，从头重放到这里，然后继续往下。

拒绝时调用 `SendDurableExecutionCallbackFailure`，或者以“拒绝”作为结果调用 Success，具体用哪种看 SDK 的返回格式再定。

### 3.5 为什么选 Durable Functions

- agent 循环大部分时间在**等**：等 LLM、等 MCP、等用户审批。
- 每次 LLM 调用和工具调用都是带检查点的 step。15 分钟上限只限制单次运行，整个执行最长 1 年。
- 等用户审批时执行挂起，**不收计算费**。
- 崩溃后从最后一个检查点恢复，不会重复调用已经成功的 LLM 和工具。

**不选的方案：**
- 普通 Lambda：单次 15 分钟上限，等审批期间还要一直计费，崩溃后只能重跑。
- Fargate 等容器：个人助手大部分时间空闲，常驻容器白付钱，启停逻辑还得自己写。
- Step Functions：agent 的路径是模型动态决定的，不是固定状态机，写在代码里更自然。

### 3.6 限制与配置

以下来自 AWS 文档（2026-12 查阅），正式开发前再核实：

| 项目 | 值 |
|---|---|
| 整个执行最长时间 | 1 年（异步调用）。**同步调用最长 30 分钟**，所以启动 Lambda 要用异步调用 |
| 单次运行 | 受函数超时限制（最长 15 分钟） |
| 调用方式 | 必须带版本号、别名或 `$LATEST`；生产环境用版本号或别名，因为 `$LATEST` 上的执行可能在新代码上恢复 |
| 存档总量 | 每次执行 100 MB（输入、输出、检查点、错误信息合计） |
| 操作数量 | 每次执行最多 30,000 个 durable 操作 |
| 配置项 | `ExecutionTimeout`（执行超时）、`RetentionPeriodInDays`（执行历史保留天数） |
| 回调 API | `SendDurableExecutionCallbackSuccess` / `Failure` / `Heartbeat` |
| 费用 | 等待期间不收计算费，按实际运行时间计费；具体单价待查定价页 |

### 3.7 必须有的硬上限

每次执行都要有：最大轮次、最大花费（按 token 估算）、最长墙钟时间（`ExecutionTimeout`）。超出后停止，并告诉用户停在哪里。

### 3.8 不是所有 Lambda 都用 Durable

只有**主 agent 循环**用 Durable。其他的照 A2 的写法，用普通 Lambda：

- REST 接口的 handler；
- 启动 Lambda（校验、建 run 记录，然后**异步**启动 agent 循环）；
- 审批回调 Lambda；
- 内部工具 Lambda。

## 4. 工具层

不是所有工具都走 MCP。分两类：

| 类型 | 例子 | 实现 |
|---|---|---|
| **外部工具（MCP）** | Notion、GitHub、Google Drive、日历等 | 后端作为 MCP 客户端，通过 streamable HTTP 连接远程 MCP 服务器（Python 用官方 `mcp` SDK） |
| **内部工具** | 生成 Excel 存到 S3、读写用户记忆、发推送通知、**创建或修改定时任务** | 我们自己写的 Python 函数或 Lambda |

“创建定时任务”也是一个内部工具：用户说“每天早上 8 点帮我汇总日程”，agent 调用这个工具，替用户创建一条 Scheduler 规则。创建前要让用户确认。

### 4.1 工具按风险分级

| 级别 | 例子 | 规则 |
|---|---|---|
| 只读 | 查日历、读文件、搜索 | 直接执行 |
| 有副作用，可撤销 | 新建文件、创建日程 | 用户输入时可直接执行；定时和 webhook 触发时看预授权 |
| 有副作用，不可撤销 | 发邮件、删除、付款、对外发消息 | **一律需要用户审批** |

### 4.2 工具数量控制

- 只加载该用户启用的 MCP 服务器。
- 工具总数超过约 30–50 个时，改用工具搜索或延迟加载，避免工具描述占满上下文。

### 4.3 写 Excel 等任务

先做成**固定工具**（例如用 openpyxl 生成文件，存到 S3，返回预签名下载链接），不让模型执行任意代码。以后如果确实需要执行模型生成的代码，再加 Lambda MicroVMs 沙箱（虚拟机级隔离）。

## 5. AWS 架构（Python）

![Python 版 AWS 架构](aws-architecture-zh.png)

> 可编辑的源文件：[aws-architecture-zh.drawio](aws-architecture-zh.drawio)。虚线表示第二阶段的内容或加密关系。

| 组件 | 选择 | 说明 |
|---|---|---|
| 用户登录 | Cognito user pool | 和 FIT3184 A2 一样 |
| 普通请求 | API Gateway REST API + Cognito 授权 | 公开产品需要的 WAF、按用户限流、API key 是 REST API 独有的 |
| 流式回复、进度 | API Gateway WebSocket API | agent 在后台异步运行，用 boto3 的 `apigatewaymanagementapi` 把内容推给客户端 |
| 主循环 | Lambda Durable Functions（python3.13 / 3.14） | 见第 3 节；由启动 Lambda 异步调用 |
| 定时任务 | EventBridge Scheduler | 支持 cron、固定频率、一次性；带重试和死信队列 |
| 推送通知 | SNS 移动推送（APNs / FCM） | A2 用的是 SNS 发邮件，这里换成移动推送 |
| 数据 | DynamoDB（按需计费）+ S3 | |
| 密钥 | KMS 加密后存储 | 用户的 LLM key 和各服务的 OAuth token |
| 基础设施即代码 | Terraform | 沿用 A2 的做法 |
| 可观测性 | CloudWatch 日志 + 每次执行的 token 和成本记录 | 从第一天就要有 |

## 6. 多租户与用户隔离

所有用户共用同一份 Lambda 代码、同一张 DynamoDB 表、同一个 S3 桶。用户之间的隔离**不会自动发生**，要靠下面这些做法。

### 6.1 分四层看隔离

| 层 | 是否所有用户共享 | 隔离靠什么 |
|---|---|---|
| **代码**（Lambda 函数本身） | 共享，所有用户跑同一份 | 不需要隔离 |
| **执行进度**（Durable 的检查点） | 按“每次执行”自动分开 | Durable 自动完成。A 这次任务的存档不会出现在 B 那次任务的重放里 |
| **数据**（DynamoDB、S3、加密的 key 和 token） | 共享：同一张表、同一个桶 | **我们自己**：所有用户数据放在 `USER#<sub>` 分区下（6.3 节） |
| **运行环境**（内存、全局变量、`/tmp`） | 会被下一次调用复用，**可能是另一个用户** | **我们自己**：用户相关的东西不放全局（6.5 节） |

### 6.2 用户身份：Cognito 的 sub

`sub`（subject，主体）是登录 token（JWT）里的标准字段，表示这个 token 属于哪个用户：

- **唯一**：用户注册时 Cognito 分配一个 UUID，不会和别人重复；
- **不变**：改邮箱、改用户名都不变，所以拿它当主键比邮箱可靠；
- **伪造不了**：token 由 Cognito 签名，API Gateway 授权器验证通过后才把 `claims` 交给 Lambda。

取法和 A2 一样：`event["requestContext"]["authorizer"]["claims"]["sub"]`。

**sub 只能从 `claims` 里取，绝不能从 body、路径、查询参数或模型输出里取。**

`sub` 回答的是“**谁在调用**”。但请求里通常还带着“**要操作哪个东西**”的 ID（run_id、file_id、schedule_id……），那是客户端传的，`sub` 管不到。两个问题都要回答，下面 6.3 节的表设计负责回答第二个。

### 6.3 数据归属：所有用户数据放在 `USER#<sub>` 分区下

DynamoDB 用单表设计，分区键带上用户：

| 数据 | 分区键 `pk` | 排序键 `sk` |
|---|---|---|
| 用户资料、偏好、长期记忆 | `USER#<sub>` | `PROFILE` |
| BYOK key（KMS 加密） | `USER#<sub>` | `KEY#<provider>` |
| 已连接的服务（OAuth token，KMS 加密） | `USER#<sub>` | `CONN#<service>` |
| 任务执行 run | `USER#<sub>` | `RUN#<run_id>` |
| 定时任务 | `USER#<sub>` | `SCHED#<schedule_id>` |
| 生成的文件 | `USER#<sub>` | `FILE#<file_id>` |
| WebSocket 连接 | `USER#<sub>` | `WS#<connection_id>` |

S3 也一样，对象键以 `users/<sub>/` 开头。WebSocket 断开事件只带连接 ID，需要一个从连接 ID 反查用户的索引。

**run 是什么：** 一次任务执行。用户发一句话，或者某个定时任务到点触发，都会产生一个 run。启动 Lambda 先建 run 记录，再启动 Durable 执行：

```
pk:          USER#<sub>                  这个任务属于谁
sk:          RUN#r-7f3a...               随机 UUID
trigger:     user / schedule / webhook
status:      running / waiting_approval / done / failed
callback_id: 暂停等审批时 Durable 给的 ID
pending_action_id: 正在等待审批的是哪个操作
```

**查任何东西都按“当前用户的分区 + 资源 ID”去查，查不到就是没权限：**

```python
sub = event["requestContext"]["authorizer"]["claims"]["sub"]
run_id = event["pathParameters"]["run_id"]

run = table.get_item(Key={"pk": f"USER#{sub}", "sk": f"RUN#{run_id}"}).get("Item")
if not run:
    return {"statusCode": 404}   # B 的任务在 USER#B 下面，A 无论如何都查不到
                                 # 用 404 而不是 403，不告诉对方“这个 ID 存在”
```

这样做的好处是：归属检查**内建在查询里，不会漏**。如果用“先按 ID 查、再比对 owner”的写法，每个接口都要记得比对，漏一个就是越权漏洞（IDOR）。

**反面例子：** A2 的 `delete_files` 和 `edit_tags` 只按 `file_id` 操作，没有用 `sub`。所以任何登录用户只要拿到别人文件的 URL，就能删掉或改标签。新项目不能照搬。

### 6.4 归属规则

1. **客户端或模型给的资源 ID 一律不可信**，只能在 `USER#<sub>` 下查。
2. **callback_id 永远不从客户端拿**：先在当前用户分区下查到 run，再从 run 记录里读出 callback_id。
3. **审批还要检查状态**：只有 `status = waiting_approval` 的 run 能被批准，且批准的操作 ID 要等于 `pending_action_id`，防止旧的审批请求被重放。
4. **定时任务和 webhook 没有 token，user_id 从记录里来**：用户创建定时任务时是登录状态，记录存在 `USER#<sub>` 下；到点触发时，从这条记录读出 user_id 再建 run。信任链是“当时验证过的 sub → 存进记录 → 后来读出来”，全程不经过客户端，也不经过模型。
5. **agent 的工具也一样**：user_id 来自这次 run 的记录（可信）；模型传来的 ID（比如“删除定时任务 s-456”）不可信，工具里同样按 `USER#<user_id>` 去查，查不到就拒绝。模型可能被邮件或网页里的提示注入。
6. **推送不能发错人**：WebSocket 和手机推送都按 run 所属的 user_id 找目标。

### 6.5 运行环境会被复用

Lambda 会复用热的执行环境。模块级变量和 `/tmp` 里的文件会留到下一次调用，而下一次调用很可能是**另一个用户**。

```python
_llm_client = None   # 模块级变量：会留到下一次调用

def get_client(user):
    global _llm_client
    if _llm_client is None:
        _llm_client = make_client(decrypt(user.api_key))   # ❌ 下一个用户会用上一个用户的 key
    return _llm_client
```

规则：**用户相关的东西**（key、MCP 连接、对话内容、临时文件）都在函数内部创建、用完即弃；全局只放和用户无关的东西，比如 boto3 client（A2 就是这么写的）。

如果以后需要更强的保证，Lambda 有 tenant isolation 模式，可以按租户分配执行环境。它能否和 Durable 一起用还没查证，到时再评估。

### 6.6 其他安全要求

1. **凭证不进提示词、不进检查点**：BYOK key 和 OAuth token 用 KMS 加密，只在工具层的 step 内部解密使用。
2. **所有外部内容都当作不可信输入**：网页、文件、邮件、MCP 返回结果、webhook 内容都可能含提示注入。不可撤销的操作一律需要人工审批。
3. **最小权限**：每个 Lambda 单独的 IAM 角色。调用回调 API 的权限只给审批 Lambda，客户端永远不能直接调用。
4. **审计记录**：记下每次工具调用（谁、什么时候、调了什么、结果如何），用户在 App 里能查。日志里不写 key、token 和完整对话内容。
5. **成本保护**：每个用户都有执行次数、并发数和定时任务数量的上限。LLM 费用走用户自己的 key，但基础设施费用是我们出的。

## 7. 第一批接入的服务

原则：**先接 OAuth 标准、权限审核简单的服务。** 对后端来说，所有服务都是“作为 MCP 客户端去调用”，方式一样；差别在每个服务的授权和审核成本。

| 服务 | 难度 | 说明 |
|---|---|---|
| 有官方远程 MCP 服务器的 SaaS（如 Notion、GitHub） | 低 | 直接用标准 OAuth 连接 |
| Google Drive，只用 `drive.file` 权限 | 低 | 只能访问我们 App 创建的或用户主动选择的文件；非敏感权限，正好覆盖“生成 Excel 存到 Drive” |
| Google 日历 | 中 | 敏感权限，需要 Google 应用验证，但不需要安全评估 |
| Gmail、Drive 完整读取 | 高 | 受限权限，公开上线要通过 Google 的安全评估（CASA）。**暂缓** |

## 8. 可以从 FIT3184 A2 复用的部分

| A2 里已经做过的 | 新项目里的用法 |
|---|---|
| Cognito user pool + REST API 的 `COGNITO_USER_POOLS` 授权 | 用户登录、调用 API，几乎原样照搬 |
| 用 `claims["sub"]` 当用户 ID | 所有工具调用的 user_id 来源；数据键改成 `USER#<sub>` 分区（第 6.3 节）。**注意 A2 的 `delete_files`、`edit_tags` 没有检查归属，不能照搬** |
| Python Lambda + Terraform | 继续用；runtime 从 3.12 升到 3.13+（Durable Functions 要求） |
| SQS → Lambda 事件源映射（tagging） | 第二阶段给 webhook 削峰 |
| EventBridge 规则 | 换成 EventBridge Scheduler（每个用户一条定时任务） |
| SNS（notify，发邮件） | 换成 SNS 移动推送 |
| DynamoDB、S3 预签名 URL | 存会话，提供生成文件的下载链接 |
| `chat` Lambda（接 Lex） | 换成接 LLM 的 agent 循环 |

## 9. 为什么用 Python

选 Python 没有实质损失：

- 唯一受影响的是 Lambda Web Functions（只支持 Node.js）和 Lambda 原生响应流（Node.js 原生支持，Python 要额外适配）。但我们的 agent 是**后台异步运行**的，本来就要通过 WebSocket 推送内容，用不上这两个。
- Python 生态反而更好：Anthropic、OpenAI、Gemini 的官方 SDK，MCP 官方 SDK，LiteLLM 这类多模型适配库都有 Python 版。
- 团队已经有 Python Lambda + Terraform 的经验。

手机或电脑客户端是另一回事，可能要用到别的语言或框架，见第 11 节。

**先把服务端 API 做成可以脱离客户端测试的**：用 OpenAPI 描述接口，用 pytest 和 curl 跑通“登录 → 发消息 → 收到 WebSocket 推送 → 审批 → 拿到结果”整条链路。客户端以后换什么技术都不影响服务端。

## 10. 分阶段路线

| 阶段 | 内容 | 完成标志 |
|---|---|---|
| 0 地基 | Cognito、REST API、DynamoDB（按 `USER#<sub>` 分区的单表设计）、BYOK key 加密存储；先接一个模型 | 能登录、填 key、单轮对话；用两个账号互相访问对方的数据，全部返回 404 |
| 1 agent 循环 | Durable Functions 循环、内部工具（生成 Excel）、WebSocket 推送、硬上限、成本记录；**模型适配层先定好接口** | “帮我做一个 xx 表格”能出文件 |
| 2 MCP | MCP 客户端、OAuth 连接管理、第一批服务、审批机制 | 能连 Notion/Drive 并完成一个跨服务任务 |
| 3 定时任务 | Scheduler、推送通知、“管理定时任务”内部工具 | “每天 8 点汇总”能自动执行并推送 |
| 4 多模型 | 接入 OpenAI、Gemini | 用户能切换模型，同一套评测都能通过 |
| 5 Webhook | 签名校验、订阅管理、SQS 削峰 | 外部事件能触发执行 |

**从阶段 1 起就维护 10–20 个黄金任务**（例如“生成表格”“查日程并汇总”“拒绝审批后的行为”），每次改动都跑一遍，并记录成本。

暂不做：多智能体。按[《多智能体架构全景》](multi-agent-landscape-zh.md)的建议，先用单一循环，等评测显示确实需要（上下文膨胀、真正可并行的任务）再加只读子智能体。

## 11. 待定问题

1. **客户端（已定方向）**：先做最简单的，重点是服务端 API 先跑通。客户端主要负责展示，但还有几件不是纯展示的事：
   - 登录，以及 Cognito token 的刷新；
   - 维护 WebSocket 连接，断线重连后补拉漏掉的消息；
   - 弹出审批界面，把“批准 / 拒绝”发回服务端；
   - 连接外部服务时，打开 OAuth 授权页并处理回调；
   - 注册推送：把设备 token 交给服务端，用来创建 SNS 推送端点；
   - 下载生成的文件（S3 预签名链接）。

   具体用什么技术（网页 / PWA、跨平台框架还是原生 App）等服务端 API 稳定后再定。注意：如果先做网页，手机推送要改走 Web Push，而不是 SNS 的 APNs / FCM。
2. **定价与成本**：LLM 走用户的 key，但 Lambda、DynamoDB、推送等基础设施费用谁出？免费额度怎么设？
3. **部署地区与数据隐私**：用户数据存在哪个 region，保留多久，用户如何删除？
4. **是否需要执行任意代码**：需要的话，加 MicroVMs 沙箱，复杂度会明显上升。
5. **第一批服务最终选哪几个**：建议先挑 2–3 个，把 OAuth 连接管理和审批流程打磨好。
