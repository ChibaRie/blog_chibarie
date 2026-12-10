---
title: "我在 Orca 里用 Antigravity，顺便聊聊多 Agent 协作"
slug: orca-antigravity-acp
date: "2026-12-11T00:00:00+08:00"
updated: "2026-12-11T00:12:00+08:00"
summary: "从本机 Orca 的 Antigravity 会话出发，拆开 ACP、OAuth 和任务委派，再用同一个博客需求对比 Orca、T3 Code 与 Herdr 怎么分工、交接和验收。"
category: ai
tags: [Orca, Antigravity, ACP, T3 Code, Herdr]
isTop: false
draft: false
---

我在本机用 Orca 的 Antigravity 聊天入口，自己发指令、看结果。对我的用法，最直接的问题是个人 Google 账号能不能继续这么用。**按 Google 现行条款，第三方界面可以通过受支持的 ACP 接口运行原版 Antigravity，个人账号也可以走官方登录流程。** 条款给出了允许的接法，「Orca 获得零风险保证」会把这个结论说得过头。 [Google Antigravity 附加条款第 6 条](https://antigravity.google/terms/) · [Google ACP 文档](https://antigravity.google/docs/ide/extensions/acp/)

## 从 11 月的社区争议到 12 月的条款澄清

- **11 月 25 日，Linux DO。** 主帖引用了 Orca 项目方的公告截图，介绍 Antigravity 可以在 Orca 的聊天界面或终端里使用。第 18 楼在问 T3 Code 新建会话时怎么选项目、模型和分支，第 19 楼是楼主的体验回复，他觉得 Orca 的项目管理更容易找到。这段讨论里的「官方」指 Orca 项目方。 [Linux DO 主帖](https://linux.do/t/topic/3241260/1) · [第 18 楼](https://linux.do/t/topic/3241260/18) · [第 19 楼](https://linux.do/t/topic/3241260/19)
- **11 月 28 日，火炬树。** 文章查的是三个客户端到底做了什么。它在当时的 Orca 实现里关注到客户端标识、账号切换和后台用量探测，在 T3 Code 里关注 ACP 接入和跨 Agent 委派，在 Herdr 里区分手动打开 `agy` 和用脚本派发。它对源码的提问仍然值得看。至于个人账号能不能被另一个 Agent 调用，要回到后来更新的条款核对。 [火炬树原文](https://torchtree.com/post/antigravity-third-party-agent-ide-terms/)
- **12 月 1 日，Google 澄清条款。** 更新说明点名了两个变化。原版 Antigravity 可以经受支持的接口被其他 Agent 调用，违反这条附加条款时，处理范围是 Antigravity 的使用权限，并有申诉渠道。 [Varun Mohan 的更新说明](https://x.com/_mohansolo/status/2127598572006744189) · [现行条款](https://antigravity.google/terms/)
- **12 月 2 日，泊舟在 X 追问。** 他把规则拉回一个具体问题，在 Orca 或 T3 Code 中用 `agy` 到底会不会被封。应用名称只能告诉我们界面长什么样。要回答接入是否符合条款，还要看用的是哪个程序、什么接口，以及谁在使用登录凭证。 [泊舟的回复](https://x.com/bozhou_ai/status/2127943151080091760)

## 本机点开 Orca 的 Antigravity 聊天时发生了什么

Orca 是我打开的应用，ACP（Agent Client Protocol）是客户端和编码 Agent 通信的协议，`agy acp` 则是 Google 在 Antigravity CLI 里提供的入口。按 Google 的文档，客户端启动这个子进程，经标准输入和输出交换 JSON-RPC 消息。Orca 可以把消息、工具调用、文件差异和权限确认做成聊天界面。任务执行仍由 `agy` 负责，包括让模型决定下一步、运行工具和返回结果。 [Google ACP 文档](https://antigravity.google/docs/ide/extensions/acp/) · [Orca 的 Antigravity 接入说明](https://github.com/stablyai/orca/issues/55624)

实际排查时，我会先弄清楚 Agent 跑在哪台机器。Windows 原生工作区和 WSL 工作区各自在自己的环境里查找 `agy`。只装 Antigravity 桌面客户端也不会自动装好 CLI。在 Orca 里找不到 Agent 时，可以先在对应环境检查 `agy --version`，再到 **Settings → Agents** 刷新检测。能查到版本只说明 CLI 可以启动，成功对话还需要在那个环境完成登录。 [Orca 的 Antigravity CLI 配置文档](https://orca.dev/docs/agents/antigravity)

还要看聊天以外的功能。Orca 项目方说明，用量显示可以在后台调用官方 `agy`，可选的多账号管理则会保存凭证副本，并切换该机器上的共享登录。GitHub 上还有用户针对 Orca v1.4.288 提出兼容性探测和临时凭证目录的问题。那条评论记录的是特定版本上的观察和待答问题，不能直接推成每个版本的行为或 Google 的违规判定。**如果只在意本机单账号聊天，单独看聊天入口、用量显示和账号管理这三处就够具体了。** [Orca 项目说明与版本讨论](https://github.com/stablyai/orca/issues/55624) · [Orca 账号管理文档](https://orca.dev/docs/agents/antigravity-accounts)

## 个人 OAuth、自动委派和反代凭证

| 场景 | 按现行条款怎么理解 |
| --- | --- |
| 自己在 Orca 聊天里发指令，由客户端连接原版 `agy acp` | Google 明确允许第三方界面通过受支持的 ACP 接口使用原版 Antigravity。`oauth-personal` 是文档列出的认证方式，浏览器登录由官方流程发起。 |
| 让另一个 Agent 把代码审查交给原版 `agy`，等它返回审查结果 | Google 的 FAQ 明确允许其他 Agent 通过受支持的接口调用原版 `agy`，也允许用 `agy -p` 非交互运行。审查任务仍由 Antigravity 自己执行。 |
| 把个人 OAuth 令牌交给第三方代理，直接拿它请求模型 | 条款禁止在官方运行时之外直接使用 Antigravity 的凭证或订阅权益。 |
| 外部 Agent 自己决定调用哪些工具，只把 Antigravity 当底层模型接口 | 条款禁止把 Antigravity 运行时改作外部 Agent 循环或推理后端的底层模型代理。改动或绕过官方运行时，以及多人共享、汇集或转售个人权益，也在禁止范围。 |

举个具体的区别。「请检查这个 worktree 的差异，找出缺少的边界测试」可以作为一项审查任务交给 Antigravity，它自己读代码、决定查哪些文件、交付审查结果。另一种设计是外部程序自己维护对话、选工具、拼好每一轮模型输入，然后拿 Antigravity 当通用推理接口。两者在界面里都可能叫「调用 Gemini」，Google 的条款看的是下面实际跑了哪一层。违反这一条可能暂停 Antigravity 使用权限，Google 说明可申诉恢复，处理范围限于 Antigravity 服务。 [Google Antigravity FAQ](https://antigravity.google/docs/faq/) · [Google Antigravity 附加条款](https://antigravity.google/terms/)

如果需要的本来就是模型 API，Google 另有 Gemini API。Google AI Ultra 也有面向参与应用的独立 Gemini 接入方式。后者同样可能显示「使用 Google 登录」，具体能用哪些应用、模型和额度得按对应文档看。 [Google AI Ultra 在其他应用中的接入说明](https://aistudio.google.com/docs/google-ai-plan-in-other-apps) · [Gemini API 认证文档](https://ai.google.dev/gemini-api/docs/api-key)

## Orca、T3 Code 和 Herdr 怎么协作

多开几个 Agent 会话，适合做相互独立的事情。真要协作，还得处理三个实际问题：它们在哪份代码上工作，前一个 Agent 的成果怎么交给下一个，以及谁验证合起来的结果。三套工具面对的是同一组问题，操作入口各有侧重。下面的对比依据项目文档和公开源码。

| 工具 | 怎么组织并行工作 | 适合的用法 |
| --- | --- | --- |
| Orca | 从仓库和 Git worktree 出发。每个任务可在独立工作目录开聊天或终端，也能把已有会话的摘要交给另一个 Agent。实验性的编排 CLI 提供任务依赖、受监督的执行会话和决策节点。 | 同一仓库分头改功能、写测试和审查，需要从一个界面跟踪进度和看差异。 [并行会话](https://orca.dev/docs/first-session) · [交接](https://orca.dev/docs/agents/codex) · [编排](https://orca.dev/docs/cli/orchestration) |
| T3 Code | 从聊天线程出发。可以把同一提示发给多个模型，为每个模型开独立线程和 worktree。`delegate_task` 支持把子任务委派给其他提供商的 Agent，也能要求独立 worktree。 | 比较不同模型给出的实现，或从主对话里委派一次独立审查。 [线程文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/thread-sidebar.md) · [委派实现](https://github.com/pingdotgg/t3code/blob/main/packages/provider-core/src/server/orchestrationInstructions.ts) |
| Herdr | 从终端窗格出发。可以在窗格里保留原生 CLI，查看 Agent 忙碌或等待的状态，用命令派发提示和等待结果，也能给任务建独立 worktree。 | 习惯在原生终端看日志和处理交互，希望用脚本决定何时派发任务。 [Agent 自动化](https://herdr.dev/tui/docs/agent-automation/) · [CLI 参考](https://herdr.dev/tui/docs/cli-reference/) |

### Orca 把工作目录放在前面

Orca 适合从「这个仓库现在有哪几个活」开始。每项工作可以落到独立的 Git worktree，也就是同一仓库的另一份检出目录。打开某个目录就能接着看聊天、跑测试、查差异。同一项工作需要换 Agent 时，Orca 的交接功能可以给新会话带上从原会话提取的上下文。对换 Agent 之后还要在原分支继续干活的场景，这比手动从长对话里捞信息方便。 [Orca 并行会话文档](https://orca.dev/docs/first-session) · [Orca 会话交接文档](https://orca.dev/docs/agents/codex)

如果需要表达「测试结束以后才能派审查」，Orca 还有实验性的编排功能，文档描述了任务依赖、执行会话和协调者收件箱。查询时文档标注编排面板和开关暂不可用。单机用几个 worktree 手动推进，和启用实验性的自动编排，是两条独立的工作路径。 [Orca 编排文档](https://orca.dev/docs/cli/orchestration)

### T3 Code 让主对话留在手里

T3 Code 的入口是线程。两个模型做同一道题时，可以从模型选择器同时发出相同提示，为它们分别创建线程和 worktree，再对照各自的改动。要协作时，主线程也可以通过 `delegate_task` 委派一项子任务，指定另一个提供商或独立工作目录。「并排跑两份实现」适合比较方案，「主线程在写、另一个线程独立审查」更适合收尾，两种情况需要的结果不同。 [T3 Code 线程文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/thread-sidebar.md) · [T3 Code 委派实现](https://github.com/pingdotgg/t3code/blob/main/packages/provider-core/src/server/orchestrationInstructions.ts)

对 Antigravity，T3 Code 也单独提供认证设置和 ACP 适配。换模型或换提供商时，线程里的聊天记录、新运行时实际拿到的交接信息、工作目录里的文件，是三样不同的东西。交接后，我更愿意让新 Agent 从当前 diff 和测试输出还原状态，再用聊天摘要补上约束。 [T3 Code 的 Antigravity 文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-antigravity.md) · [提供商适配说明](https://github.com/pingdotgg/t3code/blob/main/docs/internals/providers.md)

### Herdr 让各个 Agent 留在原生终端

Herdr 的基本单位是终端窗格。一个窗格跑代码 Agent，一个放开发服务器，一个跑测试。对于能识别的 Agent，Herdr 会显示忙碌、空闲或被阻塞等状态，也可以让脚本发送提示和等待。普通 CLI 也能在窗格里照常跑。比如我手动在一个窗格里启动 `agy`，看到的是它本身的终端界面。 [Herdr 的 Agent 文档](https://herdr.dev/tui/docs/agents/) · [自动化文档](https://herdr.dev/tui/docs/agent-automation/)

Herdr 的好处是每个进程的日志和交互都在原地，遇到权限确认也能切回去处理。代价是任务顺序和验收规则要在脚本里写清楚，或者由人来盯。终端空闲只能说明可以继续操作，脚本还得检查测试退出状态、预期文件或明确的审查输出，才能知道这一项是否完成。 [Herdr CLI 参考](https://herdr.dev/tui/docs/cli-reference/)

## 拿同一个博客需求试着分工

假设我要做一个改动，让发布前的构建能指出两个 Markdown 文件用了同一个文章 slug，并输出两个文件路径。这个需求适合拆成实现、验证和审查，因为三项工作的产物比较清楚。以下是我会怎么安排的例子。

1. **实现。** Agent 从同一份基线提交开 worktree，找到现有的内容生成流程，只修改 slug 检查。交接时给出提交号、改动文件和失败输出。
2. **验证。** 另一个 Agent 在自己的目录准备两组样例。重复 slug 应触发失败并给出两个路径，正常 slug 应照常构建。把验证用例带到实现分支后再跑一次。
3. **审查。** 第三个 Agent 读整合后的 diff 和实际测试输出，看检查是否挂在正常构建入口上，是否改变了正常文章的生成顺序。最后由我确认差异和构建结果，再决定是否发布。

放在 **Orca**，我会直接从仓库侧栏开实现和验证两个 worktree，用第三个会话审查整合后的分支。放在 **T3 Code**，我会把实现留在主线程，委派一个验证线程，只在实现可审查后派第三项任务。放在 **Herdr**，我会保留实现、测试和日志各自的窗格，等构建返回后再给审查 Agent 发消息。最容易省掉的一步反而是交接提交号。几个 Agent 同时说在看「最新代码」，它们的目录里可能还是不同的提交。

对我现在的本机用法，Orca 已经把仓库、工作目录和 Antigravity 会话放进同一个窗口。下一次真要加自动委派，我会先确认启动的是哪个程序、谁在用凭证，以及被调用方拿到的是一项任务还是逐次模型请求。至于多个 Agent 能不能把活做完，我会看它们交回来的提交、测试和审查意见。
