<!--
title: 动态组件，模拟呈现
cover: https://cdn.thenewstack.io/media/2026/12/92012183-hj-project-nju4ruxx_rm-unsplash-1024x640.jpg
summary: Anthropic推出了Claude 3D Builds新功能，允许用户直接在Claude中处理CAD模型、模拟机械装配并进行应力测试，标志着AI开始涉足实体工程设计领域。
-->

Anthropic推出了Claude 3D Builds新功能，允许用户直接在Claude中处理CAD模型、模拟机械装配并进行应力测试，标志着AI开始涉足实体工程设计领域。

> 译自：[Moving parts, simulated](https://thenewstack.io/claude-3d-builds-cad/)
> 
> 作者：Amanda Caswell

**Anthropic 于周一推出了 Claude 3D Builds**，这是一种新型的 artifact，允许用户直接在 Claude 中处理 CAD 模型，并在制造前模拟机械装配的工作方式。

在 Anthropic 在发布前与 *The New Stack* 分享的其中一个演示中，Opus 5.6 为 LED 显示屏设计了一个壁挂式外壳。用户可以拉开外壳，查看各个组件是如何组合在一起的，并运行应力测试以识别潜在的故障点。

> “这是 Claude 如何帮助您进行实体工程设计的一个早期预览。”

该公司在公告中写道：“这是 Claude 如何帮助您进行实体工程设计的一个早期预览，”并将此功能归功于 Claude Opus 5.6 和 Sonnet 5.6 中视觉推理和空间感知能力的提升，这两款模型也于周一发布。

## 动态组件，模拟呈现

在其他 CAD 程序中进行设计的用户可以将文件上传到 Claude，并通过直接在模型上发表评论来请求更改。Anthropic 还支持版本历史记录，以便用户在需要时恢复到更早的设计。

> 模拟允许用户与运动部件进行交互。

模拟允许用户与运动部件进行交互。例如，Anthropic 演示了一个机械玩具，当它被推过表面时，其内部齿轮会带动腿部和翅膀移动。

## 从设计到下载

一旦用户完成在 Claude 中的工作，他们就可以下载文件，以便在现有的 CAD 或 3D 打印软件中使用。Claude 还提供组装说明，并可以为不需要 3D 打印机的项目生成可打印的模板。

## 经过真实工程的测试

在周一发布之前，Anthropic 的客户已经在评估 Claude 在[现实世界工程约束](https://thenewstack.io/anthropic-arm-hardware-standard/)下工作的能力。

例如，Cosmon 要求 Opus 5.6 设计一个支架，在满足强度要求的同时尽量减轻重量，并适合常见的制造工艺。据 Cosmon 首席技术官 [Noah Weber](https://www.linkedin.com/in/noahweber123/) 称，该模型在一小时后交出了一个重 484 克的组件，并通过了公司的制造和强度检查。

> “工程师会非常高兴，因为有可验证的证据证明为什么这个设计能够在现实世界中存活下来。”

Weber 在与 The New Stack 共享的一份声明中说：“工程师会非常高兴，因为有可验证的证据证明为什么这个设计能够在现实世界中存活下来。”

SketchPro 的团队在其建筑师进行的盲测比较中也发现 CAD 生成能力有所提升。当被任务审查施工图纸中的错误时，Opus 5.6 识别出了 36% 的已知问题，而 Opus 5.5 的这一比例为 19%。

值得注意的是，这些公司评估的是 Opus 5.6 本身，而不是新的 3D Builds artifact。

## 可用性与技术限制

该公司提醒用户，仍应对任何承重或影响安全的组件进行物理测试。

Anthropic 尚未透露驱动 3D Builds 的物理引擎是什么，也没有透露它是如何验证其应力测试的准确性的。该公司提醒用户，仍应对任何承重或影响安全的组件进行物理测试。

适用于 Claude 的相同使用策略限制也延伸到了 3D Builds，这意味着该模型旨在拒绝生成武器或受版权保护的角色的请求。

目前，3D Builds 正在向 Claude Pro、Max 和 Ultra 订阅者开放测试版，暂无公布 API 访问计划。用户无需单独订阅，但 Anthropic 指出，生成设计比典型对话消耗更多的现有使用额度。