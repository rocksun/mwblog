<!--
title: IDrive 也要为你的编程智能体提供备份服务了
cover: https://cdn.thenewstack.io/media/2026/11/3adb3cf7-benjamin-lehman-gnyjcepvrs8-unsplash-1024x683.jpg
summary: 备份与存储服务商 IDrive 推出了全新的 AI Agents Backup 功能，旨在自动备份 Claude Code、Cursor、Codex 和 Cline 等编程智能体存储在本地的会话记录、指令文件及配置等宝贵资产，防止数据丢失。
-->

备份与存储服务商 IDrive 推出了全新的 AI Agents Backup 功能，旨在自动备份 Claude Code、Cursor、Codex 和 Cline 等编程智能体存储在本地的会话记录、指令文件及配置等宝贵资产，防止数据丢失。

> 译自：[IDrive wants to back up your coding agents, too](https://thenewstack.io/idrive-ai-agents-backup/)
> 
> 作者：Frederic Lardinois

编程智能体也需要备份，至少 IDrive 是这么认为的。

备份与存储服务商 IDrive 在周四宣布推出 [AI Agents Backup](https://www.idrive.com/ai-agents-backup)，这是其桌面应用中的一项新功能，能够自动查找这些智能体在本地为 [Claude Code、Cursor、Codex](https://thenewstack.io/claude-code-vs-cursor-vs-codex-vs-antigravity-2026/) 以及 [Cline](https://thenewstack.io/open-source-coding-agents-like-opencode-cline-and-aider-are-solving-a-huge-headache-for-developers/) 存储的数据，并将其复制到用户的 IDrive 账户中。

默认情况下，智能体往往会在开发者的机器上保留大量状态信息，包括会话记录、指令文件和 [MCP](https://thenewstack.io/model-context-protocol-a-primer-for-the-developers/) 服务器配置。问题在于，大部分这类数据都存放在开发者很少查看的隐藏文件夹中。

关键是，其中某些数据确实很有价值。毕竟，会话记录是开发者与智能体共同完成修复过程的记录，并且这些本地数据还能帮助像 Claude Code 和 Codex 这样的智能体在几天后从旧会话中恢复，继续未完成的任务。此外，还有 [AGENTS.md](https://thenewstack.io/shopify-claude-code-agentsmd/)、CLAUDE.md 文件以及诸如 MCP 配置等内容，这些都涉及一些前期设置工作，当出现问题时，很少有开发者愿意重新做一遍。

![](https://cdn.thenewstack.io/media/2026/11/48ee90b3-screenshot-2026-11-19-at-8.50.05-am-1024x546.png)

图片来源：IDrive。

正如 IDrive 首席执行官 Raghu Kulkarni 在[公告](https://www.prnewswire.com/news-releases/idrive-launches-ai-agents-backup-to-protect-claude-code-cursor-codex-and-cline-data-302943383.html)中所指出：“大多数此类数据仅存在于本地机器上，且一直被排除在备份计划之外。”他表示，这些智能体积累的历史记录和配置“是不折不扣的工作成果”。

### 会话历史很容易丢失

其中一些数据也很容易丢失。默认情况下，Claude Code 会删除超过 30 天的会话记录。用户实际上已经在 GitHub 上提交了[一长串 Issue](https://github.com/anthropics/claude-code/issues/62959)，反映历史记录毫无预兆地消失；而在 Cursor 的论坛上，也有[大量帖子](https://forum.cursor.com/t/lost-all-conversation-history-after-updating/148653)讨论用户在更新后聊天记录丢失的情况。

### IDrive 备份的内容

对于 Claude，这项新备份功能涵盖了终端和桌面应用中的 Claude Code 历史记录、设置、指令文件以及本地 MCP 服务器配置。它还会收集团队版（Team）和企业版（Enterprise）用户选择保留在自己机器上的 [Cowork 定时任务](https://thenewstack.io/claude-cowork-cloud-mobile/)。

Cursor 备份则包含聊天历史、工作区数据、快捷键绑定、扩展程序以及 Cursor Agent CLI 的会话。Codex 和 Cline 也能获得类似的待遇。

值得注意的是，IDrive 会跳过缓存和临时文件。它也不会备份源代码和代码仓库，因为该公司期望用户通过其常规的文件备份来保护这些内容。任何存放在服务提供商服务器上的聊天记录也不在备份范围内。

当用户想要恢复这些文件时，IDrive 会将它们放回原来的位置。需要注意的一点是，对于 Claude，[IDrive 的文档](https://www.idrive.com/claude-backup-faq)指出它会替换当前存在的内容。恢复操作也只能在运行相同操作系统的机器之间进行，这意味着无法将 Windows 上的设置恢复到 Mac 上。

### 开源备份替代方案

当然，这个想法并不是全新提出的。开发者已经可以使用大量的开源工具来同步和备份智能体的状态。

市面上有诸如 [bak](https://github.com/danielxxomg/bak-cli) 这类同步智能体配置的工具，以及诸如 [Agent Bak](https://agentbak.com/) 的商业服务。同时，[Agent-archive](https://github.com/wangjohn/agent-archive) 可以将会话记录传输到 S3 或 R2 存储桶中，而备份专家 Backblaze 的实验室团队也发布了[一个开源引擎](https://github.com/backblaze-labs/agent-backup-core)，用于将智能体状态备份到其 B2 存储服务中。

而 IDrive 的版本内置在消费级备份应用中，并且能够自行自动检测这四款智能体。它还提供了一套旨在迁移到新电脑的恢复流程。

该公司表示，AI Agents Backup 现已在 IDrive 桌面应用中面向所有用户推出。[Gemini CLI](https://thenewstack.io/googles-gemini-cli-agent-comes-to-github/)、[GitHub Copilot](https://thenewstack.io/github-copilot-desktop-app/) 和 [Windsurf](https://thenewstack.io/coding-agents-team-infrastructure/) 暂未列入支持名单。