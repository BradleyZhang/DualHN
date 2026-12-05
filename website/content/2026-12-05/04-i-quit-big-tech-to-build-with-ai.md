---
title: '我辞职离开大科技，去以AI建设'
date: 2026-12-05T12:24:13+08:00
draft: false
source: "Hacker News"
originalTitle: '5 Months Building With AI — Both the Doomers & Hype Crowd Are Wrong'
originalUrl: "https://drawsolve.com/blog/building-with-ai"
hnUrl: ""
points: 
comments: 
---

> Originally published on [LinkedIn](https://www.linkedin.com/pulse/5-months-building-ai-both-doomers-hype-crowd-wrong-james-stryker-c2ecc)

最初发布于 [LinkedIn](https://www.linkedin.com/pulse/5-months-building-ai-both-doomers-hype-crowd-wrong-james-stryker-c2ecc)

> In April I resigned from a secure product design job in big tech to find out how much useful work a person can actually do with AI. I've been a product design engineer for more than 23 years, from the first FDA-approved wearable robot to hardware that shipped in the tens of millions. The one discipline I'd never tackled deeply was software. I'd scratched that itch for years by writing MATLAB calculators, useful but narrow, and after building a few simple programs with coding agents I decided to find out if a domain expert could build something far more ambitious: a broad engineering calculator that does in minutes what my MATLAB tools took days to do from just a hand sketch or whiteboard picture.

4月，我离开了大型科技公司的一份稳定的产品设计工作，以了解用 AI 一个人实际能做多少有用的工作。作为一名产品设计工程师，我已有 23 年以上经验，从首款获 FDA 批准的可穿戴机器人到硬件出货量达到数千万级。我从未深入钻研过的学科是软件。这些年我通过编写 MATLAB 计算器来满足好奇，它们很实用但范围有限，在用 coding agents 建立了几个简单的程序后，我决定探索 domain expert 是否能构建某种更具野心的东西：一个广义工程计算器，只需几分钟即可完成，而我原本用 MATLAB 工具从 hand sketch 或 whiteboard picture 做同样需要几天的工作。

> I started writing code in June and five months of 100+ hour weeks later, after more than 300,000 lines of code and a test suite three quarters the size of the product, I have DrawSolve, which I just launched. What I learned along the way is nothing like what I read from either the doomer or hype crowds. Here are my key takeaways:

从6 月开始写代码，历经五个月、每周 100 多个小时的工作，编写了 30 多万行代码，测试套件规模达产品代码的四分之三，最终完成了 DrawSolve 并刚刚发布。在此过程中所学到的东西，与我从“悲观论者”或“炒作派”那里读到的内容截然不同。以下是我的核心心得：

> ## AI will not take most jobs

## AI 不会抢走大多数工作

> AI agents are not like us. They are unbelievably good at some tasks and unbelievably bad at others. They will effortlessly propose complex classifiers and schemas I can barely comprehend, then skip right past the basic question of whether the information the system needs even exists. Every day I have to stop an agent from piling on complexity to fix a bug and redirect it to the root cause.

AI agents 与我们不同。它们在某些任务上无比擅长，而在其他任务上无比糟糕。它们会毫不费力地提出复杂分类器和模式，而我几乎无法理解，然后直接跳过那个基本问题，即系统所需的信息是否真的存在。每天我都必须阻止某个 agent 在修复 bug 时堆叠复杂度，并将其重定向到根本原因。

> This was constant in the novel core logic of my program and rare in the derivative pieces: the website, login, payments, hosting, HTML. The AI can handle the repetitive derivative work and allow you to focus on the core logic.

这在我的程序的小说核心逻辑中是恒定的，而在衍生部分则很少见：网站、登录、支付、托管、 HTML。 AI 可以处理重复的衍生工作，让您专注于核心逻辑。

> AI adds enormous leverage to your ideas, but without the ideas it is essentially a space heater in a datacenter.

AI 为你的想法带来巨大的杠杆作用，但没有想法，它本质上不过是数据中心里的一台空间加热器。

> ## AI removes the easy work and leaves you the hard work

## AI 删除繁琐工作，留下艰苦的工作

> I expected building with agents to feel like having a team. It felt more like having routine tasks removed from my day and being left with nothing but hard decisions. In a normal engineering job a small fraction of your hours go to the questions that decide whether the thing works and most of the time is the plumbing that gets you there. With agents the plumbing disappears and what is left is a stream of architectural tradeoffs with a team of agents ready to tear apart and rewrite with each wrong call.

我预期使用 agents 构建会像拥有一个团队一样。感觉更像是把日常琐事从我的工作日中移除，只剩下艰难的抉择。在正常的工程工作中，只有很少一部分时间用于决定事物是否能运行的关键问题，大部分时间都花在能让你到达那里的基础搭建上。有了 agents，这些基础搭建消失了，剩下的是一连串架构权衡，而一支 agents 团队随时准备在每次错误决策后推翻并重写。

> I have never thought harder for longer and it was exhausting in a way I had not felt since early in my career. I had to learn to pace myself. The ease of building encourages casual planning, but I quickly found that without rigid constraints the agents will build similar functions in multiple places leaving me to debug and align them each one by one. I had to build systems to document and enforce each decision across the more than a thousand sessions it took to build the program.

我从未如此长时间、如此用力地思考过，这种疲惫感自从职业生涯早期以来我从未感受过。我必须学会控制自己的节奏。构建的便利鼓励了随意的规划，但我很快发现，没有严格的约束，agents 会在多个位置构建相似的功能，迫使我一个个去调试和对齐它们。我必须构建系统来记录和执行每一个决定，跨越了超过一千个 session 用于构建该程序。

> The agents did not make the hard part easier. They made it the only part.

Agent 没有让艰难的部分变得容易。Agent 让它成为唯一的部分。

> ## Building with AI is not like managing a team

## 使用 AI 构建并不等同于管理团队

> With engineers you align on a vision, remove the roadblocks, and then get out of the way so they can surprise you with their best work. With agents you define the vision and then build systems to rigidly hold them to it, because unlike people, their work drifts in a bad way rather than a good way. People are the opposite; typically I've found the key breakthroughs are when individuals push back and take things in unexpected directions I would have missed. AI is a tool you point at a specific, well-defined goal.

与工程师一起，你们确立了愿景，消除障碍，然后让他们腾出空间，使你能够以最好的方式给予他们的惊喜。 对于 Agent，你定义了愿景并构建系统来严格地把它们约束在它上面，因为与人不同，他们的工作往往偏离正轨而走向错误方向。 人们则是相反的情况；我通常发现关键突破发生在个人反抗并采取意想不到的方向，我本可以错过。 AI 是一项工具，你指向一个具体、明确的目标。

> The hand calculator made knowing how to calculate nearly worthless, but knowing what to calculate more valuable than ever, and AI is the same.

手持计算器让“懂得如何计算”几乎变得一文不值，但“懂得计算什么”却比以往任何时候都更宝贵，AI 也是同理。

> ## Better will beat cheaper

## 更好的将战胜更便宜的

> It is true that AI unlocks cheap derivative software, and likely soon entire products built by a few employees. But I believe the companies that focus on doing the same for less will ultimately fail, and the winners will be the companies that do things that were infeasible before. As a mechanical engineer I can't help comparing this to the late-90s prevalence of computer aided design tools. A company could have used them to ship the same products with fewer engineers. Instead we got a dramatic increase in optimization and complexity, and a wave of niche products that were never feasible before. You can see it in cars going from large and boxy to densely packed and curvy. Curvy cars weren't impossible before those tools; the packaging tradeoffs were just too tedious to work through by hand. Industry didn't end up needing fewer engineers. It needed more of them, powered by the software's leverage, and in some cases entirely new jobs, disciplines and industries.

确实，人工智能正在解锁低成本的衍生软件，而且很可能很快将由少数员工构建的全部产品也能实现。但我认为那些专注于为更小规模做同样的公司最终会失败，而赢家将是那些曾经前所未有难以实现的事情的公司。作为机械工程师，我无法帮助将此与九十年代末计算机辅助设计工具的普遍现象进行比较。一家公司本可以用它们来用较少的工程师发货相同的产品。相反，我们却获得了优化和复杂性的显著增加，以及一波从未可行的利基产品的涌现。你可以在汽车从大而方块状的形状转向密集且弯曲的形态时看到这一点。弯曲的汽车在这些工具出现之前并非不可能；包装之间的权衡只是手工处理太繁琐。行业最终并没有需要更少的工程师。它需要更多的工程师，这种力量来自软件的杠杆作用，在某些情况下甚至创造了全新的工作、学科和产业。

> DrawSolve is my own small example. Engineering calculators have existed for decades, but each one needs specialized code for its domain and its problem type. My MATLAB tools were the same: one to three days each, and each answered one question. What AI changes is that the setup can be general. Hand it an arbitrary sketch and a plain-language problem and it works out which physical scenarios apply and how the pieces interact, and only then integrates everything in a traditional computation stack. Any single case could have been programmed by hand, but the nearly infinite combinations could not; the space is simply too large to code discretely.

DrawSolve 是我自己的一个小例子。工程计算器已经存在了几十年，但每一个都需要针对其领域和问题类型编写专门代码。我的 MATLAB 工具也是如此：每个需要一到三天，而且每个只回答一个问题。AI 改变的是，这套搭建方式可以是通用的。给它一张任意草图和一段自然语言描述的问题，它就能判断适用哪些物理场景以及各部分如何相互作用，然后才在传统计算栈中整合所有内容。任何单个案例都可以手工编程，但近乎无限的组合无法做到；这个空间太大，无法离散编码。

> ## Models will obsolete your scaffolding — and that's good

模型将使你的脚手架过时 —— 这正是好事

> I got a firsthand lesson in how fast this moves during my second week live. I had spent five months carefully benchmarking and wiring an 89-step stateless pipeline that gave me a huge accuracy and consistency edge over models from earlier this year. Then Fable 5.2 and Carbon 4 dropped and were able to consistently solve multi-step sections of the pipeline with a single freeform agentic step. Significant portions of my original scaffolding were obsolete by week two!

我第一手感受到在上线第二周事物变化的速度。我花费了五个月时间，仔细基准测试并搭建了一个 89 步无状态 pipeline，这为我提供了相较于今年早期模型的巨大准确性和一致性优势。随后 Fable 5.2 和 Carbon 4 发布，并能够以单个 freeform agentic step 持续解决 pipeline 的多步骤部分。我的原始 scaffolding 部分在第二周就已过时！

> It was a gut punch for a day or two, and then I rebuilt the backend pipeline from 89 steps down to 15 with internal agentic loops wherever they outperformed my stateless call and deterministic check sequences. In the long run it is the best thing that could have happened to the product: most of the brittle plumbing is gone, the engine now handles brand-new engineering domains much more smoothly, and the core value to the engineer — a verified solver, clear assumptions, and a live interactive model — is maintained and fundamentally stronger — with ~100,000 fewer lines of code to maintain.

这是一记沉重打击，持续了大约一两天。随后我将 backend pipeline 从 89 个步骤重构为 15 个步骤，在所有 agentic loops 优于 stateless call 和 deterministic check sequences 的场景中，都引入了内部 agentic loops。从长远来看，这是产品可能遇到的最好的事情：大部分脆弱的基础设施已经消失，引擎现在处理全新的工程领域要顺畅得多，而对工程师的核心价值——经验证的求解器、清晰的假设和实时交互模型——得以保留，并且从根本上变得更强大，维护的代码行数减少了约 ~100,000 行代码。

> If you are building with AI, assume the models will eat your clever workarounds every six months and focus your efforts on where the user experience and underlying kernel get *stronger* with model advances.

如果你在使用 AI，假设模型每六个月都会吞噬你的巧妙技巧，请把精力集中在那些随着模型进步，用户体验和底层核心变得更强的地方。

> ## AI is leverage for the individual

## AI 是个人层面的杠杆

> AI coding tools, and soon many other kinds of tools like DrawSolve, will let anyone with a clear concept turn it into something real. These things will succeed or fail on functionality, customer experience and brand trust. For the first time in history an individual can build something that competes with a billion-dollar incumbent. Software value is going to shift away from basic features and toward user experience and tailored feature sets. And the most exciting part, for you and for me, is that AI is fluent in every language and getting started is easier than any other new technology I’ve seen. But once you get started be prepared to stretch yourself to work harder than ever.

AI 编程工具，以及即将出现的像 DrawSolve 这类工具，将让任何拥有清晰构想的人都能将其变为现实。这些产品的成败将取决于功能性、客户体验和品牌信任。历史上第一次，个人构建的产品能够与市值数十亿美元的巨头竞争。软件价值将从基础功能转移到用户体验和定制化功能集上。而对你我来说，最令人兴奋的是 AI 精通各种语言，且入门比我见过的任何其他新技术都要容易。但一旦开始，就要做好准备，付出比以往更艰苦的努力去挑战自我。

> ## The risk is in the loop, not the model

## 风险在循环中，不在模型

> I’m not a philosopher and don't have anything new to say about consciousness. What I can tell you is what models look like from the inside when you work with them one stateless call at a time. They are tools. Incredibly powerful tools, but tools. They take input, produce output, and stop. It is easy to be fooled by how well they write and converse, but the chat products are built to behave that way.

我不是哲学家，也没有什么新意见可以说关于意识。我能告诉你的是，模型的内部样子如何，当你以 stateless call 的方式与它们交互时。它们是 tools。 Incredibly powerful tools, but tools。它们取 input, 产生 output, 然后停止。它很容易被它们写得和交谈得非常好所迷惑，但 chat products 是被构建成如此行为的。

> The stories of an AI "deciding" to go rogue or hack a site are stories about the setup around the model, not the model. Take a machine that produces slightly unpredictable text, feed its output straight back in as its next instructions, and let it run unattended long enough, and of course it drifts from where it started. Nobody is surprised when a game of telephone ends somewhere strange. Keeping these systems safe is an engineering problem and engineering problems are the kind we know how to solve. The AI simply cannot go rogue in DrawSolve because there are no unrestricted and unmonitored loops.

这些关于 AI “决定” 去擅自行动或入侵网站的故事，其实都是关于模型周围的设置，而不是模型本身。取一个会产生轻微不可预测文本的机器，把它的输出直接反馈为下一次指令，并让它长时间无人干预运行，那么当然它就会偏离它开始的地方。玩“电话”游戏时，大家不会惊讶于结果会变得奇怪。保护这些系统是工程问题，而工程问题正是我们能够解决的领域。因为在 DrawSolve 中，AI 无法自行走向失控，因为不存在不受限制且无人监控的循环。

> As soon as you stop sending an AI inputs, outputs always stop.

一旦停止发送 AI 输入，输出就会永远停止。

> ## This transition will have problems — every transition has them

## 本次过渡将面临问题 — 每次迁移都有问题

> Some jobs, companies and even industries will be displaced, and new ones will be created that more than fill the void. AI will surprise us in ways I won't pretend to predict. What I do trust is human ambition and our insatiable need to refine and optimize everything we touch. AI may soon match the baseline of some jobs as they exist today, but I expect most roles to evolve and end up more rewarding. The doomers and the hype crowd should both take a deep breath, calm down, and rechannel their enthusiasm into building practical solutions that can make our lives better today.

一些工作、公司甚至整个行业将会被取代，而新的工作将会被创造，甚至超过填补空白。 AI 会以我们难以预测的方式让我们惊讶。我不假装能预测。 我所相信的是人类的雄心和我们不可满足的需求去精炼和优化我们触及的一切。 AI 可能很快匹配当今某些工作的基准，但我预期大多数角色将会演变，最终变得更有回报。 悲观派和炒作圈应该都深呼吸，冷静下来，并将热情重新投入到构建能让我们今天生活更好务实的解决方案中。

> The app I built is still early, but it works — and real engineering teams are already testing it. It is the realization of what I pictured, built by one person in five grueling months. The conventional path to building something of this scale would have been going back to school, raising a large amount of money, and hiring a software engineering team. And a few years ago even that team could not have built it, because the experience it delivers only became possible with AI inside the product, not just in the tools that built it. Whatever happens next, I'm extremely grateful that I took the leap to build a vision and am excited to soon find out if it resonates with anyone else.

我构建的应用还处于早期，但它已能运行 —— 而且真正的工程团队正在对其进行测试。这是我愿景的具象化，由一人在五个艰苦的月份中完成。构建这种规模产品的传统路径本应是：重返校园、筹集巨额资金、组建软件工程团队。甚至几年前，即便有那样的团队也无法构建它，因为它提供的体验只有在 AI 内嵌于产品内部、而非仅存在于构建它的工具中时，才成为可能。无论接下来发生什么，我都非常感激自己敢于跃入其中去构建愿景，并期待很快发现它是否能引起他人的共鸣。

> If you're curious about my app, the reference library at [drawsolve.com](https://drawsolve.com/) is live and free to explore — no installation, login, or credit card required.

如果你对我的应用感兴趣，[drawsolve.com](https://drawsolve.com/) 上的参考库已上线并免费供你探索 —— 无需安装、登录或信用卡。
