---
title: '代码驱动的 AI 插画比图像模型生成的图片更实用'
date: 2026-12-03T00:53:42+08:00
draft: false
source: "Hacker News"
originalTitle: 'Code-driven AI illustrations are more useful than images from dedicated image models'
originalUrl: "https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/"
hnUrl: ""
points: 
comments: 
---

> An interesting trend in frontier LLMs released in the second half of 2026 is that they tend to be much better at visual reasoning and creative “design” than their predecessors. If you ask these text-output models to create a 2D image (or a 3D model, as [discussed here previously](https://simonwillison.net/2026/Nov/24/llm-inflection-points/#3d-modeling-and-game-development-in-september-october)), you’re very likely to get a useful result, and you may even get one that’s aesthetically impressive. Most importantly, because these images are *defined using code* you (or the model) can make further edits to them without any of the weirdness that comes from iterating with a text-input, image-output model.

一个 在 2026 年 第二半期 发布的 前沿 LLM 趋势 是，它们 在 视觉推理 和 创意 “设计” 上 比 先前 的 版本 更 出色。 如果你让这些 文本输出 模型 创建 2D 图像 ( 或 3D 模型 ， 如 [discussed here previously](https://simonwillison.net/2026/Nov/24/llm-inflection-points/#3d-modeling-and-game-development-in-september-october)) ， 你 非常 可能 会 得 到 有用 的 结果 ， 甚至 可能 得 到 视觉 上 令 人 印象 深刻 的 结果 。 最 重要 的 是， 由于 这些 图像 是 由 代码 定义 的， 你 ( 或 模型) 可 以 在 不 产 生 任何 奇怪 的 迭 代 过 程 中 对 它们 进 行 进 一 步 编 辑， 而 无 需 像 文 本 输 入、 图 像 输 出 模 型 那 样 进 行 迭 代 的 奇 异 行 为 。

> #### Poster design with Gemini 4 Neon

#### 使用 Gemini 4 Neon 进行海报设计

> Gemini 4 Neon is getting some buzz for its 2D design skills, so I decided to try it out in AI Studio starting with the prompt:

Gemini 4 Neon 凭借其 2D 设计能力引起了一些关注，因此我决定在 AI Studio 中尝试，先从以下提示词开始：

> > `Create an SVG poster promoting the Kakapo recovery project, research details first, make the poster look really cool and give it a 1970s graphic design`

> `创建一张宣传 Kakapo（鸮鹦鹉）保护项目的 SVG 海报，先研究详细信息，让海报看起来非常酷炫，并赋予其 1970 年代平面设计风格`

> It took some iteration, partly because AI Studio doesn’t render SVGs, so the models there can’t spot visual mistakes without assistance.

经过了一些迭代， 部分是因为 AI Studio 不渲染 SVG 所以在那里，模型也需要帮助才能发现视觉错误。

> > `Make the kakapo a bit more realistic, especially the face (image search for references)`

> `让 kakapo 更真实一点，尤其是脸部（图片搜索以供参考）`

> Then:

然后：

> > \[IMAGE\] `The text here doesn't fit the pill, fix it`

> \[IMAGE\] `这里的文本不适合药丸形状，请修正`

> And:

和

> > \[IMAGE 2\], \[IMAGE 3\] `Also these`

> \[IMAGE 2\], \[IMAGE 3\] `这些也一样`

> [Here’s the full transcript](https://tools.simonwillison.net/markdown-svg-renderer?url=https%3A%2F%2Fgist.github.com%2Fsimonw%2F0ee45eec7763782019cd20f571e4a7be), exported from AI Studio as Markdown because I couldn’t find a way to share a session that didn’t require a Google login to view.

[这里有完整的对话记录](https://tools.simonwillison.net/markdown-svg-renderer?url=https%3A%2F%2Fgist.github.com%2Fsimonw%2F0ee45eec7763782019cd20f571e4a7be)，从 AI Studio 导出了 Markdown，因为我找不到一种方法来分享一个不需要 Google 登录即可查看的会话。

> The end result is pretty solid:

最终结果很扎实:

![Retro-style illustrated conservation poster in cream, dark teal, orange and yellow. Header text: "★ AOTEAROA NEW ZEALAND • TAONGA CONSERVATION ★", large title "KĀKĀPŌ", banner "RECOVERY PROGRAMME • PROTECT THE NIGHT PARROT". Centre: a plump green kākāpō with a grey beak and whiskered face perched on a branch with red rimu berries, in front of concentric orange and yellow rings on a starry night-sky arch, with curved text "★ STRIGOPS HABROPTILUS • WORLD'S ONLY FLIGHTLESS NOCTURNAL PARROT ★". Orange starburst badge: "2026 RECORD 325 BIRDS ALIVE UP FROM 51". Three stats below: "1995 → 2026 51 TO 325 75-YEAR POPULATION HIGH", "2026 RIMU MAST 90 CHICKS SINGLE-SEASON RECORD", "PREDATOR-FREE 3 ISLANDS WHENUA HOU • PUKENUI • TE KĀKAHU". Footer banner: "ADOPT A KĀKĀPŌ • KEEP SANCTUARIES WILD", "DOC TE PAPA ATAWHAI & NGĀI TAHU • DOC.GOVT.NZ/KAKAPO".](https://static.simonwillison.net/static/2026/kakapo-poster-neon.webp)

> AI Studio ran Google searches to find those numbers—I’ve checked and they are all correct. I like that it included red rimu tree fruit on the branch, since those are [essential for the breeding season](https://www.theguardian.com/world/2026/jan/13/nz-kakapo-mating-season).

AI Studio 通过 Google 搜索查找了这些数字—我已经检查过，它们全部正确。我喜欢它在树枝上包含了红色 rimu 树果，因为这些是 [essential for the breeding season] 。

> Whether or not you like the poster, the key thing about it is that *everything is editable*. You can directly edit the text in the SVG, or you can open it in Inkscape or Adobe Illustrator or [Boxy SVG](https://boxy-svg.com/app) and edit it visually.

无论你是否喜欢这张海报，它的关键点在于*一切都是可编辑的*。你可以直接编辑 SVG 中的文字，也可以将其在 Inkscape、Adobe Illustrator 或 [Boxy SVG](https://boxy-svg.com/app) 中打开，进行可视化编辑。

> #### It’s not just SVG

#### 不只是 SVG

> I have a [well documented fondness](https://simonwillison.net/tags/pelican-riding-a-bicycle/) for SVG generation, but it’s not the only game in town.

我对 SVG 生成一直[情有独钟](https://simonwillison.net/tags/pelican-riding-a-bicycle/)，但它并不是唯一的选择。

> A model hooked up to a coding agent environment can execute code to generate images. This opens up a whole realm of possibilities—generated image files, HTML and CSS, 2D HTML Canvas elements, Blender scripts, WebGPU shaders, PDF... any image mechanism that can be represented by a file on disk or the output of a script can be targeted by a model with a coding agent.

一个挂载到 coding agent 环境的模型可以执行代码生成图像。这打开了全新的可能性领域——生成的图像文件、HTML 和 CSS、2D HTML Canvas 元素、Blender 脚本、WebGPU 着色器、PDF ……”任何可以以磁盘上的文件形式或脚本的输出表示的图像机制都可被带有 coding agent 的模型目标化。

> One of the reasons [vibe game development has exploded](https://simonwillison.net/2026/Oct/28/vibe-game-development/) recently is that models like Claude Opus 5.5 and GPT-6 Astra and Gemini 4 Neon are capable of creating good-enough quality game assets—3D models, textures, sprites, etc—entirely through writing code.

最近， [vibe game development has exploded](https://simonwillison.net/2026/Oct/28/vibe-game-development/) 之所以爆发， 其中之一的原因是， 像 Claude Opus 5.5 和 GPT-6 Astra 和 Gemini 4 Neon 这样的模型， 能够完全通过编写代码来创建出足够好质量的游戏资产：3D 模型、纹理、sprites 等。

> Building them with code means that tweaking, reusing, and remixing them is a case of the model writing even more code.

用代码构建它们意味着，对它们进行调整、复用和重组，归根结底就是让模型编写更多代码。

> #### In comparison to image models

#### 相比 image models

> Most AI image generation tools use models that directly output bitmap graphics. Stable Diffusion, DALL-E, and Midjourney were early leaders in that space. The past ~15 months have seen the emergence of LLM-driven variants of this like Google’s Nano Banana and OpenAI’s ChatGPT Images. These have become competent at editing existing images and preserving details, which means you can iterate on a design over multiple conversation turns without it devolving into a mess.

大多数 AI 图像生成工具都使用直接输出位图图形的模型。Stable Diffusion、DALL-E 和 Midjourney 是这一领域的早期领先者。过去约 15 个月中，出现了由 LLM 驱动的类似这样的变体，例如 Google 的 Nano Banana 和 OpenAI 的 ChatGPT Images。这些已经能够编辑现有图像并保留细节，这意味着你可以在多个对话轮次中迭代一个设计，而不会使其变得一团糟。

> They still have their limitations. They can produce weird glitches which become apparent when you zoom in on the details. They output text shapes directly from the model, which means you don’t get the same guaranteed consistency that you would have with a real font-based typography system.

他们仍然存在局限性。  
它们能够产生奇怪的故障，当你放大细节时就会显现出来。  
它们直接从模型中输出文本形状，这意味着你无法获得与真正基于字体的排版系统相同的保证一致性。

> They are also inherently *flat*. You can describe changes you want in text, or draw annotations on an image to describe what you want, but you can’t take control of an individual element or layer and directly manipulate it to get exactly what you want.

它们也是本质上 *flat* 的。你可以用文本描述你想要的更改，或者在图像上绘制注释来描述你想要的内容，但你无法控制某个单独的元素或图层，并直接操纵它来获得你想要的精确效果。

> **Update**: There has been innovation here that I was unaware of when I wrote this article. [Ideogram 4.0](https://ideogram.ai/models/4.0/) for example claims “bounding-box layout control” through structured JSON prompting.

**更新**：这里存在我撰写本文时不知晓的创新。 [Ideogram 4.0](https://ideogram.ai/models/4.0/) 例如声称通过结构化 JSON 提示词实现“bounding-box layout control”。

> Images created through generated code solve all of those problems.

通过生成代码创建的图像解决了所有这些问题。

> If you are generating photorealistic images then dedicated image models still have their place. For most of what I care about—explanatory diagrams, editable poster designs, UI components, visualizations, assets for games—code-driven images feel to me like a better bet.

如果你在生成照片级真实感图像，专用图像模型仍有其用武之地。但对于我关心的大多数场景——解释性图表、可编辑的海报设计、UI 组件、可视化图表、游戏素材——我感觉代码驱动的生成方式是更好的选择。

> #### I thought Anthropic was at a disadvantage

#### 我以为 Anthropic 处于不利地位

> After Nano Banana and ChatGPT Images I thought Anthropic had a serious product gap on their hands.

在 Nano Banana 和 ChatGPT Images 之后， 我想 Anthropic 手里有严重的产品缺口。

> OpenAI and Google both had excellent image generation models as part of their product suites. They even had generative video models—Google still does with Veo and now [Omni](https://deepmind.google/models/gemini-omni/), OpenAI [sunset Sora](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation).

OpenAI 和 Google 都拥有其产品套件中优秀的图像生成模型。它们甚至拥有生成式视频模型——Google 仍然拥有 Veo，并且现在拥有 [Omni](https://deepmind.google/models/gemini-omni/)，OpenAI [sunset Sora](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)。

> The business world still runs on PowerPoint, so if you’re selling an enterprise contract having a great image generation model seemed to me like it would be an expected feature for many customers.

商业界仍然依赖 PowerPoint ，所以如果您正在销售一份包含优秀图像生成模型的企业合同，我认为这很可能是一个许多客户预期的功能。

> These days Claude can quite happily churn out visually compelling presentations and website designs, and [Claude Design](https://claude.com/product/design) provides a full design system platform. All built around code-driven images!

如今 Claude 完全可以很轻松地生成视觉上引人入胜的演示文稿和网站设计，并且 [Claude Design](https://claude.com/product/design) 提供了一个完整的设计系统平台。全部围绕代码驱动的图像构建！

> This feels like another variant of the [bitter lesson](https://en.wikipedia.org/wiki/Bitter_lesson): I was convinced a specialist image model was necessary to serve customers with design problems. It turns out the text-output LLMs just kept getting more capable until they could handle visual design by writing code.

这感觉像是另一个 [bitter lesson](https://en.wikipedia.org/wiki/Bitter_lesson) 的变体：我曾确信，需要一个专门的图像模型来为处理设计问题的客户提供服务。事实证明，文本输出型 LLM 只是持续变得更强大，直到它们能够通过编写代码来处理视觉设计。
