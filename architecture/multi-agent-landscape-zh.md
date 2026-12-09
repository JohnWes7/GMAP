# 多智能体架构全景：Anthropic、OpenAI、Google、xAI（截至 2026 年 11 月 24 日）

范围：各家实验室面向开发者公开的文档内容。消费级产品（ChatGPT agent、Gemini Deep Research、Grok 聊天）的内部架构未公开，因此不在讨论之列。该领域变化很快，动手构建前请重新核实与版本相关的细节。

## 1. 核心结论

1. **各家的核心架构已经趋同**：一个 LLM 运行工具循环（即“智能体”），外面包一层 **harness**（运行框架，负责上下文管理、权限、预算），通过 **MCP** 连接工具，在**沙箱**中执行代码，状态保存在**上下文窗口之外**，并辅以**链路追踪和评测（evals）**。
2. **四家的主要差异在于多智能体逻辑放在哪里**：
   - Anthropic：由模型驱动的“编排者-工作者”模式（主智能体派生子智能体），近期又在推动*把子智能体合并回单一循环*。
   - OpenAI：显式的 SDK 原语（handoffs 即交接、agents-as-tools 即把智能体当工具用），编排可由代码或 LLM 驱动，沙箱与 harness 分离。
   - Google：可组合的工作流智能体（Sequential/Parallel/Loop，即顺序/并行/循环）+ A2A 协议 + 带治理能力的企业平台。
   - xAI：多智能体直接内置在模型端点中（服务端运行，4 或 16 个智能体，由 leader 汇总）。属于黑盒。
3. **对构建者而言最强的信号**：Anthropic 自己的指南指出，许多团队把智能体拆分得过细。应从单一循环起步，只有当实测的质量、上下文或并行需求足以证明其必要性时，才添加子智能体。

## 2. 对比

| | Anthropic (Claude) | OpenAI | Google (Gemini) | xAI (Grok) |
|---|---|---|---|---|
| 多智能体风格 | 编排者-工作者；子智能体上下文隔离；或单一循环 + skills | Handoffs（路由）与 agents-as-tools（管理者） | 层级结构 + 顺序/并行/循环工作流智能体；远程智能体用 A2A | 模型原生内置：leader + N 个子智能体，服务端运行 |
| 开发者接口 | Agent SDK、Managed Agents、Messages API | Agents SDK（Python/TS）、Responses API | ADK、Gemini Enterprise Agent Platform | 通过 Responses API / xAI SDK 使用 `grok-4.20-multi-agent` |
| 上下文策略 | 子智能体只返回最终摘要；会话日志存于窗口外；skills 按需加载 | 可配置记忆、skills、AGENTS.md、快照/恢复 | 会话状态（`output_key`）、Sessions + Memory Bank | 不透明（子智能体轨迹加密） |
| 执行 | 沙箱（“手”）与 harness（“脑”）解耦 | 沙箱智能体，harness 与计算资源解耦 | 托管的 Agent Runtime（最长可运行 7 天） | 仅服务端工具（网页、X 搜索、代码执行、MCP） |
| 治理 | 权限、hooks、深度/并发/预算上限、凭证保险库代理 | Guardrails（护栏）、工具审批、链路追踪 | Agent Identity、Registry、Gateway | 开放的控制项极少 |
| 互操作 | MCP（已捐赠给 Linux 基金会） | AGENTS.md（已捐赠）、MCP | A2A（已捐赠给 Linux 基金会）、MCP | MCP 远程工具 |
| 可定制性 | 高 | 高 | 高 | 低（不支持客户端工具） |

## 3. 各厂商详情

### Anthropic

- **Research 系统（参考设计）**：主智能体（Opus）负责规划，派生 3-5 个并行子智能体（Sonnet），再由 CitationAgent 为各项论断标注出处。据其报告，在内部研究评测上比单智能体 Opus 提升 90.2%；仅 token 用量就解释了约 80% 的方差；多智能体运行消耗的 token 约为普通聊天的 15 倍，因此只应用于高价值任务。
- **提示词经验**：精确委派（目标、输出格式、工具指引、边界）；按复杂度调整投入（简单任务 1 个智能体/3-10 次调用，复杂任务 10 个以上子智能体）；工具要彼此区分明确、描述清晰；让模型自己改写工具描述（任务耗时减少 40%）。
- **生产经验**：可恢复的检查点（而非从头重启）、完整链路追踪、用彩虹部署（rainbow deployment，新旧版本并存、逐步切换）保护运行中的智能体、LLM 评审量表 + 人工审核、评估结果而非具体步骤。已知局限：主智能体会同步等待整批子智能体完成。
- **Agent SDK 子智能体**：独立的智能体实例，拥有自己的上下文窗口，只有最终消息返回给父智能体；可为每个子智能体单独设置工具、模型、skills、MCP 服务器和 maxTurns；可在后台或前台运行。现已支持嵌套，但有上限（默认深度 3、并发 20、`maxBudgetUsd`）。声称“子智能体不能再派生子智能体”的旧文章已经过时。
- **Managed Agents（2026 年 4 月）**：脑（Claude + harness）/ 手（沙箱、工具、MCP）/ 会话（只追加的事件日志），三者之间通过精简接口（`execute`、`provision`、`wake`、`getEvents`、`emitEvent`）相连。凭证不进入沙箱（由保险库代理），多个“脑”可共享“手”，首 token 延迟（TTFT）p50 降低 60%，p95 降低 90%。
- **2026 年 10 月指南《何时将子智能体合并进主循环》**：过度拆分会导致系统蔓延、交接时丢失细节、延迟增加（某客户改用单一循环后速度约为原来的 2 倍）。仅在上下文膨胀、真正可并行、或工具过多导致选择困难时保留子智能体。流程用 skills 承载，硬性限制用工具实现，工具数量控制在约 30-50 个以内，先建立约 10 个黄金评测用例，每次只合并一个子智能体并进行对比。
- **《构建高效智能体》（2024 年 12 月）**：区分工作流（预定义的代码路径）与智能体（由模型主导）。模式包括：提示链、路由、并行化、编排者-工作者、评估者-优化者。优先选择能奏效的最简方案。

### OpenAI

- **原语**：Agents、Handoffs、Guardrails、Sessions、Tracing、MCP、函数工具。
- **两种模式**：*agents as tools*（管理者保有对话控制权，专家智能体处理有边界的子任务）与 *handoffs*（分诊智能体负责路由，由专家智能体接管对话）。两者可结合使用。
- **编排**：开放式任务用 LLM 驱动；需要成本/速度可预测时用代码驱动（结构化输出、链式调用、生成者-评估者循环、`asyncio.gather` 并行）。混合使用属于正常做法。
- **2026 年 4 月更新**：harness 与计算资源解耦。harness 具备可配置记忆、感知沙箱的编排、shell 和 apply-patch 工具、MCP、skills、AGENTS.md，以及通过快照/恢复实现的持久化执行。其设计以“提示注入必然存在”为前提，凭证不进入沙箱。Python 先行；子智能体和 code mode 当时列为计划中，尚未发布。
- **链路追踪**默认开启，记录模型调用、工具调用、交接和护栏；注意，默认追踪器会把数据发送到 OpenAI 平台，除非你另行配置去向。

### Google

- **ADK**：智能体层级结构（`sub_agents`）、工作流智能体（SequentialAgent、ParallelAgent、LoopAgent）、用 `AgentTool` 把智能体封装为工具、通过 `output_key` 共享会话状态。文档记载的模式有：协调者/分发者、顺序流水线、并行扇出 + 汇总者、制作者-检查者循环。
- **A2A 协议**：让智能体相互发现（通过 agent card，即智能体名片）并跨厂商协作的标准；已发布 v0.3，并捐赠给 Linux 基金会。Google 的区分是：MCP 工具是无状态的单一函数；A2A 智能体能够推理、保持状态并处理多轮协商。
- **Gemini Enterprise Agent Platform（2026 年 4 月发布）**：构建（Studio、ADK）/ 扩展（Agent Runtime、Sessions、Memory Bank）/ 治理（Agent Identity、Registry、Gateway、Model Armor）/ 优化（评估、可观测性）。运行时支持智能体最长运行 7 天。这是四家中最完整的治理方案。
- 不足：我没有找到 Google 有与 Anthropic Research 系统那篇文章相当的工程复盘，因此 Google 的模式有文档，但“经验教训”较为单薄。

### xAI

- **`grok-4.20-multi-agent`（beta）**：发送一个请求会启动多个智能体相互讨论、协作，由 leader 智能体汇总出最终答案。可通过 `agent_count` 或 `reasoning.effort` 选择 4 个智能体（快速）或 16 个（深度研究，token 和延迟更高）。
- **限制**：仅支持服务端工具（web_search、x_search、code_execution、collections_search、远程 MCP）；不支持客户端函数调用；子智能体的推理过程默认加密隐藏；所有智能体的 token 都要付费。
- **Grok 4 Heavy** 是同一思路的早期消费级版本：多个智能体并行工作并比较结果。第三方文章提到了四个角色名（Grok、Harper、Benjamin、Lucas）；我无法在 xAI 文档中核实，请视为未经证实。
- 要点：xAI 卖的是*作为模型特性的多智能体*（集成/辩论），而不是框架。适合研究类查询，不适合用来构建你自己的智能体系统。

## 4. 组件栈（生产级多智能体系统包含什么）

1. **模型层**：模型路由（主智能体/规划者用强模型，工作者用更便宜的模型）、投入程度/推理控制。
2. **智能体循环 / harness**：轮次限制、成本预算、停止条件、重试、上下文压缩、写入闸门。
3. **编排层**：主从模式、交接、工作流智能体，或代码驱动的 DAG。委派契约（目标、格式、工具、边界）。
4. **工具**：按用户意图分组、经过校验、描述清晰；数量增长后采用工具搜索/延迟加载。
5. **Skills / 流程**：按需加载的指令（渐进式披露），取代巨型提示词或每个专家智能体一份提示词的做法。
6. **记忆与状态**：短期（会话/上下文）、窗口外的持久会话日志、长期记忆（按用户、跨会话）、草稿/计划文件。
7. **执行沙箱**：用于代码、文件、shell 的隔离计算环境；用完即弃；凭证绝不放入其中。
8. **互操作协议**：MCP（智能体对工具）、A2A（智能体对智能体）、AGENTS.md（代码仓库指引）。
9. **安全与治理**：最小权限、有副作用的操作需审批、输入/输出护栏、提示注入防御、智能体身份、审计记录、紧急停止开关。
10. **可观测性**：追踪每次模型调用/工具调用/交接，成本与 token 核算，兼顾隐私的日志记录。
11. **评估**：黄金测试集、带量表的 LLM 评审、人工审核、基于结果和最终状态的检查、重复运行、回归门禁。
12. **持久性与部署**：检查点/恢复、幂等工具、彩虹/版本化部署、后台/异步执行。
13. **人在回路**：审批点、升级处理、可中断性。

## 5. 动手构建前需要考察的事项

**先判断是否真的需要多智能体**

- 从单智能体 + 工具 + skills 起步。仅在以下情况引入子智能体：上下文膨胀、可并行的独立工作、工具过多导致选择困难、指令相互冲突。
- 在 Anthropic 的 Research 系统中，多智能体消耗约 15 倍 token。请权衡任务价值与成本。
- 软件开发任务往往高度耦合（共享代码状态）。并行*写入*的子智能体有冲突风险；并行*读取/评审/调研*的子智能体更安全。

**拓扑与控制**

- 编排者-工作者、交接、工作流流水线、对等辩论：按子问题选择，而不是全局统一选一种。
- 可预测的步骤用代码驱动控制，开放式的步骤用模型驱动。
- 硬性上限：深度、并发、轮次、金额、实际耗时。

**上下文工程（真正的瓶颈）**

- 每个子智能体接收什么（在 Claude 中只有提示字符串）、继承什么；返回什么（压缩摘要还是完整轨迹）。
- 把计划和产物存入文件/记忆，这样上下文重置时不会丢失。
- 子智能体之间的通信：非必要不使用；产物按引用传递。

**可靠性**

- 错误会在长时间运行中累积放大：设置检查点、支持恢复、重试，并让工具具备幂等性。
- 非确定性：每项评测运行多次。
- 处理子智能体返回的部分结果和超时。

**安全**

- 假定每个工具结果（网页、文件、子智能体输出）都可能包含提示注入。
- 密钥不进沙箱；需要凭证的调用走代理。
- 每个子智能体使用最小权限工具集（例如评审者 = 只读）。
- 不可逆操作（部署、删除、付款、发送）需人工审批。
- 各智能体身份独立，并保留审计日志。

**评估与可观测性（最先构建）**

- 起步时准备约 10-20 个黄金任务；基于结果评分；LLM 评审量表 + 人工审核。
- 从第一天起就有完整链路追踪；统计每个任务的 token 和成本。
- 在做出决定前，用同一套评测对比多智能体方案与合并后的单一循环方案。

**互操作与厂商锁定**

- 工具接入用 MCP 是稳妥的默认选择。只有必须跨团队或跨厂商调用智能体时才考虑 A2A。
- 选框架（Claude Agent SDK、OpenAI Agents SDK、ADK、LangGraph 等）还是轻量自研 harness。Anthropic 一贯的建议是：框架有助于起步，但可能隐藏提示词，增加调试难度。

**运维**

- 把提示词/skills/工具当作代码做版本管理；发布时不能中断正在进行的运行。
- 成本控制、速率限制、配额。
- 归属：由一个小型核心团队负责系统提示词和端到端质量。

## 6. 软件开发智能体的建议起步架构（针对本项目）

1. 单一主智能体循环，配备 skills（编码规范、测试流程、PR 流程）和 MCP 工具（代码仓库、CI、问题跟踪系统）。
2. 用沙箱执行构建/测试；凭证保存在沙箱之外。
3. **先添加只读子智能体**：代码搜索/探索、代码评审（安全、风格、测试）并行运行，并将摘要返回。
4. 添加**制作者-检查者循环**（实现者 + 评审者/测试运行者），并限定迭代次数。
5. 同一时间只让一个智能体拥有写权限（或为每个智能体分配独立的 worktree）。
6. 用会话日志 + 计划文件实现可恢复；记录每个任务的链路追踪和成本；建立黄金任务集（修 bug、新功能、重构、评审）。
7. 合并/部署设置人工审批关卡。
8. 完成以上各项之后，再以此为基线评估更复杂的拓扑。

## 7. 证据方面的注意事项

- Anthropic 的 90.2% 来自其内部研究评测，并非独立结果。
- 部分第三方博客与官方文档冲突（例如子智能体嵌套问题），本文以官方文档为准。
- xAI 文档页面以外的 Grok 细节（智能体名称、定价、延迟）来自第三方文章，未经核实。
- 根据 2026 年 4 月的公告，OpenAI 的子智能体支持当时处于“计划中”；请查阅当前 SDK 文档。

## 来源

- Anthropic，我们如何构建多智能体研究系统：<https://www.anthropic.com/engineering/multi-agent-research-system>
- Anthropic，扩展 Managed Agents：<https://www.anthropic.com/engineering/managed-agents>
- Anthropic，构建高效智能体：<https://www.anthropic.com/research/building-effective-agents>
- Claude，何时将子智能体合并进主智能体循环（2026 年 10 月 22 日）：<https://claude.com/fr/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop>
- Claude Agent SDK 子智能体文档：<https://code.claude.com/docs/en/agent-sdk/subagents.md>
- OpenAI，Agents SDK 的下一步演进：<https://openai.com/index/the-next-evolution-of-the-agents-sdk/>
- OpenAI Agents SDK 多智能体文档：<https://openai.github.io/openai-agents-python/multi_agent/>
- Google，ADK 多智能体模式开发者指南：<https://developers.googleblog.com/developers-guide-to-multi-agent-patterns-in-adk/>
- ADK 多智能体文档：<https://adk.dev/agents/multi-agents>
- Google Cloud，Gemini Enterprise Agent Platform 介绍：<https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform>
- Google Cloud，Gemini Enterprise Agent Platform 新功能（2026 年 7 月 29 日）：<https://cloud.google.com/blog/products/ai-machine-learning/whats-new-in-gemini-enterprise-agent-platform>
- A2A v0.3 公告：<https://cloud.google.com/blog/products/ai-machine-learning/agent2agent-protocol-is-getting-an-upgrade>
- Codelab，使用 ADK 在 Agent Runtime 上运行 A2A：<https://codelabs.developers.google.com/adk-a2a-agent-runtime>
- xAI 文档，多智能体：<https://docs.x.ai/developers/model-capabilities/text/multi-agent>
- xAI，Grok 4.1 Fast 与 Agent Tools API：<https://x.ai/news/grok-4-1-fast>
- Linux 基金会，Agentic AI Foundation：<https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation>
- 第三方（未经核实的 Grok 细节）：<https://dev.to/jangwook_kim_e31e7291ad98/grok-4-multi-agent-architecture-dev-guide-2026-2poc>
