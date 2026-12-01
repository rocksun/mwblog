<!--
title: 从配置到代码追踪算法的实际应用
cover: https://cdn.thenewstack.io/media/2026/11/229a3767-getty-images-vlmkazuu6qw-unsplash-1024x576.jpg
summary: 本文探讨了传统的软件物料清单（SBOM）在应对后量子密码学迁移时的局限性，介绍了密码学物料清单（CBOM）如何通过从配置到代码追踪算法来精准定位加密风险，并强调了根据资产保护价值进行迁移优先级排序及将资产清单纳入构建流程的重要性。
-->

本文探讨了传统的软件物料清单（SBOM）在应对后量子密码学迁移时的局限性，介绍了密码学物料清单（CBOM）如何通过从配置到代码追踪算法来精准定位加密风险，并强调了根据资产保护价值进行迁移优先级排序及将资产清单纳入构建流程的重要性。

> 译自：[Trace the algorithm from configuration to code](https://thenewstack.io/cbom-post-quantum-cryptography/)
> 
> 作者：Manish Kapur

**假设你拥有一项支付服务**，安全团队询问该服务目前还在哪些地方使用 RSA 进行加密。你调出了上一版本[软件物料清单](https://thenewstack.io/minimus-open-source-container-security/)（SBOM）。它列出了密码学库 Bouncy Castle，甚至精确到了版本号。接着问题来了：*我需要计划进行迁移吗？*

你无法从该 SBOM 中得出答案。该库支持多种算法，它的存在并不能告诉你服务选择了哪种算法，它究竟是使用 RSA 来加密数据还是验证签名，或者开发人员会在哪里更改该选择。更新这个软件包可能会让应用程序做的事情和以前完全一样。

> “更新这个软件包可能会让应用程序做的事情和以前完全一样。”

对于正准备迎接[后量子密码学未来](https://thenewstack.io/post-quantum-cryptography-deadline-2029/)的团队来说，这种区分至关重要。在你决定是更新库、更改设置还是修改协议之前，你需要了解服务是如何使用密码学的。密码学物料清单（CBOM）可以让团队[清点这些用途](https://www.sonarsource.com/blog/why-you-need-a-cbom/)，而无需在每次需要更改算法时都重新进行调查。[NIST](https://csrc.nist.gov/pubs/ir/8547/final) 计划在 2030 年之后逐步淘汰 RSA 和椭圆曲线算法，并在 2035 年之后禁止使用它们。

## 从配置到代码追踪算法

你将如何查明该服务是否真的请求了 RSA？

```

Java
String transform = config.get("token.cipher");
Cipher cipher = Cipher.getInstance(transform);
cipher.init(Cipher.ENCRYPT_MODE, publicKey);

```

[在这些 Java 代码中搜索](https://thenewstack.io/java-modernizes-new-tools-for-ai-and-quantum-age/) RSA 是找不到的。最后一行初始化了用于加密的密码，但第一行从 `token.cipher` 读取了算法和填充。假设该设置是 `RSA/ECB/PKCS1Padding`。

> “在这些 Java 代码中搜索 RSA 是找不到的。”

如果分析将该值追溯到 `Cipher.getInstance`，CBOM 可以告诉你软件包列表无法提供的信息：此调用请求使用 PKCS #1 v1.5 填充的 RSA 加密。这为开发人员提供了一个特定的审查位置，甚至在后量子迁移之前就可以进行：[RSA 规范](https://www.rfc-editor.org/info/rfc8017/)保留了此加密方案，以保持与现有应用程序的兼容性。

工具可以将该发现在 [CycloneDX](https://cyclonedx.org/guides/OWASP_CycloneDX-Authoritative-Guide-to-CBOM-en.pdf) 中进行记录，这是 OWASP 推出的一个用于机器可读物料清单的开放标准。除了算法之外，它还可以包含源文件和行号，以便开发人员直接找到调用位置。

## 根据密码学保护的内容进行优先级排序

出于不同的原因，两项服务可能都需要进行后量子迁移。假设一项服务通过容易受到量子攻击的密钥交换连接发送医疗记录。另一项服务接受使用 RSA 签名的短期 Token。你会先迁移哪一个？

对于医疗记录，请询问其内容必须保持机密多长时间。有人今天可以捕获加密流量并将其保留，希望以后再解密。如果记录必须保持 15 年的私密性，那么在连接迁移之前发送的所有内容都将在那么长时间内保持暴露状态。如果在第 10 年迁移，你已经发送了 10 年的记录，别人以后可以将其解密。这就是 NIST 称之为[“现在收获，以后解密”](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)的风险。

> “如果记录必须保持 15 年的私密性，那么在连接迁移之前发送的所有内容都将在那么长时间内保持暴露状态。”

Token 的签名保护的是真实性，而不是保密性。人们关心的不是几年后会有人读取过期的 Token。而是仍然信任易受攻击的签名密钥的服务，一旦该密钥被恢复，可能会接受伪造的 Token。短暂的 Token 寿命并不能让该密钥退休。为了规划该更改，你需要知道哪些服务验证了签名，以及它们何时可以接受签发者的新签名方案。

[NIST 已标准化](https://csrc.nist.gov/projects/post-quantum-cryptography)用于建立共享密钥的 ML-KEM，以及用于数字签名的 ML-SLH-DSA 和 SLH-DSA。这些服务具有不同的用途；没有一个是上面提到的 Java cipher 设置的直接替代品。CBOM 识别密码学操作，服务所有者了解它保护的内容以及哪些其他系统必须随之更改。

## 将清点工作纳入构建流程

我将从一项服务和一个简单的测试开始：将其 CBOM 交给一位未生成该 CBOM 的开发人员。他们能否将条目追溯到使用该算法的调用，并解释其参数的来源？如果算法来自构建无法看到的部署配置，那么诚实的结果就是未解析的值。记录该差距并检查部署，而不是将默认值报告为生产事实。

然后，在 CI 中与 SBOM 一起生成清点清单。使用相同的代码、配置和分析，结果应该是可重复的。在测试分支中，在构建实际读取的配置文件中更改 `token.cipher`。不要管 Java 调用和依赖项。软件包列表应保持不变。密码学清单应显示新选择并指向同一调用位置。这是对你的管道是否注意到你真正关心的更改的一个小型、具体的测试。

CBOM 不会迁移服务或证明其合规性。它能够改变的是围绕下一个版本的对话。回到支付服务，软件包列表告诉你 Bouncy Castle 已随附。CBOM 则指引你找到请求 RSA 加密的调用以及选择其填充的设置。现在，你可以询问该交换另一端的团队它能解密什么，并共同规划更改。当前的清单将“我们在哪里使用 RSA？”变成软件所有者可以做出的决定。