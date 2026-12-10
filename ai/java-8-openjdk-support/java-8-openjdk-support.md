<!--
title: 两种不同的工作
cover: https://cdn.thenewstack.io/media/2026/12/2dae87e3-aakash-dhage-f9cx8yv3-gq-unsplash-1024x563.jpg
summary: 随着OpenJDK 8全面支持结束及漏洞频发，Java 8团队面临升级或更换JDK发行版的抉择。更换JDK虽然工作量较小，但需严格评估生产环境兼容性、生命周期和商业支持，以在保障安全的同时按照自身节奏推进现代化演进。
-->

随着OpenJDK 8全面支持结束及漏洞频发，Java 8团队面临升级或更换JDK发行版的抉择。更换JDK虽然工作量较小，但需严格评估生产环境兼容性、生命周期和商业支持，以在保障安全的同时按照自身节奏推进现代化演进。

> 译自：[Two different jobs](https://thenewstack.io/java-8-openjdk-support/)
> 
> 作者：Matthew Weier O’Phinney

**当11月17日披露的OpenJDK漏洞Java4Shell的消息**传出时，它让Java团队手忙脚乱地检查他们的运行时。无论它是否触及你的环境，这都在提醒你，你的JDK是[一个安全依赖项](https://thenewstack.io/azul-java-security-jvm-mythos/)。随着新漏洞的出现——并且随着[AI加速CVE发现](https://www.openlogic.com/resources/events/webinars/ai-vulnerability-explosion-how-prioritize-patch-and-protect-your-oss)，你可以确信它们会不断涌现——我们需要评估和部署补丁，并且运行时需要持续的维护。

随着Red Hat对[OpenJDK 8](https://www.openlogic.com/blog/preparing-for-jdk-8-jdk-11-end-of-life)的完整支持已于11月30日结束，这一点对使用Java 8的团队尤为相关。团队有几种选择：为其当前发行版购买扩展支持、切换到另一个受维护的OpenJDK 8构建版本，或者在准备好时升级Java。当你探索这些途径时，提出这样一个问题是合情合理的：**更换JDK是否比[Java迁移](https://www.openlogic.com/solutions/java/openjdk-migration)更容易？**在许多情况下，答案是肯定的——尽管你仍然需要事先考虑一些重要事项。

## 两种不同的工作

将应用程序从Java 8迁移到Java 17或21可能会在各个层面暴露出兼容性问题：语言特性、JVM、库和框架。将Java 8工作负载从一个兼容的OpenJDK 8构建版本移动到另一个构建版本则是一个较小的改变。Java版本保持不变。改变的是谁来构建、测试和支持运行时。

> “将Java 8工作负载从一个兼容的OpenJDK 8构建版本移动到另一个构建版本则是一个较小的改变。Java版本保持不变。改变的是谁来构建、测试 and 支持运行时。”

需要明确的是，这条路径并非完全没有风险。团队仍然需要确认启动和应用程序行为保持不变、库的表现一致，并且垃圾收集设置和JVM标志仍然按预期工作。TLS、密码学和证书处理值得格外关注，因为更改信任存储或提供商默认设置可能会破坏在测试中看起来没问题的服务。添加具有代表性的性能测试，[审查容器基础镜像](https://thenewstack.io/bellsoft-bets-java-expertise-can-beat-hardened-container-wave/)以及操作系统或架构支持，并确认监控工具以及构建和部署流水线仍然有效。

因此，尽管切换的技术工作量通常不大，但生产验证仍然至关重要。

## “全都是OpenJDK”仅在源码层成立

各个发行版共享一个共同的[OpenJDK代码库](https://thenewstack.io/blog/what-openjdk)。该代码周围的一切因提供商而异，这些差异正是你在生产环境中需要应对的。

从生命周期开始。提供商将持续提供多长时间的Java 8更新，其安全修复来自何处，以及它们到达你的手中的速度有多快？然后看看构建版本本身。涵盖了哪些操作系统 and 架构，每个版本是如何测试的，以及构建版本发布的频率如何？

> “各个发行版共享一个共同的OpenJDK代码库。该代码周围的一切因提供商而异，这些差异正是你在生产环境中需要应对的。

许可授权值得专门提出一个问题：你能否继续在现有的条款下使用JDK？最后，问问当事情崩溃时会发生什么。当应用程序在JVM更新后失效时，谁来提供帮助，这种帮助是止步于JVM，还是延伸到它周围的框架和开源依赖项？

并非所有的JDK发行版都千篇一律，其答案的变化往往超出大多数团队的预期。坚持使用开源Java的原因之一是保持你的选择余地。将其与[扩展支持](https://thenewstack.io/solutions/java/openjdk-extended-support)相结合，可以为你提供保险，同时在未来部署哪个运行时发行版方面赋予你灵活性。

## 免费JDK不涵盖的内容

[免费的OpenJDK下载](https://thenewstack.io/openjdk-downloads)为你提供了一个构建版本。当该构建版本迎合你的生产环境时，商业级的企业级支持就派上用场了。团队通常为以下服务付费：持续访问受维护的构建版本、安全修复和漏洞指导，以及可预测的支持生命周期。

他们还要为人员付费：经验丰富的工程师，他们能够诊断跨越应用程序和运行时边界的问题，告诉你某个漏洞是否真的影响了你的设置，并协助你最终迁移到[较新版本的Java](https://thenewstack.io/java-modernizes-new-tools-for-ai-and-quantum-age/)。

## JVM很少是全部原因

一个生产环境的Java应用程序通常涉及的远不止OpenJDK。通常还有Spring或Spring Boot、Tomcat、Maven或Gradle、数据库驱动程序、Apache库、日志框架、消息传递组件以及底层Linux或容器层。

> “一个只覆盖JDK的厂商只能在该单一层级提供帮助。更广泛的开源专家团队可以帮助你排查JVM周围的整个系统。”

想象一下，一个服务在进行[JDK安全](https://thenewstack.io/blog/openjdk-vulnerabilities)更新后开始失效。是JDK的问题吗？TLS设置？[Tomcat](https://www.openlogic.com/resources/apache-tomcat-guide)？第三方库？Spring？还是它们中几个交互作用的方式？一个只覆盖JDK的厂商只能在该单一层级提供帮助。更广泛的开源专家团队可以帮助你排查JVM周围的整个系统。

## 留在Java 8可能是一个明智的决定

大量的Java 8应用程序有充分的理由停留在原地。该应用程序可能很稳定且对业务至关重要。其依赖项可能会使迁移变得复杂。现代化可能在计划中但无法立即进行。或者，该应用程序可能只剩下有限的生命周期，现在迁移的成本和风险超过了好处。

关键是要将其作为一个深思熟虑的生命周期决策，并在心中制定计划和截止日期。[Java 8扩展支持](https://thenewstack.io/solutions/java/openjdk-extended-support)不能成为永远逃避现代化的手段。它的真正价值在于控制现代化发生的时间和方式。

## 切换前的十个问题

如果你正在权衡另一个JDK 8发行版，请向每个候选者提出这些问题：

1. 该发行版将提供多长时间的Java 8构建版本？
2. 它的安全修复来自哪里？
3. 漏洞得到解决的速度有多快？
4. 支持哪些操作系统和架构？
5. 对构建版本进行了哪些测试和QA？
6. 是否存在许可或商业使用限制？
7. 对部署流水线或容器镜像有什么要求？
8. 我们应该执行哪些回归和性能测试？
9. 是否提供[技术支持](https://thenewstack.io/solutions/java)？
10. 当根本原因在别处时，这种支持是否会延伸到JVM之外？

## 让你的路线图设定时间表

迁移到另一个受维护的OpenJDK 8发行版可以腾出喘息空间，以便按照适合每个应用程序的时间表对其进行现代化改造。

当你评估这种迁移时，是否存在另一个Java 8二进制文件只是起点。更重要的是确定你将如何维护该构建版本、它将获得多长时间的支持，以及当问题超出JVM范围时谁可以提供帮助。

Java 8之所以能够运行关键系统十多年，是有其充分理由的，因此只要你知道如果出问题时谁来承担责任，就没有必要急于升级。除了[一个构建版本](https://nvd.nist.gov/vuln/detail/cve-2026-114938)（Oracle的Java 8企业性能包，**8u511b33-perf**）之外，Java4Shell影响的是Java 17及更高版本，但正确的支持策略可以帮助Java 8团队在确保安全的同时，按照自己的时间表进行现代化。归根结底，目标应该是保持你的Java应用程序安全且受支持，并将何时进行现代化的决定权掌握在你自己手中。