---
title: '《Balatro 时间线》'
date: 2026-11-29T10:40:43+08:00
draft: false
source: "Hacker News"
originalTitle: 'The Balatro Timeline'
originalUrl: "https://localthunk.com/blog/balatro-timeline-3aarh"
hnUrl: ""
points: 
comments: 
---

> It’s been approximately 3 years since I began work on Balatro - and in that time I have personally documented almost nothing about the journey. This is something that has bothered me since the game launched. I am constantly forgetting major moments in development or milestones. It’s about time I start writing down what happened, I say better late than never!

大约 3 年前我开始着手开发 Balatro —— 这段时间里，我几乎没有留下任何关于开发历程的个人记录。自游戏发售以来，这件事一直困扰着我。我总是不断遗忘开发过程中的重大时刻或里程碑。是时候开始记录发生过的一切了，我想说：迟做总比不做强！

> This is an account of everything related to Balatro development in chronological order, up to and including the launch day. This should tell the story but more importantly it will serve as a source of truth for me when I look back on this time in a few years to recall the details correctly. I already notice talking to friends, players, and media that I contradict myself on some of the details from time to time. I’ll try and keep this up to date as I remember more about what happened.

这是一份按时间顺序整理的记录，涵盖了与 Balatro 开发相关的所有事情，一直写到上线当天。它应该能把整个故事讲清楚，但更重要的是，当几年后我回顾这段时光时，它将成为我的 source of truth（唯一可靠的事实来源），帮我准确地回忆起其中的细节。在与朋友、玩家和媒体的交流中，我已经注意到，自己时不时会把某些细节说得前后矛盾。随着我对当时发生的事情记起更多，我会尽力持续更新这份记录。

> **December 13th, 2021**

**2021 年 12 月 13 日**

> - This is the creation date for **template**, a folder in my **Learning/Lua/** directory. This is the creation of the project that would eventually become Balatro.
> - I had saved up about 3 weeks of vacation time from my IT job, and since they didn’t allow people to accrue vacation year over year I just took off a bunch of time in December to work on some kind of project. At the very beginning of this time off I was working on a game called **Autohike**. I had been working on this game for a few months at this point but I wasn’t really feeling it anymore, so very early into my vacation I pivoted to cleaning up the code I had created and making a template for a new game.
> - The initial idea on Dec 13th was to create an online multiplayer version of **Big Cheat**, a game that a few friends and I had invented many years prior and played a ton based on the card games **Big 2** and **Cheat**.
> - This whole first week was mostly me trying to upgrade the engine I built with **Autohike** to better fit a card game.

- 这是 **template** 的创建日期，它是我 **Learning/Lua/** 目录下的一个文件夹。这就是那个最终演变成 Balatro 的项目的创建时刻。
- 我从 IT 工作中攒下了大约 3 周的假期，由于公司不允许员工将假期逐年累积，我就在 12 月请了一大段假，用来做某个项目。这段休假刚开始时，我正在做一款叫 **Autohike** 的游戏。到那时我已经在这款游戏上做了几个月，但已经不太有热情了，所以休假刚开始没多久，我就转向整理自己写过的代码，并为一款新游戏制作模板。
- 12 月 13 日的最初想法，是制作 **Big Cheat** 的在线多人版本。这是我和几个朋友多年前发明的一款游戏，我们基于纸牌游戏 **Big 2** 和 **Cheat** 玩了无数次。
- 整个第一周基本上都是我在尝试升级自己用 **Autohike** 构建的引擎，让它更适合卡牌游戏。

> **December 20th, 2021**

**2021年12月20日**

> - This is the creation date for **CardGame**, my current production working folder for all Balatro source code. I never bothered changing the name.
> - I remember spending a long time making custom pixel art for the red deck back and all the playing cards. It was the first time I had tried making proper pixel art.

- 创建日期为 **CardGame**，我当前的生产工作文件夹，用于所有 Balatro 源代码。  
- 我记得花费了大量时间为红色牌组背面和所有卡牌定制像素艺术。 这是我第一次尝试制作正规像素艺术。

> **End of December 2021**

2021 年 12 月底

> - I had a very weird prototype. There were no Jokers, there were no blinds to select, the upgrade system consisted of randomly choosing a card from the deck and slapping a weird ‘enhancement’ on it. But it definitely had the bones of Balatro at this point, so it was pretty clear that I abandoned the *online Big Cheat* idea immediately.
> - The game had the CHIP X MULT mechanic already. I really don’t know where this idea came from but it seemed very natural for a scoring system. Earlier in December I was watching videos of **Luck Be a Landlord** from Northernlion and that whole score attack concept really fuelled the direction I wanted to go with this game from this point onward.
> - I also made a very conscious effort not to play any more roguelike games starting now. I want to be crystal clear here and say that this **was not because I thought it would result in a better game**, this was because making games is my hobby, releasing them and making money from them is not, so naively exploring roguelike design (and especially deckbuilder design, since I had never played one before) was part of the fun for me. I wanted to make mistakes, I wanted to reinvent the wheel, I didn’t want to borrow tried-and-true designs from existing games. That likely would have resulted in a more tight game but it would have defeated the purpose of what I love about making games.
> - I started sharing progress with a few of my friends, but no builds were shared yet.

- 我有一个非常奇怪的原型。没有 Jokers，没有可选的 blinds，升级系统是从 deck 中随机选一张卡并给它贴上一个奇怪的 ‘enhancement’。但此时它肯定已经有了 Balatro 的骨架，所以很明显我立刻放弃了 *online Big Cheat* 的想法。

- 游戏已经有了 CHIP X MULT 机制。我真的不知道这个想法从哪里来，但它作为一个计分系统似乎非常自然。12 月初，我一直在看 Northernlion 的 **Luck Be a Landlord** 视频，那个整个 score attack 概念确实激发了我从那时起想要朝这个方向发展游戏的动力。

- 我还非常有意识地决定从现在开始不再玩任何 roguelike 游戏。我想在这里非常清楚地说，这**并非因为我认为这样会做出更好的游戏**，而是因为制作游戏是我的爱好，发布游戏并从中赚钱不是，所以天真地探索 roguelike 设计（尤其是 deckbuilder 设计，因为我以前从未玩过）对我的乐趣来说是其中的一部分。我想犯错，我想重新发明轮子，我不想从现有游戏中借用经过验证的设计。那可能会做出一个更紧凑的游戏，但这会违背我热爱制作游戏的初衷。

- 我开始和几个朋友分享进度，但尚未分享任何 builds。

> **January 2022**

**2022 年 1 月**

> - My vacation is over, but I am now fully immersed and ***obsessed****.* This is my favourite feeling in the world. When I was back in University I would routinely stay up until the wee hours of the morning working on my weird game projects and greet my parents while they made their morning coffee. I got back into this groove and starting in January I was hooked.
> - Evenings and weekends were Joker Poker time (my working title for Balatro, likely decided on early this month).
> - I iterate through some weird versions of the game, including a version where the only way to upgrade anything is to upgrade the cards in your deck in a sort of pseudo-shop, and those cards can be upgraded multiple times (think like Super Auto Pets, pets have different XP/levels when combined, same idea)

- 我的假期结束了，但我现在完全沉浸其中，并且 ***obsessed***。这就是我世界上最喜欢的感觉。当我回到大学时，我每天都会熬夜到清晨的早晨，忙着写我的奇怪游戏项目，还要在他们准备早餐咖啡时迎接父母。我重新进入这个节奏，从一月开始，我就已经上瘾了。

- 晚上和周末是 Joker Poker 的时间（我给 Balatro 起的临时标题，可能是在本月初就决定的）。

- 我会遍历一些奇怪的游戏版本，包括一种版本，其中升级任何东西唯一的方法是升级你的牌组里的卡牌，就像一个伪装成小店的商店；这些卡牌也可以多次升级（想想 Super Auto Pets，宠物当组合起来会有不同的经验值/等级，这也是同样的概念）。

> **February 2022**

**2022年2月**

> - I started adding Jokers to the game. I also was temporarily working remotely out of province for a few months starting at this time and found that my Balatro dev time took a pretty big hit.
> - I started adding different boss blinds to the game.

- 我开始向游戏中添加 Jokers。
- 我也在此时开始在省外远程工作了几个月，发现我的 Balatro 开发时间受到了很大冲击。
- 我开始在游戏中添加不同的 boss blinds 到游戏。

> **March 2022**

**2022年3月**

> - Early March marked an important event in the history of Balatro, and I wanted to describe why things happened the way they did. I stopped working on the project entirely.
> - I have been making games for about 10 years now and I have been doing visual art projects for much longer, and a very important habit I have developed for creative hobby projects is to **stop working on something when I no longer feel the drive**. This is for 2 main reasons; first, it allows me to move on to the next idea without totally burning out on the last thing. Second, and more importantly in this case, it allows me to take time off guilt free and possibly come back to the project later on without wrapping it in negative emotions.
> 	That leads us to…

- 3 月初，标志着 Balatro 的历史上一个重要事件，我想要描述事情发生的方式。我完全停止了对这个项目的开发。
- 我现在已经做了大约 10 年游戏，也做视觉艺术项目好长时间了，而且我为创意休闲项目培养了一个非常重要的习惯：当我不再对某件事有驱动力时，**停止做那件事**。这主要有 2 个原因；首先，它让我能够在没有完全对上一个项目燃尽的情况下，转向下一个想法。其次，更重要的是在这种情况下，它让我能够毫无负罪感地休息，并可能稍后回到项目中，而不会给它加上负面情绪。
	那把我们引向…

> **May 2022**

**2022年5月**

> - We are so back. This is the last month I am away from home but I start carving out my evenings and weekends to work on Joker Poker again.
> - My brain is teeming with ideas, I’m so excited about the game again, and I have a ton of momentum.
> - I create (and quickly scrap) a bunch of new systems to test, such as a separate currency for rerolls outside of $, and a ‘golden seal’ to be added to playing cards when you skip all blinds that returns that card to hand after it has been played
> - It is during this burst of productivity that I first start thinking about a possible Steam release of the game. This was the first time in my then 8 years of game development that I had even considered publicly releasing a game I had made. Normally they just end up going to a couple of friends, but honestly the main purpose of my games wasn’t for them to be **consumed**, but rather for them just to be **made**.
> - Another factor me starting to consider a Steam launch was that my partner was almost finished her PhD and the writing was on the wall that we may be moving out of province for good as she looked for a job. If this was the case, I would have to quit my job and look for work. I thought ***why not try and get a game developer job somewhere?*** To accomplish that, I thought having a Steam game in my portfolio would be a big benefit.
> - I really didn’t have any commercial aspirations at this time. All I knew about Steam is that there were about a million games on there and that very few could realistically make a living, so I didn’t think it was possible to consider it.
> - It was in during this month that my eventual developer name - LocalThunk - was incepted.
> - My partner was learning to code in R at the time, and she asked me “How do you name your variables?” I went on some rant about casing, using descriptive words, underscores, etc. She waits until I am finished and says “I like to call mine **thunk**”. I thought that was just about the funniest thing I had ever heard.
> - The way variables are declared in Lua is (sometimes) with the **local** keyword, thus **local thunk** was born! I wouldn’t choose this name for quite a while yet but this is the moment I looked back on when I was finally ready to create a developer handle online.

- 我们回来了。这是我离开家的最后一个月，但我开始把我的晚上和周末留出来，再投入到 Joker Poker 中。
- 我的大脑里充满了想法，我又对这个游戏感到又兴奋了，而且有大量势头。
- 我创建（并很快放弃）了一批新系统来测试，例如一个用于重新掷的独立货币，不包括 $, 还有一个 “golden seal”，可以加到扑克牌上，当你跳过所有盲注时，它会把那张牌交回手中，在它被玩过之后。
- 正是在这个生产力爆发的时候，我第一次开始考虑游戏的可能 Steam 版 发布。这是我当时 8 年的游戏开发经历中第一次考虑公开释放我做出来的游戏。正常情况下，它们最后会给朋友几个玩。但说实话，我的游戏的 主要 目的 并不 是 让 他们 被 **消费**，而是 就 只是 **被 制作**。
- 我开始考虑 Steam 发布 的 另一个因素 是，我的伴侣 几乎 完成 她 的 PhD，而且 写 的 很 清楚 我们 可能 会 搬到 别的 省 搬 走，因为 她 在 找 工作。如果 这样，我 就 得 辞职 找 工作。我 想 ***为什么 不 试着 在 某个 地方 找 一份 游戏 开发 工作 呢？*** 为了 做到 那 样，我 认为 在 我 的 作品集 里 放 一款 Steam 游戏 会 是 大 的 好处。
- 我 当时 没有 任何 商业 抱负。我 对 Steam 所 知道 的 是，上面 有 约 一个 百万 游戏，而且 很 少 有 可能 能 实际 赚钱，所以 我 不 认为 考虑 是 可能 的。
- 正 是在 这个 月 里，我 最终 的 开发 者 名字 - LocalThunk - 被 创造 出来 了。
- 我 的 伴侣 当时 在 学习 R，并且 问 我 “你 怎么 给 变量 命名？” 我 就 开始 说 一 堆 关于 大小写、 使用 描述 性 词语、 下划线 等 的 胡说。她 等 我 说完 就 说 “我 喜欢 叫 我 的 **thunk**”。我 觉得 那 是 我 听过 最 好笑 的 话。
- Lua 中 变量 声明 的 方式 是 （有时） 用 **local** 关键字，因此 **local thunk** 就 出生 了！我 并 没 有 很 久 就 选 这个 名字，但 这 是 我 最后 一次 回头 看 的 时刻，当时 我 终于 准备 好 在 线 创建 开发 者 名字 了。

> **June 2022**

**2022 年 6 月**

> - Still working on the game (details of what exactly I was adding at this point are fuzzy). I think by this time Joker Poker has economy, a bunch of Jokers, and generally resembles the current version of Balatro.
> - I share a new version of the game with some friends.

- 仍在开发该游戏(细节模糊，当时正在添加的具体内容不确定)。我认为此时Joker Poker 拥有 economy（经济）， 一堆Jokers， 并且整体上类似于Balatro 的当前版本。
- 我与一些朋友分享了游戏的新版本。

> **August 2022**

**2022年8月**

> - One of those friends gets back to me months later with very high praise. Unexpectedly high. He mentions that he has played the beta for dozens of hours.
> - In all my years of sharing projects with friends I had never received feedback like that. I couldn’t believe it, and it really pushed me over the edge to fully flesh out this idea. It was really great knowing that this game was actually being enjoyed by someone I know, and I wanted to prove to him, my other friends, my partner, my family, and myself that I could make something really fun and interesting.
> - At this point I started ***really*** increasing scope. More Jokers, Controller support, touch support, Jimbo the cheeky tutorial character, a soundtrack, proper sound effects, special editions for cards, and way more got added to the docket. I felt like scope creep incarnate, and it was amazing.

- 我的朋友过了一段时间再回复我，给出了非常高的赞誉。高得出乎意料。他提到他已经玩了几十小时的测试版。
- 在我与朋友分享项目的所有年里，我从未收到过这样的反馈。我难以置信，这真的推动我把这个想法完全发展出来。能知道这款游戏真的被我认识的人喜欢，我本想向他、我的其他朋友、我的伴侣、我的家人以及自己证明，我能做出真的很有趣的东西。
- 在这个时候，我开始***真的***增加范围。更多的小丑，手柄支持，触控支持，Jimbo 这个调皮的教程角色，原声带，适当的音效，卡牌的特殊版本，以及更多的内容被加到了待办列表上。我觉得自己像范围膨胀的化身，这太棒了。

> **January 2023**

**2023 年 1 月**

> - As anticipated, my partner got a really great job in a different province and I quit my job to move there with her. I was really excited for this new chapter in our lives, and I also decided to not look for work for the next 3-6 months and develop Joker Poker full time.
> - It was the perfect opportunity to work as a game dev full time (even if for free) and I didn’t know if I would ever have the chance again. I had some money saved up, so starting this month I really leaned into it.

- 预料到，我的伴侣在另一个省份找到了一份非常好的工作，而我为了搬去那里和她一起辞职了。我对这段新生活充满期待，并且我也决定在接下来的 3-6 个月内不找工作，而是全职游戏开发 (Joker Poker).
- 这是全职游戏开发的完美机会（即使是免费的），而且我不知道将来是否会有再次机会。我已经存了一点钱，所以从这一月起我真的投入使用了。

> **February 2023**

**2023年2月**

> - I took a brief vacation to surf in California with some friends. I showed them the new build I had been working on - a version that would end up on Steam within a few months. This version now had Vouchers!

我在加利福尼亚短暂度假，和朋友一起冲浪。  
我向他们展示我一直在开发的新版本——这款将在几个月内上 Steam。  
这个版本现在有 Vouchers！

> **March 2023**

**三月 2023**

> - This month I contacted [Luis Clemente](https://www.mobygames.com/person/1646873/luis-clemente/) on the freelance website Fiverr and he delivered an absolutely amazing soundtrack for Joker Poker. Really knocked it out of the park. I was very nervous about this because it was (at the time) the only money I had spent or planned to spend on the game.
> - I also showed the game to some friends during a discord call, and one friend made the suggestion that there should be a *flaming effect on your score* if you get a really good hand. I hated the idea at first, but I sat with it for a while and knew I was wrong. That flaming score effect really fit perfectly with the game I was trying to create. Sure glad I listened to him!
> - I workshopped a list of ~20 names for the game. I saw that the game ‘Joker Poker’ was already an app on the app store, but beyond that it felt just a bit too silly for the vibe I was shooting for. I sent this list of new names to my friends and got all of their feedback. Balatro was among that list but nobody picked it. Something about it really stuck with me so I just went with it.

- 这个月我通过自由职业平台 Fiverr 联系了 [Luis Clemente](https://www.mobygames.com/person/1646873/luis-clemente/)，他为 Joker Poker 制作了一份绝对惊艳的配乐。干得漂亮。我对这件事非常紧张，因为（当时）这是我在游戏上花掉或计划花掉的唯一一笔钱。
- 我还在一次 Discord 通话中向一些朋友展示了游戏，一位朋友建议：如果你拿到一手好牌，应该在你的分数上添加 *火焰得分效果*。起初我很讨厌这个想法，但我琢磨了一段时间，意识到自己错了。那个火焰得分效果与我试图创建的游戏完美契合。真庆幸听了他的建议！
- 我为游戏名称打磨了一个包含约 20 个选项的名称列表。我发现游戏“Joker Poker”已经是 App Store 上的一款应用了，但除此之外，它对我所追求的氛围来说又显得有点太傻乎乎了。我把这个新名称列表发给朋友们，收集了他们的反馈。Balatro 也在列表之中，但没有人选它。有什么东西让我对它念念不忘，所以我最终就选了它。

> **April 2023**

**2023 年 4 月**

> - I started creating store assets this month. I created a trailer, got my screenshots, and paid the very scary $100 Steam fee to upload a game. I also had a pretty massive code refactor at this point.
> - The name is officially **Balatro**.
> - I was pretty overwhelmed by Steam, just starting to look into things like ***how to launch an indie game?*** was really freaking me out. There are so many games released on Steam every day and so much noise about what you should and shouldn’t do, what type of game you should make, what method you should use to market it. It was a real shock to me that even though I had this game that I poured so much time into that it didn’t really seem to matter. I didn’t think this game would sell any copies before this and my initial research into Steam reinforced that idea to me.

- 我本月开始创建商店资产。我制作了预告片，拿到了我的截图，并支付了惊人的 100 美元 Steam 费用来上传游戏。我当时也进行了相当大的代码重构。
- 这个名字官方名称是 **Balatro**。
- 我对 Steam 感到非常不知所措，正开始探索比如 ***how to launch an indie game?*** 这类问题，这让我真的抓狂。每天 Steam 上都有这么多新游戏上线，还有关于你应该做什么、该玩什么类型、如何推广这些游戏的噪音太多。让我惊讶的是，虽然我已经把这款游戏投入了大量时间，但它似乎并没有真正重要。我没想到这款游戏在此之前根本不会卖出任何副本，我最初对 Steam 的调查也强化了这一点。

> **May 2023**

**2023 年 5 月**

> - I downloaded Slay the Spire and played it for the first time. Holy shit. now ***that*** is a game.
> - I did this because I was having some troubles in my controller implementation and I wanted to see how they handled controller inputs for a card game but I ended up getting sucked in. Thank goodness I avoided playing it until now because I surely would have just copied their incredible design (intentionally or subconsciously).
> - In late May, I uploaded the first public Beta build to Steam, set my store page live, and saw exactly what I expected to happen happened: nothing. The fact that I wasn’t anticipating any fanfare probably saved me some heartache because I didn’t end up feeling dejected from the very tepid response my free Beta was getting from players.
> - Feedback started coming in from the Beta players. This marks the beginning of a more player-focused development strategy I would adhere to instead of just listening to my gut all the time.
> - By end of May, Balatro had 48 wishlists on Steam

- 我下载了 Slay the Spire 并第一次玩了它。天哪。现在 ***那*** 才是游戏。
- 我这么做是因为我在控制器实现方面遇到了一些麻烦，我想看看他们如何处理卡牌游戏的控制器输入，但最终我还是被吸引了进去。幸好我一直避免玩它直到现在，因为我肯定就会直接复制他们那令人惊叹的设计（intentionally or subconsciously）。
- 五月下旬，我将首个公开 Beta 构建上传到 Steam，上线了商店页面，然后看到了我预料之中的事情发生：什么都没有。我并未期待任何喧嚣这一事实或许让我免去了一些心碎，因为我并没有因免费 Beta 版从玩家那里获得的极为冷淡的反响而感到沮丧。
- Beta 玩家的反馈开始陆续传来。这标志着我将遵循一种更加以玩家为中心的开发策略的开始，而不是总是听凭直觉。
- 到五月底，Balatro 在 Steam 上有了 48 个愿望单。

> **Early June 2023**

**2023年6月初**

> - This is about the time when Balatro stopped being a pure hobby for me.
> - YouTubers started covering the game. It was mostly small and indie game specific channels, but the attention definitely started growing over time. The Discord server I had made for feedback about the game started taking up more of my time. However, at this time there was nothing to indicate that the game was going to start popping off.
> - Even so - I started really thinking about the commercial viability of the game. *Could I actually make some money from this?* I saw a glimmer of a possibility that this might turn into something.
> - My partner and I went on a big backcountry canoe trip for a few days. During this trip we talked about the future of this game and what it meant for my work. Even with the mild momentum I was ready to move on, and since back in January I told her this would be at most 6 months I felt that I shouldn’t push it too much longer. It had already been a year and a half of dev at this point.
> - I prepared to launch the game in 2 weeks. The release date went live on my Steam page, and I started thinking about moving on to looking for a job again and getting back into normal software/IT work.
> - I got a DM on twitter from a scout at Playstack, my eventual publisher. I was super excited but this also complicated things. This was a very tumultuous time in the history of the game because I was in limbo between ***nothing will come of this game and I want to move on with my life*** and ***what if I could do this as a job?***
> - By June 10th, Balatro had 183 wishlists on Steam

- 大概就是从这个时候开始，Balatro 对我来说不再只是一个纯粹的爱好。
- YouTubers 开始报道这款游戏。大多是小众的、专注独立游戏的频道，但关注度确实在随着时间逐渐增长。我之前为了收集游戏反馈而创建的 Discord server 开始占用我越来越多的时间。不过，此时还看不出任何迹象表明这款游戏会开始爆火。
- 即便如此，我开始认真思考这款游戏的商业可行性。*我真的能从中赚到钱吗？* 我看到了一丝可能性，觉得它或许能变成某种东西。
- 我和我的伴侣去了一次为期几天的偏远地区独木舟之旅。在旅途中，我们聊了这款游戏的未来以及它对我的工作意味着什么。即便只有这点微弱的势头，我已经准备好翻篇了，而且自从一月份我就告诉她这最多只会花 6 个月，所以我觉得不该再继续拖下去。此时已经花了一年半的时间开发。
- 我做好了在两周后发布游戏的准备。发行日期已经在我的 Steam 页面上线，我开始考虑重新找工作，回到正常的 software/IT 工作里去。
- 我收到了 Playstack 的一位 scout 在 Twitter 上发来的 DM，Playstack 就是我后来的发行商。我特别兴奋，但这也让事情变得复杂起来。这是这款游戏历史上非常动荡的时期，因为我夹在 ***这游戏不会有任何结果，我想继续过我自己的生活*** 和 ***如果我把它当成一份工作来干会怎样？*** 之间摇摆不定。
- 截至 6 月 10 日，Balatro 在 Steam 上有 183 个愿望单。

> **Mid June 2023**

**2023年6月中旬**

> - Dan Gheesling plays Balatro on his stream. This is a massive streamer for my game (and a great guy!), and it starts making my wishlist numbers spike.
> - Other medium sized Youtubers and streamers start playing the game, it is building momentum. At this point the game was spreading entirely from word of mouth. I had posted a few things on Reddit and Twitter but really nothing that ever gained meaningful traction; now the game had inertia by itself.
> - It becomes clear that I should pursue the game a little further. I am approached by a few different publishers around now. I get some really great support and advice from my parents about everything going on. I strongly consider going it alone, but I also know that I need some help with all the public facing things, marketing, possible porting and just navigating this new thing I knew nothing about.
> - I hire a lawyer to help me with all the contract negotiations, help me set up a business, and I decide to sign with Playstack after speaking to studios that have worked with them in the past. They can replace whatever salary I would have made from an IT job, so this is my job now!
> - While this was a very exciting time, it was also *incredibly* stressful. I’m not used to dealing with so many people, and I felt pressure from so many different directions that I wasn’t expecting.
> - I created a demo version of the game that only lasted 50 rounds after my free Beta tester queue started getting bigger. At this point I had 300 beta testers for the full game and didn’t really need any more. This demo strategy wasn’t the best idea, but it allowed people to see what Balatro was all about without just getting the full game for free. The demo was getting around 10-20 concurrent players, which was really mind blowing for me at the time.
> - By end of June, Balatro had 2440 wishlists on Steam

- Dan Gheesling 在他的直播中玩 Balatro。这位 streamer 为我的游戏带来了巨大的关注（而且是个很棒的家伙！），这也让我的 wishlist 数量开始急剧上升。  
- 其他中等规模的 Youtubers 和 streamers 开始玩这款游戏，它逐渐获得动力。在此阶段，游戏完全是靠口耳相传在传播的。我曾在 Reddit 和 Twitter 上发布过几条内容，但真的没有任何能获得实质性 traction；现在游戏已经自行产生了惯性。  
- 很明显，我应该进一步推进这款游戏。我最近被几家不同的发行商接触到了。我从父母那里获得了非常棒的支持和建议，关于当前的所有情况。我强烈考虑独自开发，但我也知道我需要在公开发布、营销、可能的移植以及整体运营方面得到帮助，因为我对这新事物一无所知。  
- 我雇佣了一位律师来协助我进行合同谈判，帮助我设立公司，并在与过去曾与他们合作的工作室沟通后决定与 Playstack 签约。因此这已成为我的工作！  
- 虽然这段时期非常令人兴奋，但也 *incredibly* 充满压力。我并不习惯与这么多人打交道，我也感受到来自各个方向的巨大压力，这些是我未曾预料到的。  
- 我创建了一个只有 50 轮的演示版本，在我的免费 Beta tester 队列开始变大后。此时我已有 300 个全版游戏的 Beta testers 真的不需要更多。这个演示策略并不是最佳的想法，但它让人们在不花费免费全版游戏的情况下了解 Balatro 是什么。演示期间大约有 10-20 位同时在线玩家，这在我当时真是惊人。  
- 到六月底，Balatro 在 Steam 上已有 2440 wishlists。

> **July 2023**

**2023年7月**

> - I release big updates around this time for the playtesters. I add the skip tag system, and I totally revamp the tutorial to basically what it is today.
> - The trajectory for the game appears at this time to be big enough for me to replace my income for a year at least. This was so exciting to me, I hadn’t really thought about it before because I was doing this work on my weekends and during my evenings anyway.
> - After a bunch of negotiations I finally sign a publishing deal with Playstack. I won’t go too far into whether or not people should or shouldn’t have a publisher, but for me at this time it was crucial that I have some publishing help. They outlined a very sensible release plan for the game (one that we adhered to almost exactly until launch in Feb 2024) and they really expanded the audience a ton with support for more languages and porting on day 1 for every major console.
> - My demo is getting some attention from streamers still, but one day in mid July, Northernlion was pitched the game on his stream from Dan Gheesling and ended up playing it that same day. I was in the chat watching, totally dumbfounded, that someone I watched on Twitch/YouTube for over a decade at that point was playing my game. I text all my friends about it, they are all shocked as well. At the time I was more concerned about a potential crash or something going horribly wrong but I did also try to just sit, watch, and enjoy the surreal moment.
> - Northernlion was playing the 50 round demo version - and after he quickly ran through all 50 rounds I got his attention and gave him a key to play the full beta version. I think some people weren’t super fond of this because he got special treatment - but honestly I was more in fan mode than dev mode. Looking back I’m glad I gave him the key - that was a massive moment for my game and even though it was tricky to navigate.
> - Playstack and I decide that we should take down the demo and come up with a better strategy than limiting players to 50 rounds
> - By end of July, Balatro had 28,661 wishlists on Steam

- 我在这个时期会发布大型更新给 playtesters。我添加了跳过标签系统，并且完全重新设计教程，使其基本上成为现在的样子。  
- 当时游戏的发展轨迹看起来足以让我至少在一年内替换我的收入。这对我来说非常令人兴奋，我在此之前并没有真正想过，因为我已经在周末和晚上进行这项工作。  
- 在进行了一系列谈判后，我终于与 Playstack 签订了发布协议。我不想过度探讨人们是否应该或不应该拥有发行商，但在我当时看来，拥有出版帮助至关重要。他们为游戏制定了非常合理的发布计划（我们几乎 Exactly 遵循到 2024 年 2 月的发布），并且极大地扩大了受众，通过支持更多语言以及在所有主要主机上于发布日即时进行移植。  
- 我的演示仍然在吸引一些直播者的关注，但在七月中旬，Northernlion 在 Dan Gheesling 的直播中被推荐了这款游戏，并在同一天进行了游玩。我正在聊天中观看，完全惊呆了，因为在那段时间我观看了超过十年的 Twitch/YouTube 的家伙正在玩我的游戏。我给所有朋友发了消息，他们也都惊讶不已。当时我更担心可能出现崩溃或其他灾难性问题，但我也尝试坐下来观看并享受那种超现实的时刻。  
- Northernlion 在 50 个回合 demo 版本中进行了游玩 - 并且在他迅速完成全部 50 回合后，我引起了他的注意并给了他一个 key 来玩完整的 beta 版本。我认为有些人不太喜欢这一点，因为他获得了特殊待遇 - 但老实说，我更多处于 fan 模式而非 dev 模式。回顾过去，我很高兴给了他 key - 那对我的游戏来说是一个巨大的转折点，尽管这很难操作。  
- Playstack 和我决定取下 demo 并制定比限制玩家 50 回合更好的策略  
- 截至七月底，Balatro 在 Steam 上已有 28,661 个愿望列表

> **August 2023**

2023 年 8 月

> - The new demo plan is in place, and most of August is me preparing for a September release of this demo. The plan now is to make the demo **content** limited instead of **round** limited. This means that players can play as much as they want, which is much more sensible.
> - The demo should be ready a couple weeks before the Fall 2023 Next Fest in October. Next Fest is a festival set up by Steam to shine a spotlight on upcoming games for the platform. While we weren’t planning on adding Balatro as an official entry in the October 2023 Next Fest - we thought having a demo available at the same time as the festival might gather some incidental attention.
> - This is when my sleep and heart started having issues. I have talked about this a tiny bit in the past, but I really struggled with my physical and mental health from this time onward all the way up to launch. This was entirely because of the stress around dealing with the public, players, and the pressure to get everything done before February 2024.
> - We start exploring the feasibility of porting the game to different platforms. I won’t talk about this much more because of the agreements around those platforms, but suffice it to say this ended up being a very large portion of my work time over the coming months
> - By end of August, Balatro had 38,011 wishlists on Steam

- 新的 Demo 计划已就绪，8 月的大部分时间我都在为 9 月发布该 Demo 做准备。现在的计划是让 Demo 变为 **内容限制** 而非 **回合限制**。这意味着玩家可以无限畅玩，这更加合理。
- Demo 预计将在 2023 年 10 月举行的 Steam 秋季新品节（Fall 2023 Next Fest）前几周准备就绪。新品节是 Steam 设立的一个活动，旨在为平台即将推出的游戏提供聚光灯。虽然我们没有计划在 2023 年 10 月的新品节中将《Balatro》作为官方参展作品，但我们认为在节日期间同步提供 Demo 或许能吸引一些额外的关注。
- 就是从这个时候开始，我的睡眠和心脏出现了问题。我过去略微提过这一点，但从那时起一直到发售，我都在与身心健康问题作斗争。这完全是因为应对公众、玩家以及在 2024 年 2 月前完成所有工作的压力所导致的。
- 我们开始探索将游戏移植到不同平台的可行性。由于相关平台协议的限制，我不会对此多加阐述，只能说这最终占据了未来几个月我工作时间的很大一部分。
- 8 月底时，《Balatro》在 Steam 上已拥有 38,011 个愿望单。

> **September 2023**

**2023年9月**

> - I start converting all the text in the game to an external english file to facilitate localization to other languages. I didn’t plan on having this game translated when it was a hobby so I had to do this all after the fact. It didn’t end up being too horrible, just some rework that I could have saved if I knew I was doing this from the beginning.
> - Near the end of September, I launch the new demo on Steam. People generally really like it! I try and make some tweaks based on player feedback, but it’s clear this approach is much better than limiting players to 50 rounds.
> - The last few months I have been very involved in the Balatro Discord server. I try and chat with players all the time, and I try to take their criticisms seriously. I feel like the demo and beta players knew more about how to play the game properly than I did, so I found it was really important to listen to what they had to say about the game in order to properly assess what I need to change or tweak for balance.
> - By the time the September demo is live, there are tons of players chatting in the Discord server all the time. I feel pretty overwhelmed by it all but I feel like I need to interact with them constantly. I didn’t want to waste the opportunity, and we also chatted a lot about general design things that players might be interested to see in the full 1.0 version of the game.
> - By end of September, Balatro had 49,791 wishlists on Steam

- 我开始将游戏中的所有文本提取到外部英语文件中，以便于后续本地化为其他语言。起初把这款游戏作为爱好项目开发时，我并未计划进行翻译，因此不得不在事后补课般完成这项工作。结果倒也没那么糟糕，只是些返工，如果从一开始就知道要做这件事，本可以省下这些功夫。
- 9 月底，我在 Steam 上发布了新的试玩版。玩家普遍反响很好！我尝试根据玩家反馈做一些微调，但很明显，这种方式比将玩家限制在 50 回合内要好得多。
- 过去几个月，我深度参与了 Balatro 的 Discord 服务器运营。我尽量一直和玩家聊天，并认真对待他们的批评。我觉得试玩版和测试版玩家比我更懂如何正确地玩这款游戏，所以认真倾听他们对游戏的看法，对于准确评估我需要为平衡性做出哪些更改或微调至关重要。
- 等到 9 月试玩版上线时，Discord 服务器里已经有大量玩家持续活跃。我感到有点应接不暇，但又觉得必须持续与他们互动。我不想错失这个机会，我们也聊了很多玩家可能感兴趣的、关于正式 1.0 版本的通用设计构想。
- 截至 9 月底，Balatro 在 Steam 上已获得 49,791 个愿望单。

> **October 2023**

2023 年 10 月

> - Next Fest goes live early in the month, and as anticipated we do catch a lot of attention for having a demo live at the same time. We get pretty good coverage in general around this time from YouTubers, streamers, and even some media.
> - We originally planned on taking the demo down a week or so after the Next Fest ended, but so many people kept playing it that we decided to keep that version of the demo live for quite a while longer.
> - I started finalizing the content plan for the 1.0 version of the game. The biggest addition is the inclusion of a sort of ‘ascension’ system. This is from Slay the Spire (see? Told you I’d steal from it) but I think it was a super cool way to add difficulty and give players a sort of checklist to work through.
> - I also had a meeting with Playstack this month where I described to them the final content in the game, including ‘120 Jokers’. Later that week I had another meeting with them, and someone mentioned something about 150 Jokers. I couldn’t remember if I accidentally said I was going to make 150 or if they misheard me, but either way I thought that 150 was a much better number so I added 30 more Jokers to the plan.
> - I can’t remember if it was now or in September, but we enlist the help of Maarten De Meyer to help with our porting efforts. Maarten was absolutely instrumental in getting Balatro on every platform, and frankly he’s a Love2D wizard.
> - My sleep and my heart are getting worse. Every few nights I need to sleep sitting upright on the couch because sleeping while lying down kept getting interrupted by my heart. I stupidly thought that I couldn’t handle going to the doctor while dealing with all the dev and business stuff swirling around at the time. I felt totally overwhelmed.
> - By end of October, Balatro had 77,380 wishlists on Steam

- Next Fest 在月初上线，正如预期的那样，由于我们的 demo 同时上线，确实吸引了不少关注。这段时间我们通常能获得不错的曝光，来自 YouTubers、主播，甚至一些媒体。
- 我们原本计划在 Next Fest 结束一周左右后下架 demo，但依然有非常多的玩家在玩，于是我们决定让这个版本的 demo 继续在线运营相当长一段时间。
- 我开始敲定游戏的 1.0 版本内容计划。最大的新增内容是一种类似于"进阶（ascension）"的系统。这个灵感来自 Slay the Spire（看吧？我说过我会借鉴它），但我认为这是一个非常棒的方式来增加难度，同时给玩家提供一个可以逐步完成的目标清单。
- 我这个月还和 Playstack 开了一次会，向他们描述了游戏的最终内容，包括"120 个 Joker"。那周晚些时候，我又和他们开了另一次会，有人提到了 150 个 Joker 的事。我记不清是自己不小心说要做 150 个，还是他们听错了，但不管怎样，我觉得 150 是个更好的数字，于是我在计划里又加了 30 个 Joker。
- 我记不清是现在还是九月份，我们请来了 Maarten De Meyer 协助我们的移植工作。Maarten 对把 Balatro 送上每一个平台起到了不可或缺的作用，坦白说，他简直是个 Love2D 巫师。
- 我的睡眠和心脏状况越来越糟。每隔几晚我就需要坐在沙发上、靠着睡，因为躺下睡觉时心脏总会被不断打断。我当时愚蠢地以为，在处理这堆围绕在身边的开发和业务事务的同时，自己没法抽身去看医生。我感到彻底不堪重负。
- 到十月底，Balatro 在 Steam 上已累积 77,380 个愿望单

> **November 2023**

**2023 年 11 月**

> - We keep the demo up for the entire month of November since our player numbers are still pretty high. More of the same from previous months. This is basically crunch time, so for the next couple months I’m just working on finishing everything in my plan.
> - The game is to be launched right after the following Next Fest scheduled for February 2024. This means that we want a new version of the demo with slightly different content to be available for that Next Fest, so I am working on that on the side.
> - Additionally, we have an idea to make an invitational tournament for streamers with an early build of this new version of the demo. This is scheduled to happen some time in late January 2024.
> - By end of November, Balatro had 87,280 wishlists on Steam

- 我们保留演示版整个十一月，因为玩家人数仍然很高。与前几个月无大差异。这基本上是冲刺期，所以接下来的几个月我只专注于完成计划里的一切。
- 游戏将在随后的 February 2024 Next Fest 之后发布。这意味着我们希望有一个略有不同内容的新演示版本能在那个 Next Fest 发布，所以我为此在一边努力。
- 此外，我们有个想法，要用这新版演示文稿的早期构建版组织一场主播邀请赛。计划安排在 2024 年 1 月下旬进行。
- 截至十一月底，Balatro 在 Steam 上的愿望单数量达到 87,280 个

> **December 2023**

**2023 年 12 月**

> - More of the same. By this time it’s clear we can launch on every platform thanks to monumental effort by both Maarten and his wizardry and also a massive amount of optimization to my code base that I had worked on over the previous months.
> - We decide to take down the demo by the end of December because we want some breathing room before we launch the next iteration
> - By end of December, Balatro had 94,212 wishlists on Steam

- 同样如此。此时，我们可以发行到每个平台，得益于 Maarten 的巨大努力和他的巧手，同时也得益于我之前的几个月对代码库的大量优化。
- 我们决定在年底前下架演示版，以便在推出下一次迭代前喘口气。
- 12 月底前， Balatro 在 Steam 上已有 94,212 份愿望清单。

> **January 2024**

**2024 年 1 月**

> - My heart is really bothering me. I routinely can’t sleep until the sun comes up, and my mental health is really suffering. I love working on the game but working on it so publicly and with such an intensity for so long is really catching up with me.
> - One night I am watching the movie ***The Abyss*** with my partner and suddenly I get tunnel vision, my heart is absolutely pounding and I feel like something is seriously wrong. I sit on the couch for a while, totally freaked out. I’m really scared.
> - I call my doctor and see him the next morning for an appointment. He assures me that this wasn’t a heart attack or heart failure but an anxiety attack. I am not normally an anxious person and have never had issues with this in the past but I think the intense stress for such a long time has done quite a bit of damage.
> - He asks me if my work has been stressful lately. I don’t even know how to explain.
> - January 19th is the invitational tournament. We have 6 streamers participate. This was actually a really great moment for me to sit back and watch the fruits of my labour for once - not work on the game and just enjoy.
> - My partner and I order sushi, sit down and watch the multi-stream broadcast by MurphyObv playing a hilarious character. It was probably my favourite moment of the entire pre-launch phase of the game. Just really wonderful to see this silly game come together for a moment and watch a bunch of people participate like a community.
> - Hafu wins, because of course she does. She’s Hafu!
> - We announce the launch date of the game; February 20th
> - By end of January, Balatro had 114,977 wishlists on Steam

- 我的心脏真的很不舒服。我经常要等到太阳升起才能入睡，心理健康也受到了很大影响。我很喜欢开发这款游戏，但这么久以来一直如此公开、如此高强度地开发它，已经开始反过来拖累我了。
- 一天晚上，我和伴侣一起看电影 ***The Abyss***，突然我的视野变窄，心脏疯狂狂跳，感觉非常不对劲。我在沙发上坐了一会儿，完全被吓坏了。我真的很害怕。
- 我打电话给我的医生，第二天早上去看了门诊。他向我保证，这不是心脏病发作或心力衰竭，而是焦虑发作。我平时并不是一个容易焦虑的人，过去也从未出现过这方面的问题，但我认为长期处于这种高强度压力下已经造成了相当大的伤害。
- 他问我，最近的工作是不是压力很大。我甚至不知道该怎么解释。
- 1 月 19 日是邀请赛。有 6 位主播参加。这对我来说其实是一个很好的时刻，让我总算有一次可以坐下来看看自己的劳动成果——不用做游戏，只是享受。
- 我和伴侣点了寿司，坐下来观看 MurphyObv 扮演一个滑稽角色的多路直播。这很可能是我整个游戏发售前阶段最喜欢的时刻。看到这款有些傻气的游戏在这一刻汇聚成形，并看到一群人像一个社区一样参与进来，真的很美好。
- Hafu 赢了，当然如此。她可是 Hafu！
- 我们宣布游戏的发布日期；2 月 20 日
- 到 1 月底，Balatro 在 Steam 上的愿望单数量达到 114,977 个

> **February 2024**

**二月 2024**

> - I was still working on implementing stuff in the game in February believe it or not. I was in super crunch mode.
> - I had a private server made a little while earlier with testers from the Balatro community that I felt exhibited an exceptional ability to give feedback, understand the vision of the game, and analyze the flaws with it. I think this was instrumental in making sure that the 1.0 version of the game really started fun out the gate. I chatted with them a ton this month.
> - I knew there would be tweaks after launch but this was important to ensure that something catastrophic didn’t happen.
> - We have a really strong Next Fest. We get a ton of coverage from streamers, YouTubers, and media yet again. Balatro is one of the most played games of the festival.
> - I start properly playing the game myself about a week before launch - and it’s actually *fun*. I have a pretty emotional moment where I feel like I did the thing I set out to do. Finally. I made the fun game I wanted to make.
> - We have an absurd amount of momentum leading up to launch day, far more than what anyone was expecting.
> - February 19th rolls around. The 19th is the review embargo day, and Playstack did a truly exceptional job getting this game in the hands of traditional media to write their reviews before launch. I didn’t know what to expect, this was a pretty weird game after all. Average ratings of 6 or 7?
> - The first big review is from PC Gamer: 91. Playstack and I are on a call when they break the news to me, and I can tell they are pretty shocked. I am shocked. That rating doesn’t make any sense.
> - More ratings pour in, and by the time the day is done we are sitting above 90 on both Metacritic and OpenCritic. I wasn’t even thinking that this was a possibility, but it sure did build a ton of hype for launch day. I don’t think I would have rated Balatro higher than an 8 and I made the damn thing.
> - By launch day, Balatro has 208,401 wishlists on Steam
> - February 20th, 8am PST is when the game is supposed to go live across all platforms. We launch it 15 minutes early. I cannot describe to you how nervous I am that I’ll be patching like a madman not only all day, but all *month.* I told my partner that I won’t be making any plans until the end of March because I fully anticipated the sky to fall and for me to be working 24/7 to fix the inevitable disaster.
> - To my shock - nothing goes wrong. People love the game, they’re having a great time. I think there may have been some small bugs but definitely nothing massive, nothing like what I was anticipating. Streamers are playing it, media is writing about it. I have so many texts from friends and family. It is the most surreal day of my life.
> - The launch is 10-20 times larger than we were anticipating.
> - One of the moments that sticks out to me is the moment I first checked the Steam page for sales. I checked this page for the first time a couple hours after launch almost on a whim, not expecting to see any sales information yet, and we had already sold 50,000 copies on Steam. The numbers on that page made no sense. This was meant for just a few of my friends and yet somehow all these strangers chose to buy it. The revenue on that page after just a couple hours was over $600,000, far more money than I’ve made in my entire life. By the end of launch day, Balatro has sold 119,000 units on Steam alone.
> - The other moment from that day that sticks out is later that day when my partner got home from work. She had been following along all day and struggling to get any work done, and when she got home she gave me a great big hug. I wasn’t sure I’d even survive the launch but here we were. I could not have done this without her. We ordered burgers for supper and popped a bottle of champagne to celebrate.

- 信不信由你，二月份我还在给游戏实现功能。我当时处于超级 crunch mode。
- 我之前搭了一个私有服务器，邀请了 Balatro 社区的测试者，我觉得他们表现出非凡的能力，能提供反馈、理解游戏愿景，并分析游戏中的缺陷。我认为这对于确保 1.0 版本的游戏开局就很好玩起到了关键作用。本月我和他们聊了很多。
- 我知道发售后会有调整，但这很重要，可以确保不会发生毁灭性的问题。
- 我们在 Next Fest 上表现非常强劲。我们又一次获得了主播、YouTuber 和媒体的大量报道。Balatro 是本届节目中游玩人数最多的游戏之一。
- 发售前大约一周我才真正开始自己玩这款游戏——它实际上 *fun*。我有一个非常激动的时刻，感觉自己做到了当初出发时想做的事。终于。我做出了想做的好玩游戏。
- 距离发售日我们积累了惊人的势头，远超任何人的预期。
- 2 月 19 日到来了。19 日是评论解禁日，Playstack 出色地将这款游戏交到传统媒体手中，让他们在发售前撰写评测。我不知会有什么结果，毕竟这是一款相当奇怪的游戏。平均评分会是 6 or 7 分吗？
- 第一个重大评测来自 PC Gamer：91。Playstack 和我正在通话时，他们告诉我这个消息，我能听出他们很震惊。我自己也很震惊。这个评分说不通。
- 更多评分涌入，到当天结束时，我们在 Metacritic 和 OpenCritic 上都保持在 90 分以上。我甚至没想过这是可能的，但这确实为发售日积攒了大量热度。我觉得自己不会给 Balatro 打出超过 8 分的评分，而我可是亲手做出这款游戏的人。
- 到发售日，Balatro 在 Steam 上有 208,401 个 wishlists。
- 2 月 20 日 8am PST 是游戏预计在所有平台上线的时间。我们提前 15 分钟上线。我无法形容自己有多么紧张，担心自己不仅要整天，还要整个 *月* 都像个疯子一样打补丁。我告诉我的伴侣，直到三月底我都不会安排任何计划，因为我完全预料到天会塌下来，我得 24/7 工作来修复那场不可避免的灾难。
- 让我震惊的是——什么都没出错。人们喜欢这款游戏，玩得很开心。我想可能有一些小错误，但绝对没有什么严重问题，完全不是我预料到的那种。主播们在玩，媒体在写文章。我收到来自朋友和家人的无数短信。这是我生命中最超现实的一天。
- 发售规模是我们预期的 10-20 倍。
- 让我印象深刻的时刻之一，是我第一次查看 Steam 页面上的销量。发售后几个小时，我几乎随手看了一眼这个页面，本不期望能看到任何销售数据，结果我们已经在 Steam 上卖出了 50,000 份。那个页面上的数字完全说不通。这本是给我几个朋友玩的，可不知怎么，这么多陌生人却选择购买。仅仅几个小时后，该页面上的收入就超过了 $600,000，远超我一生所赚。到发售日结束，Balatro 仅在 Steam 上就售出了 119,000 units。
- 那天另一个让我印象深刻的时刻是，后来我伴侣下班回到家。她一直关注着事态进展，一整天都难以工作，回家后她给了我一个大大的拥抱。我不确定自己能否撑过发售日，但我们熬过来了。没有她我做不到这一点。我们点了汉堡当晚餐，开了一瓶香槟庆祝。
