---
title: 'GPT-6.3 Astra 在视频创作和3D建模方面能力强悍'
date: 2026-12-16T18:09:57+08:00
draft: false
source: "Hacker News"
originalTitle: 'GPT-6.3 Astra is a beast at video creation and 3D modeling'
originalUrl: "https://simonwillison.net/2026/Dec/13/astra-is-a-beast/"
hnUrl: ""
points: 
comments: 
---

> It’s only been generally available for about 48 hours, but it’s quickly becoming apparent that one of the most impressive capabilities of OpenAI’s [new GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) is its talent for 2D and 3D animation and modeling.

它仅在大约 48 小时前正式发布，但很快就很明显的是 OpenAI的 最令人印象深刻的能力 在 2D 和 3D 动画和建模方面的才能。

> I’ll share some of my own experiments and dig into how it achieved these results.

我将分享一些我自己的实验，并深入探讨它是如何取得这些成果的。

> #### 2D animated AI mega-slop

#### 2D 动画 AI 海量垃圾内容

> Matthew Berman [shared his result](https://twitter.com/matthewberman/status/2131483662709592168) for the prompt “Make the most AI-slop video you possibly can”. I couldn’t resist trying that exact prompt myself.

Matthew Berman [共享了他的结果](https://twitter.com/matthewberman/status/2131483662709592168) 针对提示词 “Make the most AI-slop video you possibly can”。我无法抗拒亲自尝试那个完全相同的提示词。

> I ran it using the ChatGPT iOS app, in a fresh “Work” session using GPT-6.3 Astra Ultra. Here’s the resulting abomination:

我在 ChatGPT iOS 应用中运行了它，使用的是一个全新的“Work”会话，模型为 GPT-6.3 Astra Ultra。结果如下，简直是个怪胎：

<video controls="controls" width="720" height="1280"><source src="https://static.simonwillison.net/static/2026/slop-video.mp4" type="video/mp4"></video>

> Astra evidently has a masterful understanding of the slop aesthetic. From the reasoning trace:

Astra 显然对 slop 审美有精湛的理解。 从 reasoning trace:

> > The kitten got zero likes on his birthday and cried hard enough to flood Dubai. I’ve got the opening shots, and I’m bringing in a pelican on a bicycle for the rescue.

> 小猫生日当天完全没有任何点赞，甚至哭得足够让迪拜泛滥。  
> 我已经有了开场镜头，现在我要骑自行车把一只鹈鹕带进救援。

> OpenAI retired their video generation model, Sora, [earlier this year](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation). So how did Astra create this animated video?

OpenAI 退休了他们的视频生成模型 Sora，[earlier this year](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)。Astra 是如何创建这个动态视频的？

> Unsurprisingly, the answer is code, combined with their static image generation model.

不出所料，答案是代码，结合他们的静态图像生成模型。

> Astra started out by using the `image_gen` tool to create several reference images. Annoyingly, that tool doesn’t expose the exact version of the underlying image model, but I expect it’s [ChatGPT Images 2.6](https://openai.com/index/introducing-images-2-6/), which was released on November 4th.

Astra 最初使用 `image_gen` 工具创建了几张参考图像。 令人沮丧的是，该工具没有暴露底层图像模型的精确版本，但我预计它是 [ChatGPT Images 2.6](https://openai.com/index/introducing-images-2-6/)，该版本于 11 月 4 日发布。

> Here’s one of those reference images:

(无内容)

> I extracted the prompts it sent to the image generator into [this markdown file](https://github.com/simonw/zero-likes/blob/main/Zero-Likes-prompts.md). Some highlights:

我把它发送给图像生成器的提示词提取到了 [这个 Markdown 文件](https://github.com/simonw/zero-likes/blob/main/Zero-Likes-prompts.md) 中。一些亮点：

> > Almost offensively sentimental hyper-real CGI, detailed, over-saturated orange and teal, blown-out golden rim lights, huge round wet glassy innocent eyes with multiple specular highlights. Pure kitsch, unreal engine maximalism, award winning viral social media slop. \[...\]
> > 
> > Rescuer is an anthropomorphic white pelican with a long orange gular pouch and beak on a professional bodybuilder’s spectacularly jacked physique with white feathers, wearing a bright red tank top and gold chain. Comically muscular, extremely heroic.

> Almost offensively sentimental hyper-real CGI, detailed, over-saturated orange and teal, blown-out golden rim lights, huge round wet glassy innocent eyes with multiple specular highlights. Pure kitsch, Unreal Engine maximalism, award winning viral social media slop. \[...\]
> 
> Rescuer 是一只白鹈鹕，拥有细长的橙色喉袋和喙，站在专业健美运动员的惊人卷曲体格上，羽毛洁白。它穿着亮红色的背心和金链。滑稽的肌肉，极具英雄气概。

> Why a pelican on a bicycle? For a moment I thought it might have learned about [my benchmark](https://simonwillison.net/tags/pelican-riding-a-bicycle/) from the model weights, but it turned out the ChatGPT memory feature had injected notes about pelicans on bicycles (and an alarmingly long list of other pieces of personal context) invisibly into the conversation without me asking it to. I continue [to dislike this feature](https://simonwillison.net/2025/May/21/chatgpt-new-memory/).

为什么是鹈鹕骑自行车？ momentarily 我以为它可能从模型权重中学习到了 [my benchmark](https://simonwillison.net/tags/pelican-riding-a-bicycle/)，但原来 ChatGPT 的记忆功能在未征询我同意的情况下，默默地将关于鹈鹕骑自行车（以及 alarmingly long list of other pieces of personal context）的笔记隐蔽地注入了对话，而我并未要求它这样做。 I continue [to dislike this feature](https://simonwillison.net/2025/May/21/chatgpt-new-memory/).

> When I asked why it had picked a pelican, it said:

当我问它为什么选择鹈鹕时，它回答道：

> > It was a deliberate Easter egg for you. I know from previous conversations that **a pelican riding a bicycle** is your signature AI image-generation benchmark.
> > 
> > Making him a ridiculously muscular single father of 47 who cycles across a flooded Dubai seemed like the natural evolution of that benchmark.

这正是为您设计的彩蛋。

我从之前的对话中知道， **一只骑自行车的鹈鹕** 是 AI 图像生成基准。

> 
> 让他成为一个肌肉发达的47 岁单身父亲，在洪水覆盖的 迪拜 骑行， 似乎是该基准的自然演进。

> Astra has a dry sense of humor which I am rather enjoying.

Astra 的幽默感很“干”，而我挺享受这样的风格。

> #### But let’s talk about the code

#### 但让我们来谈谈代码

> In Astra’s [own words](https://gist.github.com/simonw/52dba1b614081fcad5763a1a738cd7c6):

在 Astra 的 [own words](https://gist.github.com/simonw/52dba1b614081fcad5763a1a738cd7c6)：

> > I generated six images, then wrote a custom animation engine in C++ specifically for this 30-second video.

我生成了六张图片，然后在 C++ 中编写了一个自定义动画引擎，专门针对这段 30 秒视频。

> Astra is the first model I’ve used which seems keen to use C++!

Astra 是我第一次使用的模型，它似乎很渴望使用 C++！

> I had it provide me a zip file with all of the build scripts, which I’ve [pushed to this GitHub repository](https://github.com/simonw/zero-likes). It used 1,635 lines of C++, 660 of Python, and 158 of JavaScript.

我让它提供了一个包含所有构建脚本的 zip 文件，我已将其推送到这个 [GitHub 仓库](https://github.com/simonw/zero-likes)。它使用了 1,635 行 C++、660 行 Python 和 158 行 JavaScript。

> There are some neat tricks in there.

这里有一些巧妙的技巧。

> The video is crafted from six generated images ([0](https://github.com/simonw/zero-likes/blob/main/render/0.png), [1](https://github.com/simonw/zero-likes/blob/main/render/1.png), [2](https://github.com/simonw/zero-likes/blob/main/render/2.png), [3](https://github.com/simonw/zero-likes/blob/main/render/3.png), [4](https://github.com/simonw/zero-likes/blob/main/render/4.png), [5](https://github.com/simonw/zero-likes/blob/main/render/5.png)), each of which is a triptych (the model’s own term) of three panels, as seen above.

该视频由六张生成的图片（[0](https://github.com/simonw/zero-likes/blob/main/render/0.png), [1](https://github.com/simonw/zero-likes/blob/main/render/1.png), [2](https://github.com/simonw/zero-likes/blob/main/render/2.png), [3](https://github.com/simonw/zero-likes/blob/main/render/3.png), [4](https://github.com/simonw/zero-likes/blob/main/render/4.png), [5](https://github.com/simonw/zero-likes/blob/main/render/5.png)）构建，每一张图片都是一幅三联画（模型的自称术语），由三段面板组成，如上所示。

> The C++ code then animates them. [tears.h](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/tears.h) is a fluid simulation engine for the tears (there are a lot of tears in this video). [money.h](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/money.h) generates rotating coins and fluttering bank notes entirely in code. [cycling.h](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/cycling.h) extracts and then deforms the leg parts of a pelican image to make it appear like it’s cycling.

随后，C++ 代码会动画处理它们。 [tears.h](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/tears.h) 是用于流体模拟的 'tears' 引擎（本视频中有很多流泪）。 [money.h](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/money.h) 在代码中完全生成旋转的硬币和起伏的纸币。 [cycling.h](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/cycling.h) 从鹈鹕图像的腿部部分提取并变形，使其看起来仿佛在骑行。

> When I asked how it worked, Astra built me this explainer video showing how each of the animated scenes is constructed:

当我问它如何工作时，Astra 为我构建了这个解释视频，展示每个动画场景是如何构建的：

<video controls="controls" width="1440" height="864"><source src="https://static.simonwillison.net/static/2026/Zero-Likes-breakdown.mp4" type="video/mp4"></video>

> The audio narration was created using [CMU’s Flite](https://github.com/festvox/flite) speech synthesis engine, driven [by Python ctypes in speech.py](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/speech.py).

音频旁白是使用 [CMU’s Flite](https://github.com/festvox/flite) 语音合成引擎，驱动 [Python ctypes 在 speech.py](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/speech.py)。

> The musical score is composed using Python, with [FluidSynth](https://github.com/fluidsynth/fluidsynth) (again via `ctypes`) and the [TimGM6mb.sf2](https://timbrechbill.com/saxguru/Timidity.php) sound font providing the instruments.

该乐谱使用 Python 编写， [FluidSynth] (再次通过 `ctypes`) 和 [TimGM6mb.sf2] 音色库提供乐器。

> The captions are rendered [by this type.js Node script](https://github.com/simonw/zero-likes/blob/main/type.js), using `OpenSans-ExtraBold.ttf` and `NotoColorEmoji.ttf`. Here’s the list of captions:

这些字幕由 [这个 type.js Node script](https://github.com/simonw/zero-likes/blob/main/type.js) 渲染，使用 `OpenSans-ExtraBold.ttf` 和 `NotoColorEmoji.ttf`。以下是字幕列表：

```
const captions=[
 [0,0,925,'THIS KITTEN','🥺'],[0,2,1010,'GOT 0 LIKES','💔','red'],[0,5,1005,'ON HIS BIRTHDAY','😭'],
 [1,0,915,'HE CRIED','😭','blue'],[1,2,919,'SO HARD...','😭'],
 [2,0,928,'HIS TEARS','💦','blue'],[2,2,929,'FLOODED',null],[2,3,932,'DUBAI','😱','red'],
 [3,0,982,'THE RICH','💸','green'],[3,2,982,'ESCAPED',null],[3,3,982,'ON PRIVATE',null],[3,5,982,'BANANAS','🍌'],
 [4,0,853,'BUT THIS',null],[4,2,855,'PELICAN','😳'],[4,3,941,'A SINGLE DAD',null],[4,6,932,'OF 47','🤯'],
 [5,0,939,'PEDALED',null],[5,1,956,'6,000 MILES','🔥','green',[1,3]],[5,4,937,'THROUGH THE TEARS','💦','blue'],
 [6,0,973,'JUST TO',null],[6,2,974,'GIVE HIM...',null],[7,0,99,'ONE LIKE','❤️'],
 [8,0,922,'20 YEARS LATER',null],[9,0,886,'THAT KITTEN',null],[9,2,900,'BECAME...','👑'],
 [10,0,1081,'THE CEO','💰','green'],[10,4,1081,'OF WATER','💧','blue'],
 [11,0,913,'EVERY TIME',null],[11,2,913,'YOU SCROLL','📱'],[12,0,945,'HE FIRES','🔥','red'],[12,2,949,'A DOLPHIN','💔'],
 [13,0,840,'TYPE “AMEN”','🙏','green'],[13,2,880,'TO SAVE GARY','😭']
];
```

> There are a lot of component parts to all of this!

这一切都有很多组成部分！

> I used “Ultra” mode for the video, and most of my experiments so far with GPT-6.3 Astra—both in ChatGPT Work and in Codex—have used Ultra mode. I’m on the $200/month OpenAI plan and I am finding that the 3x usage allowance for 6.3 compared to 6.2 means defaulting to Ultra is still staying well within my credit budget.

我使用 ‘Ultra’ 模式进行视频录制，到目前为止大部分与 GPT-6.3 Astra——无论是在 ChatGPT Work 还是在 Codex 中——的实验都使用了 Ultra 模式。我订阅了 $200/month 的 OpenAI 计划，我发现 6.3 比 6.2 的 3x 用量允许意味着默认使用 Ultra 仍然完全在我的信用额度范围内。

> #### Game projects come with a clear aesthetic

#### 游戏项目自带清晰的美学

> I decided to let it loose on [my Battle Drones RTS project](https://simonwillison.net/2026/Oct/20/battledrones/), which was mainly assembled by Claude Opus 5.5. I fired up Codex and said:

我决定把它释放到[我的 Battle Drones RTS 项目] (https://simonwillison.net/2026/Oct/20/battledrones/)，它主要由 Claude Opus 5.5 组装。我启动了 Codex 并说：

> > `In ~/dev/battledrones start your own worktree branch and be ambitious and wildly creative in improving this game - make it much more fun and give the graphics a significant upgrade too`

在 ~/dev/battledrones 开始你自己的 worktree 分支，大胆创新改进这款游戏，让它更加好玩，并显著提升图形效果

> I haven’t merged the branch into main yet, but you can see what it came up with [on the PR](https://github.com/simonw/battledrones/pull/51) or [via this Cloudflare Pages preview](https://d98c2ba2-battledrones.simonw.workers.dev/).

我还没有将该分支合并到 main，但你可以查看一下 [在 PR 中](https://github.com/simonw/battledrones/pull/51) 或 [通过此 Cloudflare Pages 预览](https://d98c2ba2-battledrones.simonw.workers.dev/)。

> It’s definitely got more of a sense of “fun” now—it added a weird Afterglow “arcade mode” where you control an individual Goliath, and applied a number of different graphical upgrades—my favorite is the new tire tracks left by the tanks.

现在它确实更有“趣味”了——它加入了一个奇怪的 Afterglow “arcade mode”，让你控制单个 Goliath，并应用了多种不同的图形升级——我最喜欢的是坦克留下的新轮胎痕迹。

> It also redesigned the launch screen to look like this:

它还重新设计了启动屏幕，使其看起来像这样：

![A towering blue robot and the bold, slanted Battle Drones logo fill the left side against a fiery orange sky. A yellow “Play Skirmish” button stands out on the dark menu on the right.](https://static.simonwillison.net/static/2026/battle-drones-astra.jpg)

> Then David Cramer [shared this image](https://x.com/zeeg/status/2131913871875281297) of his game project, also by Astra, saying “I’ve seen a half dozen that look like this today”:

然后大卫·克雷默[分享了这张图片]他的游戏项目，也由 Astra 表示：“我今天看到六个看起来像这个的。”：

![The bold, slanted Riftfront logo sits above a dark menu with a yellow “Quick Play” button on the left. On the right, an armored figure in a flowing red scarf overlooks a canyon at sunset.](https://static.simonwillison.net/static/2026/riftfront.jpeg)

> It turns out Astra has a very obvious preferred aesthetic for game projects, which really stands out once you’ve seen a few examples.

事实证明，Astra 对游戏项目有着非常明显的偏好审美，看过几个例子后就会发现它非常突出。

> #### Does it Blend?

#### 它能混合吗？

> I love [trying these models with Blender](https://til.simonwillison.net/llms/blender-coding-agents-macos), so I fired up a fresh Codex session and prompted:

我喜欢[用 Blender 试用这些模型](https://til.simonwillison.net/llms/blender-coding-agents-macos)，于是我启动了一个新的 Codex 会话并提示：

> > `You have Blender on this machine. Use it to create a short extremely realistic 3D video of a kakapo parrot - research online for reference images first`

> `这台机器上有 Blender。使用它来创建一段短小且极其逼真的 kakapo parrot 3D 视频 - 首先在网上查找参考图片`

> I was impressed by the initial frame—really great feathers!—but when I clicked “play”, the face started moving in a way that didn’t seem to connect with the body.

初始帧令我印象深刻——羽毛细节真的很棒！但当我点击“播放”时，面部的运动似乎与身体没有关联。

<video controls="controls" width="1920" height="1080"><source src="https://static.simonwillison.net/static/2026/Kakapo-largest.mp4" type="video/mp4"></video>

> I opened up the Blender file it had created (130MB! presumably because of all those feathers) and found that it had only bothered with the areas of the bird that would be in the shot:

我打开了它创建的 Blender 文件（约 130MB！大概是因为那些羽毛），发现它只处理了那些会出现在镜头中的鸟的区域：

![In Blender, the kākāpō’s dense olive-brown feathers stop abruptly above a smooth, dark underside with no legs or feet. Gray ferns and tree trunks surround the bird.](https://static.simonwillison.net/static/2026/kakapo-blender.jpg)

> I expect I could get a better result if I encouraged Astra to find some videos of Kākāpō and use its video analysis abilities for extra inspiration.

我期望，如果我鼓励 Astra 找到一些 Kākāpō 的视频，并利用其视频分析能力以获取额外的灵感，我能够获得更好的结果。

> #### And some stuff other people have built

#### 还有一些其他人建造过的东西

> Twitter is *flooded* with impressive GPT-6.3 Astra 3D projects right now. Here are a few that caught my eye, imported (by Astra driving a browser in Codex) from my Twitter bookmarks:

Twitter *flooded* with impressive GPT-6.3 Astra 3D projects 现在。这里有一些吸引了我的注意，从我的 Twitter 收藏夹中导入（由 Astra 驱动的浏览器在 Codex 中）：

![An upside-down view of a domed glasshouse in the garden](https://static.simonwillison.net/static/2026/astra-3d/victornunez-2132140748183109859.jpg)

> A 184-acre garden with 38,219 trees in Three.js Victor E. Nunez ( @victornunez ) · December 13, 2026

一个 184 英亩的花园，包含 38,219 棵树 in Three.js Victor E. Nunez ( @victornunez ) · 2026年12月13日

![Swimmers in the pools beneath the glass roof of San Francisco’s Sutro Baths](https://static.simonwillison.net/static/2026/astra-3d/sharifshameem-2131470229683548483.jpg)

> San Francisco’s Sutro Baths recreated in Blender Sharif Shameem ( @sharifshameem ) · December 11, 2026

San Francisco’s Sutro Baths 在 Blender 中重现 Sharif Shameem ( @sharifshameem ) · December 11, 2026

![Light shafts crossing a ruined indoor pool with peeling tiles and abandoned equipment](https://static.simonwillison.net/static/2026/astra-3d/Dimillian-2131676822584844724-1.jpg)

> An abandoned swimming pool you can explore in your browser Thomas Ricouard ( @Dimillian ) · December 12, 2026

你可以在浏览器中探索的废弃游泳池 Thomas Ricouard ( @Dimillian ) · December 12, 2026

![Waves crashing between Gothic towers and a glowing rose window](https://static.simonwillison.net/static/2026/astra-3d/emollick-2131606595498893821.jpg)

> An infinite city of neo-Gothic towers in a stormy ocean Ethan Mollick ( @emollick ) · December 11, 2026

暴风雨海洋中，一座由新哥特式（neo-Gothic）塔楼构成的无限城市 Ethan Mollick ( @emollick ) · 2026 年 12 月 11 日

![The illuminated towers of the Sagrada Família above Barcelona at dusk](https://static.simonwillison.net/static/2026/astra-3d/krishnerkar-2131877531280347304.jpg)

> A time-lapse of the Sagrada Família’s 144-year construction krish ( @krishnerkar ) · December 12, 2026

圣家堂 144 年建设 的 timelapse krish ( @krishnerkar ) · 2026 年 12 月 12 日

![Multicolored balls bouncing through a spiral of glowing polygonal rings](https://static.simonwillison.net/static/2026/astra-3d/goodside-2131894788362486042.jpg)

> From five bouncing balls to a 3D neon maze Riley Goodside ( @goodside ) · December 12, 2026

从五个弹跳的球到 3D 霓虹迷宫 Riley Goodside ( @goodside ) · 2026年12月12日

![Matt Webb showing the Around the World music video in his browser](https://static.simonwillison.net/static/2026/astra-3d/genmon-2132089244768464967.jpg)

> A voice-controlled version of Daft Punk’s “Around the World” Matt Webb ( @genmon ) · December 13, 2026

语音控制版 Daft Punk’s “Around the World” Matt Webb ( @genmon ) · December 13, 2026

![A gray tabby cat walking across a kitchen floor](https://static.simonwillison.net/static/2026/astra-3d/gabrielchua-2131479019971555620.jpg)

> A cat knocking a glass of water off a table Gabriel Chua ( @gabrielchua ) · December 11, 2026

一只猫把水杯从桌子上推倒 Gabriel Chua ( @gabrielchua ) · December 11, 2026
