---
title: 'Anthropic和OpenAI关于近期密码学进展的联合声明'
date: 2026-12-06T10:51:56+08:00
draft: false
source: "Hacker News"
originalTitle: 'Joint statement from Anthropic and OpenAI on recent advances in cryptography'
originalUrl: "https://www.anthropic.com/news/joint-statement-cryptography"
hnUrl: ""
points: 
comments: 
---

> In recent months, while testing unreleased models, researchers at Anthropic and OpenAI separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed. These findings do not affect NIST’s post-quantum standards and they aren’t an immediate threat to the public.

近几个月，在测试未发布模型时, Anthropropic 和 OpenAI 的研究人员分别发现了保护互联网的一些密码学中的弱点。这些弱点源于基础数学，并且一直存在。这些发现不影响 NIST 的后量子标准，也不是对公众的即时威胁。

> We promptly reported these weaknesses to the US government and have been working closely with them since then, including close consultation on what to disclose and when, while emphasizing the need to move responsibly and quickly. The government referred to these discoveries in [its December 2 announcement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/).

我们已及时向美国政府报告了这些弱点，并自那时起一直与其密切合作，包括就披露什么内容以及何时披露进行密切协商，同时强调了负责任且快速行动的必要性。政府在其 [12 月 2 日的公告](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 中提及了这些发现。

> We strongly support the [government’s call](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) to speed up the move to post-quantum cryptography—the new standards rely on different math principles that do not share the same weaknesses. These weaknesses are also unrelated to [Anthropic’s recent papers on lattice cryptography](https://github.com/anthropics/formal-math/tree/main/lattices).

我们强烈支持[政府的呼吁](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)加速向后量子密码体系过渡——新标准基于不同的数学原理，不共享相同的弱点。这些弱点也与[Anthropic的近期论文关于格子密码学](https://github.com/anthropics/formal-math/tree/main/lattices)无关。

> AI is advancing quickly, and American labs are not the only research labs. We and everyone else can address these challenges by taking the steps the NSA has laid out. Anthropic and OpenAI are aggressively bringing forward the migration of our own systems from several years out to the first half of 2027, with critical systems finishing migration earlier.

AI 正在快速推进，而美国的实验室并非唯一的研究实验室。我们和所有人都可以按照 NSA 提出的方法应对这些挑战。Anthropic 和 OpenAI 正在积极推进自身系统的迁移，将原定几年的迁移时间提前至 2027 年上半年，关键系统将更早完成迁移。

> We test our models’ cryptographic capabilities to learn what they can do before we release them, and because finding weaknesses early gives defenders time to act. This is best practice in cryptography: systems earn trust by surviving repeated attempts to break them. As the Turing Award-winning cryptographer Shafi Goldwasser [wrote this week](https://fortune.com/2026/12/04/ai-quantum-computing-cryptography-goldwasser-anthropic-lattice/?googsrc=ai-uk), slowing legitimate research will not prevent adversaries from making similar discoveries. We have restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines. Both companies are also increasing safeguards around our commercial and internal models to prevent them from helping to develop new attacks on widely used cryptography.

我们在发布前测试模型的加密能力，以了解其能做什么，同时也因为尽早发现弱点能给防御者争取行动时间。这是密码学领域的最佳实践：系统通过经受住反复的破解尝试来赢得信任。正如图灵奖得主、密码学家 Shafi Goldwasser [本周所写](https://fortune.com/2026/12/04/ai-quantum-computing-cryptography-goldwasser-anthropic-lattice/?googsrc=ai-uk)，减缓合法研究无法阻止对手做出类似发现。我们已限制这些发现的访问权限，加强了对最强模型的安全管控，且不会发布我们的方法或确切发现时间线。双方公司也在增加对商业模型和内部模型的防护，防止它们协助开发针对广泛使用的密码学的新攻击。
