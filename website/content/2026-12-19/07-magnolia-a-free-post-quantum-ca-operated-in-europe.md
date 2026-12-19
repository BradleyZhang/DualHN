---
title: 'Magnolia：欧洲运营的免费后量子证书颁发者'
date: 2026-12-19T10:36:50+08:00
draft: false
source: "Hacker News"
originalTitle: 'Magnolia, a free post-quantum CA operated in Europe'
originalUrl: "https://blog.magnolia-ca.eu/hello/"
hnUrl: ""
points: 
comments: 
---

> ## Magnolia, a free post-⁠quantum CA operated in Europe

## Magnolia，一个免费的 post-quantum CA 在欧洲运营

> We’re excited to announce that [Geomys](https://geomys.org/) is building a public post-quantum certification authority (CA). We’re calling it **Magnolia**.

我们很高兴地宣布，[Geomys](https://geomys.org/) 正在构建一个公共后量子认证机构（CA）。我们将其命名为 **Magnolia**。

> Magnolia is operated from Europe, and will make [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) (MTCs) available globally through [ACME](https://www.rfc-editor.org/info/rfc8555/), without requiring a separate sign-up. The certificates we issue will be free forever. Our goal is for Magnolia to become a built-in option in widely used ACME clients.

Magnolia 由欧洲运营， 并将通过 [ACME](https://www.rfc-editor.org/info/rfc8555/) 免费提供 [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) (MTCs) 供全球使用， 无需单独注册。 我们发布的证书将永久免费。 我们的目标是让 Magnolia 成为广泛使用的 ACME 客户端中的内置选项。

> If you are the developer of an ACME client or TLS stack, we already offer [some experimental services](https://groups.google.com/a/chromium.org/g/mtcs/c/7Xz6gkc2KJs/m/1-ByDszZEAAJ) you can use to test your implementations, and you can try our certificates with [Google Chrome Canary](https://googlechrome.github.io/chromerootprogram/cqrp/testing/#how-do-i-enable-the-testing-root-store-in-chrome). If you are a website operator, we’ll have something for you soon; in the meantime make sure you know how to update your ACME client and TLS server!

如果您是 ACME 客户端或 TLS 栈的开发者，我们已经提供了一些[实验性服务](https://groups.google.com/a/chromium.org/g/mtcs/c/7Xz6gkc2KJs/m/1-ByDszZEAAJ)供您测试实现，并且您可以结合 [Google Chrome Canary](https://googlechrome.github.io/chromerootprogram/cqrp/testing/#how-do-i-enable-the-testing-root-store-in-chrome) 来试用我们的证书。如果您是网站运营者，我们很快会为您提供相关支持；在此期间，请确保您知道如何更新您的 ACME 客户端和 TLS 服务器！

> ## Why now?

## 为什么现在？

> We live in *interesting times* for cryptography and the internet. We need to transition to post-quantum algorithms, and we need to do so [way faster](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) than we anticipated following [drastic progress](https://words.filippo.io/nsa-advisory/) in cryptanalysis of classical asymmetric cryptography.

对于密码学和互联网而言，我们正生活在一个*有趣的时代*。我们需要向后量子算法过渡，而且由于经典非对称密码学的密码分析取得了[重大进展](https://words.filippo.io/nsa-advisory/)，我们必须以比原先预期[快得多](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)的速度完成这一过渡。

> However, post-quantum signatures and public keys are much larger than their classical counterparts. For the Web PKI, simply substituting them into today’s certificate chains and Certificate Transparency systems would impose significant bandwidth, storage, and operational costs. All major browsers indicated that they consider Merkle Tree Certificates to be the way forward, instead.

然而，后量子签名和公钥比其经典对应物大得多。对于 Web PKI 而言，若直接将其替换进当今的证书链和证书透明度系统中，将带来显著的带宽、存储和运维成本。所有主流浏览器均表示，认为 Merkle Tree Certificates（默克尔树证书）才是未来的发展方向。

> Merkle Tree Certificates are a new generation of X.509 certificates designed to make it practical to migrate authentication on the Web to post-quantum signatures, despite their almost ridiculous sizes. A traditional ML-DSA-44 certificate chain with CT would be about 13.3 kB (!!) bytes; an equivalent MTC can be as small as 2,300 bytes.

Merkle Tree Certificates（Merkle 树证书）是新一代 X.509 证书，旨在使 Web 认证迁移到后量子签名成为可能，尽管后量子签名的体积近乎荒谬地巨大。一个包含 CT（Certificate Transparency）的传统 ML-DSA-44 证书链大约为 13.3 kB（!!）；而一个同等效果的 MTC 可以小至 2,300 字节。

> Now, to make this transition happen, we need MTC CAs. Hence: Magnolia.

现在，为了实现这一过渡，我们需要 MTC CAs。 因此： Magnolia。

> We won’t commit to any specific dates for general availability because no one would believe they are realistic, but we measure time in days and weeks, not months. We’re prioritizing rapid rollout at the moment, but we also have plans to push the ecosystem towards stronger technical assurances in the longer term.

我们不会承诺任何具体日期的一般可用性，因为没有人会相信它们是现实的，但我们以天和周为单位衡量时间，而不是月。我们目前正在优先推进快速部署，但我们也计划在更长时期内推动生态系统向更强的技术保障发展。

> Our ambitious timeline and long-term security objectives would not be possible without our partners at [Crypto4A](https://crypto4a.com/). Their Hardware Security Modules (HSM) are the most advanced we have encountered in terms of post-quantum readiness, from key backups to the necessary FIPS 140-3 Level 3 validation. We are particularly excited to use their post-quantum attestation capabilities to provide cryptographic assurance that our keys have been securely and correctly generated. We also look forward to collaborating with their team to develop stateful transparency log-aware signing, to prevent *even a compromised CA* from concealing certificates from the MTC transparency log. We’ll be sharing more technical details on this front in the coming months.

我们的雄心勃勃的时间表和长期安全目标无法实现，没有我们的合作伙伴 [Crypto4A](https://crypto4a.com/)。他们的硬件安全模块（ HSM ）是我们遇到的最先进的，在后量子准备方面，从密钥备份到必要的 FIPS 140-3 第3级验证。我们特别期待使用他们的后量子认证能力，为确保我们的密钥已被安全且正确生成提供密码学保证。我们也期待与他们的团队合作，开发一种基于状态的透明度日志感知的签名，以防止即使是被攻破的 CA 从隐藏 MTC 透明度日志中的证书。我们将未来几个月里分享更多关于这一方面的技术细节。

> ## Why us?

## 为什么选择我们？

> Magnolia sits at the intersection of work [Geomys](https://geomys.org/) already does. Our experience in cryptography, transparency, compliance, and internet infrastructure operations makes Geomys a natural home for a public MTC CA.

Magnolia 位于 [Geomys](https://geomys.org/) 已经开展的工作交叉点。我们在 cryptography 、 transparency 、 compliance 、以及 internet infrastructure operations 方面的经验 使 Geomys 成为公共 MTC CA 的自然主场。

> Geomys already maintains critical cryptographic code in the Go standard library. We’re also no stranger to compliance and audit requirements, having successfully delivered the [FIPS 140-3 validation](https://geomys.org/fips140) of that same code (and the first ever FIPS 140-3 validated module with ML-KEM support). We already build and operate public transparency infrastructure, including a [Certificate Transparency log](https://tuscolo.sunlight.geomys.org/) with best-in-class availability, and production tlog witnesses for [Google’s transparency log witness programme](https://witnessplz.transparency.goog/).

Geomys 已经在 Go 标准库中保留了关键的密码学代码。我们也不陌生于合规和审计要求，成功交付了该代码的 [FIPS 140-3 validation](https://geomys.org/fips140)（以及首个具备 ML-KEM 支持的 FIPS 140-3 验证模块）。我们已经构建并运营公开透明的基础设施，包括一个 [Certificate Transparency log](https://tuscolo.sunlight.geomys.org/)，具备 best-in-class 可用性，以及针对 [Google’s transparency log witness programme](https://witnessplz.transparency.goog/) 的 production tlog witnesses。

> This experience makes Geomys eligible to apply as an MTC CA during the early [Phase 2 of Chrome’s Quantum Resistant Root Program](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/).

此经历使 Geomys 符合资格，可在 [Phase 2 of Chrome's Quantum Resistant Root Program](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) 的早期阶段期间申请 MTC CA。

> To build Magnolia, we assembled a team of WebPKI and internet infrastructure veterans:

构建 Magnolia，我们组建了一支由 WebPKI 和 internet infrastructure 资深专家组成的团队：

> - **Filippo Valsorda**. Filippo is the founder of Geomys, a co-author of the Merkle Tree Certificates specification, and a maintainer of the Go cryptography standard library. He designed the Static CT API, the new version of Certificate Transparency, and wrote Sunlight, the Static CT implementation used in 48% of WebPKI certificates. At Google he led the Go Security team, including co-designing the tlog-based Go Checksum Database, and at Cloudflare he implemented and deployed the early versions of TLS 1.3.
> - **Daniel McCarney**. Daniel is a systems security engineer and a maintainer of the Go cryptography standard library and its TLS implementation. He is also a maintainer of Rustls, a high-performance Rust TLS implementation, and a contributor to upki, a new effort to bring browser-grade certificate validation to more applications. He co-authored the ACME protocol (RFC 8555), worked on its first production deployment at Let’s Encrypt, and helped get ZLint, the X.509 certificate linter, ready for use at internet scale.
> - **Ryan Sleevi**. Ryan spent a decade on the Google Chrome security team shaping modern WebPKI policy, representing Chrome at the CA/Browser Forum and serving as a peer for Mozilla’s CA Certificates module. He helped establish the Chrome Root Program and drove major improvements across the Baseline Requirements and browser root policies, including SHA-1 deprecation, mandatory Certificate Transparency, stricter domain validation, and shorter certificate lifetimes.
> - **Ben Cartwright-Cox**. Ben is the founder of BGP.Tools, an industry-standard tool for internet carrier network engineering and analysis. He was previously at Cloudflare doing SRE and Security product development, and developed the physical infrastructure for a leading UK bank. He is also a reviewer for the IETF BGP Directorate, a co-chair of the RIPE Routing working group, and develops RPKI ecosystem standards and software.

- **Filippo Valsorda**. Filippo 是 Geomys 的创始人，也是 Merkle Tree Certificates 规范的共同作者，并且是 Go 加密标准库的维护者。他设计了 Static CT API 设计了新版 Certificate Transparency，并编写了 Sunlight，即用于 48% WebPKI 证书的 Static CT 实现。在 Google，他领导了 Go Security 团队，包括共同设计 tlog-based Go Checksum Database，并在 Cloudflare 实现并部署了 TLS 1.3 的早期版本。

- **Daniel McCarney**. Daniel 是系统安全工程师，也是 Go 加密标准库 及其 TLS 实现的维护者。他也是 Rustls 的维护者，Rustls 是一种高性能的 Rust TLS 实现，同时是 upki 是一项新努力，将浏览器级别的证书验证带到更多应用。他共同制定了 ACME 协议 (RFC 8555)，并在 Let’s Encrypt 的首次生产部署中参与了该协议的工作，并帮助将 ZLint，即 X.509 证书钻石检查器，准备好在互联网尺度上使用。

- **Ryan Sleevi**. Ryan 在 Google Chrome 安全团队任职十年，塑造现代 WebPKI 政策，代表 Chrome 在 CA/Browser Forum，并作为 Mozilla CA Certificates 模块的 peer。他帮助建立了 Chrome Root Program，并在 Baseline Requirements 与 browser root policies 中推动了重大改进，包括 SHA-1 弃用、Certificate Transparency 强制、更严格的域名验证以及更短的 certificate lifetimes。

- **Ben Cartwright-Cox**. Ben 是 BGP.Tools 的创始人，这是一个 industry-standard tool 面向互联网 carrier network engineering and analysis。他曾在 Cloudflare 从事 SRE 和 Security 产品开发，并为领先的 UK bank 建设了物理基础设施。他也是 IETF BGP 工作组的审阅者，RIPE Routing 工作组的联合主席，并开发 RPKI 生态系统 标准和 software。

> Lastly, we’re not doing this alone. We’ve recruited a technical advisory board bringing together decades of PKI, HSM, and transparency log experience. Magnolia’s technical work is advised by:

最后，我们并不会独自进行。我们已组建一个技术咨询委员会，该委员会汇集了数十年 PKI、HSM 和 transparency log 经验。Magnolia's 技术工作由：

> - **Andrew Ayer,** the founder of SSLMate and a WebPKI security researcher. He has reported over 60 certificate authority compliance issues, and his work has prompted changes to ACME and root store policies.
> - **Cynthia Revström**, who folks may know from her various X.509/WHOIS/networking projects, such as using a Nintendo Switch console as an Ethernet switch. She is also involved in the RIPE community and was one of the early adopters of delegated RPKI, combining routing security with PKI.
> - **David Adrian**, a contributor somewhere between a security person, a startup person, and an academic. Most recently, he was the lead PM for HTTPS and PKI in Chrome. Previously, he founded Censys and used ZMap to write a lot of papers.
> - **Richard Barnes**, an independent security researcher who enjoys securing core Internet stuff. He was part of the team that started Let’s Encrypt, and led the development of important Internet security technologies like ACME, HPKE, MLS, and Web Authentication (i.e. passkeys).
> - **Ryan Hurst**, who has spent over 30 years working in security, with experience spanning defensive security, operating systems, digital identity, cryptography, and networking. His work has focused on designing, building, and operating security technologies and infrastructure used by billions of people worldwide.

- **Andrew Ayer，** SSLMate 的创始人兼 WebPKI 安全研究员。他报告了超过 60 个证书机构合规性问题，他的工作推动了 ACME 和根存储策略的变更。

- **Cynthia Revström**，人们可能从她的各种 X.509/WHOIS/网络项目中认识她，例如将 Nintendo Switch 控制台用作以太网交换机。她还参与 RIPE 社区，是委派 RPKI 的早期采用者之一，将路由安全与 PKI 相结合。

- **David Adrian**，一位介于安全人员、创业人员和学者之间的贡献者。最近，他曾是 Chrome 中 HTTPS 和 PKI 的首席产品经理。此前，他创立了 Censys，并使用 ZMap 撰写了大量论文。

- **Richard Barnes**，一位独立安全研究员，热衷于保护核心互联网基础设施。他是发起 Let’s Encrypt 的团队成员，并主导开发了 ACME、HPKE、MLS 和 Web Authentication（即通行密钥）等重要的互联网安全技术。

- **Ryan Hurst**，在安全领域工作超过 30 年，经验涵盖防御性安全、操作系统、数字身份、密码学和网络。他的工作重点在于设计、构建和运行全球数十亿人使用的安全技术和基础设施。

> ## European infrastructure for a global public good

## 面向全球公共产品的欧洲基础设施

> The Web PKI is critical public infrastructure, and Europe should have strong, independent operators within it. Meeting that need means more than hosting in European data centers: operational control, key stewardship, policy decisions, and accountability must also be rooted here.

Web PKI 是至关重要的公共基础设施，欧洲应该在其中拥有强大且独立的运营者。满足这一需求意味着不仅仅是部署在欧洲数据中心：运营控制、密钥管理、政策决策和问责制也必须扎根于此。

> Geomys is building our trust services operation in Europe, *on our own hardware*, and under a European legal and operational framework. Geographic and organizational diversity make the Web PKI more resilient, reduce concentration and single points of failure, and give the ecosystem trustworthy choices aligned with digital sovereignty.

Geomys 构建我们的可信服务运营在欧洲，*on our own hardware*，并在欧洲法律和运营框架下。地理和组织多样性使 Web PKI 更具弹性，降低集中度和单点故障，并为生态系统提供与数字主权相符的可信选择。

> ## What comes next

## 接下来是什么？

> In the coming months we’ll share more about our technical designs and roadmap. We plan to run Magnolia with radical transparency, technical and operational.

在未来几个月里，我们将分享更多关于我们的技术设计和路线图。我们计划以彻底透明、技术和运营的方式运行 Magnolia。

> Merkle Tree Certificates are an opportunity to leverage transparency log technology to increase assurance while reducing the amount of trust necessary in individual CAs, and we intend to take full advantage of it to help make the internet more secure.

Merkle Tree Certificates 是利用 transparency log technology 的机会，可在提高保证度的同时减少对单个 CA 的信任需求，我们打算充分利用它来帮助使互联网更安全。

> We will also provide commercial services to other CAs, to ensure long-term sustainability without having to charge subscribers or rely on donations.

我们也将向其他 CAs 提供商业服务，以确保长期可持续性，而无需向订阅者收费或依赖捐赠。

> The post-quantum Web PKI needs multiple capable, independent participants. We’re excited to build one of them in Europe, and to make it available to everyone.

后量子 Web PKI 需要多个具备能力且独立的参与者。
我们很高兴在欧洲构建其中一个，并让它对所有人可用。
