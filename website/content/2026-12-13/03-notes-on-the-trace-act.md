---
title: 'TRACE法案注释'
date: 2026-12-13T17:54:21+08:00
draft: false
source: "Hacker News"
originalTitle: 'Notes on the TRACE Act'
originalUrl: "https://neilmacintyre.com/posts/trace-act/"
hnUrl: ""
points: 
comments: 
---

> The *TRACE Act* [H.R.11301](https://www.congress.gov/bill/119th-congress/house-bill/11301) is a proposed bill to require individuals and companies that host model weights developed by a “foreign entity of concern" and that include more parameters than an annually determined number of parameters to record who uploaded and downloaded the model for up to 2 years after the user’s “account” was last accessed. It also requires a record of people who upload or download certain agent loops and harnesses developed in one the designated countries.

*TRACE Act* [H.R.11301](https://www.congress.gov/bill/119th-congress/house-bill/11301) 是一项拟议法案，要求托管由 “foreign entity of concern” 开发的、且参数量超过每年确定的参数数量的 model weights 的个人和公司，记录该模型的上传者和下载者，保存期限为用户 “account” 最后一次访问后最长 2 年。该法案还要求记录在指定国家之一开发的某些 agent loops 和 harnesses 的上传者和下载者。

> The stated intent, according to the bill’s main sponsor, NJ Congressman Josh Gottheimer, is that

据该法案的主要提案人、NJ 国会议员 Josh Gottheimer 称，其公开宣称的意图是

> > Chinese state-backed hackers are already using free, open source AI tools to automate attacks on American targets, threatening our sensitive government systems and critical infrastructure. Right now, anyone can download these tools without leaving a trace, and when one shows up in an attack, investigators are left in the dark … If you’re uploading or downloading powerful AI or hacking tools built by China and other foreign adversaries, that platform should know who you are, so that bad actors and cyber criminals can be held accountable. [RELEASE: Gottheimer, Moolenaar](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)

> 由中国国家支持的黑客已经在使用免费的开源 AI 工具自动化地对美国目标发起攻击，威胁着我们的敏感政府系统和关键基础设施。目前，任何人都可以下载这些工具而不留下任何痕迹，当其中一款工具出现在一次攻击中时，调查人员便无从下手……如果你正在上传或下载由中国和其他外国对手开发的强大 AI 或黑客工具，该平台应该知道你的身份，以便让恶意行为者和网络罪犯承担责任。 [RELEASE: Gottheimer, Moolenaar](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)

> It’s interesting that the cited threat is “Chinese state-backed hackers” who would obviously have other means of accessing Chinese model weights and harnesses without needing to go through a model host that is under US jurisdiction. Furthermore, the bill explicitly states its’s not about blocking downloads: “Nothing in this section may be construed as … Authorizing the denial of access to a user that is in compliance with the requirements of this section.”

有趣的是，所援引的威胁是“中国国家支持的黑客”，而他们显然有其他途径访问中国的模型权重和运行框架，无需通过受美国管辖的模型托管服务。此外，该法案明确表示，其目的并非阻止下载：“本节的任何内容均不得被解释为……授权拒绝向符合本节要求的用户提供访问。”

> Interesting, too, is the requirement to “delete registration information relating to a user not later than 2 years after the account of the user on the platform was last accessed.” I guess it is plausible that 2 years from now all the software exploits that a current model can find will be patched, but if a model is capable of supporting the development of a “chemical, biological, radiological, or nuclear weapon” today, I’m not sure why it would not have the same effectiveness two years from now. Further, the bill sets no minimum on the time a record must be maintained, so conceivably these records could be maintained for much less than the two year limit.

同样有趣的是这一要求：“不得迟于用户最后一次访问其在平台上的账户后 2 年，删除与该用户相关的注册信息。”我猜想，2 年后当前模型能够发现的所有软件漏洞利用都将被修复，这是可能的，但如果一个模型今天就能够支持“化学、生物、放射性或核武器”的开发，我不确定为什么它在两年后就不会同样有效。此外，该法案并未规定记录必须保存的最短期限，因此这些记录的实际保存时间完全可能远短于两年的上限。

> The only real winners of this bill, that I can think of, are model hosts like Hugging Face who would have a legal moat to competition. Academic institutions, startups, and even indvidual researchers who fine-tunes a model for public or commercial use can simply host their model weights on an FTP server today; if this bill were to pass, they would likely need to contract a third party to manage the identity records for legal protection.

我能想到的，这项法案真正的赢家只有 Hugging Face 这类模型托管平台，它们将因此获得一道抵御竞争的法律护城河。学术机构、初创公司，甚至是对模型进行 fine-tuning 并将其用于公开或商业用途的个人研究者，今天都可以直接将自己的模型权重托管在 FTP 服务器上；如果这项法案通过，他们很可能需要与第三方签订合同，由其管理身份记录以提供法律保护。

> At best, I imagine this will be an ineffective bill that adds some administrative bloat to hosting models. At worst, it’s laying the groundwork to censor what models are available for public use. Since models will be an increasingly important tool to have an informed view of the world, having capable open models will be a vital to maintaining free thought and free speech.

最好的情况是，我认为这将是一项无效的法案，只会给模型托管增加一些行政负担。最坏的情况是，它正在为审查哪些模型可供公众使用铺平道路。鉴于模型将成为帮助人们了解世界的一种越来越重要的工具，拥有能力强大的开放模型对于维护思想自由和言论自由至关重要。
