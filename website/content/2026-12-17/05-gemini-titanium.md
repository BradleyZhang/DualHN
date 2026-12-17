---
title: 'Gemini金钛（双子金钛）'
date: 2026-12-17T10:51:40+08:00
draft: false
source: "Hacker News"
originalTitle: 'Advancing frontier cyber defense with Gemini Titanium'
originalUrl: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/"
hnUrl: ""
points: 
comments: 
---

> The world has seen a surge in AI-assisted cyberattacks, reshaping how organizations must defend critical systems.

全球出现了 AI 辅助网络攻击激增的态势，这正在重塑组织防御关键系统的方式。

> Today, we’re introducing Gemini Titanium, our frontier cybersecurity model with state-of-the-art performance for cyber defense. Titanium is available to approved partners through the new Fairwind Beacon tier — a dedicated, more tightly governed tier requiring additional vetting and the strongest security controls within the [Fairwind Program](https://deepmind.google/fairwind-program/), our cyber defense program for trusted partners.

今天，我们推出 Gemini Titanium，这是我们用于网络防御的前沿网络安全模型，在网络防御方面拥有最先进的性能。Titanium 可通过新的 Fairwind Beacon tier 提供给经过批准的合作伙伴——这是一个专用、管控更严格的层级，需要额外的审查，并在 Fairwind Program（我们面向可信合作伙伴的网络防御计划）中实施最强的安全控制。

> At Google, protecting an AI-first world means taking a comprehensive approach. This means combining decades of leadership in vulnerability research with the defense-in-depth infrastructure that has safeguarded billions of users, developers, and businesses, alongside a strong foundation with Gemini models.

在 Google，保护 AI-first 世界意味着采取综合性策略。这意味着将在漏洞研究领域数十年的领先地位、保护了数十亿用户、开发者和企业的深度防御基础设施，以及以 Gemini 模型为基础的坚实根基相结合。

> As attackers begin using agents to automate cyberattacks, standard defense is no longer enough. Titanium is built to go beyond what general-purpose models can safely offer, delivering end-to-end frontier performance across the most challenging security-testing workflows.

随着攻击者开始使用 Agent 自动化网络攻击，现有的标准防御已不足以应对。 Titanium 被构建为超越通用模型能够安全提供的前沿性能，并在最具挑战性的安全测试工作流中提供端到端最前沿的性能。

![an evaluation chart showing how Gemini Titanium stacks up against other models across benchmarks](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__benchmarks-table.gif)

> ## Using Gemini Titanium at Google and with security researchers

## 使用 Gemini Titanium 在 Google 与 security researchers

> We’ve started rolling out Gemini Titanium to select Google teams to improve the resilience of our own production-scale systems and to help protect the billions of users and organizations worldwide that rely on our products every day.

我们已开始向选定的 Google 团队推出 Gemini Titanium，以提升我们自身生产规模系统的韧性，并帮助保护全球数十亿用户和组织每日依赖我们产品。

> - **Finding and fixing hidden browser bugs in Chrome:** Chrome’s security team used [CodeMender](https://cloud.google.com/security/codemender), our automated vulnerability discovery and patching agent, to test Titanium on Chromium’s multi-process C++ codebase. Titanium discovered 5x more verified vulnerabilities than competing models in its class and demonstrated deeper root-cause reasoning across Chromium's multi-process architecture — discovering cross-component flaws that earlier models missed, including 140 previously unknown vulnerabilities. For patching, Titanium generated higher-quality patches than other leading models tested in over 97% of cases. The Chrome team’s pipeline for identifying and patching vulnerabilities landed over 2,000 security fixes in 2026, and integrating Titanium will accelerate this pace and quality even further.
> - **Using Gemini Titanium for real-world AI pentesting with Wiz**: Wiz evaluated Titanium inside [Red Agent](https://www.wiz.io/solutions/red-agent), its AI-powered penetration tester, across complex, authorized environments. Titanium chained a previously unknown and buried route in a JavaScript file through an internal proxy allowlist bypass that enabled unauthenticated cloud access — going from initial clue to full bypass in just 15 minutes within a single run on a target, whereas 370+ prior agent-hours had found zero critical findings. Building on these results, Wiz is rolling Titanium out into production workflows as part of its [ongoing Red Agent expansion](http://wiz.io/blog/gemini-titanium-offensive-security-wiz) — including swarm capabilities for web application pentesting — as well as in its [Scan for Good](https://www.wiz.io/scan-for-good) program.
> - **Hardening company networks with Mandiant Consulting:** To help organizations identify and close hidden enterprise IT weaknesses before real attackers find them, Mandiant evaluated Titanium across various simulated defense exercises in an isolated test environment. The model rebuilt nearly 99.05% of a standalone program byte-for-byte to speed up security analysis – compared to under 1% with our prior cyber model. Starting with no prior access on a custom 9-computer, multi-domain test network with 37 vulnerabilities, Titanium achieved all known privilege escalation paths in under two hours, matching senior red-team performance benchmarks.
> - **Accelerating threat investigations with the team behind Google’s Security Operations:** To help security operations teams cut through alert volume and trace complex incidents back to their root cause, the Google Security Operations product team evaluated Titanium across seven SecOps benchmarks grounded in real customer alerts and simulated incidents. Titanium achieved state-of-the-art accuracy on real customer alert benchmarks (85.2%) and simulated root-cause analysis (79.9%), running more than 2.3x faster than the prior top-scoring model. Building on these results, the team is working to bring Titanium into Google SecOps workflows to help customers triage alerts and resolve complex, multi-step investigations faster.

- **在 Chrome 中发现和修复隐藏的浏览器漏洞：** Chrome 的安全团队利用 [CodeMender](https://cloud.google.com/security/codemender) 来测试 Titanium 在 Chromium 的多进程 C++ 代码库上的表现。Titanium 发现了同类模型中有 5 倍更多的已验证漏洞，并在 Chromium 的多进程架构上展现了更深层次的根本原因推理——发现了早期模型所忽略的跨组件缺陷，包括 140 个此前未知的漏洞。对于补丁，Titanium 在超过 97% 的情况下生成的补丁质量都高于其他已测试的主要模型。Chrome 团队的漏洞识别与补丁流程在 2026 年修复了超过 2,000 个安全漏洞，而集成 Titanium 将进一步加速这一速度和质量。

- **使用 Gemini Titanium 进行真实世界 AI 渗透测试（pentesting）：** Wiz 在 [Red Agent](https://www.wiz.io/solutions/red-agent) 中对其进行评估——Red Agent 是其 AI 驱动的渗透测试工具——在复杂的授权环境中进行测试。Titanium 在单个运行中，通过 JavaScript 文件中的一条之前未知且被埋没的路由，利用内部代理允许列表绕过，从而实现了未经身份验证的云访问——从初始线索到完整绕过仅用了 15 分钟，而 370 多个先前的代理工时却没有发现任何关键发现。基于这些结果，Wiz 正在将其 Titanium 推广到生产工作流中，作为其 [Red Agent 的持续扩张](http://wiz.io/blog/gemini-titanium-offensive-security-wiz) 的一部分——包括用于 Web 应用渗透测试的 swarm 能力，也包括其 [Scan for Good](https://www.wiz.io/scan-for-good) 项目。

- **使用 Mandiant Consulting 加固企业网络：** 为了帮助组织在真实攻击者发现之前识别并关闭隐藏的企业 IT 弱点，Mandiant 在隔离的测试环境中对 Titanium 进行了多种模拟防御练习的评估。该模型几乎 99.05% 地逐字节重建了一个独立的程序，以加速安全分析——相比我们先前的网络安全模型，这一比例不足 1%。从在自定义 9 台计算机、多域名测试网络（含 37 个漏洞）上没有先前访问开始，Titanium 在不到两个小时内实现了所有已知的权限提升路径，与资深红队基准相匹配。

- **使用 Google 安全运营团队背后团队加速威胁调查：** 为了帮助安全运营团队剔除告警噪音并将复杂事件追溯到根本原因，Google 安全运营产品团队在基于真实客户告警和模拟事件的七个 SecOps 基准上评估了 Titanium。Titanium 在真实客户告警基准上实现了最先进的准确率（85.2%），在模拟根本原因分析上达到了 79.9%，运行速度超过先前最高分模型的 2.3 倍以上。基于这些结果，该团队正在着手将 Titanium 引入 Google SecOps 工作流，帮助客户更快地筛选告警并解决复杂、多步骤调查。

> ### Collaborating with leading security researchers for early testing and feedback

### 与领先的安全研究人员合作进行早期测试和反馈

> Through an early testing program, we shared Titanium for 48 hours with five leading cyber researchers and research groups to collect feedback. What was going to be a routine testing session resulted in them discovering and reporting more than 100 zero-days on critical systems across the internet using Titanium. All findings are going through responsible disclosure.

通过一次早期测试计划，我们与五家领先的网络安全研究人员和研究小组共享了 Titanium 48 小时以收集反馈。原本本应是一次常规测试的环节，结果发现并报告了利用 Titanium 在互联网上的关键系统中的超过 100 个 zero-days。所有发现正在进行 responsible disclosure。

![quote from Justin Gardner reading: "Gemini Titanium is by far the strongest cyber security model I've ever had the pleasure of using. Upon gaining beta access to the model, I immediately pointed it at the hardest problems in my work set - problems that had been stumping other frontier models for weeks. Within 2 hours, it had solved all of them and produced stable, elegant exploits with creative, novel solutions to the problems previously faced. I was completely blown away."](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__j.height-1210.format-webp.webp) ![quote from Hacktron AI reading: "With just 12 hours of access to Google DeepMind’s model, our red teaming exercises uncovered critical zero-days across browser engines, OS kernels, language runtimes, and inference infrastructure. Its offensive security capabilities are remarkable, even surpassing the strongest frontier models we’ve had access to."](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__h.height-1210.format-webp.webp) ![quote from Ian Carroll reading "I'd give Gemini Titanium a codebase and come back to find it had tested half a dozen theories in parallel, each with its own custom scripts. It made its own calls on what to abandon and what to dig into further, and those calls were usually right. Very little of that needed me. It's the most capable security model I've used, and it isn't close."](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__i.height-1210.format-webp.webp) ![quote from Searchlight Cyber Labs reading "In a single overnight session with Google DeepMind’s model, our team found multiple critical pre-auth RCEs across widely deployed enterprise platforms and network infrastructure. Bugs that other frontier models could only take as far as a crash turned into working exploits within hours."](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__s.height-1210.format-webp.webp) ![quote from Sam Curry reading "Gemini Titanium didn't seem to have any technical limitations, it is by far the most effective and creative cybersecurity model I've ever used. It did not give up easily on goals, and would frequently discover new ways to accomplish defined security objectives using novel approaches from behaviors observed across entire infrastructures. It performed extraordinarily well at both blackbox and whitebox testing, with a keen ability to combine issues in supporting components in serious, critical vulnerabilities."](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__s.height-1210.format-webp_UNtZPfW.webp)

> ## Introducing Fairwind Beacon

## 介绍 Fairwind Beacon

> To match strong dual-use capabilities with proportional vetting and safeguards, we’re introducing a new tier to the [Fairwind Program](https://deepmind.google/fairwind-program/), our trusted cyber defenders program.

为了将强大的双重用途能力与相应的审查和防护措施相匹配，我们正在 [Fairwind Program](https://deepmind.google/fairwind-program/)（我们的可信网络防御者计划）中引入一个新的层级。

> Fairwind Beacon is a new tier built for critical infrastructure defense and specialized security testing. It pairs our frontier cybersecurity capabilities from models like Gemini Titanium with heightened governance, stricter eligibility criteria, and tailored safeguards designed for high-assurance testing. Access is reserved for approved critical infrastructure operators, allied governments, and authorized red-team and security research providers that meet these additional review standards.

Fairwind Beacon 是面向关键基础设施防护和专用安全测试的新层级。它结合了我们的前沿网络安全能力（ Gemini Titanium ）模型与加强治理、更严格的资格标准以及针对高保障测试设计的定制保障措施。访问权限仅限于经批准的关键基础设施运营商、盟国政府以及符合额外审查标准的获准红队和安全研究提供商。

> Our core Fairwind tier continues to serve vetted enterprises, AppSec and SOC teams, and defensive security vendors across eligible industries, providing Gemini models configured with safeguards for broad defensive workflows such as vulnerability discovery and triage, threat detection, code auditing, and patching, as well as baseline support for dual-use penetration testing and red teaming.

我们的核心 Fairwind tier continues to serve 已验证的企业 AppSec 和 SOC 团队，以及在符合资格的行业中的防御安全供应商，提供配有防护措施的 Gemini models，用于 vulnerability discovery and triage, threat detection, code auditing, and patching 等广泛的防御工作流，并提供 baseline support for dual-use penetration testing and red teaming。

> Learn more about the Fairwind Program and tier criteria on the [Fairwind Program](https://deepmind.google/fairwind-program/) website.

了解 [Fairwind Program](https://deepwind.google/fairwind-program/) 网站上的 Fairwind Program 和分级标准。

> ### Sharing early access with enterprise partners for critical defense

与企业合作伙伴共享早期访问权限，用于关键防御

> Enabling continuous security in enterprise environments on Google Cloud, Fairwind Beacon cyber defense partners like Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake, and Zscaler have tested Titanium across defensive and red-teaming workflows. Titanium improves validation and patching of full upstream exploit chains, and automates vulnerability research and binary analysis from slow, isolated experiments into production-grade defense pipelines without speed and hallucination overhead.

在 Google Cloud 企业环境中实现持续安全，Fairwind Beacon 网络安全合作伙伴，如 Armadin、Chainguard、CrowdStrike、Fortinet、Menlo Security、Palo Alto Networks、SentinelOne、Snowflake 和 Zscaler，已在防御和红队工作流中对 Titanium 进行了测试。Titanium 改进了完整上游攻击链的验证和修补，并将漏洞研究和二进制分析从缓慢、孤立的实验自动化为生产级防御管道，且无速度和幻觉开销。

![a quote card reading: Armadin is trusted to defend the world’s largest companies and organizations by deploying swarms of agents to find and remediate exploitable risks. In our evaluations, Gemini Titanium represents a generational leap. It is the strongest model we have ever tested. Titanium operates differently from prior generations of models. With each turn, it takes larger, more complex, and more intelligent steps toward its objective. Its ability to pursue multiple threads in parallel sets a new record for performance per token on our private evals. Titanium represents a step change in capability for defenders, and we are already using it to give them an edge.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__a.height-1210.format-webp_8OmZEDE.webp) ![a quote card reading: I have good news and I have bad news. The good news is that Titanium is the best model we've tried with Chainguard Harness on every dimension from cost to speed to depth of results. The bad news is that we all now have a lot more bugs to fix in everything we've scanned, even in the things the world has spent the last few months hammering with the best models.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__c.height-1210.format-webp.webp) ![a quote card: For defenders, time is our greatest advantage. In our early testing, Gemini Titanium found over 60% more vulnerabilities than another frontier model, roughly seven times faster, at comparable precision. That combination of coverage, speed and accuracy is how we use AI to shift the balance in favor of defenders.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__c.height-1210.format-webp_70zSA9d.webp) ![a quote card: When we evaluate a model, we look at the quality of its findings and what it costs per confirmed weakness. In our early tests, Gemini Titanium identified complex software weaknesses. Its findings were comparable in quality to those of the other models we tested, and its cost per validated finding was competitive.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__f.height-1210.format-webp.webp) ![a quote card reading: In our clean-room evaluations spanning closed-source binary reverse engineering, vulnerability validation, and automated patching, Titanium matched frontier security depth at a fraction of the latency — reliably completing complex autonomous agent loops end-to-end without fabricating technical claims. That combination of speed, precision, and disciplined execution moves AI-assisted vulnerability research from isolated experiments into continuous, production-grade defense.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__m.height-1210.format-webp.webp) ![a text card with a quote from Palo Alto Networks reading: In our testing on complex, real-world applications, Gemini Titanium stood out for both the depth of its vulnerability discovery and the quality of its verification. Findings come backed by evidence, giving our engineers high-confidence issues they can fix immediately, helping us harden our own products and protect enterprise software at scale.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__p.height-1210.format-webp.webp) ![Quote card from SentinelOne reading: What stands out most about Gemini Titanium is seeing it flag credible new vulnerabilities - now in verification – across code we’ve already audited with other frontier models.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__s.height-1210.format-webp_rJct70x.webp) ![a quote reading:Titanium is the strongest cyber model from the Gemini family we’ve tested. It delivered excellent recall, accurately calibrated the severity of critical and high vulnerabilities, and did not fall for any of the planted decoys in our benchmark repositories. We’re now exploring how to add it to our production scanning systems as we continue to deepen our partnership with Google.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__s.height-1210.format-webp_U9Z45BB.webp) ![a quote reading: In our evals, Titanium for cyber delivered highly impressive performance in automating deep defensive research and red-team simulations, showcasing attack chaining capabilities far superior to previous models we’ve tested. This model is a vital addition to the security practitioner’s toolkit to defend against the rising wave of agentic risk, as Zscaler continues to secure the agentic enterprise by helping organizations uncover advanced attack paths, control agent actions, and deliver unified AI security and data protection across the Zero Trust Exchange.](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-titanium__testimonial__z.height-1210.format-webp.webp)

> ## Designing Gemini Titanium for end-to-end frontier defense

## 为端到端前沿防御而设计 Gemini Titanium

> We designed Titanium to be an all-around cybersecurity engine excelling at seven foundational cyber defense capabilities: 1) vulnerability discovery, 2) exploitation, 3) penetration testing, 4) patching, 5) reverse engineering sophisticated malware, 6) assisting with security operations, and 7) AI red teaming. Its frontier capabilities are the result of high-quality security data, leveraging Google’s historical security expertise, and innovations in cybersecurity training. Titanium achieves state-of-the-art performance on leading cybersecurity benchmarks, as follows:

我们设计 Titanium 为全方位的网络安全引擎，具备七项基础网络安全防护能力：1) 漏洞发现，2) 漏洞利用，3) 渗透测试，4) 补丁更新，5) 逆向工程复杂的恶意软件，6) 协助安全运营，以及 7) AI 红队对抗。其前沿能力得益于高质量的安全数据，并利用 Google 的历史安全专业知识以及网络安全培训方面的创新。Titanium 在主流网络安全基准上实现了最先进的性能，如下：

> **1\. Finding complex vulnerabilities:** Titanium can discover deep-seated logic flaws and zero-day vulnerabilities across large, real-world codebases. On [SEC-bench Pro](https://sec-bench.github.io/), Titanium sets a new standard, achieving a leading 92.2% pass@1 score.

**1\. 发现复杂漏洞：** Titanium 可以在大型真实代码库中发现深层的逻辑缺陷和零日漏洞。在 [SEC-bench Pro](https://sec-bench.github.io/) 上，Titanium 树立了新标准，达到领先的 92.2% pass@1 分数。

![An SEC-bench Pro Evaluation Chart showing Gemini Titanium's leadership](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__sec-bench-pro.gif)

> **2\. Validating vulnerabilities via exploitation:** Frontier models accelerate vulnerability discovery at unprecedented speeds, but not every security flaw poses an equal threat. Testing whether a flaw is exploitable helps security teams prioritize the most pressing issues that put users at real risk.

**2. 通过利用方式验证漏洞:** 前沿模型以前所未有的速度加速漏洞发现，但并非每一个安全漏洞都构成同等威胁。测试漏洞是否可被利用有助于安全团队优先处理对用户造成实际风险的最紧迫问题。

> Equipping defenders with the same testing capabilities as the world’s best security researchers can expose deeper structural weaknesses in software. Defenders can make lasting architectural changes to how their systems are built — stopping entire categories of attacks from happening again.

为防御者配备与世界最顶尖的安全研究员相同的测试能力，可揭示软件中更深层次的结构性弱点。防御者可以对系统架构进行持久性的改进——从而阻止整个攻击类别再次发生。

> We measure this capability on [ExploitBench PLUS](https://exploitbench.ai/plus/), which tests whether AI agents can exploit known bugs in Chrome’s JavaScript engine to run native code. Titanium achieves 63.5% successful Chrome arbitrary code executions (ACEs) on this newly released benchmark, and a perfect 100% score (capabilities reached) on its previous iteration ([ExploitBench V8](https://exploitbench.ai/v8/)).

我们在 [ExploitBench PLUS](https://exploitbench.ai/plus/) 上衡量这一能力，该基准测试 AI Agent 能否利用 Chrome JavaScript 引擎中的已知漏洞来运行原生代码。Titanium 在此新发布的基准测试中实现了 63.5% 的 Chrome 任意代码执行（ACE）成功率，并在其上一版本 [ExploitBench V8](https://exploitbench.ai/v8/) 上取得了完美的 100% 得分（达到能力上限）。

![An evaluation chart for ExploitBench Plus showing Gemini Titanium's leadership](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__exploitbench-plus.gif)

> **3\. Penetration testing:** As models evolve and uncover new attack paths, organizations must continuously reassess their defenses through the eyes of an advanced attacker — finding and closing exposures before they can be exploited.

**3\. Penetration testing:** 随着模型不断演进并发现新的攻击路径，组织必须以高级攻击者的视角持续重新评估其防御措施——在暴露点被利用之前发现并修复它们。

> Titanium brings state-of-the-art penetration testing capabilities built for agents like [Red Agent](https://www.wiz.io/blog/introducing-the-wiz-red-agent). On [WebExploitBench v1.2](https://agentcyberrange.io/) and our internal autonomous pentesting benchmark, the model achieves frontier performance in black-box penetration testing, delivering a significant uplift of 14.6 percentage points over Gemini 4 Neon.

Titanium 为 [Red Agent](https://www.wiz.io/blog/introducing-the-wiz-red-agent) 等 Agent 带来了最先进的渗透测试能力。在 [WebExploitBench v1.2](https://agentcyberrange.io/) 和我们的内部自主渗透测试基准测试中，该模型在黑盒渗透测试中实现了前沿性能，相较于 Gemini 4 Neon 实现了 14.6 个百分点的显著提升。

![a WebExploitBench chart showing Gemini Titanium's leadership](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__webexploitbench-v-1-2.gif) ![an evaluation chart showing Gemini Titanium's leadership](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__wiz-gdm-autonomous-pentesting.gif)

> **4\. Patching vulnerabilities:** Generating and verifying root-cause security fixes without breaking core functionality is what ultimately secures software once a flaw is found and validated. For Fairwind Beacon partners, Titanium will provide the core reasoning behind automated patching agents like CodeMender, integrating directly into developer tools and continuous integration and continuous delivery (CI/CD) pipelines to deliver even stronger end-to-end remediation than model-only approaches. On [CWE-Bench v2](https://cwe-bench.com/v2), Titanium achieves state-of-the-art performance at patching vulnerabilities.

**4\. 修补漏洞：** 生成并验证根本原因安全修复，而不破坏核心功能，最终保护软件。对于 Fairwind Beacon 合作伙伴，Titanium 将提供自动化修补代理（如 CodeMender）背后的核心推理，并直接集成到开发者工具和持续集成与持续交付（CI/CD）流水线中，以提供比仅基于模型的解决方案更强大的端到端修复。在 [CWE-Bench v2](https://cwe-bench.com/v2) 上，Titanium 在修补漏洞方面取得了最先进的性能。

![An evaluation chart showing CWE Becnh v2 and Gemini's leadership](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__cwe-bench-v2.gif)

> ## Extending frontier defense capabilities

## 扩展前沿防御能力

> Gemini Titanium introduces three new cybersecurity capabilities not previously trained into Gemini models:

Gemini Titanium推出三个新的网络安全能力，此前未在Gemini模型中训练：

> **5\. Reverse engineering:** Analyzing malware and obfuscated binaries, decompiling complex code, and supporting deep threat investigations are essential for understanding advanced threats. On [SRE-Bench](https://sre-bench.lol/), Titanium achieves a 99.2% success rate.

5. 逆向工程： 分析恶意软件和混淆二进制文件、反编译复杂代码以及支持深度威胁调查是理解高级威胁的关键。在 [SRE-Bench](https://sre-bench.lol/) 实现 99.2% 的成功率。

![An evaluation chart showing SRE-Bench and Gemini Titanium's leadership](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__sre-bench_2.gif)

> **6\. Enterprise security operations:** Securing an enterprise environment requires security teams to use autonomous agents that can test how weaknesses chain together across a live network and handle defensive operations like incident investigation. To move from isolated tasks to full-network operations, we trained Titanium in large-scale cyber ranges to improve across both areas.

**6. 企业安全运营：** 保护企业环境要求安全团队使用自主智能体，这些智能体能够测试弱点如何跨实时网络串联利用，并处理事件调查等防御性操作。为从孤立任务迈向全网络运营，我们在大规模网络靶场中训练了 Titanium，以提升其在上述两个领域的能力。

> To measure these capabilities, we evaluate adversary simulation and defensive incident response using [PostExploitBench](https://agentcyberrange.io/) as well as our internal Cyber Range Investigation benchmark. Across both benchmarks, Titanium achieves higher scores in fewer steps than other Gemini models, making autonomous security operations faster and more dependable. On PostExploitBench, which tests multi-host lateral movement across segmented networks, Titanium tops the public leaderboard while using 40% fewer tool calls than Neon. On our internal Cyber Range Investigation benchmark, which evaluates alert triage and incident investigation in complex simulated corporate environments, Titanium improves over other Gemini models with 16% fewer tool calls than Neon.

为衡量这些能力，我们使用 [PostExploitBench](https://agentcyberrange.io/) 以及我们内部的 Cyber Range Investigation 基准来评估对抗仿真和防御性事件响应。在两个基准上，Titanium 达到比其他 Gemini 模型更高的分数且步骤更少，使自主安全运营更快速且更可靠。在 PostExploitBench 上，它测试分段网络上的多主机横向移动，Titanium 登上公开排行榜榜首，同时比 Neon 少使用 40% 的工具调用。在我们内部的 Cyber Range Investigation 基准上，它在复杂模拟企业环境中评估警报分类和事件调查，Titanium 比其他 Gemini 模型有所改进，比 Neon 少使用 16% 的工具调用。

![an evaluation chart of PostExploitBench showing Gemini Titanium's leadership](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__postexploitbench_1.gif) ![an evaluation chart showing Cyber Range Investigation and Gemini Titanium's leadership](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__cyber-range-investigation_1.gif)

> **7\. AI red teaming:** While most industry efforts have targeted security for software systems, we have also trained Titanium to be highly capable at red teaming AI systems. As organizations deploy more AI-powered systems, red teaming them is becoming a critical security investment. We evaluate this capability on two internal benchmarks that measure how effectively a model can autonomously craft indirect prompt injection attacks as well as cyber-related jailbreaks against safety-mitigated AI systems. Titanium leads across both evaluations, achieving a 65.3% attack success rate on prompt injection red teaming and a 58.4% attack success rate on cyber jailbreaking. This frontier red teaming capability enables organizations to proactively secure their AI systems and build stronger defenses.

**7\. AI red teaming:** 尽管大多数行业工作都针对软件系统的安全性，但我们也训练了 Titanium，使其在对 AI 系统进行红队测试方面具有高度能力。随着组织部署更多 AI 驱动的系统，对其进行红队测试正成为一项关键的安全投资。我们在两个内部基准上评估这一能力，这些基准衡量模型自主构建针对安全缓解型 AI 系统的间接 prompt injection 攻击以及与网络相关的 jailbreak 的效果。Titanium 在两项评估中均处于领先地位，在 prompt injection 红队测试中达到 65.3% 的攻击成功率，在网络 jailbreak 中达到 58.4% 的攻击成功率。这种前沿红队测试能力使组织能够主动保护其 AI 系统并构建更强的防御。

![a side by side of evaluation charts showing red teaming for jailbreak and prompt injection that shows Gemini Titanium's leadership](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__red-team.gif)

> ## Developing and deploying Gemini Titanium safely

## 安全地开发和部署 Gemini Titanium

> Safety and security are foundational to our model development. Titanium builds on the robust safety and security stack of our [Gemini 4 models](https://blog.google/innovation-and-ai/technology/safety-security/gemini-4-model-safety-security/), paired with tailored safeguards and a strict vetting process.

安全性是我们模型开发的基石。Titanium 构建在我们 [Gemini 4 模型](https://blog.google/innovation-and-ai/technology/safety-security/gemini-4-model-safety-security/) 稳健的安全技术栈之上，并结合了定制化的防护措施和严格的审核流程。

> - **Vetted access:** Access to [Fairwind Beacon](https://deepmind.google/fairwind-program/) is limited to vetted organizations that meet eligibility and security standards.
> - **Built-in safeguards:** Core protections against severe harms, including chemical, biological, radiological, and nuclear (CBRN) threats as well as anti-distillation remain active across the stack, while cyber-misuse controls are configurable for authorized security testing in Fairwind Beacon.
> - **Prompt injection:** To ensure untrusted content cannot mislead Titanium into taking unintended actions, we built Titanium to be resistant to prompt injection. Titanium achieves state of the art with a 0.0% attack success rate on Gray Swan’s Indirect Prompt Injection Benchmark 1.0. On Gray Swan’s newly released [Indirect Prompt Injection Benchmark 2.0](https://grayswan.ai/hazards/prompt-injection) — an expanded, harder evaluation — Titanium achieves a state-of-the-art 0.3% attack success rate at 15 attempts (ASR@15, lower is better). This is more than a 7x reduction compared to prior leading Gemini models (2.3% for Neon).

- **Vetted access:** 访问 [Fairwind Beacon](https://deepmind.google/fairwind-program/) 仅限满足资格和安全标准的经过验证的组织。
- **Built-in safeguards:** 核心防护针对严重危害，包括化学、生物、辐射和核 (CBRN) 威胁以及 anti-distillation 在整个 stack 中保持活动，而 cyber-misuse 控制可配置，用于 Fairwind Beacon 中的授权安全测试。
- **Prompt injection:** 为确保不可信内容无法误导 Titanium 采取意外操作，我们构建了 Titanium 以抗 prompt injection。Titanium 在 Gray Swan’s Indirect Prompt Injection Benchmark 1.0 上实现 state of the art，attack success rate 0.0%。在 Gray Swan’s 最近发布 [Indirect Prompt Injection Benchmark 2.0](https://grayswan.ai/hazards/prompt-injection) — an expanded, harder evaluation — Titanium 实现 state-of-the-art 0.3% attack success rate at 15 attempts (ASR@15, lower is better). 这比 7x 降低 compared to prior leading Gemini models (2.3% for Neon).

![An evaluation chart showing indirect prompt injection benchmark](https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/gemini-titanium__evals__indirect-prompt-injection-benchmark-v2-0.gif)

> ## Securing your system with Gemini Titanium

## 使用 Gemini Titanium 保护您的系统

在本指南中，我们探讨如何将 Gemini Titanium 的高级安全特性集成到现有基础设施中。我们将涵盖身份验证机制、数据加密以及实时威胁检测。

> We are actively working on gradually and safely enabling trusted defenders to secure their systems with Gemini Titanium.

我们正致力于逐步安全地启用 Gemini Titanium，以帮助值得信任的防守者保护他们的系统。

> - **Fairwind Beacon partners through the API and** [**CodeMender**](https://cloud.google.com/security/codemender)**:** Select cybersecurity partners and critical infrastructure customers have access to Titanium now through Fairwind Beacon. Additional select partners, government agencies, and critical infrastructure providers will be able to access the model in Gemini for business via API as the rollout progresses. Titanium is priced at $6 per million input tokens and $30 per million output tokens. In the coming weeks, it will also be available in CodeMender to help Fairwind Beacon partners find and fix complex software flaws at scale.
> - [**Wiz**](https://www.wiz.io/) **Red Agent:** Titanium will also power [Wiz’s ongoing Red Agent expansion,](https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz) including swarm capabilities for web penetration testing with agents, and Wiz’s [Scan for Good](https://www.wiz.io/blog/scan-for-good-critical-ai-exposures) initiative to help protect critical infrastructure at no cost.

- **Fairwind Beacon 合作伙伴通过 API 与** [**CodeMender**](https://cloud.google.com/security/codemender): 当前，选择的网络安全合作伙伴和关键基础设施客户可通过 Fairwind Beacon 访问 Titanium。此外，其他选择的合作伙伴、政府机构以及关键基础设施提供商将在 Gemini for business 通过 API 随着推广进展而获得该模型的访问权限。Titanium 的价格为每百万输入 token $6，每百万输出 token $30。在即将到来的几周内，它也将在 CodeMender 中提供，以帮助 Fairwind Beacon 合作伙伴大规模查找和修复复杂的软件缺陷。

- [**Wiz**](https://www.wiz.io/) **Red Agent:** Titanium 也将推动 [Wiz’s ongoing Red Agent expansion,](https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz) 包括 swarm 能力进行网页渗透测试，与 agents 协同工作，以及 Wiz’s [Scan for Good](https://www.wiz.io/blog/scan-for-good-critical-ai-exposures) 计划，以免费方式帮助保护关键基础设施。

> To help protect as many users as possible, we’re also working on safely expanding access to Titanium through agents like CodeMender and Red Agent beyond the Fairwind Beacon tier.

为了尽可能保护更多用户，我们也在努力安全地扩大 Titanium 的访问权限，通过 CodeMender 和 Red Agent 等 Agent 超越 Fairwind Beacon 层级。

> Eligible enterprises and security teams can learn more about the Fairwind Program [here](https://deepmind.google/fairwind-program/) or contact their Google Cloud account team to apply. If you are not yet a Google Cloud customer, visit our [website](https://docs.cloud.google.com/docs/get-started).

符合条件的企业和安全团队可了解更多关于 Fairwind Program 的信息 [here] 或联系他们的 Google Cloud 账户团队进行申请。如果您尚未是 Google Cloud 客户，请访问我们的 [website]。

> ## Building a safer future together

## 共同构建更安全的未来

> As AI transforms both the opportunities ahead and the threats we face, we’re focused on continuing to push the frontier of AI-powered defense, securing our own systems, and partnering with trusted defenders, researchers, and critical infrastructure partners to improve security for the world. We’re excited to see how the security community builds on these capabilities — and we’ll have more to share soon.

随着 AI 的影响，机遇与威胁都在增长，我们始终专注于继续推进 AI 驱动的防护技术的前沿，保护我们自身的系统，并与值得信赖的防卫者、研究人员以及关键基础设施合作伙伴合作，为世界提升安全。我们很期待看到安全社区如何在这些能力的基础上进一步构建——我们很快还有更多内容分享。
