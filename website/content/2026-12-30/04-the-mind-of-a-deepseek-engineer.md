---
title: '深海思工程师的头脑'
date: 2026-12-30T10:37:47+08:00
draft: false
source: "Hacker News"
originalTitle: 'Inside the Mind of a DeepSeek Engineer'
originalUrl: "https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer"
hnUrl: ""
points: 
comments: 
---

> Today, I came across a year-end reflection by [Liu Shengyu (刘胜与)](https://interestinglsy.github.io/), a researcher at DeepSeek specializing in kernel development and optimization. I thought it would be worth sharing with readers as a window into how a Chinese AI engineer sees the debate over open- versus closed-source models, the China-US AI race, and his own place in it all.

今天，我读到了 DeepSeek 专注于内核开发与优化的研究员 [刘胜与](https://interestinglsy.github.io/) 的年终总结。我觉得值得分享给读者，作为一扇窗口，让大家了解一位中国 AI 工程师如何看待开源与闭源模型之争、中美 AI 竞赛，以及他自身在其中的定位。

> Liu is the former captain of Peking University’s Weiming Supercomputing Team. He joined DeepSeek in April 2025 and was responsible for delivering the primary attention kernel for DeepSeek V4.1.

Liu 是北京大学未明超算团队的前任队长。他于 2025 年 4 月加入 DeepSeek 负责交付 DeepSeek V4.1 的主注意力核心。

> In September, Liu published a widely read essay titled *[I Had to Bury My Talent in Yesterday](https://baike.baidu.com/en/item/I%20Have%20to%20Bury%20My%20Talent%20in%20Yesterday/5967434)* (《我不得不把才华埋葬在昨天》). Alongside his anxieties about the pace of AI development, he warned that a technological monopoly held by closed-source AI companies could usher in a dystopian society reminiscent of *Cyberpunk 2077*. He reserved some particularly harsh words for Anthropic:

9月，刘发布了一篇阅读量极广的文章 *[I Had to Bury My Talent in Yesterday](https://baike.baidu.com/en/item/I%20Have%20to%20Bury%20My%20Talent%20in%20Yesterday/5967434)* (《我不得不把才华埋葬在昨天》)。伴随他对 AI 发展的焦虑，他警告称，闭源 AI 公司持有的技术垄断可能导致反乌托邦社会，这与 *Cyberpunk 2077* 如出一辙。他对 Anthropic 留下了特别严厉的评语：

> > To put it a little dramatically, the prospect of Anthropic possessing the most advanced AI, or AGI, is no less alarming than that of Hitler acquiring atomic bomb technology before the Allies.

用有点戏剧化的说法， Anthropic 占有最先进的 AI 或 AGI 的前景，并不比 希特勒 在盟军之前获得原子弹技术 更不令人不安。

> In the essay below, Liu reflects further on how AI might reshape human society, what he calls the “Big Sleep Theory,” and why he has chosen to stay at DeepSeek even as the technology he is helping build steadily renders his own expertise obsolete.

在以下这篇随笔中，Liu 进一步反思了 AI 可能如何重塑人类社会、他所谓的“大睡眠理论”，以及为何他选择留在 DeepSeek，即便他正在协助构建的技术正稳步令其自身的专业知识变得过时。

> What I particularly love about Liu’s writing is his optimistic spirit. It reminds me of a couplet by the Tang dynasty poet Liu Yuxi:

我特别喜欢刘的作品中体现出的乐观精神。这让我想起唐代诗人刘禹锡的一副对联：

> > A thousand sails glide past the sunken ship;  
> > Before the ailing tree, ten thousand others burst into spring.
> > 
> > 沉舟侧畔千帆过，病树前头万木春

> 沉舟侧畔千帆过，
> 病树前头万木春。

> Or, as Liu himself puts it:

正如刘本人所言：

> > After all, better to stage a revolution against myself than to let someone across the Pacific bury me. We must strive to grow stronger ourselves.
> > 
> > Of course, I’d rather not be overthrown. But if I must be overthrown, I’d like to be the one who overthrows me.

> 毕竟，与其让太平洋对岸的人将我埋葬，不如亲自对我发动一场革命。我们必须努力自强。
>
> 当然，我宁愿不被推翻。但如果我必须被推翻，我希望推翻我的人是我自己。

> I was also struck by his response to the “Big Sleep Theory” (大睡理论) — the increasingly popular idea that, given how quickly AI is advancing, you might as well get some sleep, take care of yourself, and wait for a more capable model to come along.

我也被他的回答打动，他对“Big Sleep Theory” (大睡理论) —  — 这个日益流行的观点认为，鉴于 AI 进展速度之快，不如好好休息、照顾自己，等待一个更有能力的模型出现。

> Liu knows that future models will soon render much of his current work pointless. The catch is that if he stops doing that work today, those future models may never arrive.

Liu 知道，未来的模型很快就会让他现在的大部分工作变得毫无意义。问题在于，如果他今天停止做那些工作，那些未来的模型可能永远不会到来。

> He also believes that recursive self-improvement (RSI) will gradually remove humans from the AI development process altogether. “Wherever a human remains in the loop,” he writes, “that is where the bottleneck in the speed of evolution will be.”

他也相信递归自我改进（RSI）将逐步从人工智能开发流程中剔除人类，彻底消除。“只要人类仍在循环中”，他写道，“那正是进化的速度瓶颈所在。”

> So why stay at DeepSeek and work so hard to make himself obsolete?

所以，为什么还要留在 DeepSeek，拼命工作让自己变得“无用武之地”？

> > I hope that the continued improvement of AI models will translate into real improvements in ordinary people’s quality of life.
> > 
> > That is also why I have chosen to stay at DeepSeek. Of all the companies out there, I feel that DeepSeek’s ideals come closest to this wish of mine.

> 我希望 AI 模型的持续改进能够转化为普通人的生活质量的实际提升 。
> 
> 这也是我之所以选择留在 DeepSeek 的原因 。在所有公司中，我感到 DeepSeek 的理想最符合我的这一愿望 。

> My reading is that he sees far greater promise for human progress in open-source models than in those developed by companies that may harbor ambitions of “deciding the fate of all humanity.” (Yes, I’m looking at you, Anthropic.)

我的看法是，他认为开源模型比那些可能有野心决定全人类命运的公司开发的模型更有巨大的前景。（是的，我盯着你，Anthropic。）

> For my part, I think the US-China AI race is fundamentally a long game. Any attempt by either side to contain the other will only strengthen the latter’s resolve to become technologically self-reliant, unavoidably accelerating the very progress it seeks to slow.

在我看来，我认为中美人工智能竞赛本质上是一场长期博弈。任何一方试图遏制另一方的举措只会增强后者致力于技术自主的决心，不可避免地加速它本欲减缓的进展。

> What worries me more is the mutual distrust that such efforts breed. It reminds me of the classic security dilemma that fueled the Cold War nuclear arms race, in which measures taken by one side to make itself more secure ultimately left both sides feeling less secure. I suspect some US AI companies are pushing us toward a similar dynamic in AI, one that could ultimately destabilize bilaterial relations and make any deceleration in AI virtually impossible.

更令我担忧的是此类举措所滋生的相互不信任。这让我想起曾推动冷战核军备竞赛的经典安全困境：一方为增强自身安全而采取的措施，最终却让双方都感到更不安全。我怀疑一些美国 AI 公司正将我们推向 AI 领域类似的动态，这种动态最终可能破坏双边关系的稳定，并使 AI 的任何减速几乎变得不可能。

> Below is the English version of his essay I made with the help of AI:

以下是我借助 AI 制作的他的文章英文版：

> ---

收到。请提供需要翻译的英文原文或 Markdown 链接。

> **[My 2026 Year in Review — On This Vast Open Field, in the Tides of the Age](https://mp.weixin.qq.com/s/UusYj64MH4KPv96ErEuuWg)**

**[我的 2026 年度回顾——在这片广阔的原野上，在时代的浪潮中](https://mp.weixin.qq.com/s/UusYj64MH4KPv96ErEuuWg)**

> Time really does fly. In the blink of an eye, 2026 is drawing to a close.

时间过得真快。转眼间，2026 年已接近尾声。

> I have a little tradition. At the end of each year, I pick one song from among my favorites whose lyrics and atmosphere best capture what I’ve been through that year, and give it the title of my “Song of the Year.”

我有一个小传统。每到年末，我从最喜欢的歌曲中挑选一首，其歌词和氛围最能勾勒出我一年里所经历的故事，并把它作为我的 “Song of the Year”。

> In 2023, I chose *Dual Ego* from *Honkai Impact 3rd*, in remembrance of how I rescued my emotional self from the brink of oblivion and allowed it to be reborn. In 2024, I chose Yuezheng Ling’s *Flower* (《花》) to celebrate how, having regained my capacity to feel and settled on the principle of “never forgetting to savor the beauty of the present while laying the groundwork for the future,” my life gradually blossomed from the monochrome of my freshman and sophomore years into a world of vibrant colors, and I finally began to have a life of my own. In 2025, I chose Huantuan’s *World’s End!! The March!! Goes On!!!* (《世末!!步伐!!不停息!!!》) to capture my state of mind during those intensely stressful months of running “four tracks in parallel” — coursework, an internship, my undergraduate thesis, and an industry-sponsored research project. I would gaze at the faint light on the distant horizon and quietly remind myself that one day, all of this would come to an end. Come the summer of 2025, I would surely graduate without a hitch and make my way to Hangzhou, where my own “little miracle of summer” would be waiting for me.

在 2023 年，我选择了 *Dual Ego*（出自 *Honkai Impact 3rd*），以此为念，纪念我如何将我的情感自我从毁灭的边缘救回，并让它重生。在 2024 年，我选择了 Yuezheng Ling 的 *Flower*（《花》）来庆祝：在重新找回感受的能力、并确立了“在为未来铺平基础的同时，永远不忘记品味当下的美好”这一原则的前提下，我的生活从新生期和大二时期的单色世界逐渐绽放成充满活力的色彩世界，最终开始拥有了自己的生活。在 2025 年，我选择了 Huantuan 的 *World's End!! The March!! Goes On!!!*（《世末!!步伐!!不停息!!!》）来捕捉那段在“四条轨道并行”——课程作业、实习、本科毕业论文和一项由行业赞助的研究项目——期间我所处的高强度紧张状态。我凝视着远方地平线的微光，并静默地提醒自己，总有一天，这一切都会结束。来 2025 年的夏天，我一定会顺利毕业，并前往 Hangzhou，在那里，等着我自己的“夏日小奇迹”。

> These songs differed wildly in style, but they all shared a sense of hope and optimism.

这些歌曲在风格上差异巨大，但它们都共享一种希望和乐观的感觉。

> This year, as the tsunami of AI gradually engulfs more and more fields, including my own line of work — writing and optimizing kernels — as my job at the company increasingly begins to feel like digging my own grave, as intelligence grows ever cheaper, and as we all ponder what the societies, modes of production, and systems of distribution of the future might look like, I imagine that those of us living through this era, myself included, feel some mixture of uncertainty, loss, and helplessness.

今年，随着 AI 浪潮逐渐吞噬越来越多领域，包括我自己的工作——编写和优化 kernels；随着我在公司的工作越来越像是在亲手挖坟墓；随着智能变得越来越廉价；当我们都在思考未来的社会、生产方式和分配制度将会是什么样子时，我猜想，我们这些身处这个时代的人，包括我自己，内心都交织着不确定、失落和无助。

> During the first half of the year, I had reached what was very nearly the pinnacle of my craft as a kernel developer. **While overseeing the company’s Core Attention kernels on NVIDIA platforms, I had also managed to push tensor unit utilization in the Attention kernel I wrote for Huawei platforms to an almost unimaginable height — over 98%. Back then, I felt invincible.** There wasn’t a kernel in the world I couldn’t write. It was as though I were standing inside a wooden cabin, looking out through the window at a vast expanse of farmland, heavy with golden wheat, stretching as far as the eye could see, mine to harvest to my heart’s content.

今年上半年，我几乎达到了作为 kernel 开发者的巅峰。当我监管公司的 Core Attention kernels 在 NVIDIA 平台上时，我也成功将我为 Huawei 平台编写的 Attention kernel 中的 tensor unit utilization 推到了近乎难以想象的高度—— 超过 98%。当时，我觉得自己无敌。世上没有我写不了的 kernel。仿佛我站在一间木屋里，透过窗户望出去，是辽阔的农田，金黄的小麦，延伸到视线尽头，任我收割，任我心旷神怡。

> Then, in the second half of the year, the AI tsunami struck. At first, AI gradually took over the peripheral tasks of kernel development. Then, little by little, it began to make its way into the very heart of the craft — the design and implementation of kernels themselves.

那年下半年，AI 海啸来袭。起初，AI 逐渐接管了内核开发的边缘任务。随后，它一点点渗透到这门技艺的核心——内核本身的设计与实现。

> How the world changes. “Some deserts on this planet were oceans once.”

世界是如何变化的."这个星球上的一些沙漠曾经是海洋。"

> The tranquil plains were slowly swallowed by unfathomably deep waters. Towering waves rose from the tide, engulfing the wheat fields and surging over the cabin. My little wooden cabin is still standing, barely, but it has long since slipped beneath the surface of the sea. There it lies, buried in the ocean floor's sediment, along with all my skills and memories of optimizing kernels by hand in the pre-AI era.

平静的平原被无边深邃的水域慢慢吞没。 巨大的波浪从潮汐中升起，吞没了麦田并冲过小木屋。 我那座小木屋仍然屹立不倒，勉强地，但它早已滑落到海面之下。 它安放在那里，被埋在海底沉积物中，与我手工优化内核的所有技能和记忆一起，那些记忆来自 pre-AI 时代。

> **My blade may still be as sharp as ever, but no one in this age uses blades anymore.**

我的刀仍然和以往一样锋利，但这年代的人已不再使用刀具。

> And so, this year, I have chosen two Songs of the Year — COP’s *Shattered Dreams* (《碎梦》) and *Cumulonimbus at World’s End* (《世末积雨云》).

因此，今年我选择了两首年度歌曲 — COP’s *Shattered Dreams* (《碎梦》) 和 *Cumulonimbus at World’s End* (《世末积雨云》。

> > I can no longer tell where my warm tears end and the rain begins.  
> > Standing just one step away from the collapse,  
> > Only then do I realize that the one I pushed away with my own hands  
> > Was once right here beside me.

我已分不清 热泪尽处 与 雨水始处  
站在崩塌边缘 仅一步之遥  
方才惊觉 曾被亲手推开的那个人  
原就近在咫尺

> With *Shattered Dreams*, I try to describe how, despite knowing full well that I am hastening the day I lose my job, I am still doing everything I can to teach models how to write kernels, all in the hope of narrowing the gap between Chinese models and the world’s best. I review agent trajectories, generate training data, refine skills, and provide feedback.

在《破碎的梦想》中，我试图描述这样一种心境：明知自己正在加速失业的那一天到来，却仍竭尽全力教导模型编写 **kernel**，只为缩小中国模型与世界顶尖水平之间的差距。我复盘 **Agent** 轨迹、生成训练数据、打磨技能、提供反馈。

> > The spring silkworm spins its silk until the day it dies,  
> > The candle’s tears run dry only when it burns to ash.

> 春蚕到死，丝方尽。
> 蜡炬成灰，泪始干。

> I am pouring everything I have learned in my life into DeepSeek’s models, substantially improving their capabilities in AI infrastructure, of which kernel development is a part. But the day DeepSeek’s models truly master the art of writing kernels will also be the day I’m just about ready to be laid to rest.

我将毕生所学都倾注于 DeepSeek 的模型中，显著提升其在 AI infrastructure 领域的能力，而 kernel development 是其中的一部分。但当 DeepSeek 的模型真正掌握编写 kernel 的艺术之日，也将是我即将长眠之时。

> What am I supposed to do after that? What should I turn my hand to next?

接下来该怎么办？该往何处发展？

> The truth is, I don’t know either. **For now, all I can do is keep chasing the frontier. After all, it’s better to stage a revolution against myself than to let someone across the Pacific bury me. We must still strive to grow stronger through our own efforts.**

事实是，我也不知道。**眼下我能做的，只有不断追赶前沿。毕竟，与其让太平洋对岸的人把我埋葬，不如对自己发动一场革命。我们依然必须靠自己的努力变得更强。**

> **“Of course I’d rather not be overthrown. But if I must be overthrown, I’d like to be the one who overthrows me.”**

**“当然，我宁愿不被推翻。但如果我必须被推翻，我希望能成为将我推翻的人。”**

> What makes things even harder is that I can’t afford to take the “Big Sleep.”

让情况更难的是，我负担不起去 “Big Sleep”。

> Toward the end of the year, the “Big Sleep Theory” began to gain traction.

在年末，“Big Sleep Theory” 开始流行起来。

> “It took just ten days to go from GPT Astra 6.3 to GPT Ada. All you need to do is get some sleep, take care of yourself, and wait for a more capable model to come along.”

仅仅十天，即可从 GPT Astra 6.3 到 GPT Ada。所有你需要做的就是好好休息，照顾自己，并等待一个更有能力的模型到来。

> I hear people say this all the time, usually accompanied by a picture of that little milk frog hitting the snooze button.

我经常听到人们这么说，通常配有一张那只小 milk frog 按 snooze button 的图片。

> And they’re right. Much of the work I’m doing today, from the routine maintenance of our kernel libraries to teaching AI how to write kernels, will lose its purpose within a few months. The models we have by then will be able to handle it all with ease.

他们说得对。今天我做的工作，从维护我们的内核库，到训练 AI 编写内核，都将在几个月内失去其意义。到时候，我们拥有的模型就能轻松应对所有事情。

> But there’s something peculiar about this kind of work. If we don’t do it now, those “models we’ll have by then” will never come into existence.

但这类工作有一种奇特之处。如果我们现在不做，那些“到那时我们将拥有的模型”将永远不会存在。

> This curious recursive effect makes the Big Sleep feel rather like a slow form of suicide for me, forcing me to stay awake and alert for the time being.

这种奇特的递归效应让“大睡”显得颇像一种慢性自杀，迫使我暂时保持清醒和警惕。

> **It takes a certain amount of courage to resist the temptation of the Big Sleep in this day and age.**

**在当今时代，抵制诱惑的 Big Sleep 需要一定程度的勇气。**

> > A utopia built of tears, perched atop the great metropolis.  
> > It is your wish that will bring it all to ruin.  
> > In the very last minute left to gaze upon the azure sky,  
> > What is it that moves you so?

> 一座由泪水筑成的乌托邦，栖息于大都市之上。
> 正是你的愿望将令它化为废墟。
> 在最后仅剩的片刻，凝视那蔚蓝天空，
> 究竟是什么让你如此动容？

> With *Cumulonimbus at World’s End*, I try to tell the story of all the people caught in the tide of AI. Some rise, others sink. Some have barely had time to ride a wave up and break through the surface before the next generation of foundation models comes crashing down, smashing them against the rocks.

在 *Cumulonimbus at World’s End* 中，我试图讲述所有被 AI 浪潮捕获的人物的故事。有的上升，有的下沉。有些人几乎没有时间冲上波浪，冲破表面，却在下一代基础模型降临之前就被它们撞击岩石。

> As AI advances at breakneck speed, the world’s established order is gradually descending into chaos. Anthropic has extended its knowledge embargo from China to the whole of humanity. Google has returned to the front ranks after a long period of silence. OpenAI appears neutral, yet continues to make its models more capable. Chinese models are still racing to catch up, doing everything they can to keep the gap from widening beyond a few months to half a year.

随着人工智能以惊人的速度发展，世界既有的秩序正逐渐陷入混乱。Anthropic 已将其知识 embargo 从中国延长至全人类。Google 已在长时间沉默后回归前列。OpenAI 看似中立，却继续让其模型更具能力。中文模型仍在追赶，尽力防止差距扩大到几个月甚至半年。

> Beneath the chaos, powerful undercurrents are stirring. Many industries have already been shaken, while others have fallen into an uneasy silence in anticipation of what’s coming. The rift between China and the United States continues to widen, and the disparity in compute is becoming ever more pronounced. Every foundation model developer wants the top spot, and some may even harbor ambitions of deciding the fate of all humanity.

在混乱之下，有力的暗流正涌动。许多行业已备受震荡，而其他一些陷入了对即将到来之事的沉寂期待。中美之间的鸿沟继续扩大， compute 差距日益明显。每个 foundation model 开发者都想夺得榜首，其中一些甚至抱有决定人类命运的野心。

> Everyone has their own ideas about how society should be organized, too. One particular company would like to rule as a dictator. Some people advocate communism, while others champion universal basic income (UBI). Yet each of these proposals faces two fundamental questions. Does it make sense, and can we actually get there?

人们对社会应该如何组织也有各自的观点。一家公司特别希望成为独裁者。有人主张共产主义，而另一些人则倡导全民基本收入（ UBI）。然而，每个提议都面临两个根本问题：它是否有意义，以及我们真的能够实现吗？

> The future is becoming increasingly difficult to make out.

未来变得越来越难以看清。

> AI surpasses humans in two respects — intelligence and energy.

AI 在两个方面超越了人类 —— 智力和能源。

> In terms of intelligence, AI possesses extraordinary reasoning abilities and can absorb information at tremendous speed (its prefill speed, which is especially important for multi-agent collaboration and interaction with the physical world). And whenever a foundation model developer so desires, it can train its models specifically for a given task. Sometimes I get the feeling that, at their core, a great many jobs in the future will boil down to generating training data.

在智能方面，AI 拥有非凡的推理能力，并能以惊人的速度吸收信息（其 prefill 速度，这对于 multi-agent 协作以及与物理世界的交互尤其重要）。并且每当 foundation model 开发者希望如此时，它可以为特定任务专门训练其模型。有时我有一种感觉，在本质上，未来大量工作将归结为生成训练数据。

> In terms of energy, AI can issue commands at 300 tokens per second, spin up hundreds or even thousands of subagents to work together, toil day and night without rest, and command anywhere from kilowatts to megawatts of power.

就能源而言，AI 能以每秒 300 token 的速度发布指令，启动数百甚至数千个子 Agent 协同工作，日夜不休地劳作，并能调动从千瓦到兆瓦级别的功率。

> A day in the realm of agents is a year on Earth.

Agent 领域的一天，等于地球上的一年。

> AI is advancing at a truly staggering pace. Does anyone even remember that DeepSeek-V3.2 was only a year ago?

AI 正以惊人的速度迅速发展。 谁甚至记得 DeepSeek-V3.2 只是一年前？

> I believe that in 2027, AI will continue to barrel through one industry after another like a Dayun heavy-duty truck, reshaping them in its wake. And as embodied AI develops, it will gradually make its way into the physical world.

我相信，在 2027 年，AI 将像 Dayun heavy-duty truck 一样，继续接连横扫各行各业，并在其身后重塑它们。随着 具身 AI（embodied AI）的发展，它将逐渐进入物理世界。

> The flywheel of RSI (recursive self-improvement) will keep spinning, gradually removing humans from the chain of AI evolution. Wherever a human remains in the loop, that is where the bottleneck in the speed of evolution will be.

RSI (recursive self-improvement) 的飞轮将保持旋转，逐渐从 AI 进化链 中移除人类。无论人类是否仍在 loop 中，那里就是进化速度的瓶颈。

> By the end of 2027, AI will have grown more powerful than we can scarcely imagine today.

到 2027 年底，AI 将比我们今天几乎无法想象的更加强大。

> ## My Future Self

## 未来的我

> So what, exactly, should the future me do?

那么，未来的我，到底该做什么？

> Frankly, the world is changing so rapidly that I can barely see what things will look like six months from now.

老实说，世界变化得如此迅速，我六个月后都看不出会变成什么样。

> But one thing is certain. AI will continue to develop, and its capabilities will continue to improve. I don’t believe that any amount of clamoring from a handful of companies can bring that to a halt. The steady march of technological progress is an unstoppable force of history.

但有一件事是确定的。人工智能将继续发展，并且其能力将继续提升。我不相信来自一批公司任何形式的呼吁都能阻止这一进程。技术进步的稳步前行是一股不可阻止的历史力量。

> For foundation model developers caught in this current, it’s like rowing upstream. If you aren’t moving forward, you’re drifting backward.

Foundation model 开发者 陷入 这股浪潮 时，就像逆流而行。 如果你不前进，就会向后漂流。

> And as I mentioned earlier, I don’t have the luxury of taking the Big Sleep and waiting for models to get better.

正如我之前提到的，我没有条件选择 Big Sleep 并等待 models 改进。

> For the immediate future, however uncertain things may be, all I can do is keep running through the darkness, feeling my way forward as I go. First, I’ll help hoist that big, plump fish of ours up into the front ranks. Once she’s capable of solving most of the problems in kernel development, I’ll switch fields and help hone her abilities in other areas.

对于眼前的未来，尽管情况如何不确定，我所能做的只有继续在黑暗中前行，循着感觉走向前方。首先，我会帮助把我们那条大胖鱼举到前列位置。当她能够解决大多数内核开发中的问题时，我会转到其他领域，帮助她提升能力。

> But what about the more distant future?

但是，更遥远的未来又如何呢？

> I truly cannot see that far.

我真的看不那么远。

> Quite a few people have put forward their own visions of a future society, from “universal basic income” and “universal high income” to “let’s just fast-forward straight to communism.”

相当一部分人提出了他们对未来社会的自己的设想，从“universal basic income”和“universal high income”到“let’s just fast-forward straight to communism”。

> To be honest, I know relatively little about political science, economics, or the social sciences more broadly. Nor do I have enough experience of life to judge which form of society would be more desirable or more attainable.

坦率地说，我对政治科学、经济学或社会科学的了解相对有限。我也没有足够的生活经验来判断哪种社会形态更值得追求或更容易实现。

> All I have is a simple, perhaps rather naive wish.

我仅有一个简单的、或许颇为天真的愿望。

> **I hope that the continued improvement of AI models will translate into real improvements in ordinary people’s quality of life.**

我希望 AI 模型的持续改进能转化为普通人生活质量的实质性提升。

> That is also why I have chosen to stay at DeepSeek. Of all the companies out there, I feel that DeepSeek’s ideals come closest to this wish of mine. After all, you can hardly count on Anthropic to make that happen, can you?

这也是我决定留在 DeepSeek 的原因。在所有公司中，我感到 DeepSeek 的理想最符合我的愿望。毕竟，你几乎无法指望 Anthropic 能够实现这件事，不是吗？

> I imagine those of you still enjoying the Big Sleep would prefer such a future, too, so that when you finally wake up, you’ll find yourselves in heaven rather than hell.

我想象，那些仍在享受大睡的你们，也会更倾向于这样的未来，以便当你们最终醒来时，你们会发现自己在天堂而不是地狱。

> I think back to the end of 2025, when I closed my year-end reflection with these words:

我回想到2025年末，当时我用这些话结束了年度反思：

> > My memories have been written to disk. It’s time to keep moving forward.  
> > And I will go chasing after that dreamlike beauty a thousand times, ten thousand times over.

> 我的记忆已写入磁盘。是时候继续前行了。  
> 而我将去追寻那梦一般的美丽，千次、万次，反复追寻。

> Looking back on it now, I can’t help but feel a little of what those old lines describe:

回首往事，我禁不住感受到了几分那些老诗句所描绘的滋味：

> > Time slips away, a thousand years go by,  
> > And all of it passes into stories told with a laugh.

时光悄然溜走，千载岁月匆匆，
一切尽化作谈笑间的传说。

> All I know for certain is that I will keep moving forward.

我只确定的是，我会继续前进。

> As for whether the future will be as beautiful as a dream, well, that depends on me — and on all of you reading this.

关于未来是否会像梦一样美丽，嗯，那取决于我——以及所有正在阅读这篇文章的读者。

> ## Afterword

## 后记

> The summer of 2026 was the best summer I’ve had since I started working.

2026 年夏天是我开始工作以来最好的夏天。

> That year, my colleagues next door came up with MegaMoE, while I delivered fused attention. Back then, it felt as though the inference system was full of low-hanging fruit. Put some serious effort into writing a few kernels, and you could get a 10% end-to-end speedup.

今年，我隔壁的同事们提出了 MegaMoE，而我交付了 fused attention. 那时候，感觉推理系统充满了低垂的果实. 投入严肃的精力编写几个 kernel，就能获得 10% 的 end-to-end speedup.

> AI agents were still pretty weak back then, capable of handling only the peripheral work. Time still moved slowly. You could spend a whole day designing a kernel, another day writing it, half a day debugging it, and another two or three days optimizing it. Investigating a single microbenchmark issue meant spending the better part of half a day writing code by hand, going through the data yourself, and pulling the results together.

当时， AI agents 仍然比较弱，只能处理边缘工作。时间依然缓慢。你可以花整整一天设计一个内核，一天写它，半天调试它，两到三天优化它。调查单个微基准测试问题意味着要花掉半天中的大部分时间手动编写代码，自己查看数据，并把结果整合在一起。

> Models weren’t improving nearly as fast as they are today, either. Each company would take a little over a month to release a new version. News of breakthroughs from academia and industry came much less frequently than it does now, too. Maybe once or twice a week.

模型的改进速度如今没有现在快，而且如此。每家公司发布新版本需要略多于一个月。学术和产业界的突破性进展消息如今的频率远高于当时，而且如此。也许每周一次或两次。

> Even then, I knew I’d probably be buried in another six months or so. But that future still felt quite a long way off.

即便如此，我那时就知道，大概再过六个月左右，我就会被埋葬了。但那个未来仍觉得相当遥远。

> Later, a whole batch of Huawei GPU arrived, and together we optimized the kernels on them by hand until we achieved over 95% MFU. Back then, whenever someone called out a new performance number, everyone would drop what they were doing and cheer together.

后来，一整批华为 GPU 到达，我们一起手动优化了它们的内核，直到实现超过 95% MFU。那时，每当有人提出新的性能数值时，大家会放下手中的工作并一起欢呼。

> There were so many anime and fandom events that summer, too. In July, I went to Bilibili World, the Langhui Market, Luo Tianyi’s birthday celebration, and her Hangzhou concert. In October, I joined the Hangzhou Vocaloid community’s group outing, attended Tianyi’s concert in Jinan, and went to the Chinese Vocaloid-only convention in Beijing. There was something happening almost every week. My days were wonderfully full.

那个夏天，动漫和同人活动也特别多。七月，我参加了 Bilibili World、Langhui Market、洛天依生日会，以及她在杭州的演唱会。十月，我参加了 杭州 Vocaloid 社区的集体出游，去济南看了天依的演唱会，还去了北京的中文 Vocaloid 专属展会。几乎每周都有活动。日子充实得美妙。

> I was happy.

我很高兴。

> For a while, I could almost believe I was living in the golden age of humanity.

有一段时间，我几乎相信自己正生活在人类的黄金时代。
