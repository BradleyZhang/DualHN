---
title: 'AI攻击工具正在对技术债务追加保证金'
date: 2026-12-17T10:15:10+08:00
draft: false
source: "Hacker News"
originalTitle: 'AI Attack Tools are Making Margin Calls on Tech Debt – Krebs on Security'
originalUrl: "https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/"
hnUrl: ""
points: 
comments: 
---

> The recent proliferation of easy to use AI-based cyberattack platforms has unleashed a torrent of data breaches and tech outages across corporate America and the U.S. government in recent weeks. Security experts warn these attack platforms help to streamline and speed up intrusions, and that cybercriminals are finding rampant success with them not by exploiting novel “zero-day” vulnerabilities but by rapidly pinpointing where organizations have buried their infosec skeletons.

近期易于使用的基于人工智能的网络攻击平台的快速扩散，引发了过去几周在美国企业和美国政府范围内的大量数据泄露和技术中断。安全专家警告，这些攻击平台有助于简化并加速入侵，并且黑客正通过迅速定位组织内部隐藏的信息安全基础设施而非利用新颖的 zero-day 漏洞取得成功。

> The FBI recently joined many security firms in [warning](https://www.ic3.gov/PSA/2026/PSA261205) about a spike in automated attacks from **ARTEX**, an AI-based autonomous penetration testing tool first released on GitHub in July 2026. ARTEX’s developer pulled the code offline in October after media reports identified its use in a growing number of cyber intrusions, but by that time the code had already been incorporated or “forked” into several dozen open-source copycat variants, with names like **CyberStrikeAI** and **Cairn**.

FBI 最近加入了许多安全公司，[警告](https://www.ic3.gov/PSA/2026/PSA261205) 关于 **ARTEX** 导致的自动化攻击激增，而 **ARTEX** 是一种基于 AI 的自主渗透测试工具，于 2026 年 7 月首次发布在 GitHub 上。ARTEX 的开发人员在媒体报道识别出该工具已被用于日益增长数量的网络入侵之后，于 10 月将代码下线；但到那时，代码已被纳入或 “forked” 到数十个开源仿制变体，其名称如 **CyberStrikeAI** 和 **Cairn**。

> Experts say ARTEX and its ilk work by rapidly finding and chaining together multiple low-level misconfigurations, vulnerabilities, and exposed credentials to gain administrative control over a target. Using these platforms requires little to no technical sophistication, apart from connecting them to accounts at large language model (LLM) providers — particularly China-based LLMs that have fewer (or at least more pliable) guardrails restricting what users can do on their platforms.

专家表示，ARTEX 及同类工具通过快速查找并串联多个低级别错误配置、漏洞和泄露的凭证，从而获取目标的管理员控制权。使用这些平台几乎不需要任何技术门槛，只需将其连接到大语言模型（LLM）供应商的账户即可 —— 特别是中国的 LLM，它们针对用户在平台上的操作限制较少（或至少限制更为宽松）。

> Using natural language instructions, attackers can simply tell ARTEX what to attack or what they’re after, and the platform will spin up multiple AI “agents” that try to achieve that goal by aggressively probing the target and any of its suppliers and partners for known security weaknesses and exposed secrets. This rather “noisy” activity can include exploiting unpatched systems, brute-force “password spraying” attacks to break into online accounts, and poring over all public code commits made by employees at the targeted app, website or network in the hunt for leaked API keys.

攻击者可以使用自然语言指示 ARTEX 要攻击什么或他们想要的目标， 平台会启动多个 AI “agents” 积极探测目标及其供应商和合作伙伴的已知安全弱点和暴露的 API 密钥。 这种相对“噪音”活动可能包括利用未打补丁系统、 进行暴力破解 （brute-force） 密码喷射 （password spraying） 攻击以破入在线账户， 以及检查目标应用、网站或网络中所有公开的代码提交， 寻找员工泄露的 API 密钥。

> According to the FBI, ARTEX excels at “identifying and exploiting peripheral systems receiving less security attention than flagship applications, including partner and supplier portals, mobile backends, employee applications, sales-support systems, legacy services, third party integrations, and applications created across different business units.”

根据 FBI，ARTEX 擅长“识别并利用安全关注度低于旗舰应用程序的外围系统，包括合作伙伴和供应商门户、移动后端、员工应用程序、销售支持系统、遗留服务、第三方集成以及跨不同业务单元创建的应用程序。”

> There is a phrase in the lexicon of information security called “tech debt” that aptly describes why these autonomous attack platforms are having so much success right now. Put simply, tech debt is the accumulation and continued use of outdated IT infrastructure that is unpalatably expensive and/or inconvenient to replace. It describes a pattern of “security by obscurity” that involves hiding and limiting access to all of the IT stuff that’s woefully insecure, often while repeatedly kicking the can down the road on a variety of important security initiatives.

信息安全领域有一个术语，即“tech debt” （技术债务），它准确地说明了这些自主攻击平台为何现在如此成功。简单来说，tech debt （技术债务）是对过时 IT 基础设施的积累及其持续使用，这些设施更换起来极其昂贵且/或不便。它描述了一种 “security by obscurity” （隐蔽安全）的模式，即隐藏并限制对所有 IT 设备的访问，这些设备极其不安全，往往在多个重要安全项目上不断推诿。

> Tech debt often flows from a failure to revisit critical security assumptions made eons ago in Internet time, such as the amount of resources an attacker would likely need to exploit security gaps, or the likelihood of certain types of cyberattacks. But as the FBI explained in its warning, tools like ARTEX provide robust automation for the time-consuming phases of attacks — vulnerability enumeration and exploitation — meaning that even small shoestring-budget threat groups can now run concurrent intrusion campaigns at a scale previously unavailable to them.

技术债往往源于未能重新审视很久以前（按互联网时间计算）做出的关键安全假设，例如攻击者利用安全漏洞可能需要的资源量，或特定类型网络攻击发生的可能性。但正如 FBI 在其预警中所解释的，ARTEX 等工具为攻击中耗时的阶段——漏洞枚举和利用——提供了强大的自动化能力，这意味着即使是预算有限的小型威胁组织，现在也能大规模开展并发入侵活动，而这在以前是难以企及的。

> **Patrick Gray**, co-host of the **Risky Business** podcast, put it succinctly in [a recent show](https://risky.biz/RB859/) that examined a spate of ARTEX-fueled breaches, noting that tons of organizations are still laboring under the delusion that it would take an entire army of attackers, nation-state level resources, and incredible persistence to break their security.

**Patrick Gray**, co-host of the **Risky Business** podcast, 他简洁地表示在 [a recent show](https://risky.biz/RB859/) that examined a spate of ARTEX-fueled breaches, noting that tons of organizations are still laboring under the delusion that it would take an entire army of attackers, nation-state level resources, and incredible persistence to break their security.

> “I think there’s a lot of chickens coming home to roost,” Gray said. “I think for too long people really have relied on the fact that there aren’t enough man hours in the underground to go and exploit everything, and AI changes that.”

格雷说：“我认为有很多鸡正在回家归巢。” “我认为太久了人们真的依赖于地下没有足够的人力工作小时去剥削一切这一事实，而 AI 改变了这一点。”

> Many of these attack frameworks lack basic authentication features and are wide open to anyone who wishes to abuse them. Security firms report that they are increasingly finding wildly different types of threat actors conducting attack campaigns at the same time from the same hosts, which can muddy the waters and make correctly attributing cyberattacks more challenging.

许多此类攻击框架缺乏基础认证功能，对任何意图滥用者完全敞开。安全厂商报告称，他们发现越来越多截然不同类型的威胁行为体同时从同一主机发起攻击行动，这会混淆视听，使网络攻击归因变得更加困难。

> “There are overlaps right now between the tools, the models, and the actors,” said **Chris Krebs**, former director of the Cybersecurity and Infrastructure Security Agency (CISA), in an interview with KrebsOnSecurty \[no relation\].

“当前，工具、模型和行动者之间存在重叠，”**Chris Krebs** 在一次 KrebsOnSecurty \[无关联\] 的采访中说，他是 Cybersecurity and Infrastructure Security Agency (CISA) 的前局长。

> “A Chinese criminal group might be using the exact same operational setup as an MSS actor \[China’s Ministry of State Security\], so that their workflow and everything about it are going to be substantially the same as a state actor,” Krebs said. “There are a lot of people doing these attacks that don’t have the operational security you’d typically associate with a successful cybercrime group. So they’re leaving things wide open, making notes sitting on an unsecured server, and you can see everything.”

“一个中国犯罪集团可能使用与 MSS 演员 \[China’s Ministry of State Security\] 完全相同的操作设置，因此他们的工作流程以及所有细节都将与国家行为者相当相似，”Krebs 说。 “有很多人们进行这些攻击，但他们并没有通常与成功的网络犯罪集团相关联的操作安全性。因此他们留下一切都敞开，在未保护的服务器上保存笔记，而且你可以看到所有东西。”

> In late October, KrebsOnSecurity spoke with **Snorre Fagerland**, founding researcher with the security firm **NorForge**, as he pointed out several web-based panels for the Cairn exploitation framework that were openly accessible (Fagerland’s research was [first covered](https://www.reuters.com/legal/government/how-one-hacker-used-ai-agents-few-thousand-dollars-break-into-scores-sites-2026-10-19/) by Reuters). The homepage of each attack tool featured multiple projects or prior tasks set by users of the platform, and each of these could be viewed to see the various steps and logic that the platform’s AI agents followed to accomplish the requested task or “goal.”

10 月下旬，**KrebsOnSecurity** 采访了安全公司 **NorForge** 的创始研究员 **Snorre Fagerland**，他指出了多个 **Cairn** 攻击框架基于 Web 的控制面板处于公开可访问状态（Fagerland 的研究[最早由 Reuters 报道](https://www.reuters.com/legal/government/how-one-hacker-used-ai-agents-few-thousand-dollars-break-into-scores-sites-2026-10-19/)）。每个攻击工具的主页均展示了多个项目或平台用户设定的历史任务，点击查看即可看到该平台 **AI agents** 为完成请求的任务或“目标”所遵循的各个步骤和逻辑。

> [![](https://krebsonsecurity.com/wp-content/uploads/2026/12/Cairn-tasks.png)](https://krebsonsecurity.com/wp-content/uploads/2026/12/Cairn-tasks.png)

[![](https://krebsonsecurity.com/wp-content/uploads/2026/12/Cairn-tasks.png)](https://krebsonsecurity.com/wp-content/uploads/2026/12/Cairn-tasks.png)

> The landing page of a Cairn attack framework in late October, showing multiple different cybercrime tasks. Click to enlarge.

2024 年 10 月下旬 Cairn 攻击框架的登录页面，显示多种不同的网络犯罪任务。点击放大。

> “These tasks trigger multiple workers to solve problems like, ‘How can I compromise this webpage?,’ and they would all then try to solve that in different ways and post their findings to an internal blackboard of sorts that they’d use to keep each other up to date,” Fagerland said, describing an attack panel powered by Cairn.

这些任务会触发多个 Worker 来解决诸如“我要如何攻破这个网页？”之类的问题，它们会尝试用不同的方式来解决该问题，并将发现发布到一种内部“黑板”上，以此相互同步进度，”Fagerland 在描述由 Cairn 驱动的攻击面板时说道。

> We can see this information sharing process in action in the screenshot below, with the blue rectangles representing “facts” about the target that the platform’s agents were able to uncover in their quest to reach their goal — which in this case was to steal payment card data from a financial services company based in Singapore.

我们可以在下方截图中看到该信息共享过程的实际运行情况，蓝色矩形代表平台的 Agent 在追求目标的过程中所挖掘出的关于目标的 “facts” —— 在此案例中，目标是从一家总部位于 Singapore 的金融服务公司窃取支付卡数据。

> [![](https://krebsonsecurity.com/wp-content/uploads/2026/12/cairn-cc-task.png)](https://krebsonsecurity.com/wp-content/uploads/2026/12/cairn-cc-task.png)

[![https://krebsonsecurity.com/wp-content/uploads/2026/12/cairn-cc-task.png](https://krebsonsecurity.com/wp-content/uploads/2026/12/cairn-cc-task.png)]

> A Cairn attack harness being used to steal payment card data. Click to enlarge.

一个 Cairn attack harness 被用于盗取支付卡数据。点击查看大图。

> “Now, if you create a new project in this dashboard, you are essentially the king of the agents,” Fagerland explained. “You define what you want and the agents do their damnedest to make that happen.”

“现在，如果你在这个仪表盘中创建一个新项目，你本质上就是 Agent 的主宰，”Fagerland 解释道。“你定义需求，Agent 会竭尽全力将其变为现实。”

> These “agentic” attack platforms also increasingly are being used to exploit newly patched security vulnerabilities, and they are massively shortening the window of time that organizations have to apply critical security updates before those flaws are exploited widely. On December 11, the security firm **Infrawatch** [described](https://infrawatch.com/blog/artex-us-government-servers-nemesiis) how a Chinese-speaking threat actor using ARTEX planted working backdoor “web shells” on 81 U.S. government servers, granting the attackers remote control over these servers in under 13 hours by exploiting a vulnerability ([CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)) that Microsoft had [just patched](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/) 24 hours earlier.

这些“智能体化”攻击平台也正被越来越多地用于利用新修补的安全漏洞，它们大幅缩短了组织在关键安全更新广泛被利用前应用补丁的时间窗口。12 月 11 日，安全公司 **Infrawatch** [披露](https://infrawatch.com/blog/artex-us-government-servers-nemesiis)了一名讲中文的威胁行为体如何利用 ARTEX 在 81 台美国政府服务器上植入了可工作的后门“Web Shell”，在微软[刚刚修补](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/)该漏洞 ([CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)) 24 小时后，攻击者便在 13 小时内获得了对这些服务器的远程控制权。

> The Internet infrastructure monitoring firm **Censys** [reports](https://censys.com/blog/nemesiis-cve-2026-142748-technical-analysis/) that it found nearly 1.5 million Internet-facing Microsoft servers vulnerable to this attack, and that only a low single-digit percentage of servers reporting identifiable build numbers showed a patched build the day after Microsoft released a security update for the flaw.

互联网基础设施监测公司 **Censys** [报告](https://censys.com/blog/nemesiis-cve-2026-142748-technical-analysis/) 称，它发现近 150 万台面向互联网的 Microsoft 服务器易受此次攻击，并且，在报告可识别构建版本的服务器中，仅有低个位数百分比的服务器在 Microsoft 发布针对该漏洞的安全更新次日显示出已修补的构建版本。

> **Chris Ueland** is co-founder and CEO of [Hunt Intelligence](https://hunt.io/), a cybersecurity firm that has been ingesting the report logs and data from ARTEX attack platforms and others like it, and then tracking whether those attacks accomplished their assigned goal in the process.

**Chris Ueland** 是 [Hunt Intelligence](https://hunt.io/) 的联合创始人兼 CEO，这是一家网络安全公司，一直在收集 ARTEX 攻击平台及同类平台的报告日志和数据，并追踪这些攻击在过程中是否实现了既定目标。

> Ueland said somewhere between five and ten percent of ARTEX’s targets are getting breached, and that the number of these attacks and attack platforms continues to ramp up. Ueland said Hunt has tracked nearly 12,000 unique Internet addresses associated with active ARTEX agentic platforms in the past 30 days, with a sizable increase in attack hosts just in the past week.

Ueland 说，ARTEX 的目标中有介于五到十百分之间的目标正在被攻破，并且这些攻击及其攻击平台的数量还在持续增加。Ueland 说，Hunt 在过去 30 天内跟踪了近 12,000 个与 ARTEX 活跃的代理式平台相关的唯一 Internet 地址，而在过去一周内，攻击主机的数量也显著增加。

![](https://krebsonsecurity.com/wp-content/uploads/2026/12/hunt-artex.png)

> Hunt.io says it is tracking thousands of hosts associated with active ARTEX attack platforms.

Hunt.io 称其正在追踪数千个与活跃的 ARTEX 攻击平台相关联的主机。

> Ueland said some of the more impactful breaches involving the use of tools like ARTEX have hit organizations that recently were acquired or that acquired the IT infrastructure of another company.

Ueland 表示，一些危害较大、涉及使用 ARTEX 等工具的安全入侵事件，波及了近期被收购、或收购了另一公司 IT 基础设施的组织。

> “Seems like acquisitions are a great way for ARTEX \[attackers\] to get into companies,” he said. “A lot of it involves a bunch of things that need to be chained together. It’s mostly tech debt combined with improperly scoped API keys, and then combined with supply chain weaknesses.”

“看起来收购是 ARTEX [攻击者] 渗透企业的绝佳途径，”他说。“其中大部分涉及需要串联在一起的一堆东西。这主要是技术债（tech debt）与权限范围设置不当的 API 密钥相结合，再加上供应链弱点。”

> Krebs said many organizations that have suffered intrusions at the hands of ARTEX probably don’t know it yet, and that detecting ARTEX attacks has less to do with looking for the usual “indicators of compromise” like known malicious Internet addresses and hostnames.

Krebs 表示，受 ARTEX 侵入的许多组织可能还不知道，并且，检测 ARTEX 攻击与查找通常的“indicators of compromise”如已知恶意 Internet 地址和 hostnames 没有关系。

> “You’re looking for behavior, not indicators,” he said. “Bursts of activity, speed, brute-force logins, the noisy stuff. Defenders have caught activity like this with behavioral detection before. Both sides are adapting.”

"你要找的是行为，而不是指标。"他说道。"活动的高峰、速度、暴力破解登录、那些嘈杂的东西。防御方以前用行为检测识别出过这种活动。双方都在调整。"

> This tracks with [a report](https://www.huntress.com/blog/detecting-artex-intrusions) released December 7 by the security firm **Huntress**, which found most ARTEX-driven intrusions are both uncommonly fast and noisy. Huntress said in one incident it investigated late last month, they saw an agent executing more than 270 commands in under an hour, with 82 of those happening in a single 10-minute interval.

这与 [a report](https://www.huntress.com/blog/detecting-artex-intrusions) 发布于 12月 7日 由安全公司 **Huntress**，其中发现大多数 ARTEX-driven 入侵 既异常快又吵闹。Huntress 称，在其上个月调查的某起事件中，他们看到一个 Agent 在一小时内执行了 270 commands，其中有 82 commands 在单一的 10-minute interval 内发生。

> “Across every incident the SOC has handled that we have assessed to be linked to an agentic offensive framework, what sticks out is the sheer breadth of commands and the extremely fast pacing of the incident,” the Huntress report observed, noting that organizations should be looking for “account activity spikes, disabled security tools, and unusual outbound traffic that may indicate exploitation or data exfiltration.”

“在 SOC 处理的每一起我们评估为与 agentic offensive framework 相关的安全事件中，最引人注目的是所使用的命令种类极其繁多以及事件节奏极快，”Huntress report 指出，并提醒组织应留意“账户活动激增、已禁用的安全工具以及可能表明被利用或发生数据外泄的异常出站流量。”

> Unfortunately, many organizations weighed down by tech debt are also now struggling to find help from competent cyber incident response firms, which appear to be understaffed and overwhelmed with incidents involving platforms like ARTEX. From conversations with people at many of the leading incident response companies over the past month, it is clear that hardly any of them are taking on new clients, and most are already struggling to service clients who paid retainers to have the company’s assistance on-call.

不幸的是，许多被技术债务拖累的组织现在也难以从专业的网络事件响应公司获得帮助，这些公司似乎人手不足，并且在处理涉及 ARTEX 等平台的事件中不堪重负。在过去一个月里与许多领先的事件响应公司的人员交谈后很明显，几乎没有一家公司愿意接新客户，大多数公司已经难以服务那些支付了保留费以便随时获得公司协助的客户。

> Several months of non-stop tech outages, global patch emergencies, breaches and disruptions at banks, airlines and other critical infrastructure providers have left many consumers shaken and feeling powerless. Meanwhile, experts are telling people to get used to these inconveniences, and that organizations should make every effort to reduce the number of Internet-facing devices that require defending. That last bit was a core message of a [new cyber directive](https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/) on securing AI issued by the White House on December 11, which instructs agencies to inventory and “remove any internet exposure that is not operationally necessary.”

持续数月的不间断技术故障、全球补丁应急响应，以及银行、航空公司等关键基础设施提供商接连遭遇的泄露与中断事件，令众多消费者震惊不已，倍感无力。与此同时，专家们建议大众习惯这些不便，并指出组织应竭尽全力减少需要防护的面向互联网的设备数量。这一核心观点正是白宫于 12 月 11 日发布的[关于保障 AI 安全的新网络指令](https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/)的核心内容，该指令要求各机构清点资产，并“移除任何非操作必要的互联网暴露面”。

> There is another lesson to take from all of this uncertainty: the importance of not putting all of your eggs into one basket. Take stock of and reduce your single points of failure, whether it has to do with technology, your finances, or something else that could immediately put you in a bind if it were suddenly unavailable.

从所有这些不确定性中可以得到的另一课是：不要把所有的鸡蛋放进同一个篮子里。审视并减少你的单点故障，无论它涉及技术、财务，或其他一旦突然不可用就会让你陷入困境的事物。

> Some of the world’s top financial experts are urging the same. Both Australia and New Zealand have been hit by a wave of banking outages and cyber incidents this month. Last week, New Zealand’s Reserve Bank reportedly took its website offline as a precaution against an unspecified “potential cybersecurity exploit.” According to [1news.co.nz](https://www.1news.co.nz/2026/12/11/reserve-bank-takes-website-offline-over-potential-cyber-exploit/), the Reserve Bank apologized for any inconvenience, and actually encouraged New Zealanders to consider opening accounts with a second banking provider to help minimize the impact of future disruptions.

世界顶尖的金融专家也在发出同样的呼吁。本月，澳大利亚和新西兰均遭遇了一波银行停机和网络安全事件。据报道，上周新西兰储备银行作为预防措施，因未指明的“潜在网络安全漏洞利用”而使其网站下线。根据 [1news.co.nz](https://www.1news.co.nz/2026/12/11/reserve-bank-takes-website-offline-over-potential-cyber-exploit/) 的报道，该储备银行为造成的不便道歉，并实际上鼓励新西兰人考虑在第二家银行开设账户，以帮助降低未来中断的影响。
