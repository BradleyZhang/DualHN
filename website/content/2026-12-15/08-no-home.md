---
title: '无家可归'
date: 2026-12-16T00:40:33+08:00
draft: false
source: "Hacker News"
originalTitle: 'No home. — Ethan Marcotte'
originalUrl: "https://ethanmarcotte.com/wrote/no-home/"
hnUrl: ""
points: 
comments: 
---

> Earlier this week I was doing a little design work for a client’s website. Nothing especially fancy, mind you: we’d already done a lot of the big, sprawling exploration work, and I was making good progress on the latest round of feedback.

本周早些时候，我为一位客户的网站做了一些设计工作。这项工作本身并没有什么特别 fancy 的地方：我们已经完成了大量前期宏观的探索工作，我也在最新一轮反馈上取得了良好进展。

> Good progress, at least, until a little window popped up over my design work. It looked something like this. [^1]

至少进展还算顺利，直到一个小窗口突然弹出，挡在了我的设计工作上方。它看起来大概是这样的。 [^1]

![An application window titled “What are you trying to do?” It has a blue microphone icon next to a grayed-out arrow pointing upward. Underneath are four options: “Create variants,” “Make an alternate color scheme,” “Define a component,” and a grayed-out option that reads “More options.”](https://ethanmarcotte.com/media/i-spy-a-modal.svg)

> That tiny little rectangle held a surprising amount of content, but I was staring at one detail in particular: there was a microphone icon on my screen, all lit up in blue. Glowing. Active.

那个小小的矩形包含的内容多得令人惊讶，但我尤其盯着一个细节看：我的屏幕上有一个麦克风图标，整个亮成了蓝色。在发光。已激活。

![Cropped detail of an application window, showing a blue microphone icon next to a grayed-out arrow pointing upward.](https://ethanmarcotte.com/media/i-spy-a-modal-zoom.svg)

> I quite honestly didn’t know what to do with that information. But after a few minutes some hindpart of my brain decided it’d conduct a speedrun through several emotions, apparently with [noclip](https://en.wikipedia.org/wiki/Glossary_of_video_game_terms#noclip_mode) turned on.

老实说，我完全不知道该如何处理这个信息。但几分钟后，我大脑的某个后部区域决定要对几种情绪进行一次 speedrun，显然还开启了 [noclip](https://en.wikipedia.org/wiki/Glossary_of_video_game_terms#noclip_mode) 模式。

> Like, I began by slipping into diagnostic mode. How did this even appear on my screen? Honestly, I had no idea. Did my hand slip while it was moving elements around? Did I click on something I shouldn’t have? Did I hit the wrong combination of keys?

就是说，我开始进入了诊断模式。这到底是怎么出现在我屏幕上的？说实话，我完全不知道。是我移动元素的时候手滑了吗？是我点到了什么不该点的东西吗？还是我按错了组合键？

> Maybe it was a defensive measure, but I’m not proud that some knee-jerk design ~~complaints~~ criticism slipped in. The interface just seemed so…counterproductive. I mean that quite literally: I was *working* when this modal slammed into view. Instead of working, why not blog in this tiny box about what you’re trying to do? Instead of working, why not review this list of irrelevant tasks? I came here to finish some design work, and I’m treated to a view of Clippy wearing a pair of khakis and a fleece pullover.

也许这是一种防御措施，但我并不自豪，因为其中不经意地混入了一些膝跳反应式的设计 ~~抱怨~~ 批评。这个界面实在是太……适得其反了。我说的就是字面意思：当这个 modal 突然弹出时，我正*在工作*。与其工作，为什么不在这个小框里写博客，谈谈你正想做什么？与其工作，为什么不去看看这份无关紧要的任务清单呢？我来这里是为了完成一些设计工作，结果却看到了 Clippy 穿着一条卡其裤和一件抓绒套头衫。

> Running underneath all of this was, as you might imagine, full-on panic. Where was the audio stored? Who could access it? How were the recordings processed? Would my voice be fed into some model for training? For analysis? For replication? *Why the actual hell was my design application recording me?*

在这一切之下，如你所想，弥漫着彻头彻尾的恐慌。音频存储在哪里？谁可以访问它？录音是如何处理的？我的声音会被输入某个模型用于训练吗？用于分析？用于复制？*我的设计应用到底为什么在录我？*

> I think it was at this point that I closed my laptop, stood up, and stepped outside for a walk.

我想就是在那一刻，我合上了笔记本电脑，站起身，走出门外去散步。

> ---

---

> When I got back, I worked through my more pressing concerns. I figured out how to open the modal, and confirmed that it wasn’t actively recording; clicking on the microphone icon caused [the macOS permissions dialog](https://support.listeninc.com/hc/en-us/articles/360028771992-macOS-Microphone-Permissions) to pop up, asking if I *really* wanted to give my design application access to my microphone. I emphatically and furiously did not, so I dismissed the prompt and got back to my work. No harm done, not really.

我回来后，先处理了那些更紧迫的问题。我摸索出如何打开 modal，并确认它没有在录音；点击麦克风图标会弹出 [macOS 权限对话框](https://support.listeninc.com/hc/en-us/articles/360028771992-macOS-Microphone-Permissions)，询问我是否*真的*想让我的设计应用访问我的麦克风。我坚决又愤怒地拒绝了，于是关闭了该提示，回去继续工作。也没什么大碍，真的没有。

> But.

但是。

> Every product feature is a story about the organization that shipped it. It’s a story about the priorities they set for themselves, and how they allocated time, money, and people. A story about the features they decided they *wouldn’t* ship to get a key feature out the door. The cruder, crayon-scrawl-on-newspaper version of this are all those *why did you make `X feature` when `Y feature` is still broken* -style complaints you’ve probably seen on social media. Harsh and unhelpful, sure, but there’s a little truth in there. After all, something always has to give.

每个产品功能都讲述着发布它的组织的故事。它讲述着他们为自己设定的优先级，以及他们如何分配时间、金钱和人力。它讲述着他们决定*不会*发布的那些功能——正是为了让某个关键功能能够顺利上线。这种说法的粗糙版本，就像用蜡笔在报纸上乱涂乱画，就是你在社交媒体上可能见过的那种抱怨：*为什么 `Y feature` 还坏着，你们却做了 `X feature`* 式的抱怨。这类抱怨固然尖刻且无济于事，但其中确实有一点道理。毕竟，总得有所取舍。

> And sometimes, it’s about *who* has to give. I couldn’t help but wonder: did anyone on this product team raise any objections when they were asked to build a feature that would surveil their users? Were those questions discussed, or even heard? After all, these products tell stories about who’s allowed to ask questions, or disagree.

而有时，问题在于 *谁* 必须做出让步。我不禁想：当这个产品团队被要求开发一项会监视其用户的功能时，有人提出过反对意见吗？那些问题是否被讨论过，甚至是否被听见过？毕竟，这些产品本身就讲述了谁被允许提问、谁能够提出异议的故事。

> But more than that, I’m so tired of the constant triangulation I have to do in order to just, like, safely interact with my own computer. I read end-user license agreements and privacy policies, trying to understand where my data’s being sold. My phone only lets me opt out of its “artificial intelligence” if I tell it I live in a different country. And of course, there’s the endless slew of prompts from every single application I use, each of them asking, wheedling, begging for more permissions. No, you may not see other devices on my network. No, you may not access my camera. No, you may not pinpoint my physical location.

但更让我感到疲惫的是，为了能安全地使用我自己的电脑，我不得不无休止地进行交叉核查。我会阅读最终用户许可协议和隐私政策，试图弄清楚我的数据究竟被卖到了哪里。我的手机只有在我谎称自己身处另一个国家时，才允许我退出它的“人工智能”。当然，还有我使用的每一个应用都源源不断地弹出提示，它们一个个都在请求、央求、乞求获得更多权限。不，你不能查看我网络上的其他设备。不，你不能访问我的相机。不，你不能精确定位我的物理位置。

> Seriously, I am exhausted by it all. In a sense, my last few `[redacted]` decades of using computers have felt like watching people I don’t know install new pieces of furniture in my home, all without asking. And these days, you apparently have to check that chair to make sure there isn’t a microphone hidden in it.

说真的，我对这一切已经疲惫不堪了。在某种程度上，我过去几十年的 `[redacted]` 电脑使用经历，就像是看着一群我不认识的人在未经我允许的情况下，往我家里安装新家具一样。而如今，你显然还得检查那把椅子，确保里面没有藏着麦克风。

> Just to state the obvious: I don’t want to encounter literal, actual audio surveillance while I’m moving rectangles around on a screen. But even more than that, I want a tech industry that wouldn’t even consider that as an option.

说点显而易见的话：我不想在屏幕上移动矩形框时，碰到真正字面意义上的音频监控。但比这更重要的是，我希望整个科技行业根本不会把这当作一个选项来考虑。

![A blue microphone icon with a lightly pulsing halo emanating from underneath it.](https://ethanmarcotte.com/media/i-spy-pulse.svg)

> [^1]: This isn’t the actual modal: this is a mockup I designed. I’m not trying to single out any specific application here.

[^1]: 这并不是实际的 modal：这是我设计的一个 mockup。我并不是想针对某个特定的应用。
