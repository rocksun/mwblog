<!--
title: Ghostty 创始人打造全新终端：让 AI 编程智能体在断开连接后持续运行
cover: https://cdn.thenewstack.io/media/2018/03/8fa2e419-laptop.jpg
summary: Ghostty 创始人 Mitchell Hashimoto 推出了全新的免费终端 Rex。该工具支持远程连接与多路复用，允许开发者在断开连接或切换设备时，让 AI 智能体继续在后台运行，并为智能体提供了程序化访问终端的能力。
-->

Ghostty 创始人 Mitchell Hashimoto 推出了全新的免费终端 Rex。该工具支持远程连接与多路复用，允许开发者在断开连接或切换设备时，让 AI 智能体继续在后台运行，并为智能体提供了程序化访问终端的能力。

> 译自：[Ghostty’s creator built a terminal that keeps AI coding agents running after you disconnect](https://thenewstack.io/rex-terminal-coding-agents/)
> 
> 作者：Amanda Caswell

**Superlogical 的创始人包括 HashiCorp 共同创始人兼 Ghostty 创造者 [Mitchell Hashimoto](https://www.linkedin.com/in/mitchellh/)，** 该公司在经历了两个月的公开测试和近 14 万早期访问注册后，于周四[向公众开放了 Rex](https://www.superlogical.com/updates/rex-available-to-everyone)。

这款免费、可自托管的终端将围绕 libghostty 构建的原生前端与多路复用器后端结合在一起，使开发者能够从远程机器断开连接或在不同设备（包括 iPhone）之间切换，而不会中断处于活跃状态的编程智能体。

Rex 为编程智能体提供了对终端会话的程序化访问权限，使它们能够在单独的窗格中执行命令并使用结果，而不会中断其主要工作流程。

> Superlogical 表示，已有数万人每天都在使用 Rex。

Superlogical 表示，已有数万人每天都在使用 Rex。《The New Stack》已就此联系 Rex 团队以获取置评，但在截稿前未收到回复。

## 智能体接管终端

Rex 将这些功能带入了带有 CLI 和服务器 API 的原生终端应用程序中。兼容 Claude Code、Codex、OpenCode 和 Pi 的[智能体技能](https://www.superlogical.com/rex/docs/automate/agent-skill)为智能体提供了使用 Rex 命令的指令。

Superlogical 演示了智能体如何在单独的窗格中运行测试套件并从输出中检索失败信息。

```
rex run --label tests --split=below -- make testrex wait tests; echo $?rex capture -b tests | grep -- '--- FAIL'
```

开发者还可以使用 Lua 脚本来响应进程退出或程序状态的变化，而无需重复轮询会话。

主智能体可以使用这些功能在[单个编程工具包](https://thenewstack.io/google-antigravity-orchestration-terms/)之外协调其他智能体，尽管开发者仍然需要自己实现编排逻辑。

## 当智能体需要你时

运行[半打编程智能体](https://thenewstack.io/claude-code-agent-view/)的开发者可能没有理由检查其中五个，但需要立即响应第六个。

Rex 通过其活动模式（Activity Mode）和一个名为[程序状态协议（Program Status Protocol）](https://www.superlogical.com/rex/docs/build/program-status)的开放规范来解决这个问题，该规范允许程序使用 OSC 7501 转义序列将其当前状态传达给终端。

开源终端运行时 [Herdr Core](https://github.com/herdrdev/herdr-core) 已经实现了 OSC 7501，为开发者提供了一个独立于编程工具包监控程序状态的通用协议。

## 在服务器重启中存活

Rex 将终端界面与执行程序和维护会话历史记录的服务器分离开来。

> 关闭客户端应用程序不会终止在服务器上运行的进程。

关闭客户端应用程序不会终止在服务器上运行的进程。开发者可以从另一台设备重新连接并访问相同的运行会话。

然而，从服务器重启中恢复则更为复杂。Superlogical 的[程序恢复协议（Program Resume Protocol）](https://www.superlogical.com/rex/docs/build/program-resume)允许应用程序在重启后报告重建会话所需的命令，前提是符合可配置的信任规则。

Rex 安装了一个钩子，以便在服务器重启后恢复 Claude Code 会话，但无法保留手动导出的环境变量。

[无人值守工作流](https://thenewstack.io/claude-code-can-now-do-your-job-overnight/)的自动恢复取决于智能体与 Rex 的集成。Codex 和 OpenCode 尚不支持报告自动恢复所需的信息。如果没有匹配的检测规则，Rex 将仅恢复 Shell 及其工作目录。

## 安全权衡

在权限受控严格的环境中，赋予智能体访问其他终端会话的权限会引发安全隐患。

> Superlogical 表示，Rex 不会收集使用分析数据或终端内容，不需要账号，并且可以完全在开发者控制的基础设施上运行。

Superlogical 表示，Rex 不会收集使用分析数据或终端内容，不需要账号，并且可以完全在开发者控制的基础设施上运行。不过，应用程序本身并非开源。

根据该公司[远程访问文档](https://www.superlogical.com/rex/docs/linux/remote-access)的说明，Rex 目前依靠连接机制来建立调用者的身份。未来计划引入更全面的认证和授权系统。

该公司建议将 SSH 用于远程连接，这允许开发者使用其现有的凭据，而无需暴露额外的网络监听器。

Rex 还提供了可配置的信任规则，用于确定哪些程序可以自动运行、它们可以在哪些目录中运行，以及可以保留哪些命令行参数。

根据[会话恢复文档](https://www.superlogical.com/rex/docs/features/session-restore)，在支持的基于 Unix 的系统上，恢复命令及其保留的参数以纯文本形式存储，并受到严格的文件访问权限保护。Superlogical 计划在密钥存储可用的地方引入加密功能。

## 超越终端

Hashimoto [在 Hacker News 上写道](https://news.ycombinator.com/item?id=50749139&utm_)：“Rex 服务器没有终端的概念”，这表明该架构可以适应命令行工具之外的应用场景。

他写道：“我猜测在不到 12 个月的时间里，我们将看到完全没有终端画面的 Rex 截图。”

Hashimoto 认为企业访问管理和按需远程计算资源是潜在的商业机会，尽管 Superlogical 尚未正式公布其商业模式。

原生客户端适用于 Apple 设备，Windows 客户端预计于 2027 年初推出，Linux 客户端也已在计划中。Rex 目前已经支持 Linux、Windows 和 FreeBSD 上的服务器。