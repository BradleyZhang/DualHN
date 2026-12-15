---
title: '在Oxide的技术评审'
date: 2026-12-16T01:12:55+08:00
draft: false
source: "Hacker News"
originalTitle: 'RFD 801 Technical Review at Oxide'
originalUrl: "https://rfd.shared.oxide.computer/rfd/0801"
hnUrl: ""
points: 
comments: 
---

> > If you want to go fast, go alone; if you want to go far, go together.

> 如果你想走得快，就一个人走；如果你想走得远，就一起走。

> — Proverb of unknown origin

— 来源不明的谚语

> At Oxide, we want to go far — which means doing so together: checking our ideas with one another, across a spectrum of formality ranging from informal review of an idea at its earliest stages, to commenting on an RFD, to reviewing a block comment or architecture diagram, to poring over a schematic, to careful line-by-line code review.

在 Oxide，我们希望走得更远——这意味着要一起前行：彼此检验我们的想法，并在一个正式程度各异的谱系中展开——从想法最初阶段的非正式评审，到对 RFD 的评论，到审查 block comment 或架构图，到仔细研究原理图，再到逐行进行严谨的代码评审。

> One important belief that we have at Oxide is the **primacy of our artifacts**. Lest this seem self-evident: in an LLM age, it has become fashionable to decry the artifact as being beneath (or beyond) human review. We do not believe this; we believe that the code matters — as do the schematic and the layout and the supply chain and the logistics and everything else that’s involved in delivering a world-beating product to our customers.

在 Oxide，我们的一个重要信念是 **产物的至上性**。需要说明的是，这一点并非理所当然：在 LLM 时代，认为产物不值得人工审查（或已经超出了人工审查的范畴）已经成为一种时尚。我们并不认同这种看法；我们相信代码至关重要——原理图、布局、供应链、后勤，以及将一款世界领先的产品交付给我们的客户所涉及的一切其他环节，同样至关重要。

> That said, we also have a wide range of artifacts that we create; for example, a proto board, an internal service, a debugging tool, and a software prototype all vary widely from one another — and these all together don’t begin to include the artifacts that constitute the shipping product.

话虽如此，我们也会创建各种各样的工件；例如，原型板、内部服务、调试工具和软件原型彼此之间差异很大——而且这些加在一起，也远远谈不上涵盖构成最终发布产品的工件。

> So there is not (and will not be) a single mechanism of review that captures all of our endeavor. Rather, this RFD will elucidate what we are trying to achieve with review, and guidance for how best to effect it. This RFD will resist being overly mechanical or pat: nuance and ambiguity abound, and we ultimately remain guided by our values in why (and how) we do review.

因此，不存在（将来也不会存在）一种单一的审查机制能够涵盖我们全部的工作。相反，本 RFD 将阐明我们希望通过审查实现的目标，并提供如何最有效地实施审查的指导。本 RFD 将避免过于机械化或简单化：细微差别和模糊性无处不在，而我们最终始终以价值观为指引，来决定为什么（以及如何）进行审查。

> ## Values in review

## 审查中的值

> Why do we seek and provide review of our work? As with so many things, it’s worth taking this apart in terms of our values — provided here in rough priority order with respect to review.

我们为什么要寻求并提供对我们工作的审查？正如关于许多事情一样，值得从我们的价值观角度来剖析这一点——此处按与审查相关的粗略优先级顺序列出了这些价值观。

> ### Responsibility

### 职责

> At Oxide, we have a responsibility to the customers that depend on us. This means a responsibility for the artifacts that we create for them: we owe it to our customers and to ourselves to make sure that we have put forth our best effort for their creation and correctness. We also have a responsibility to our future selves to create our artifacts in such a way that options are neither unnecessarily foreclosed upon nor artificially preserved.

在 Oxide，我们对依赖我们的客户负有责任。这意味着我们要对为他们创建的工件负责：出于对客户和对我们自身的责任，我们必须确保在创建和正确性方面都竭尽全力。我们同样要对未来的自己负责，以既不无谓地关闭选项、也不人为地保留选项的方式，创建我们的工件。

> Review is an essential expression of this responsibility, and it starts with **self-review**: for any artifact, the responsible engineer owes it to themselves and their reviewers to review it thoroughly on their own before soliciting review from others.<sup>[<a href="#_footnotedef_1" title="View footnote.">1</a>]</sup>

审查是履行这一责任的重要体现，其起点在于 **self-review**：对于任何产物，负责的工程师都有义务在向他人征求审查意见之前，先自行对其进行彻底审查，这既是对自身负责，也是对审查者负责。<sup>[<a href="#_footnotedef_1" title="View footnote.">1</a>]</sup>

> ### Teamwork

### 团队协作

> Review is also an expression of our teamwork — that none of us truly endeavors alone. Review allows us to share the cognitive load of the immediate work and to clearly express that all of us together own the result. While the greatest expertise for a body of work can still be expected to lie with the responsible engineer, review allows us to transcend single individuals when the work needs to be supported or expanded upon. Review helps this twofold: not just by getting reviewers exposure to work they might not have otherwise had, but also by assuring that an artifact has the approachability necessary to allow a team to stand behind it. (That is, many review comments distill down to a request for a better comment explaining the inner workings of a particular mechanism!)

评审也是我们团队合作的一种体现 —— 我们任何人都不是真正孤军奋战。通过评审，我们可以分担当前工作的认知负荷，并清楚地表明，最终成果由我们所有人共同拥有。尽管人们仍然期望某项工作最深厚的专业知识掌握在负责该工作的工程师手中，但当这项工作需要得到支持或进一步扩展时，评审使我们能够超越对单个人的依赖。评审在两个方面对此有所帮助：它不仅让评审者接触到他们原本可能没有机会接触的工作，还能确保产出物具备必要的可理解性，使团队能够为其背书。（也就是说，许多评审意见归结起来，其实就是要求补充更好的注释，来解释某个特定机制的内部工作原理！）

> There are further, subtler ways that review bolsters teamwork. For example, by way of reviewing the work of a peer, one’s *own* engineering work is often enhanced. This can happen in direct ways (where the reviewer’s work directly interfaces with the reviewed work), but indirect ones too: the reviewer may well draw inspiration from the code that they review, choosing to incorporate particularly successful techniques or approaches into their own work. More generally, review is an important mechanism to spread and reinforce our engineering norms: it allows us to mentor and be mentored.

还有一些更微妙的方式，评审能强化团队协作。例如，通过评审同事的工作，*自己*的工程工作往往也能得到提升。这既可以直接发生（评审者的工作与被评审的工作直接衔接），也可以间接发生：评审者很可能会从所评审的代码中汲取灵感，选择将其中特别成功的技术或方法融入到自己的工作中。更普遍地说，评审是传播和强化我们工程规范的重要机制：它让我们能够指导他人，也能被他人指导。

> ### Rigor

### 严谨性

> It may seem that the most obvious aspect of review is to catch mistakes, so it might be surprising to find rigor ordered after responsibility and teamwork. But the ordering is deliberate: if rigor trumped all, artifacts that are provably correct would need no review. Rigor might be ordered after responsibility and teamwork, but it is no less important than that: it’s a very important motivator for review, taking several forms.

表面上看，审查最显而易见的一个方面就是发现错误，因此看到严谨性排在责任和团队合作之后，可能会让人感到意外。但这样的排序是刻意的：如果严谨性高于一切，那么那些已证明正确的产出物就无需审查了。严谨性虽然排在责任和团队合作之后，但其重要性丝毫不逊于二者：它是推动审查的一个非常重要的动力，并以多种形式呈现。

> In its most straightforward sense, rigor in review may reveal that the artifact as constructed is incorrect. That is, the review has found a defect — and has done so when it was without customer consequence.

在最直接的意义上，评审的严谨性可能会揭示已构建的工件存在不正确之处。也就是说，评审已经发现了一个缺陷——而且是在尚未对客户造成后果的情况下发现的。

> But rigor may reveal subtler issues, whereby the artifact might be correct as constructed, but marginal in some important way. Perhaps it has cliffy performance attributes, becoming [accidentally quadratic](https://accidentallyquadratic.tumblr.com/) under some conditions or inputs. Perhaps the change under review fixes an important defect, but neglects a doppelganger elsewhere. Perhaps there is a pre-existing defect that has been spotted in the review. Finally — and especially important in an age of LLM assistance — perhaps the change as proposed is unnecessarily complicated, making future change impossible or error prone.

但严谨审查可能揭示更隐蔽的问题，即该产物按其构建方式可能是正确的，但在某些重要方面却处于临界状态。也许其性能特征存在断崖式突变，在某些条件或输入下会[意外地呈现二次复杂度](https://accidentallyquadratic.tumblr.com/)。正在审查的变更也许修复了一个重要缺陷，却忽略了别处一个孪生缺陷。也许审查中发现了一个先前存在的缺陷。最后——尤其在 LLM 辅助的时代，这一点尤为重要——所提出的变更也许过于复杂，导致未来的修改变得不可能或极易出错。

> All of these are important expressions of our rigor, assuring that we deliver the best possible artifact.

所有这些都是我们严谨性的重要体现，确保我们交付尽可能最佳的成果。

> ### Empathy

### 同理心

> Review is — by construction — a social act, and as such review is also an expression of our empathy for one another. Those doing work must do so with empathy for reviewers, creating an artifact that is not only designed to be executed, but also to be human-comprehensible: to be read and to be understood. Further, it is our empathy for the reviewer that drives us to extensive self-review, assuring that our reviewers are not tasked with cognitive burden that we have not taken up ourselves.

审查从本质上说是一种社会行为，也正因如此，审查也是我们彼此同理心的一种表达。执行工作的人必须怀着对审查者的同理心开展工作，创建的产物不仅应设计为可执行，还应设计为可被人理解：能够被阅读，能够被理解。此外，正是对审查者的同理心促使我们进行充分的自我审查，确保审查者不会承担我们自己尚未承担的认知负担。

> Reviewers, in kind, are guided in part by empathy for the engineer doing the work: is the review comment helpful, or is the work merely not done the way that we would do it? Is it reasonable to ask the responsible engineer to make the requested changes or would those changes be out of scope for their work?

审查者反过来，也会在某种程度上出于对正在做这项工作的工程师的同理心：这条审查意见是否有帮助，还是这项工作只是没有按我们会去做的方式来完成？要求负责的工程师做出所请求的修改是否合理，还是这些修改已经超出了其工作的范围？

> Ultimately (and as outlined by [RFD 113](https://rfd.shared.oxide.computer/rfd/0113)), the determination of what changes to make (or not) is left to the responsible engineer — but it’s important that both reviewer and responsible engineer each have empathy for the other’s perspective.

最终（正如 [RFD 113](https://rfd.shared.oxide.computer/rfd/0113) 所述），是否进行修改的决定由负责的工程师自行判断——但重要的是，审阅者和负责的工程师都应对对方的视角抱有同理心。

> ### Versatility and Curiosity

### 多功能性与好奇心

> We often review — or are called upon to review work — that is not exactly in our domain of expertise. These reviews can be time consuming, but they are healthy for our versatility — and they stoke our curiosity. A review in a new domain is an opportunity to expand ourselves as technologists, and learn how something works!

我们经常评审——或者被要求评审——那些不完全属于我们专业领域的工作。这些评审可能耗时费力，但它们有利于增强我们的多面性，并激发我们的好奇心。在新领域进行评审，是我们作为技术人员拓展自我的机会，也是学习事物如何运作的机会！

> ## Factors for review

## 评审因素

> ### Complexity

### 复杂度

> The mortal enemy of software engineering is complexity — and many of the domain’s prominent practitioners have famously warned of its perils.[\[brooks\]](#brooks) [\[dijkstra\]](#dijkstra) [\[hickey\]](#hickey) [\[hoare\]](#hoare) [\[ousterhout\]](#ousterhout) [\[wirth\]](#wirth) When doing any review, an important factor — perhaps the prevailing factor — should be understanding the complexity, endeavoring to separate (in [Brooks'](#brooks) famous parlance) the accidental from the essential. Where the complexity is essential (and much of it is!), it should be comprehensible; where it is accidental, it should be reduced or removed.

软件工程最大的敌人是复杂性 —— 而该领域许多杰出的从业者都曾著名地警告过其危害。[\[brooks\]](#brooks) [\[dijkstra\]](#dijkstra) [\[hickey\]](#hickey) [\[hoare\]](#hoare) [\[ousterhout\]](#ousterhout) [\[wirth\]](#wirth) 在进行任何审查时，一个重要的因素 —— 或许是最首要的因素 —— 应该是理解复杂性，并努力（用 [Brooks'](#brooks) 著名的说法）将偶然复杂性与本质复杂性区分开来。当复杂性是本质的（而且大部分都是！）时，它应该是可以理解的；当复杂性是偶然的时候，则应该减少或消除它。

> Note that complexity becomes an especially important factor in the presence of LLMs, which are often not incentivized to reduce it to its essence.[\[cantrill\]](https://speakerdeck.com/bcantrill/code-matters) When and where LLMs are involved, self-review to reduce complexity is especially important.

请注意，在 LLM 存在的情况下，复杂度会成为一个尤为重要的因素，而 LLM 往往缺乏动力将其简化到本质。[\[cantrill\]](https://speakerdeck.com/bcantrill/code-matters) 无论何时、何地涉及 LLM，进行自我审查以降低复杂度都尤为重要。

> ### Comprehensibility

### 可理解性

> Concomitant with reviewing for complexity is reviewing for comprehensibility. Explaining our systems — and otherwise structuring them so they are comprehensible — acts as an important check on their complexity. While comprehensibility has always been an important aspect of our systems, in an LLM age, it has taken on a new dimension and urgency: human comprehensibility is an important constraint on our work to assure that we do not become dependent on LLMs to merely comprehend our own systems. This, in turn, assures that we do not drift beyond a complexity event horizon where our systems develop such incomprehensible mass that they cannot be salvaged. To be clear, comprehensibility does not presume or suppose that a single human understands the entire system, but merely that an appropriately motivated engineer *can* develop an understanding by studying the artifact and (especially) its *in situ* commentary.

与审查复杂度同步进行的，还有对可理解性的审查。解释我们的系统——以及通过其他方式对其进行结构化，使其变得可理解——是对其复杂度的重要制约。尽管可理解性一直是我们系统的重要方面，但在 LLM 时代，它获得了新的维度和紧迫性：人类的可理解性是对我们工作的重要约束，以确保我们不会变得依赖 LLMs 仅仅来理解我们自己的系统。这反过来又确保我们不会漂移越过复杂度事件视界，在那里，我们的系统会累积起如此庞大、不可理解的体量，以致无法挽救。需要明确的是，可理解性并不假定或假设某一个人能够理解整个系统，而仅仅是假定一位具备适当动机的工程师 *可以* 通过研究工件，尤其是其 *in situ* 注释，来建立起理解。

> ### Risk

### 风险

> Risk varies across artifacts and within them: not all potential failures are the same. As reviewers, risk should be a factor not merely in terms of the specific changes, but the domain of those changes: if risk is higher, review should be more involved. Risk should be evaluated not only in terms of correctness, but also reversibility: what are the consequences if the change is wrong or otherwise incomplete? What will the failure modes be? How will they be debugged? Are there other aspects that can mitigate any perceived risk?

风险在不同工件之间以及工件内部都存在差异：并非所有潜在故障都相同。作为评审者，风险不仅仅需要从具体变更的角度来考虑，还需要从这些变更所属领域的角度来考虑：如果风险较高，评审就应该更加深入。评估风险时，不仅要考虑正确性，还要考虑可逆性：如果变更不正确或不完整，会造成什么后果？会有哪些故障模式？将如何调试这些故障？还有哪些其他方面可以缓解已感知的风险？

> ### Robustness

### 鲁棒性

> Robustness is more than correctness: is the change implemented in a way that will induce fragility? How marginal is the design or implementation? How are aberrant conditions handled?

健壮性不只是正确性：该变更的实现方式是否会引入脆弱性？其设计或实现是否过于勉强？异常情况是如何处理的？

> ### Verifiability

### 可验证性

> One interesting upshot of LLM-aided engineering is that certain techniques of verification that may have been conventionally too time-consuming to implement have now become within reach. These techniques include property-based testing, model checking, [oracle-based testing](https://en.wikipedia.org/wiki/Test_oracle), formal program proving, etc. Where these formalisms exist, they can simplify some aspects of review with respect to correctness, and review can focus on the verifiability itself — both in terms of its mechanism and its adequacy. While LLMs have made work in verifiability more attainable, they have also exacerbated a tautological failure mode: if a single misunderstanding is present in both a generated artifact and its generated verification, the fact that it’s verified may be reduced to performative rigor.

LLM 辅助工程带来的一个有趣附带结果是，某些验证技术在传统上可能因实现耗时过长而难以采用，现在变得触手可及。这些技术包括 property-based testing、model checking、[oracle-based testing](https://en.wikipedia.org/wiki/Test_oracle)、formal program proving 等。当这些形式化方法存在时，它们可以简化审查中关于正确性的某些方面，而审查可以聚焦于可验证性本身——既包括其机制，也包括其充分性。尽管 LLM 使可验证性方面的工作更易实现，但也加剧了一种同义反复式的失效模式：如果同一个误解同时存在于生成的产物及其生成的验证中，那么“已被验证”这一事实可能退化为表演式的严谨。

> ## Mechanisms of review

## 审查机制

> ### Self-review

### 自我审查

> The single most important review at Oxide is self-review. LLMs can be very useful here, especially as they can be explicitly instructed to review for certain aspects (e.g., security vulnerabilities). LLMs can be useful to self-review even (or especially?) if LLMs were involved in artifact generation, as they can be given context to inform looking for specific anti-patterns (e.g., they can be given explicit instruction to " [write it normal](https://github.com/hawkw/prompts/tree/main/skills/write-it-normal) ").

Oxide 中最重要的一次 review 就是 self-review。LLMs 在这里可以非常有用，尤其是因为可以明确指示它们针对某些方面（例如安全漏洞）进行 review。即使（或尤其是在？）LLMs 参与了 artifact 生成，LLMs 也可以用于 self-review，因为可以为它们提供上下文，以指导它们查找特定的 anti-patterns（例如，可以明确指示它们 " [write it normal](https://github.com/hawkw/prompts/tree/main/skills/write-it-normal) "）。

> On using LLMs in self-review, one cautionary note: when using LLMs to assist in writing code, the responsible engineer will need to be especially mindful of detailed self-review. That is: there needs to be human eyeballs on self-reviewed code; at no time can we put code up for review that no human has read.

关于使用 LLMs 进行自我审查，有一点注意事项：当使用 LLMs 辅助编写代码时，负责的工程师需要特别注意进行详细的自我审查。也就是说，自我审查过的代码必须有人亲自审阅；任何时候都不能把没有任何人阅读过的代码提交进行评审。

> However it’s assisted, self-review remains our most important single review — always necessary, but (depending on artifact) often not sufficient.

无论借助何种辅助方式，自我审查始终都是我们最重要的单次审查——虽然必不可少，但（视产出物而定）往往还不够。

> ### RFD review

### RFD 评审

> RFDs can provide a helpful waystation on work to ask large questions about approach. Are we solving the right problem? Is the approach one that will minimize complexity? What commitments about the future does the work represent? If this feedback can be given when a body of work is still under discussion as an RFD, it is potentially much more actionable than after an artifact has been developed.

RFDs 可以在工作过程中提供一个有帮助的中途停靠点，用来提出关于方法层面的重大问题。我们是在解决正确的问题吗？这种方法能将复杂度降至最低吗？这项工作代表了对未来的哪些承诺？如果这类反馈能够在某项工作仍以 RFD 形式进行讨论时给出，那么它可能比在工件开发完成之后给出更具可操作性。

> ### Pair review

### 结对审查

> When working very closely with someone else, it can be helpful to review one another’s work as the larger body unfolds. This can be very productive, but it should also be coupled with a shared desire to make the paired-upon work decipherable to outsiders. (That is, in extensive pair review, there is a danger of ceasing to review for comprehensibility because there exists so much shared context within the pair.) Where pair review has been used as part of a body of work, that should be made clear in any PR.

当与他人密切协作时，随着整体工作的展开，相互评审对方的工作会很有帮助。这种方式可能非常高效，但也应伴随着一种共同的意愿，即让结对完成的工作对外部人员来说清晰易懂。（也就是说，在大量使用 pair review 时，存在一种风险：由于结对双方之间有如此多的共享上下文，人们可能会不再从可理解性角度进行评审。）如果在整体工作中使用了 pair review，则应在任何 PR 中明确说明这一点。

> ### Asynchronous review

### 异步审查

> Most reviews are asynchronous: reviewers are tagged, and review at their leisure. There are clear strengths to asynchronous reviews, as they allow reviewers to spend as much time as they need, over whatever duration of time is sensible. Asynchronous review also demands that artifacts speak for themselves: there is no talk track to asynchronous review.

大多数评审都是异步的：评审者会被 @ 提醒，然后在空闲时进行评审。异步评审具有明显的优势，因为它允许评审者根据需要花费时间，无论持续多久，只要在合理范围内即可。异步评审还要求产出物本身能够自证其意：异步评审没有配套的讲解词。

> There are drawbacks to this approach too, however: asynchronous reviews can pile up (that is, engineers can become buried in review), and the review itself can be slowed by asynchronous iteration. While asynchronous review is our most common mechanism of review (and is likely to remain so), other mechanisms merit consideration.

然而，这种方法也存在缺点：异步审查可能会积压（即工程师可能会被审查工作淹没），而且审查本身也可能因为异步迭代而被拖慢。尽管异步审查是我们最常见的审查机制（而且今后很可能依然如此），但其他机制也值得考虑。

> ### Walkthrough review

### Walkthrough (走查) 审查

> Less common today — though at one time the dominant paradigm for review — is a synchronous walkthrough review. On the one hand, there is a reason that the world moved away from this kind of review: finding a mutual time can be difficult and the reviews themselves get an implicit (or explicit) time box that may curtail some detailed exploration.

如今较少见的是同步走查审查——尽管它曾经是审查的主导范式。一方面，业界之所以逐渐摒弃这类审查，是有原因的：找到一个共同时间可能很困难，而且审查本身往往会受到隐性（或显性）时间盒的限制，从而可能抑制对细节的深入探索。

> Still, this mechanism of review has advantages too. For example, structuring a walkthrough review necessitates the responsible engineer to structure a narrative that is approachable to the reviewer. And review iteration is immediate: questions can be answered — and potentially changes made — live. This style can be especially useful to comprehensibility: when the reviewer asks for more details on a particular aspect of the artifact, it’s often a live indicator that a better comment is called for.

不过，这种评审机制也有其优势。例如，进行走查评审要求负责的工程师构建一条评审者易于理解的叙述脉络。而评审迭代也是即时的：问题可以现场解答，甚至可以现场作出修改。这种方式尤其有助于提升可理解性：当评审者要求对交付物的某个具体方面提供更多细节时，这往往是一个实时信号，表明需要补充更好的注释。

> Finally, a walkthrough review can be most useful when the stakes are highest — when there is little room for error. And indeed, at Oxide, schematic reviews have continued to use walkthrough reviews, to great effect.

最后，当风险最高、几乎没有容错空间时，走查评审最有用。事实上，在 Oxide，原理图审查一直采用走查评审，并取得了很好的效果。

> ## Review anti-patterns

## 评审反模式

> ### Mis-sized review

### 尺寸不合适的审查

> Sizing reviews — especially for involved work — can be tricky. Bundle too much together in a single review, and the reviewer becomes flooded; bundle too little, and review seems to be a drip of unrelated (and potentially poorly motivated) changes. In this regard, granularity of review can feel like granularity of repository in that the anti-patterns of the extremes are easier to identify than the best practice. Refactoring can make this quite a bit worse, as the refactor alone may appear to be devoid of motivation. Because the size of a review can vary so widely (and because personal preferences for review also vary), it can be worth explicitly asking reviewers for the desired granularity of review.

为 review 定规模——尤其对于复杂的工作——可能并不容易。如果在单个 review 中打包太多内容，reviewer 就会被淹没；如果打包太少，review 又会变成一连串零散的、互不相关的变更（其动机甚至可能并不明确）。在这方面，review 的粒度问题与 repository 的粒度问题很相似，因为两个极端所对应的反模式都比最佳实践更容易识别。重构会让这一问题变得更加严重，因为仅看重构本身，可能显得缺乏明确的动机。由于 review 的规模可能差异极大（且个人对 review 的偏好也各不相同），因此不妨明确询问 reviewer 期望的 review 粒度。

> ## Review best practices

## 审查最佳实践

> ### Big theory statements

### 大理论陈述

> Comments that explain the theory of operation of a subsystem — so-called "big theory statements" after some of its [canonical historical examples](https://github.com/illumos/illumos-gate/blob/45a931d1dc0d5f5aa8a69c6300fb06acafc77078/usr/src/uts/common/os/rwlock.c#L43)  — are extraordinarily helpful to reviewers. Like comments themselves, these big theory statements serve as both a form of self-review for the responsible engineer and to greatly aid the reviewers in their comprehension.

解释某个子系统工作原理的注释——即所谓的 "big theory statements"，其命名源自一些[经典的历史示例](https://github.com/illumos/illumos-gate/blob/45a931d1dc0d5f5aa8a69c6300fb06acafc77078/usr/src/uts/common/os/rwlock.c#L43)——对代码审查者来说极具帮助。正如注释本身一样，这些 big theory statements 既是负责工程师自我审查的一种形式，也能极大地帮助审查者理解。

> ### Reviewer orientation

### 审稿人导览

> Even absent a theory of operation, it can be very valuable to have a guide that orients the reviewer — especially if a change includes changes like refactoring that will have an outsized effect on the size of the review. It can be helpful to guide reviewers to aspects that are riskiest (or conversely: away from the least risky), and where there remain open questions if any. Further, it can be helpful to indicate what review has already been done. How has self-review been performed? Was pair review engaged? What attention has been given to verifiability? As with so many things, this need for review orientation has become more acute in an LLM age: review sizes have gotten indisputably larger — but also may be more likely to contain elements that require less review. Orienting the reviewer is essential.

即使缺少运行原理说明，一份能为审查者指明方向的指南也非常有价值——尤其当变更中包含像 refactoring 这样的改动，而这类改动会显著放大审查规模时。引导审查者关注风险最高的部分（或者反过来，避开风险最低的部分），并指出仍存在未决问题的地方（如果有的话），会很有帮助。此外，说明已经完成了哪些审查工作也会很有帮助。自我审查是如何进行的？是否采用了结对审查？对可验证性给予了多少关注？与许多其他事情一样，在 LLM 时代，这种对审查方向引导的需求已变得更加迫切：审查规模无疑已变得更大，但其中也更可能包含一些需要较少审查的元素。为审查者指明方向至关重要。

> ## Review guidance

## 审查指南

> Ultimately, the scope and depth of reviews will depend on the nature of the work, and one should expect and embrace ambiguity. This ambiguity is challenging when exploratory work transitions to become on a trajectory to intersect the product. At what point does the prototype work distill into reviewed work that is shipping in the product? Indeed, this ambiguity itself may merit a sort of meta review where we seek the guidance from peers about what kind of review is required (especially if and as the role of a module or subsystem has changed in prominence or criticality).

最终，评审的范围和深度将取决于工作的性质，而我们应当预期并接受这种不确定性。当探索性工作开始转向一条可能与产品发生交汇的轨迹时，这种不确定性便成为一种挑战。原型工作究竟在哪个时点会转变为经过评审并随产品交付的工作？事实上，这种不确定性本身就可能需要某种元评审，即向同行寻求指导，以确定需要哪种评审（尤其是在某个模块或子系统的角色在重要性或关键性方面发生变化，或者其角色正在发生变化时）。

> Even in the presence of such ambiguity, there is guidance that we can be concrete about:

即使存在这样的模糊性，也存在一些我们可以具体说明的指导：

> - The artifacts matter
> - Self-review is always necessary
> - We should strive for comprehensibility in our artifacts
> - Reviews should focus on complexity — and the elimination of accidental complexity
> - Review can be guided by verifiability
> - Asynchronous review remains dominant, but is not the only way to review: pair review and walkthrough review may both merit consideration
> - Review is an expression of shared responsibility, not merely a check for correctness
> - Both responsible engineer and reviewer should have empathy for the other: reviewers should not be relied on to displace or lighten self-review, and responsible engineers should not be expected to sort through machine-generated feedback

- 产出物至关重要
- 自我审查始终是必要的
- 我们应当努力使产出物易于理解
- 审查应聚焦于复杂度 —— 以及消除偶然复杂性
- 审查可以以可验证性为指导
- 异步审查仍是主流，但并非唯一的审查方式：结对审查和走查审查都值得考虑
- 审查是共同责任的体现，而不仅仅是对正确性的检查
- 负责工程师和审查者都应对对方抱有同理心：不应依赖审查者来替代自我审查或减轻其负担，也不应期望负责工程师去筛选机器生成的反馈

> To sum, consider Oxide’s values, be mindful of the factors of review, and be open-minded with respect to mechanism. And to the degree that LLMs have made it even faster to go alone, it is imperative that we use review to assure that we go far, together.

总而言之，要考虑 Oxide 的价值观，留意审查的要素，并对机制保持开放的心态。正因为 LLMs 让独自前行变得更为快速，我们才更必须借助审查，来确保我们能够共同走得更远。

> ## External References

## 外部引用

> - \[brooks\] Frederick P. Brooks, Jr., "No Silver Bullet — Essence and Accident in Software Engineering," *IEEE Computer* (April 1987).
> - \[cantrill\] Bryan Cantrill, [Code Matters: Reflections on Rust in the LLM Age](https://speakerdeck.com/bcantrill/code-matters), Rust NYC (October 2026).
> - \[dijkstra\] Edsger W. Dijkstra, "The Humble Programmer" (1972 ACM Turing Award Lecture).
> - \[hickey\] Rich Hickey, "Simple Made Easy," Strange Loop Conference (September 2011).
> - \[hoare\] C.A.R. Hoare, "The Emperor’s Old Clothes" (1980 ACM Turing Award Lecture)
> - \[ousterhout\] John K. Ousterhout, *A Philosophy of Software Design* (2018).
> - \[RFD 113\] Oxide Computer Company. [RFD 113 Engineering Determination](https://rfd.shared.oxide.computer/rfd/0113)
> - \[RFD 576\] Oxide Computer Company. [RFD 576 Using LLMs at Oxide](https://rfd.shared.oxide.computer/rfd/0576)
> - \[wirth\] Niklaus Wirth, "A Plea for Lean Software," *IEEE Computer* (February 1995).

- \[brooks\] Frederick P. Brooks, Jr., "No Silver Bullet — Essence and Accident in Software Engineering," *IEEE Computer* (1987 年 4 月).
- \[cantrill\] Bryan Cantrill, [Code Matters: Reflections on Rust in the LLM Age](https://speakerdeck.com/bcantrill/code-matters), Rust NYC (2026 年 10 月).
- \[dijkstra\] Edsger W. Dijkstra, "The Humble Programmer" (1972 ACM Turing Award Lecture).
- \[hickey\] Rich Hickey, "Simple Made Easy," Strange Loop Conference (2011 年 9 月).
- \[hoare\] C.A.R. Hoare, "The Emperor’s Old Clothes" (1980 ACM Turing Award Lecture)
- \[ousterhout\] John K. Ousterhout, *A Philosophy of Software Design* (2018).
- \[RFD 113\] Oxide Computer Company. [RFD 113 Engineering Determination](https://rfd.shared.oxide.computer/rfd/0113)
- \[RFD 576\] Oxide Computer Company. [RFD 576 Using LLMs at Oxide](https://rfd.shared.oxide.computer/rfd/0576)
- \[wirth\] Niklaus Wirth, "A Plea for Lean Software," *IEEE Computer* (1995 年 2 月).
