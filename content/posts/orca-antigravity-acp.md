---
title: "我在 Orca 里用 Antigravity，顺便聊聊多 Agent 协作"
slug: orca-antigravity-acp
date: "2026-12-11T00:00:00+08:00"
summary: "从本机 Orca 的 Antigravity 会话出发，梳理 Google 更新后的 ACP、个人 OAuth 和跨 Agent 调用规则，再对比 Orca、T3 Code 与 Herdr 的协作方式。"
category: ai
tags: [Orca, Antigravity, ACP, T3 Code, Herdr]
isTop: false
draft: false
---

我在本机用 Orca 的 Antigravity 聊天入口，自己发指令、看结果。这里有两层：Orca 提供聊天界面，通过 ACP（Agent Client Protocol）和本机的 `agy acp` 通信，Google 的 Antigravity CLI 负责运行 Agent 和登录。**按 Google 现行条款，通过受支持的 ACP 接口运行原版 Antigravity 属于允许的用法，个人 Google 账号也可以走官方登录流程。** 这条许可适用于满足条件的接入方式，把它写成 Orca 获得了「零风险」保证会超出条款的表述。 [Google Antigravity 附加条款第 6 条](https://antigravity.google/terms/) · [Google ACP 文档](https://antigravity.google/docs/ide/extensions/acp/) · [Orca 项目的接入说明](https://github.com/stablyai/orca/issues/55624)

## 三条链接分别说了什么

- **火炬树，11 月 28 日。** 文章对照了当时的条款和客户端实现，提醒 Orca 用户关注客户端标识、多账号凭证管理和后台用量探测，也区分了 T3 Code 的 ACP 接入与 Herdr 的终端用法。它对个人账号跨 Agent 调用的判断早于 12 月 1 日的条款澄清。 [火炬树原文](https://torchtree.com/post/antigravity-third-party-agent-ide-terms/) · [12 月 1 日更新说明](https://x.com/_mohansolo/status/2127598572006744189)
- **泊舟的 X 回复，12 月 2 日。** 他在条款更新后的讨论里追问，在 Orca 或 T3 Code 中用 `agy` 到底会不会被封。推文提出的是一个具体产品问题。 [泊舟的回复](https://x.com/bozhou_ai/status/2127943151080091760)
- **Linux DO，11 月 25 日。** 主帖引用了 Orca 项目方的公告截图，介绍 Antigravity 可以在 Orca 的聊天界面或终端界面使用。第 19 楼谈的是体验，楼主觉得 Orca 的项目管理入口比 T3 Code 更清晰。 [Linux DO 主帖](https://linux.do/t/topic/3241260/1) · [第 19 楼](https://linux.do/t/topic/3241260/19)

## 个人 OAuth、自动委派和反代凭证

**个人账号可以在原版 `agy` 里登录。** Google 的 ACP 文档列出了 `oauth-personal`，登录时由官方程序打开浏览器。第 6 条禁止的是第三方软件在官方运行时之外直接使用 Antigravity 的凭证或订阅权益，例如取出 OAuth 令牌交给代理服务请求模型。 [Google ACP 认证文档](https://antigravity.google/docs/ide/extensions/acp/#authentication) · [Google Antigravity 附加条款](https://antigravity.google/terms/)

**另一个 Agent 也可以委派完整任务。** 新版 FAQ 明确允许通过受支持的接口调用原版 Antigravity，例如把一个代码审查任务委派给 `agy -p`。把 Antigravity 包装成外部 Agent 循环的底层模型代理、改动或绕过官方运行时，以及多人共享、汇集或转售个人订阅权益，仍属于条款禁止范围。按第 6 条，这类违规可能导致 Antigravity 使用权限被暂停，可申诉恢复，处理范围限于 Antigravity 服务。 [Google Antigravity FAQ](https://antigravity.google/docs/faq/) · [Google Antigravity 附加条款](https://antigravity.google/terms/)

## Orca、T3 Code 和 Herdr 怎么协作

我更关心一次任务怎么分工，比如想让一个 Agent 改功能、另一个写测试，最后找一个独立审查。三套工具都能放进这个流程，但它们组织工作的方式不同。下面的对比依据项目文档和公开源码。

| 工具 | 怎么组织并行工作 | 适合的用法 |
| --- | --- | --- |
| Orca | 从仓库和 Git worktree 出发。每个任务可在独立工作目录开聊天或终端，也能把已有会话的摘要交给另一个 Agent。实验性的编排 CLI 提供任务依赖、受监督的执行会话和决策节点。 | 同一仓库分头改功能、写测试和审查，需要从一个界面跟踪进度和看差异。 [并行会话](https://orca.dev/docs/first-session) · [交接](https://orca.dev/docs/agents/codex) · [编排](https://orca.dev/docs/cli/orchestration) |
| T3 Code | 从聊天线程出发。可以把同一提示发给多个模型，为每个模型开独立线程和 worktree。`delegate_task` 支持把子任务委派给其他提供商的 Agent，也能要求独立 worktree。 | 比较不同模型给出的实现，或从主对话里委派一次独立审查。 [线程文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/thread-sidebar.md) · [委派实现](https://github.com/pingdotgg/t3code/blob/main/packages/provider-core/src/server/orchestrationInstructions.ts) |
| Herdr | 从终端窗格出发。可以在窗格里保留原生 CLI，查看 Agent 忙碌或等待的状态，用命令派发提示和等待结果，也能给任务建独立 worktree。 | 习惯在原生终端看日志和处理交互，希望用脚本决定何时派发任务。 [Agent 自动化](https://herdr.dev/tui/docs/agent-automation/) · [CLI 参考](https://herdr.dev/tui/docs/cli-reference/) |

对我的本机用法，Orca 已经能把仓库、工作目录和 Antigravity 会话放在同一个窗口里。如果以后把手动会话改成自动派发，我会先看它实际启动了什么进程、凭证由谁使用，以及收到的是完整任务还是外部 Agent 的逐次模型请求。这三点比界面上写着「支持 Antigravity」更能说明接入走的是哪条路径。
