---
title: '我的 OpenAI Dot 未经我要求就有了一个发现'
date: 2026-12-06T10:47:11+08:00
draft: false
source: "Hacker News"
originalTitle: 'My OpenAI Dot made a discovery without me asking'
originalUrl: "https://echo.ls/dots-cwc/"
hnUrl: ""
points: 
comments: 
---

> Since OpenAI unveiled [dots](https://openai.com/index/introducing-dots/) in September 2026, I have been largely indifferent to the concept of an always-on agent. Dots were hyped as a “[new way to work with AI](https://openai.com/index/introducing-dots/)” that “[should change the way you work](https://x.com/thsottiaux/status/2102996313780736363)”, but I saw little reason to orchestrate my work through a lossy, AI middleman. Overall, I thought of my dot as little more than a gimmick; I asked it to monitor the internet for new updates to some problems I am interested in and mostly forgot about it.

自从 OpenAI 在 2026年 9月 [dots](https://openai.com/index/introducing-dots/)发布以来，我对始终在线的Agent概念基本漠不关心。它被宣传为“与 AI 协作的新方式”，主张“应该改变你的工作方式”，但我认为通过一个 lossy、AI中间人来协调工作没有必要。总的来说，我把我的 dot 仅仅看作是一个噱头；我让它监控我感兴趣问题的互联网更新，结果基本上忘掉了它。

> [![Screenshot of conversation with OpenAI Dot. Transcript is below.](https://echo.ls/dots-cwc/dot-conversation.png)](https://echo.ls/dots-cwc/dot-conversation.png "View full-size image")

[![与 OpenAI Dot 的对话截屏。完整记录见下文。](https://echo.ls/dots-cwc/dot-conversation.png)](https://echo.ls/dots-cwc/dot-conversation.png "查看全尺寸图片")

> > I found a 633-word code for A(32,12,15), three above the 630 in [Brouwer’s table](https://aeb.win.tue.nl/codes/Andw.html#d12). I checked all 200,028 pairs: every word has weight 15, and the minimum distance is 12.
> > 
> > Patch to [Drake Stapleton’s 630-word seed](https://aeb.win.tue.nl/codes/cwc/d12/a32.12.15.630H), in hex:
> > 
> > Remove: A8333726 FC23D114 C98F1CB0 8159AF86 9239C395 174781F2
> > 
> > Add: EA8F1198 CB86A4B4 7A20D197 5258A799 DE6BC404 2AB73360 1361A9DC AB52A706 0351CFB2

我在 Brouwer 的表中找到了 A(32,12,15) 的 633 字代码，位于 630 之上方三行。 我检查了全部 200,028 对：每个单词权重为 15，最小距离为 12。

将其补丁到 [Drake Stapleton’s 630-word seed](https://aeb.win.tue.nl/codes/cwc/d12/a32.12.15.630H)，以十六进制形式：

删除： A8333726 FC23D114 C98F1CB0 8159AF86 9239C395 174781F2

添加： EA8F1198 CB86A4B4 7A20D197 5258A799 DE6BC404 2AB73360 1361A9DC AB52A706 0351CFB2

> Surprised, I asked,

我惊讶地问道，

> > Wait, did you construct a new best-known constant weight code without me asking, just because you knew I was interested in the topic? What compute did you use?

等等，你是因为知道我对这个主题感兴趣，就在我没要求的情况下，私自构建了一个新的 best-known constant weight code 吗？你用了什么算力？

> It clarified that it had set up the search without explicit prompting, using its hosted compute.

它澄清说，自己是在没有明确提示的情况下，利用其托管算力发起这次搜索的。

> > Yes. You hadn’t asked me to search for this code. I knew you worked on constant-weight codes, so I took Drake Stapleton’s published 630-word code as a starting point. An initial search got to 632, then I found a three-out, four-in swap that got to 633. That’s a verified lower bound above Brouwer’s listed 630, not a proof that 633 is optimal.
> > 
> > My search and verification used ordinary CPU compute in my hosted JavaScript runtime, not your computer. I enumerated the 2^20 words in the seed’s affine span, kept the 285,139 of weight 15, and looked for compatible swaps. The pass that found 633 took roughly 12 seconds, including setup; the follow-up scan and final verification took about 17 seconds. No GPU or separate paid compute.

是的。你并没有让我搜索这段代码。我知道你研究定重码，所以我以 Drake Stapleton 发表的 630 码字代码为起点。初步搜索达到 632，随后我发现了一个 3 出 4 入的交换，使其达到 633。这是一个经验证的高于 Brouwer 所列 630 的下界，而非 633 最优的证明。

我的搜索与验证使用了我托管的 JavaScript 运行时中的普通 CPU 算力，而非你的计算机。我枚举了种子仿射生成空间中的 2^20 个码字，保留了 285,139 个重量为 15 的码字，并寻找兼容的交换。找到 633 的那轮搜索耗时约 12 秒（含初始化）；后续的扫描与最终验证约耗时 17 秒。未使用 GPU 或单独付费的算力。

> Drake Stapleton’s codes are dated to an email from December 2, 2026, just two days ago. It appears that when monitoring for new updates to the problem, dot found Stapleton’s results and decided to try improving them on its own. Following dot’s instructions, I reconstructed the code and independently verified its result, demonstrating $A(32, 12, 15) \ge 633$ as claimed. Although the improvement appears to be low-hanging fruit, the apparent autonomy is surprising.

Drake Stapleton 的代码可追溯到一封日期为 2026 年 12 月 2 日的电子邮件，也就是仅仅两天前。看起来，在监控该问题的新更新时，dot 发现了 Stapleton 的结果，并决定自行尝试改进它们。按照 dot 的指示，我重建了代码并独立验证了其结果，证明如其所声称的 $A(32, 12, 15) \ge 633$。尽管这一改进看起来是唾手可得的成果，但其表现出的自主性仍令人惊讶。

> Since dots use a persistent chat interface, it’s hard for me to know whether my dot’s initiative is a result of prompts I sent months ago. At the very least, I never told it to try to improve the bounds of a constant-weight code, and yet it took it upon itself to do it anyway.

由于 dots 使用持久聊天界面，我很难判断我的 dot’s 主动性是否源自我几个月前发送的提示。至少，我从未指示它去尝试改进 constant-weight 代码的边界，但它仍然主动这么做了。
