---
title: '美国网络安全公司Kryptos Logic提供了为Predator间谍软件提供动力的代码'
date: 2026-12-16T00:49:07+08:00
draft: false
source: "Hacker News"
originalTitle: 'Hidden Exploits'
originalUrl: "https://www.lighthousereports.com/investigation/hidden-exploits/"
hnUrl: ""
points: 
comments: 
---

> ###### December 14, 2026

###### 2026 年 12 月 14 日

> #### US cybersecurity firm Kryptos Logic provided the code which powered Intellexa’s Predator spyware. It fuelled a global hacking spree.

#### 美国网络安全公司 Kryptos Logic 提供了驱动 Intellexa 的 Predator 间谍软件运行的代码。它引发了一场全球范围的黑客攻击狂潮。

> ---

---

> *Update, December 15: This story has been revised to include a new statement and additional comment from Kryptos Logic, emailed after the story was published. The new statement can be read in full [here](https://www.lighthousereports.com/wp-content/uploads/2026/12/Statement-from-Kryptos-Logic.pdf).*

*更新，12 月 15 日：本报道已修订，新增了 Kryptos Logic 在报道发表后通过电子邮件发送的新声明和补充评论。新声明的全文可[在此处](https://www.lighthousereports.com/wp-content/uploads/2026/12/Statement-from-Kryptos-Logic.pdf)查阅。*

> ---

---

> On a Friday in May 2017, computer screens in dozens of National Health Service locations in the UK flashed red and displayed an ominous message: “Ooops, your files have been encrypted!” it read, demanding $300 in bitcoin to free them. The ransom note overtook departure boards at German railway stations. Struck by the cyber attack, Renault-Nissan was forced to halt car production at plants in France, India, Romania, and Slovenia. FedEx, hit in its Memphis and Indianapolis hubs, experienced national shipping delays.

2017 年 5 月的一个星期五，英国国民健康服务数十个地点的电脑屏幕闪烁红光，并显示出一条不祥的信息：“哎呀，您的文件已被加密！”该信息要求支付 300 美元的比特币才能解锁这些文件。这条勒索信息还占据了德国铁路车站的出发信息牌。遭受此次网络攻击后，Renault-Nissan 被迫停止其位于法国、印度、罗马尼亚和斯洛文尼亚的工厂的汽车生产。FedEx 的孟菲斯和印第安纳波利斯枢纽受到影响，导致全国范围的货运延误。

> As panic set in worldwide, American businessman Salim Neino was enroute to Venice for a vacation with his wife. Then 33 years old, he ran Kryptos Logic, a boutique cybersecurity firm based outside of Los Angeles. With the help of Marcus Hutchins, a 22-year-old hacker working for Kryptos Logic out of his parents’ home in Devon, England, Neino’s firm found a “kill switch” buried in the ransomware, known as WannaCry, helping to stop its spread.

当恐慌在全球蔓延时，美国商人 Salim Neino 正与妻子一起前往 Venice 度假。当时 33 岁的他经营着 Kryptos Logic，这是一家总部位于 Los Angeles 以外的小型专业网络安全公司。在 Marcus Hutchins 的帮助下——他是一名 22 岁的 hacker，当时在 England 的 Devon 的父母家中为 Kryptos Logic 工作——Neino 的公司在名为 WannaCry 的 ransomware 中发现了一个隐藏的 "kill switch"，从而帮助阻止了其传播。

> Neino and his company would go on to be hailed as the saviours of the internet, earning an article in the *Los Angeles Times* headlined, “How a tiny L.A. cybersecurity firm pulled the plug on a global ransomware attack.” A month after the attack, Neino testified before Congress. “Vulnerabilities exist at virtually every level of our computer infrastructure,” he told the House Committee on Science, Space and Technology. “Exploiting and weaponizing such vulnerabilities has a surprisingly low entry barrier: anyone can join in, including rogue teenagers, nation states, and everyone in-between.” In this case, he noted, the world had been lucky. WannaCry exploited a known software flaw that had already been fixed on many systems. If it had relied on a so-called “zero-day,” a flaw that the developer does not know exists and thus has zero days to patch, the damage would have been far greater.

Neino 和他的公司后来被誉为互联网的救世主，并因此在 *Los Angeles Times* 获登一篇文章，标题为 “一家位于 L.A. 的小型 cybersecurity 公司如何阻止了一场全球 ransomware 攻击”。攻击发生一个月后，Neino 在国会作证。“我们计算机基础设施的几乎每一个层面都存在漏洞，”他对众议院科学、空间与技术委员会说道。“利用这些漏洞并将其武器化，其进入门槛低得令人吃惊：任何人都能参与其中，包括叛逆的青少年、民族国家，以及两者之间的所有人。”他指出，在这起事件中，世界算是幸运的。WannaCry 利用的是一个已知的软件缺陷，而许多系统早已修复了该缺陷。如果它利用的是所谓的 “zero-day” 漏洞——一种开发者并不知道其存在、因而没有时间修补的缺陷——所造成的损害将会大得多。

> Over the past two decades a lucrative, secretive, and dangerous industry has formed around the zero-days Neino described. Young, sometimes teenage, hackers write code to exploit these flaws. These exploits travel through shady brokers and middlemen to intelligence agencies and private surveillance companies that leverage them to hack into computers and smartphones. This code delivers the spyware that turns phones into silent witnesses, capable of extracting the most intimate details of a person’s life. Spyware has been used for legitimate criminal investigation and intelligence gathering, but regimes have also deployed it as an instrument of repression, blackmail, and political advantage. It has been linked to at least two assassinations.

在过去的二十年里，围绕 Neino 所描述的 zero-days (零日漏洞)，已经形成了一个利润丰厚、隐秘且危险的行业。年轻的黑客，有时甚至只有十几岁，编写代码来利用这些漏洞。这些 exploits (漏洞利用代码) 通过可疑的经纪人和中间人，流转到情报机构和私营监控公司手中，后者利用它们入侵计算机和智能手机。这类代码植入的 spyware (间谍软件) 能将手机变成沉默的见证者，提取出一个人生活中最私密的细节。Spyware 已被用于合法的刑事调查和情报收集，但一些政权也将其用作镇压、敲诈勒索和谋取政治优势的工具。它至少与两起暗杀事件有关。

> Without zero-days, the most elite commercial spyware would not function. Despite his warning to Congress about the danger of security vulnerabilities in the wrong hands, Neino, the saviour of the Internet during the 2017 WannaCry attack, has quietly become one of the key people feeding this high-end market.

没有 zero-day 漏洞，最顶尖的商业间谍软件就无法运作。尽管他曾向国会警告，安全漏洞落入不当之人手中会带来危险，但 Neino，这位 2017 年 WannaCry 攻击期间互联网的救星，已悄然成为这一高端市场的主要供给者之一。

> An investigation by Lighthouse Reports, *Amnesty International’s Security Lab, Mother Jones, Inside Story*, and *Haaretz* reveals how efforts by the US and its allies to rein in the commercial spyware industry have missed a big source of the problem in their own backyards. Based on court documents, internal corporate records, technical analysis of source code, and interviews with industry insiders knowledgeable about Kryptos Logic and its operations, this account details the hidden world of an industry known to few but with implications for all of us and uncovers how Kryptos Logic, from its base in a surf town south of Los Angeles, became one of the exploit industry’s most important suppliers.

由 Lighthouse Reports、*Amnesty International’s Security Lab、Mother Jones、Inside Story* 与 *Haaretz* 共同开展的一项调查显示，美国及其盟友遏制商业间谍软件行业的努力，忽视了自家后院的一个主要问题源头。本报道基于法庭文件、公司内部记录、对源代码的技术分析，以及对熟悉 Kryptos Logic 及其运营情况的业内人士的访谈，详细描绘了一个鲜为人知却与我们所有人息息相关的行业的隐秘世界，并揭示了 Kryptos Logic 如何从其位于洛杉矶以南一个冲浪小镇的基地，成长为漏洞利用行业最重要的供应商之一。

> ## Only the good guys

## 只有好人

> In recent years, the exploit market has boomed. In 2019, Zerodium, an American zero-day broker, offered up to $2.5 million for high-end smartphone vulnerabilities. More recently, two brokers based in the United Arab Emirates and Russia advertised payouts of up to $20 million. The high prices reflect scarcity and a short shelf life. If a vulnerability is patched, exploits can become useless overnight. The market depends on secrecy, a steady supply of exploits that can penetrate the latest security fixes, and talent—researchers capable of finding flaws before anyone else does. At least in the US, buying and selling security vulnerabilities is generally legal, but the spyware that utilizes these exploits requires an export license from the Commerce Department.

近年来，漏洞利用市场蓬勃发展。2019 年，美国 zero-day 经纪商 Zerodium 曾为高端智能手机漏洞开出高达 250 万美元的收购价。最近，两家分别位于阿拉伯联合酋长国和俄罗斯的经纪商甚至宣称可支付高达 2000 万美元的报酬。高昂的价格反映了这类漏洞的稀缺性和短暂的时效性。一旦漏洞被修复，漏洞利用工具可能在一夜之间变得毫无用处。这个市场依赖于保密性、能够突破最新安全补丁的漏洞利用工具的持续供应，以及人才——即能够比任何人更早发现漏洞的研究人员。至少在美国，买卖安全漏洞通常是合法的，但利用这些漏洞利用工具的间谍软件需要获得美国商务部的出口许可证。

> In a 2019 talk at Black Hat, a cybersecurity conference in Las Vegas, Israeli exploit broker Maor Shwartz—an unusually public figure in a market that prizes silence—estimated that there were perhaps 400 people in the world with the skills to reliably find flaws and the willingness to sell ways to exploit them to third parties.

在 2019 年于拉斯维加斯举行的网络安全大会 Black Hat 上的一次演讲中，以色列漏洞利用经纪人 Maor Shwartz——在这个推崇沉默的市场中，他是一位异常公开的人物——估计，全世界大约只有 400 人具备可靠地发现漏洞的技能，并愿意将利用这些漏洞的方法出售给第三方。

![](https://i0.wp.com/www.lighthousereports.com/wp-content/uploads/2026/12/Shwartz-slide-23-researchers-by-groups1-scaled-png.webp)

> A slide from exploit broker Maor Shwartz’s talk at the Black Hat cybersecurity conference in Las Vegas, 2019. | Credit: Maor Shwartz / Black Hat USA 2019

漏洞经纪人 Maor Shwartz 于 2019 年在拉斯维加斯举行的 Black Hat 网络安全大会上的演讲幻灯片。| 来源：Maor Shwartz / Black Hat USA 2019

> Many of these researchers are young, self-taught, and came up through online forums and hacking contests rather than through university computer science departments. They gather at a select group of small and exclusive conferences in Montreal, Berlin, and Seoul, where 20-year-olds in t-shirts present on how to break into iPhones protected by Apple’s lockdown mode. Afterwards, in hallways and hotel bars, these researchers sit down with men in suits to cut deals worth millions. It’s a world in which, according to Shwartz, everyone knows everyone and “trust is everything.”

这些研究员中有许多人年轻、自学成才，并非通过大学计算机科学系培养出来，而是通过在线论坛和黑客竞赛成长起来的。他们聚集在蒙特利尔、柏林和首尔举行的少数几个小型专属会议上，在那里，穿着 T 恤的 20 岁年轻人会作报告，讲解如何攻破受 Apple 锁定模式保护的 iPhone。会后，在走廊和酒店酒吧里，这些研究员会与西装革履的男士坐下来，达成价值数百万美元的交易。据 Shwartz 所说，在这个世界里，人人都认识彼此，而且“信任就是一切”。

> Salim Neino, like Shwartz, has quietly become an important cog in this shadowy industry. “If you want maximum profit you go to Maor and Salim,” an industry insider said. Neino attracted talent with two promises, according to this and another industry source. He offered the biggest paychecks. And he stated that his customers were limited to the “good guys”: the US and allied countries.

Salim Neino 如 Shwartz 一样，已经悄然成为这个阴暗行业中重要的一环。“如果你想要获得最大利润，就去找 Maor 和 Salim，”一位业内人士表示。据该消息人士和另一位业内消息人士称，Neino 通过两个承诺吸引人才。他开出了最高的薪酬。他还表示，他的客户仅限于“好人”：美国及其盟友国家。

> Beyond the scant biographical details Neino supplied to the *Los Angeles Times*—which reported in 2017 that he was “genial, earnest and still fit from his wrestling days”—there is little trace of him online. He grew up in the Los Angeles suburb of Lawndale. His father, a Jordanian immigrant, worked in the region’s aerospace industry, and from an early age Neino was drawn to programming, he told the *Times*. He majored in computer science at Cal State University Long Beach and founded Kryptos Logic in 2008 with $120,000 in capital raised from friends and family. Three years later, in 2011, he and his firm came to wider attention within the tight knit cybersecurity community when he earned a coveted “Black Badge” at a Las Vegas hacking contest.

除了 Neino 向 *Los Angeles Times* 提供的少量传记细节外——该媒体在 2017 年报道称他“随和、真诚，摔跤时的健壮体格依然保持得很好”——他在网上几乎没有留下什么踪迹。他在洛杉矶郊区 Lawndale 长大。他的父亲是一位约旦移民，在该地区的航空航天行业工作；据 Neino 告诉 *Times*，他从小就对编程感兴趣。他在 Cal State University Long Beach 主修计算机科学，并于 2008 年凭借向朋友和家人筹集的 $120,000 资本创立了 Kryptos Logic。三年后的 2011 年，他和他的公司在圈子紧密的网络安全社区中获得了更广泛的关注，因为他在拉斯维加斯的一场黑客竞赛中赢得了令人垂涎的“Black Badge”。

> Neino’s company publicly promotes itself as a “threat intelligence service” that “develops cybersecurity solutions.” But there is another part of Kryptos Logic’s business that it does not advertise. It is also a purveyor of zero-day exploits. This aspect of its business would likely have remained hidden if not for a lawsuit, filed in Israel by a shareholder in the Aliada Group, a holding company that was part of the Intellexa Consortium, a network of affiliated firms behind the notorious Predator spyware that has targeted people around the world, including members of Congress.

Neino 的公司公开将自己宣传为一家“威胁情报服务”提供商，声称“开发网络安全解决方案”。但 Kryptos Logic 的业务还有另一部分，是它从未对外宣传的。它也是 zero-day 漏洞利用工具的供应商。如果不是一起在以色列由 Aliada Group 股东提起的诉讼，这部分业务很可能一直都不为人知。Aliada Group 是一家控股公司，属于 Intellexa Consortium，而 Intellexa Consortium 是一个关联企业网络，其背后的 Predator 间谍软件臭名昭著，已在全球范围内针对众多人士，其中包括国会议员。

> The Israeli lawsuit (which described Intellexa as a “brand name” of the Aliada Group) was filed in 2020 by Avraham Rubinstein, whose role in the Intellexa operation was purchasing new exploits to deliver its spyware to the devices of unsuspecting victims. But the relationship soured, and Rubinstein sued his former business partners, alleging that they siphoned away assets and diluted his shares. (The case was eventually settled out of court.) Rubinstein’s complaint was heavily—though poorly—redacted, and we were able to recover the full court filing. His allegations provide startling detail not only on the rise of one of the world’s most notorious spyware firms but also on Kryptos Logic’s role in supplying Intellexa with the security vulnerabilities that enabled its customers’ spying.

这起以色列诉讼（将 Intellexa 描述为 Aliada Group 的“品牌名称”）于 2020 年由 Avraham Rubinstein 提起，他在 Intellexa 运营中的角色是购买新的 exploits，以将公司的间谍软件投递到不知情受害者的设备上。但是双方关系恶化，Rubinstein 起诉了他的前商业伙伴，指控他们转移走了资产并稀释了他的股份。（该案最终在庭外达成和解。）Rubinstein 的诉状经过了大量涂黑处理——尽管处理得很不到位——我们得以恢复完整的法庭文件。他的指控提供了令人震惊的细节，不仅涉及全球最臭名昭著的间谍软件公司之一的崛起，还涉及 Kryptos Logic 在向 Intellexa 提供安全漏洞方面的作用，正是这些漏洞使 Intellexa 的客户得以进行间谍活动。

<iframe title="lawsuit_animation_v3" src="https://player.vimeo.com/video/1254608717?autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0"></iframe>

> ## A “pivotal meeting”

## 一次“关键会议”

> Intellexa first approached Neino in early 2020 in a moment of crisis, according to Rubinstein’s lawsuit.

根据 Rubinstein 的诉讼，Intellexa 在 2020 年初首次接洽 Neino，当时正处于危机时刻。

> Israeli entrepreneur Tal Dilian had established the company a year earlier. A veteran of the surveillance business, he had commanded Unit 81, the elite technology unit of Israel’s military intelligence, from 1998 to 2002. He retired the following year after an Army investigation into allegations that he mismanaged funds. (The case was closed without charges.) He reinvented himself in Cyprus, which a member of the country’s parliament once described as a “greenhouse” for surveillance companies, where he co-founded Circles, a location-tracking firm.

以色列企业家 Tal Dilian 于一年前创办了该公司。他是监控行业的资深从业者，曾于 1998 年至 2002 年指挥以色列军事情报部门的精英技术单位 Unit 81。他在军方就其涉嫌不当管理资金的指控展开调查后，于次年退役。（该案最终未提起指控而结案。）后来，他在塞浦路斯重新开启事业，该国一名议员曾将塞浦路斯描述为监控公司的“温室”，他还在那里共同创办了定位追踪公司 Circles。

> By 2019, he was assembling something bigger. His plan was to build a one-stop-shop for spyware and associated surveillance needs. His ambition, people who knew him said, was to rival NSO Group, the Israeli maker of the Pegasus spyware that allegedly monitored Jamal Khashoggi’s family and close associates prior to the journalist’s murder by the Saudi regime.

到 2019 年时，他正在组建一个更大的项目。他的计划是打造一个一站式平台，涵盖间谍软件及相关的监控需求。熟悉他的人说，他的野心是挑战 NSO Group，这家以色列公司是 Pegasus 间谍软件的开发商，据称该软件曾在 Jamal Khashoggi 遭沙特政权谋害之前，监控了他的家人和亲近伙伴。

> But barely a year later, the new venture, which he branded Intellexa, was in a quandary, according to Rubinstein’s complaint. It had signed tens of millions of contracts that it could no longer deliver on, because Google had patched three zero-day vulnerabilities that Intellexa’s cutting-edge spyware exploited. The timing could hardly have been worse. Intellexa’s salesmen had spent a year demonstrating how they could break into any Android phone and orders were coming in. Now its flagship product was no longer working, and Intellexa had no researchers of its own to find new vulnerabilities.

但仅仅一年后，根据 Rubinstein 的投诉，他命名为 Intellexa 的这家新公司便陷入了困境。它已经签署了价值数千万的合同，却无法再履行，因为 Google 已经修复了 Intellexa 的尖端间谍软件所利用的三个零日漏洞。时机再糟糕不过了。Intellexa 的销售人员已经花了一年时间演示如何攻入任何 Android 手机，订单也开始涌入。如今，它的旗舰产品已经无法发挥作用，而 Intellexa 也没有自己的研究人员来发现新的漏洞。

> The company turned to Rubinstein to purchase new exploits to keep the pipeline flowing. According to his complaint, Rubinstein reached out to Maor Shwartz, who in turn put him in touch with a company that “operates ‘under the radar’” and “has many vulnerabilities (ZeroDay) that no other party in the world has information about”: Kryptos Logic. Rubinstein’s complaint said that Salim Neino had built a team of vulnerability researchers that was “among the leading in the world.”  
> (Rubinstein said that he “provided consulting services to Intellexa on a part-time basis during 2019 and early 2020” and “ceased all such activities in early March 2020.” Shwartz did not respond to multiple requests for comment.)

该公司求助于 Rubinstein，购买新的 exploits，以保持流水线持续运转。根据他的诉状，Rubinstein 联系了 Maor Shwartz，后者又将他介绍给一家公司，这家公司“低调运作”，且“拥有许多世界上其他任何一方都不了解的漏洞 (ZeroDay)”：Kryptos Logic。Rubinstein 的诉状称，Salim Neino 组建了一支漏洞研究人员团队，该团队“在全球名列前茅”。

（Rubinstein 表示，他“在 2019 年和 2020 年初兼职为 Intellexa 提供咨询服务”，并“于 2020 年 3 月初停止了所有此类活动”。Shwartz 没有回应多次置评请求。）

> In February 2020, Rubinstein and two other business partners flew to Los Angeles to meet Neino and Shwartz at a Marriott. Over the course of three days, according to Rubinstein’s filing, they hammered out a long term strategic collaboration covering iOS and Android vulnerabilities, with a revenue sharing agreement. Rubinstein described it as a “pivotal meeting” that provided Intellexa with a “a stable source for the acquisition of vulnerabilities and exploits, a matter which turned it into a leading actor in the world of cyber.” (Kryptos Logic did not respond to our specific questions. It said the information we had provided “appeared to include assertions that are inaccurate, omit important context, and also raise numerous factual and highly technical issues that require careful review.”)

2020 年 2 月，Rubinstein 与另外两位商业合伙人飞往洛杉矶，在 Marriott 酒店会见 Neino 和 Shwartz。据 Rubinstein 提交的文件所述，在此后的三天里，他们敲定了一项长期战略合作，涵盖 iOS 和 Android 漏洞，并达成了收入分成协议。Rubinstein 将此次会面描述为一次“关键性会议”，它为 Intellexa 提供了一个“获取漏洞和漏洞利用代码的稳定来源，这使该公司成为网络领域领先的参与者”。（Kryptos Logic 没有回应我们的具体问题。它表示，我们提供的信息“似乎包含不准确的说法，遗漏了重要背景，并提出了许多需要仔细审查的事实问题和高度技术性的问题”。）

> Intellexa would also soon become one of the most notorious names in the spyware industry.

Intellexa 也将很快成为间谍软件行业中最臭名昭著的名字之一。

> ## Running hot

## 运行过热

> In 2021, Ayman Nour received a string of WhatsApp messages from an Egyptian number. Some carried what looked like news articles and links, including one that appeared to come from the Egyptian newspaper Al Masry Al Youm. Nour, an exiled Egyptian politician who had fled his home country eight years earlier after opposing President Abdel Fattah el-Sisi’s military coup, clicked on one of the links. Within minutes, Predator had infiltrated his phone, seizing near total access to his device, including the ability to read messages, record phone calls, copy his contacts, and track his GPS location.

2021 年，艾曼·努尔收到一连串来自一个埃及号码的 WhatsApp 消息。其中一些包含看起来像新闻文章和链接的内容，其中一条似乎来自埃及报纸 Al Masry Al Youm。努尔是一位流亡海外的埃及政治家，八年前他反对总统阿卜杜勒·法塔赫·塞西的军事政变后逃离了祖国，随后他点击了其中一个链接。几分钟之内，Predator 就已入侵了他的手机，获取了该设备近乎完全的访问权限，包括读取消息、录制电话通话、复制他的联系人以及追踪其 GPS 位置。

> Nour began to suspect he was being monitored after he noticed his phone began “running hot,” which can be a telltale sign that spyware is harvesting data in the background. The Citizen Lab, a research unit at the University of Toronto specializing in digital threats to democracy and human rights, examined his device and confirmed the presence of spyware. In a report later that year, it exposed the existence of Predator and tied the spyware to Intellexa.

Nour 开始怀疑自己被监控了，因为他注意到手机开始“发热”，这可能是间谍软件在后台窃取数据的典型迹象。The Citizen Lab 是多伦多大学的一个研究单位，专门研究数字技术对民主和人权构成的威胁，它检查了他的设备，并确认其中存在间谍软件。在同年稍后发布的一份报告中，它披露了 Predator 的存在，并将这款间谍软件与 Intellexa 联系起来。

> The same day, tech giant Meta published a list of spoof links used by Predator’s operators to infect targets and detailed the countries where these hacking operations had played out. It wasn’t just Egypt. Intellexa spyware had also been deployed in countries including Armenia, Oman, Colombia, Côte d’Ivoire, the Philippines, Germany, and Greece, where Intellexa had established its headquarters. When reporters from Athens-based investigative platform Inside Story dug into Intellexa’s Greek connections, their story sparked the interest of veteran financial journalist Thanasis Koukakis, who believed he was also targeted. Like Nour, he approached The Citizen Lab for confirmation. It turned out he too had been the victim of a boobytrapped domain, this one posing as a Greek blog.

同一天，科技巨头 Meta 发布了一份仿冒链接列表，这些链接被 Predator 的操作者用于感染目标，并详细说明了这些黑客行动发生的国家。不仅仅是埃及。Intellexa 间谍软件还被部署在多个国家，包括亚美尼亚、阿曼、哥伦比亚、科特迪瓦、菲律宾、德国和希腊，Intellexa 的总部就设立在希腊。当总部位于雅典的调查平台 Inside Story 的记者深入挖掘 Intellexa 与希腊的关联时，他们的报道引起了资深财经记者 Thanasis Koukakis 的兴趣，他认为自己也是被针对的目标。和 Nour 一样，他也联系了 The Citizen Lab 以求证实。结果发现，他也是一个设有陷阱的域名的受害者，这个域名伪装成了一个希腊博客。

![](https://i0.wp.com/www.lighthousereports.com/wp-content/uploads/2026/12/%CE%A0%CF%81%CE%BF%CE%B2%CE%BF%CE%BB%CE%AE-%CF%80%CF%81%CF%8C%CF%83%CF%86%CE%B1%CF%84%CF%89%CE%BD-%CF%86%CF%89%CF%84%CF%8C-3.jpg?w=1170&ssl=1)

> Screenshot of the text message sent to Koukakis containing a Predator infection link. | Credit: Lighthouse Reports

发送给 Koukakis 的包含 Predator 感染链接的短信截图。 | 来源：Lighthouse Reports

> Koukakis’s discovery lit the fuse on what would become one of Europe’s largest spying scandals. Reporters discovered domains similar to the one that lured Koukakis had also targeted high-level members of the Greek opposition and dozens of other prominent people, including the editor of an influential newspaper and the president of a leading soccer club. Victims had received, among other things, fake news articles, bogus confirmations for Covid vaccination appointments and digital greeting cards.

Koukakis 的发现点燃了导火索，引发了一场后来成为欧洲最大规模间谍丑闻之一的事件。记者们发现，与诱骗 Koukakis 的域名相似的其他域名，还曾针对希腊反对派的高层成员以及数十位其他知名人士，其中包括一家有影响力的报纸的编辑和一家顶级足球俱乐部的主席。受害者收到的内容包括假新闻文章、虚假的 Covid 疫苗接种预约确认以及电子贺卡等。

> Also caught up in this hacking spree was Artemis Seaford, a US-Greek dual citizen, who was based part-time in Greece working for Meta. The case exemplified the unprecedented spread of Predator across the country. Seaford told *The New York Times* that she did not know why she was targeted but could not see “any reasonable national security concerns behind it.”

在这场黑客攻击浪潮中同样遭殃的还有 Artemis Seaford，她是一位拥有美希双重国籍的公民，一部分时间常驻希腊，为 Meta 工作。这一案例凸显了 Predator 在全国范围内的前所未有蔓延程度。Seaford 告诉 *The New York Times*，她不知道自己为何成为攻击目标，但看不出“背后有什么合理的国家安全考量”。

> From its base in Athens, Intellexa sold Predator to repressive governments around the world. A 2022 [investigation](https://www.lighthousereports.com/investigation/flight-of-the-predator/) by Lighthouse Reports, Haaretz and Inside Story found that the company had delivered phone hacking software to the Rapid Support Forces, a Sudanese paramilitary group accused of atrocities, shortly before the country plunged into civil war. Subsequent investigations found Predator was deployed in Angola, Kazakhstan, Vietnam, Saudi Arabia, and Mozambique.

总部位于雅典的 Intellexa 将 Predator 出售给世界各地的压迫性政府。2022 年 Lighthouse Reports、Haaretz 和 Inside Story 进行的一项[调查](https://www.lighthousereports.com/investigation/flight-of-the-predator/)发现，该公司在苏丹陷入内战前不久，曾向被指控犯下暴行的苏丹准军事组织 Rapid Support Forces 交付了手机入侵软件。后续调查发现，Predator 已在安哥拉、哈萨克斯坦、越南、沙特阿拉伯和莫桑比克部署。

> “The role of technology providers ends with supplying the tools,” Dilian said in a statement, a copy of which is [published](https://www.lighthousereports.com/wp-content/uploads/2026/12/Hidden-Exploits-Statement-by-Tal-Dilian.pdf) alongside this investigation. “They do not conduct operations, select targets, decide against whom the technology is used, break into devices, extract information, participate in intelligence collection or access information gathered through government operations. All operational decisions, including target selection, methods and the use of information, are made exclusively by the authorized government agency, which bears full responsibility for the operation and its outcomes. The separation between the technology provider and the agency operating the technology is fundamental.”

“技术提供商的角色仅限于提供工具，” Dilian 在一份声明中说道，该声明的副本已随本调查一同[发表](https://www.lighthousereports.com/wp-content/uploads/2026/12/Hidden-Exploits-Statement-by-Tal-Dilian.pdf)。“他们不开展行动、不选择目标、不决定针对谁使用该技术、不入侵设备、不提取信息、不参与情报收集，也不接触通过政府行动收集到的信息。所有行动决策，包括目标选择、方法和信息的使用，都完全由获授权的政府机构做出，该机构对行动及其结果承担全部责任。技术提供商与运营该技术的机构之间的分离是根本性的。”

> ## Smack, Crank, Yaba, Molly

## Smack, Crank, Yaba, Molly

这些是毒品的俚语。

Smack = 海洛因
Crank = 甲基苯丙胺
Yaba = 甲基苯丙胺片剂
Molly = MDMA

> As tech companies patched bugs and issued software upgrades, Intellexa seemed to stay one step ahead. We viewed internal records showing the exploit files that Intellexa used to circumvent the latest security fixes. According to an analysis by Amnesty’s Security Lab and sources knowledgeable about the relationship between Kryptos Logic and Intellexa, these exploits came from Kryptos Logic. Without them, Predator was useless.

随着科技公司修复漏洞并发布软件升级，Intellexa 似乎始终领先一步。我们查阅了内部记录，其中显示了 Intellexa 用于绕过最新安全修复的 exploit 文件。根据 Amnesty Security Lab 的分析以及熟悉 Kryptos Logic 与 Intellexa 之间关系的消息人士的信息，这些 exploit 均来自 Kryptos Logic。没有它们，Predator 便毫无用处。

> The file names were immediately recognisable to industry insiders: Smack, Crank, Molly, Yaba. It was a developers’ in-joke, known also to multiple people outside the company. Kryptos Logic’s coders had, for years, named their exploits after street drug slang. “Because they’re all degenerates,” one industry insider quipped.  
> Kryptos Logic’s code evolved even as Intellexa’s activities became more notorious. An updated version of Crank offered a workaround for an iOS release in January 2022, a month after The Citizen Lab’s report first publicly exposed Predator. Updates of Smack kept the spyware functioning through successive security upgrades, after Predator was publicly tied to the surveillance of Greek reporter Koukakis, and again in mid-2023, months after a major *New York Times* expose described Intellexa as emblematic of an “out of control” industry.

这些文件名业内人士一眼就能认出来：Smack、Crank、Molly、Yaba。这是开发者之间的一个内部玩笑，公司外的不少人也知道。多年以来，Kryptos Logic 的程序员一直以街头毒品俚语命名他们的漏洞利用代码。一位业内人士打趣道：“因为他们都是一群堕落分子。”

Kryptos Logic 的代码不断演进，尽管 Intellexa 的活动变得愈发臭名昭著。2022 年 1 月，Crank 的一个更新版本针对 iOS 的一次发布提供了一个变通方案；就在一个月前，The Citizen Lab 的报告首次公开曝光了 Predator。此后，Smack 的多次更新使这款间谍软件在接连的安全升级中持续运行，这一情况发生在 Predator 被公开指与对希腊记者 Koukakis 的监视有关之后，并在 2023 年中期再次发生——当时距离 *New York Times* 发表一篇重要揭秘报道已有数月，该报道将 Intellexa 描述为一个“失控”行业中的典型代表。

![](https://i0.wp.com/www.lighthousereports.com/wp-content/uploads/2026/12/Smack-code-editor-web_1-png.webp)

> Code excerpts from the ‘smack’ exploit | Source: Amnesty’s Security Lab

‘smack’ 漏洞利用的代码片段 | 来源：Amnesty 的 Security Lab

> In July 2023, the US Commerce Department added Intellexa and other associated companies to an “entity list,” effectively barring American companies from doing business with them. The listing stated that Intellexa’s activities “pose distinct and growing security risks to the United States, facilitate repression, and enable human rights abuses.” The following March, the Treasury Department sanctioned Tal Dilian and his wife, along with five corporate entities associated with the Intellexa Consortium, for “distributing commercial spyware technology used to target Americans, including US government officials, journalists, and policy experts.” Six months later, in September 2024, Treasury sanctioned another five executives and two Intellexa entities, including the Aliada Group. “The United States will not tolerate the misuse of technologies that undermine Americans’ national security or that of our allies, nor will we tolerate the misuse of technologies to perpetrate human rights abuses or undermine freedom of expression,” State Department spokesman Matthew Miller announced at the time.

2023 年 7 月，美国商务部将 Intellexa 及其他关联公司列入 “实体清单”，实际上禁止美国公司与其开展业务。该清单指出，Intellexa 的活动“对美国构成独特且日益增长的安全风险，促进压迫，并使人权侵害成为可能。”次年 3 月，财政部对 Tal Dilian 及其妻子，以及与 Intellexa Consortium 关联的五家公司实体实施制裁，理由是“分发用于针对美国人（包括美国政府官员、记者和政策专家）的商业间谍软件技术。”六个月后，即 2024 年 9 月，财政部又对另外五名高管和两个 Intellexa 实体实施制裁，其中包括 Aliada Group。当时，国务院发言人 Matthew Miller 宣布：“美国不会容忍滥用技术危害美国及其盟友的国家安全，也不会容忍滥用技术实施人权侵害或破坏言论自由。”

> In a statement, Kryptos Logic confirmed it once had a business relationship with Intellexa but said that it had “stopped working with” the company “after learning about the designation by Treasury.” The Intellexa records we viewed and technical analysis by Google and Amnesty show the company was still using Kryptos-supplied exploit files after the initial Commerce Department designation.” (In an email sent after publication, Kryptos Logic stated that “after Intellexa was added to the Entity List in July 2023” it “ceased providing any materials or products to Intellexa” and that “later in March 2024, after OFAC designated Intellexa and related individuals and entities, Kryptos Logic ensured that there was no longer any business relationship of any kind with Intellexa, even though we had in 2023 ceased providing Intellexa with any materials or products.”)

在一份声明中，Kryptos Logic 确认其曾经与 Intellexa 存在业务关系，但表示其在“得知 Treasury 的指定后”就“停止与”该公司合作。我们查看的 Intellexa 记录以及 Google 和 Amnesty 的技术分析显示，该公司在 Commerce Department 初次作出指定后，仍在使用由 Kryptos 提供的 exploit 文件。（Kryptos Logic 在发表后发送的一封电子邮件中表示，在“2023 年 7 月 Intellexa 被列入 Entity List 之后”，其“停止向 Intellexa 提供任何材料或产品”，并且“后来在 2024 年 3 月，OFAC 指定 Intellexa 及相关个人和实体之后，Kryptos Logic 确保与 Intellexa 不再有任何形式的业务关系，尽管我们已于 2023 年停止向 Intellexa 提供任何材料或产品”。）

> “The evidence that a US-based cybersecurity company appears to have been a key supplier to Intellexa through scandal after scandal is particularly shocking,” said Donncha Ó Cearbhaill, head of Amnesty International’s Security Lab, whose technical report into how Kryptos Logic enabled Intellexa’s spyware is published as part of this investigation. “Our analysis has found that Intellexa has used dozens of zero-day exploits since 2021, many of which tie to Kryptos Logic. Despite the many well-documented abuses linked to Intellexa over this period, Kryptos Logic appears to have kept supplying the company until at least 2024, profiting from the global spread of Predator.”

“有证据表明，一家总部位于美国的网络安全公司在接连不断的丑闻中似乎一直是 Intellexa 的关键供应商，这尤其令人震惊，” Amnesty International Security Lab 负责人 Donncha Ó Cearbhaill 表示，他关于 Kryptos Logic 如何为 Intellexa 的间谍软件提供支持的技术报告已作为本次调查的一部分发布。“我们的分析发现，Intellexa 自 2021 年以来已使用数十个 zero-day exploits，其中许多都与 Kryptos Logic 有关。尽管在这一时期，与 Intellexa 相关的滥用行为有大量详尽记录，Kryptos Logic 似乎仍持续向该公司供货，直到至少 2024 年，并从 Predator 的全球传播中获利。”

> Artemis Seaford wondered how Kryptos justified working with Intellexa as evidence of its involvement in global spying operations piled up. “As someone who was personally targeted with Intellexa’s Predator spyware,” she said in an interview, “I know firsthand how invasive and harmful this technology can be. It is deeply disturbing to learn that an American company supplied technology that appears to have been essential to making these surveillance operations possible.”

随着其参与全球间谍行动的证据不断累积，Artemis Seaford 想知道 Kryptos 如何为与 Intellexa 合作辩护。“作为一名本身曾被 Intellexa 的 Predator spyware 针对的人，”她在采访中说道，“我深知这项技术可能有多么具有侵入性和危害性。得知一家美国公司提供了技术，而这些技术似乎对使这些监控行动成为可能至关重要，这令人深感不安。”

> In reply to detailed questions, Kryptos Logic said: “Your email describes subsequent conduct by Intellexa customers and other third parties, but it does not explain the factual basis for attributing responsibility for that conduct to Kryptos Logic. We assume your story will provide your readers the alleged connection among the particular material, the particular downstream use, Kryptos Logic’s alleged knowledge of that use, and any reason to believe that Kryptos Logic had an ability to control what occurred.”

针对详细提问，Kryptos Logic 回应称：“您的邮件描述了 Intellexa 客户和其他第三方后续的行为，但并未说明将该行为的责任归于 Kryptos Logic 的事实依据。我们假设，您的报道将向读者提供所谓关联的依据，包括特定材料、特定下游用途、Kryptos Logic 对该用途的所谓知情，以及任何能表明 Kryptos Logic 有能力控制所发生之事的理由。”

> ## “A very weak opening move”

## “一个非常弱的开局着法”

> Last February, a criminal court in Athens sentenced Intellexa’s Tal Dilian to eight years of prison for his role in what has been dubbed “Greece’s Watergate.” He remains free pending an appeal and last week told a court that Greece’s intelligence service had purchased Predator, contradicting denials by the government that it was involved in the hacking scandal.

今年 2 月，雅典一家刑事法院判处 Intellexa 的 Tal Dilian 8 年监禁，理由是他在被称作“希腊水门事件”的丑闻中扮演了某种角色。他目前在等待上诉期间仍保持自由，并于上周在法庭上表示，希腊情报部门曾购买 Predator，这与政府否认卷入该黑客攻击丑闻的说法相矛盾。

> Despite his legal troubles, a report last year by Google—which has been in an ongoing cat-and-mouse game with the spyware industry—found that Intellexa was “evading restrictions and thriving.” Researchers kept identifying and patching flaws, the report said, yet “Intellexa repeatedly demonstrates an ability to procure or develop new zero-day exploits, quickly adapting and continuing operations.”

尽管他深陷法律纠纷，Google 去年发布的一份报告——该公司一直与间谍软件行业处于持续的猫鼠博弈中——发现 Intellexa 正“规避限制并蓬勃发展”。报告称，研究人员不断发现并修补漏洞，然而，“Intellexa 一再展现出采购或开发新的 zero-day exploit 的能力，能够快速调整并继续运营。”

> The Trump administration, following their predecessor’s crackdown on spyware providers such as Intellexa and the NSO Group, has sent a decidedly different message to the industry. Late last year, it lifted sanctions against three officials associated with Intellexa, including Dilian’s wife. Around the same time, an American investment group purchased a controlling stake in Israel’s NSO Group, which had been blacklisted by the Commerce Department in 2021, and installed David Friedman, Donald Trump’s former lawyer and ambassador to Israel, as the firm’s executive chairman. “If the administration, as I expect they’ll be, is receptive to considering any opportunity that might keep Americans safer, it will consider us,” Friedman told the *Wall Street Journal*.

Trump 政府在其前任对 Intellexa 和 NSO Group 等间谍软件供应商进行打击之后，向该行业发出了截然不同的信号。去年年底，该政府解除了对三名与 Intellexa 相关的官员的制裁，其中包括 Dilian 的妻子。大致在同一时间，一个美国投资集团收购了以色列 NSO Group 的控股权——该公司曾于 2021 年被美国商务部列入黑名单——并任命 Donald Trump 的前律师兼驻以色列大使 David Friedman 为该公司的执行董事长。“如果该政府像我预期的那样，愿意考虑任何可能让美国人更安全的机会，它就会考虑我们，” Friedman 在接受 *Wall Street Journal* 采访时表示。

> “The Trump Administration appears to be broadly receptive to using commercial spyware to infiltrate cell phones and allowing US investment in sanctioned spyware companies like NSO Group,” members of Democratic members of Congress wrote in a letter to Commerce Secretary Howard Lutnick in May.

“特朗普政府似乎普遍乐于使用商业间谍软件渗透手机，并允许美国投资于像 NSO Group 这样受制裁的间谍软件公司，”民主党国会议员在 5 月写给商务部长 Howard Lutnick 的一封信中写道。

> Tal Dilian said demand for the type of tools his company provides is only growing. “Contrary to the impression your publications seek to create,” he said, “the global trend is not a retreat from advanced cyber capabilities, but growing recognition of their importance to national security, counterterrorism and the fight against cybercrime. The United States is expanding cooperation with vetted private companies, including in support of defined cyber activities under direct government authority and oversight. In Europe, countries such as Germany, Ireland and Austria are advancing changes intended to strengthen security and law enforcement capabilities and enable the use of advanced technological tools. Japan, too, recognizes the importance of these capabilities and the need for responsible cooperation with the private sector. The direction is clear: governments are seeking stronger capabilities, alongside government oversight and accountability.”

Tal Dilian 表示，对其公司所提供的这类工具的需求只增不减。他说：“与你们媒体报道试图营造的印象相反，全球趋势并不是放弃先进的网络能力，而是越来越认识到这些能力对国家安全、反恐和打击网络犯罪的重要性。美国正在扩大与经过审查的私营公司的合作，包括在政府的直接授权和监督下，支持界定明确的网络活动。在欧洲，德国、爱尔兰和奥地利等国家正在推进相关变革，旨在加强安全和执法能力，并允许使用先进的技术工具。日本同样认识到这些能力的重要性，以及与私营部门开展负责任合作的必要性。方向很明确：各国政府正在寻求更强大的能力，同时加强政府监督和问责。”

> Yet oversight and accountability has been uneven, and applied tepidly at best.

然而，监督和问责一直很不均衡，而且充其量只是不温不火地执行。

> Since 2024, a group of countries led by the UK and France, along with representatives of various tech companies, have been in discussions about a new voluntary code of conduct for the spyware industry, known as the Pall Mall Process. After nearly three years of talks to thrash out language around curbing spyware proliferation, the group published its code of conduct last month. But civil society groups say it falls short of existing corporate obligations, including to conduct due diligence to prevent participation in potential human rights abuses.

自 2024 年以来，由英国和法国牵头的一组国家与多家科技公司的代表，一直在就一项针对间谍软件行业的新自愿行为准则进行讨论，该准则被称为 Pall Mall Process。经过近三年的谈判，以敲定关于遏制间谍软件扩散的措辞后，该小组于上个月发布了其行为准则。但公民社会团体表示，该准则未达到现有的企业责任要求，包括进行尽职调查以防止参与潜在的人权侵犯。

> Fionnuala Ní Aoláin, faculty director of the Human Rights Center at the University of Minnesota Law School and a specialist in surveillance technology and international law, called the Pall Mall agreement “a very weak opening move.”

Fionnuala Ní Aoláin，明尼苏达大学法学院人权中心主任，也是监控技术与国际法领域的专家，将 Pall Mall 协议评价为“一个非常薄弱的开局”。

> To date, scrutiny of the wayward spyware industry has focused almost entirely on the suppliers of the hacking tools themselves, firms like Intellexa and NSO Group. Meanwhile, companies such as Kryptos Logic—which enable the spying by identifying security flaws and writing the code to exploit them—have flown almost entirely under the radar.

迄今为止，对失控的间谍软件行业的审视几乎完全集中在黑客工具本身的供应商身上，例如 Intellexa 和 NSO Group 等公司。与此同时，像 Kryptos Logic 这样的公司——它们通过识别安全漏洞并编写利用这些漏洞的代码来促成间谍活动——几乎完全未被外界察觉。

> “There is an exceedingly small number of researchers and groups globally capable of developing new zero-day exploits for the latest mobile devices,” said Amnesty’s Donncha Ó Cearbhaill. “Spyware firms like Intellexa would simply cease to exist if the supply of new exploits dried up. Reining in the secretive exploit industry is one of the most important levers we have not yet pulled to end the global spyware crisis.”

“全球范围内有能力为最新移动设备开发新型 zero-day 漏洞利用的研究人员和团队数量极少，”Amnesty 的 Donncha Ó Cearbhaill 表示。“如果新型漏洞利用的供应枯竭，像 Intellexa 这样的间谍软件公司将不复存在。遏制这个隐秘的漏洞利用产业，是我们为终结全球间谍软件危机尚未动用过的最重要杠杆之一。”
