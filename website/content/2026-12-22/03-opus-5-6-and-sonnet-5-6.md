---
title: 'Opus 5.6 和 Sonnet 5.6'
date: 2026-12-22T10:45:11+08:00
draft: false
source: "Hacker News"
originalTitle: 'Introducing Claude Opus 5.6 and Claude Sonnet 5.6'
originalUrl: "https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6"
hnUrl: ""
points: 
comments: 
---

> We’re launching Opus 5.6 and Sonnet 5.6: two much more intelligent models for coding, analysis, and design, with strong safeguards in high-risk areas.

我们推出 Opus 5.6 和 Sonnet 5.6：这两个在编程、分析和设计方面智能大幅提升的模型，在高风险领域具备强有力的安全防护措施。

> Claude Opus 5.6 is a substantial improvement on Claude Opus 5.5 and is available at the same price. It’s more conscientious than Opus 5.5, reading sources deeply and doing more to check its work. It shows particular improvements in vision and spatial awareness, making it much better than Opus 5.5 at building simulations and visualizations, assisting in front-end web work, reading dense charts and documents, producing 3D models, and creating its own images and videos.

Claude Opus 5.6 是 Claude Opus 5.5 的重大改进，同价可用。它比 Opus 5.5 更尽责，深入阅读来源并更多核对其工作。它在视觉和空间感知方面有显著提升，使其在构建模拟和可视化、辅助前端网页工作、阅读密集图表和文档、生成 3D 模型以及创建自己的图像和视频方面，比 Opus 5.5 更出色。

> Claude Sonnet 5.6 also shows greatly improved intelligence compared with Claude Sonnet 5.5 and is priced the same per token. It’s more dependable on high-volume work. In everyday conversation, early testers have found its responses clearer and easier to read than those of Sonnet 5.5. We’ve made it the new default model on our Free plan on [claude.ai](https://claude.ai/), bringing near-frontier intelligence to all Claude accounts.

Claude Sonnet 5.6 与 Claude Sonnet 5.5 相比，其智能也有显著提升，并且每 token 的价格相同。它在高容量工作中更可靠。在日常对话中，早期测试者发现其回复比 Sonnet 5.5 的回复更清晰、更易阅读。我们在 [claude.ai](https://claude.ai/) 的免费计划中将其设为新的默认模型，将接近前沿的智能带到所有 Claude 账户。

> Both models are rolling out in [Claude Duet](https://claude.com/product/claude-duet), our proactive agent for everyday work, and their improved spatial skills contribute to [Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds), a new type of artifact where Claude can easily create and refine 3D models from user instructions.

两款模型均在 [Claude Duet](https://claude.com/product/claude-duet)，我们主动的日常工作助手中同步推出，它们的改进空间技能有助于 [Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds)，一种新型产出，Claude 可在用户指令下轻松创建和优化 3D 模型。

> For the holidays, we’re increasing usage limits up to 2x for customers on eligible paid plans from December 21 to January 3. See the Availability section for more details.

在假期期间，我们将为符合条件的付费计划的客户，将使用限额最高可提高 2x，时间为从 12 月 21 日至 1 月 3 日。详情请参见可用性部分。

> We have implemented a series of strong safeguards for Opus 5.6 and Sonnet 5.6 to prevent misuse in areas that present the highest risk (and we held back the general release of Opus 5.6 to strengthen some of these protections in light of its capabilities). These safeguards cover biology, cybersecurity, a narrow slice of AI research (LLM pretraining, not everyday coding or machine learning), and cryptography; in most cases, the safeguards will redirect certain requests to an earlier model. At present, the safeguards are conservative, and we know they might prevent some users from doing valuable work. We would rather start too strict, and narrow the safeguards as we reduce false positives over time, than risk harm from our models being misused.

我们为 Opus 5.6 和 Sonnet 5.6 实施了一系列强有力的防护措施，以防止在风险最高的领域被滥用（鉴于 Opus 5.6 的能力，我们推迟了其全面发布，以加强其中部分防护）。这些防护措施涵盖生物学、网络安全、AI 研究的一个窄切面（LLM 预训练，而非日常编码或机器学习）以及密码学；在大多数情况下，防护措施会将特定请求重定向到早期模型。目前，这些防护措施偏向保守，我们知晓它们可能会阻碍部分用户开展有价值的工作。我们宁愿起步时过于严格，并在随着时间推移减少误报后逐步收窄防护范围，也不愿冒模型被滥用导致危害的风险。

> In our automated behavioral audit, Opus 5.6 and Sonnet 5.6 matched or improved on our recent models on most measures of misaligned behavior. Our full range of prerelease safety and alignment tests is reported in the [Claude Opus 5.6 and Claude Sonnet 5.6 system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card). In addition, we have [updated](https://www.anthropic.com/news/updating-claudes-constitution) Claude’s constitution, the document that describes our vision for the models’ behavior.

在我们的自动化行为审计中， Opus 5.6 和 Sonnet 5.6 在大多数错位行为衡量指标上与我们的最新模型相匹配或有所提升。我们全部预发布安全与对齐测试在 [Claude Opus 5.6 and Claude Sonnet 5.6 system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card) 中报告。此外，我们已 [updated](https://www.anthropic.com/news/updating-claudes-constitution) Claude’s constitution，描述我们对模型行为愿景的文档。

> ## Benchmarks

## 基准

> The table below shows how Claude Opus 5.6 and Claude Sonnet 5.6 compare with their predecessors and with other models in the industry:

下表显示了 Claude Opus 5.6 和 Claude Sonnet 5.6 与其前代模型以及行业内其他模型的对比：

<table><thead><tr><td></td><th>Opus 5.6</th><th>Sonnet 5.6</th><th>GPT-6.3 Astra</th><th>Gemini 4 Neon</th><th>Gemini Helium</th></tr></thead><tbody><tr><th>Agentic codingFrontierCode 2.0 Main</th><th colspan="4"></th></tr><tr><th rowspan="1">Agentic codingFrontierCode 2.0 Main</th><td>57.6%Xhigh effort</td><td>52.1%Xhigh effort</td><td>44.1%</td><td>46.2%High effort</td><td>37.0%</td></tr><tr><th>Agentic codingTerminal-Bench 4.1</th><th colspan="4"></th></tr><tr><th rowspan="1">Agentic codingTerminal-Bench 4.1</th><td>73.0%</td><td>67.9%</td><td>67.3%</td><td>65.2%</td><td>60.0%</td></tr><tr><th>Agentic scientific researchTerminal-Bench-Science 0.1</th><th colspan="4"></th></tr><tr><th rowspan="1">Agentic scientific researchTerminal-Bench-Science 0.1</th><td>79.3%</td><td>74.9%</td><td>78.9%</td><td>70.5%</td><td>61.0%</td></tr><tr><th>Legal workHarvey LAB 2.0 (Elo)</th><th colspan="4"></th></tr><tr><th rowspan="1">Legal workHarvey LAB 2.0 (Elo)</th><td>2219</td><td>2109</td><td>1996</td><td>1719</td><td>–</td></tr><tr><th>General intelligenceAA Intelligence Index v5.1</th><th colspan="4"></th></tr><tr><th rowspan="1">General intelligenceAA Intelligence Index v5.1</th><td>65</td><td>59</td><td>61</td><td>59</td><td>55</td></tr><tr><th>Business workflowsAutomationBench 1.5</th><th colspan="4"></th></tr><tr><th rowspan="1">Business workflowsAutomationBench 1.5</th><td>63.0%</td><td>50.0%</td><td>45.0%</td><td>71.0%</td><td>52.0%</td></tr><tr><th>HealthcareHealthBench Professional (AA, raw)</th><th colspan="4"></th></tr><tr><th rowspan="1">HealthcareHealthBench Professional (AA, raw)</th><td>76.7%</td><td>76.1%</td><td>72.0%</td><td>75.1%</td><td>–</td></tr><tr><th>Visual reasoningBenchCAD 2.1 (with tools)</th><th colspan="4"></th></tr><tr><th rowspan="1">Visual reasoningBenchCAD 2.1 (with tools)</th><td>91.4%</td><td>82.0%</td><td>–</td><td>–</td><td>–</td></tr><tr><th>RoboticsRoboDojo Sim<sup>†</sup></th><th colspan="4"></th></tr><tr><th rowspan="1">RoboticsRoboDojo Sim<sup>†</sup></th><td>82.2%</td><td>59.6%</td><td>75.5%</td><td>44.2%</td><td>–</td></tr><tr><th>CybersecurityCVE Rediscovery<sup>‡</sup></th><th colspan="4"></th></tr><tr><th rowspan="1">CybersecurityCVE Rediscovery<sup>‡</sup></th><td>91.2%</td><td>85.6%</td><td>–</td><td>–</td><td>–</td></tr><tr><th>Computational materials scienceInternal benchmark</th><th colspan="4"></th></tr><tr><th rowspan="1">Computational materials scienceInternal benchmark</th><td>56.6</td><td>45.5</td><td>–</td><td>–</td><td>–</td></tr></tbody></table>

> Unless otherwise noted, scores are at each model’s highest effort setting where reported. For more information, see the [system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card). † RoboDojo Sim: All scores are from our own runs. See the [system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card) for methodology and setup differences. ‡ CVE Rediscovery: An internal evaluation run with cyber and bio safeguards off.

除非另有说明， scores are at each model’s highest effort setting where reported。 了解更多信息， see the [system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)。 † RoboDojo Sim: All scores are from our own runs。 See the [system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card) for methodology and setup differences。 ‡ CVE Rediscovery: An internal evaluation run with cyber and bio safeguards off。

> The graphs below plot capability against cost per task. At default effort, Opus 5.6 outperforms Opus 5.5 at a similar or lower cost per task. Sonnet 5.6 also provides substantially better results than Sonnet 5.5. To be more thorough in its coding work, it pulls more tools into its context and costs around 10% more at default levels in Claude Code. For cost-sensitive use cases, setting Sonnet 5.6’s effort level to Low reduces costs while still producing stronger results than Sonnet 5.5.

下图展示 capability 对 cost per task 的关系。在默认 effort level 下 Opus 5.6 的性能优于 Opus 5.5，且 cost per task 相似或更低。Sonnet 5.6 相比 Sonnet 5.5 也提供了显著更好的结果。为了在 coding work 中更全面，Sonnet 5.6 会拉取更多工具 进入其 context，在 Claude Code 的默认 levels 下费用约高 10%。对于成本敏感的使用场景，将 Sonnet 5.6 的 effort level 设置为 Low 可降低成本，同时仍产生强于 Sonnet 5.5 的结果。

> - **Opus 5.6**
> - **Sonnet 5.6**
> - Opus 5.5
> - Sonnet 5.5
> - Fable 5.2
> - GPT-6.3 Astra
> - GPT-6.2 Sol
> - Gemini 4 Neon
> - Gemini Helium
> <svg width="960" height="538" viewBox="0 0 960 538" role="img" aria-label="FrontierCode 2.0"><defs></defs><g><g transform="translate(0, 488)"><line stroke-opacity="0.2" stroke="currentColor" x1="53" x2="948"></line><text fill="currentColor" x="43" dy="0.35em" text-anchor="end">0</text></g> <g transform="translate(0, 409)"><line stroke-opacity="0.2" stroke="currentColor" x1="53" x2="948"></line><text fill="currentColor" x="43" dy="0.35em" text-anchor="end">10</text></g> <g transform="translate(0, 329)"><line stroke-opacity="0.2" stroke="currentColor" x1="53" x2="948"></line><text fill="currentColor" x="43" dy="0.35em" text-anchor="end">20</text></g> <g transform="translate(0, 250)"><line stroke-opacity="0.2" stroke="currentColor" x1="53" x2="948"></line><text fill="currentColor" x="43" dy="0.35em" text-anchor="end">30</text></g> <g transform="translate(0, 171)"><line stroke-opacity="0.2" stroke="currentColor" x1="53" x2="948"></line><text fill="currentColor" x="43" dy="0.35em" text-anchor="end">40</text></g> <g transform="translate(0, 91)"><line stroke-opacity="0.2" stroke="currentColor" x1="53" x2="948"></line><text fill="currentColor" x="43" dy="0.35em" text-anchor="end">50</text></g> <g transform="translate(0, 12)"><line stroke-opacity="0.2" stroke="currentColor" x1="53" x2="948"></line><text fill="currentColor" x="43" dy="0.35em" text-anchor="end">60</text></g> <line stroke-opacity="0.2" stroke="currentColor" x1="53" x2="53" y1="12" y2="488"></line><text fill="currentColor" transform="translate(2, 250) rotate(-90)" dy="0.35em" text-anchor="middle">Score (%)</text></g> <g><line stroke-opacity="0.2" stroke="currentColor" x1="53" x2="948" y1="488" y2="488"></line><g transform="translate(166, 0)"><text fill="currentColor" y="498" dy="1em" text-anchor="middle">0.50</text></g> <g transform="translate(279, 0)"><text fill="currentColor" y="498" dy="1em" text-anchor="middle">1</text></g> <g transform="translate(393, 0)"><text fill="currentColor" y="498" dy="1em" text-anchor="middle">2</text></g> <g transform="translate(542, 0)"><text fill="currentColor" y="498" dy="1em" text-anchor="middle">5</text></g> <g transform="translate(655, 0)"><text fill="currentColor" y="498" dy="1em" text-anchor="middle">10</text></g> <g transform="translate(769, 0)"><text fill="currentColor" y="498" dy="1em" text-anchor="middle">20</text></g> <g transform="translate(918, 0)"><text fill="currentColor" y="498" dy="1em" text-anchor="middle">50</text></g> <text fill="currentColor" x="500.5" y="528" dy="1em" text-anchor="middle"><tspan x="500.5">Cost per rollout (USD, log scale)</tspan></text></g><g><path fill="none" style="--chart-delay:0.96s;stroke:color-mix(in oklab, #9ca3af, currentColor currentColor)" pathLength="1" d="M66,425L204,311L296,227L315,194"></path></g><g><path fill="none" style="--chart-delay:0.84s;stroke:color-mix(in oklab, #9ca3af, currentColor currentColor)" pathLength="1" d="M273,271L406,185L521,121L612,133"></path></g><g><path fill="none" style="--chart-delay:0.72s;stroke:color-mix(in oklab, #9ca3af, currentColor currentColor)" pathLength="1" d="M130,225L219,184L259,173L276,172L321,141"></path></g><g><path fill="none" style="--chart-delay:0.6s;stroke:color-mix(in oklab, #9ca3af, currentColor currentColor)" pathLength="1" d="M230,343L327,208L410,176L453,140L527,138"></path></g><g><path fill="none" style="--chart-delay:0.48s;stroke:currentColor" d="M400,208L428,180L591,121L713,90L900,106"></path></g><g><path fill="none" style="--chart-delay:0.36s;stroke:currentColor" d="M74,411L116,369L238,306L416,198L716,153"></path></g><g><path fill="none" style="--chart-delay:0.24s;stroke:currentColor" d="M232,371L366,239L424,200L548,133L697,113"></path></g><g><path fill="none" style="--chart-delay:0.12s;stroke:currentColor" pathLength="1" d="M159,154L193,118L273,95L357,75L497,75"></path></g><g><path fill="none" style="--chart-delay:0s;stroke:currentColor" pathLength="1" d="M319,42L328,44L377,46L465,31L694,44"></path></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g></g><g tabindex="0" role="img" aria-label="Opus 5.6 · Low: 56.2% $1.28"><circle cx="319" cy="42" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Opus 5.6 · Med: 56.0% $1.35"><circle cx="328" cy="44" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Opus 5.6 · High: 55.7% $1.82"><circle cx="377" cy="46" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Opus 5.6 · Xhigh: 57.6% $3.12"><circle cx="465" cy="31" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Opus 5.6 · Max: 56.0% $12.68"><circle cx="694" cy="44" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.6 · Low: 42.1% $0.48"><circle cx="159" cy="154" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.6 · Med: 46.6% $0.59"><circle cx="193" cy="118" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.6 · High: 49.5% $0.96"><circle cx="273" cy="95" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.6 · Xhigh: 52.1% $1.61"><circle cx="357" cy="75" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.6 · Max: 52.0% $3.79"><circle cx="497" cy="75" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Opus 5.5 · Low: 14.8% $0.75"><circle cx="232" cy="371" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Opus 5.5 · Med: 31.4% $1.70"><circle cx="366" cy="239" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Opus 5.5 · High: 36.3% $2.42"><circle cx="424" cy="200" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Opus 5.5 · Xhigh: 44.7% $5.18"><circle cx="548" cy="133" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Opus 5.5 · Max: 47.3% $12.87"><circle cx="697" cy="113" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.5 · Low: 9.7% $0.28"><circle cx="74" cy="411" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.5 · Med: 15.0% $0.37"><circle cx="116" cy="369" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.5 · High: 22.9% $0.78"><circle cx="238" cy="306" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.5 · Xhigh: 36.5% $2.31"><circle cx="416" cy="198" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Sonnet 5.5 · Max: 42.2% $14.51"><circle cx="716" cy="153" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Fable 5.2 · Low: 35.3% $2.10"><circle cx="400" cy="208" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Fable 5.2 · Med: 38.8% $2.48"><circle cx="428" cy="180" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Fable 5.2 · High: 46.2% $6.72"><circle cx="591" cy="121" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Fable 5.2 · Xhigh: 50.2% $14.19"><circle cx="713" cy="90" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Fable 5.2 · Max: 48.2% $44.70"><circle cx="900" cy="106" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.3 Astra · Low: 18.3% $0.74"><circle cx="230" cy="343" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.3 Astra · Med: 35.3% $1.34"><circle cx="327" cy="208" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.3 Astra · High: 39.3% $2.22"><circle cx="410" cy="176" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.3 Astra · Xhigh: 43.9% $2.89"><circle cx="453" cy="140" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.3 Astra · Max: 44.1% $4.56"><circle cx="527" cy="138" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.2 Sol · Low: 33.1% $0.40"><circle cx="130" cy="225" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.2 Sol · Med: 38.3% $0.69"><circle cx="219" cy="184" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.2 Sol · High: 39.7% $0.88"><circle cx="259" cy="173" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.2 Sol · Xhigh: 39.8% $0.98"><circle cx="276" cy="172" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="GPT-6.2 Sol · Max: 43.8% $1.29"><circle cx="321" cy="141" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Gemini 4 Neon · Low: 27.4% $0.96"><circle cx="273" cy="271" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Gemini 4 Neon · Med: 38.2% $2.17"><circle cx="406" cy="185" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Gemini 4 Neon · High: 46.2% $4.38"><circle cx="521" cy="121" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Gemini 4 Neon · Xhigh: 44.8% $7.67"><circle cx="612" cy="133" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Gemini Helium · Low: 7.9% $0.27"><circle cx="66" cy="425" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Gemini Helium · Med: 22.3% $0.63"><circle cx="204" cy="311" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Gemini Helium · High: 32.9% $1.11"><circle cx="296" cy="227" r="7" fill="none"></circle></g><g tabindex="0" role="img" aria-label="Gemini Helium · Xhigh: 37.0% $1.24"><circle cx="315" cy="194" r="7" fill="none"></circle></g></svg>

- Opus 5.6
- Sonnet 5.6
- Opus 5.5
- Sonnet 5.5
- Fable 5.2
- GPT-6.3 Astra
- GPT-6.2 Sol
- Gemini 4 Neon
- Gemini Helium

Opus 5.6 · 低: 56.2% $1.28
Opus 5.6 · 中: 56.0% $1.35
Opus 5.6 · 高: 55.7% $1.82
Opus 5.6 · 极高: 57.6% $3.12
Opus 5.6 · 最大: 56.0% $12.68
Sonnet 5.6 · 低: 42.1% $0.48
Sonnet 5.6 · 中: 46.6% $0.59
Sonnet 5.6 · 高: 49.5% $0.96
Sonnet 5.6 · 极高: 52.1% $1.61
Sonnet 5.6 · 最大: 52.0% $3.79
Opus 5.5 · 低: 14.8% $0.75
Opus 5.5 · 中: 31.4% $1.70
Opus 5.5 · 高: 36.3% $2.42
Opus 5.5 · 极高: 44.7% $5.18
Opus 5.5 · 最大: 47.3% $12.87
Sonnet 5.5 · 低: 9.7% $0.28
Sonnet 5.5 · 中: 15.0% $0.37
Sonnet 5.5 · 高: 22.9% $0.78
Sonnet 5.5 · 极高: 36.5% $2.31
Sonnet 5.5 · 最大: 42.2% $14.51
Fable 5.2 · 低: 35.3% $2.10
Fable 5.2 · 中: 38.8% $2.48
Fable 5.2 · 高: 46.2% $6.72
Fable 5.2 · 极高: 50.2% $14.19
Fable 5.2 · 最大: 48.2% $44.70
GPT-6.3 Astra · 低: 18.3% $0.74
GPT-6.3 Astra · 中: 35.3% $1.34
GPT-6.3 Astra · 高: 39.3% $2.22
GPT-6.3 Astra · 极高: 43.9% $2.89
GPT-6.3 Astra · 最大: 44.1% $4.56
GPT-6.2 Sol · 低: 33.1% $0.40
GPT-6.2 Sol · 中: 38.3% $0.69
GPT-6.2 Sol · 高: 39.7% $0.88
GPT-6.2 Sol · 极高: 39.8% $0.98
GPT-6.2 Sol · 最大: 43.8% $1.29
Gemini 4 Neon · 低: 27.4% $0.96
Gemini 4 Neon · 中: 38.2% $2.17
Gemini 4 Neon · 高: 46.2% $4.38
Gemini 4 Neon · 极高: 44.8% $7.67
Gemini Helium · 低: 7.9% $0.27
Gemini Helium · 中: 22.3% $0.63
Gemini Helium · 高: 32.9% $1.11
Gemini Helium · 极高: 37.0% $1.24

> At Medium effort, Opus 5.6 scores 56% to Opus 5.5’s 31% at a lower cost per rollout. Sonnet 5.6 scores 47% to Sonnet 5.5’s 15% but at a higher cost ($0.59 vs. $0.37); at Low effort it scores 42% for $0.48. Both models score above competitor models across price points.

在 Medium effort（中等强度）设置下，Opus 5.6 得分 56%，而 Opus 5.5 为 31%，且每次 rollout 成本更低。Sonnet 5.6 得分 47%，Sonnet 5.5 为 15%，但成本较高（0.59 美元对比 0.37 美元）；在 Low effort（低强度）下，Sonnet 5.6 得分 42%，成本为 0.48 美元。两款模型在各价位段得分均高于竞品模型。

> ## Working with Opus 5.6 and Sonnet 5.6

## 使用 Opus 5.6 和 Sonnet 5.6

> We and our early testers ran a variety of tests on the two models to see what the improvements on the above benchmarks mean in practice. We describe a few of them below.

我们和我们的早期测试者对上述两个模型进行了多种测试，以了解上述基准测试上的改进在实践中意味着什么。下面我们描述其中一些。

> ### Complex work with Opus 5.6

### 使用 Opus 5.6 的复杂工作
该项目利用 Opus 5.6 模型进行先进的自然语言处理任务，集成自定义提示工程 (prompt engineering) 与微调 (fine-tuning) 以提高输出质量。

> We asked Opus 5.6 and Opus 5.5 to build a virtual computer that could run a Linux desktop operating system inside a browser tab—and gave them 10 minutes to do so. Opus 5.5 told us the time limit wasn’t long enough and didn’t complete the task. By contrast, Opus 5.6 managed to build a working (if slow) virtual computer in three out of five attempts. When we increased the time limit to 12 hours, both models succeeded, but Opus 5.6’s virtual computer started up in 35 seconds, compared with two minutes in the case of Opus 5.5.

我们 Opus 5.6 和 Opus 5.5 构建一个虚拟计算机，能在浏览器标签页内运行 Linux desktop operating system，并给了它们 10 minutes 完成。Opus 5.5 告诉我们时间限制不够长，未完成任务。相比之下， Opus 5.6 在五次尝试中三次成功构建了一个运行（虽然慢）的虚拟计算机。当我们将时间限制提高到 12 hours 时 两个模型都成功了，但 Opus 5.6 的虚拟计算机启动时间为 35 seconds， 与 two minutes 相比在 Opus 5.5 的则为 two minutes。

> To compare their physical engineering skills, we asked Opus 5.6 and Opus 5.5 to design a circuit board that doubled as an electric motor (see the video below). Working from our drawings, rules, and feedback, each model had to choose the parts, design the circuit, and lay out the board—and then adapt when we changed our mind and asked for different specifications. Opus 5.6’s board passed all of our checks in three of five attempts (missing only one check in the other two); Opus 5.5’s board was missing crucial connections and never passed all the checks.

为比较其物理工程能力，我们要求 Opus 5.6 和 Opus 5.5 设计一块兼作电动机的电路板（参见下方视频）。基于我们的图纸、规则和反馈，每个模型都必须选择零件、设计电路并布置电路板——随后还要适应我们改变主意并提出不同规格的情况。Opus 5.6 的电路板在五次尝试中有三次通过了所有检查（其余两次仅漏一项检查）；Opus 5.5 的电路板缺少关键连接，从未通过所有检查。

> Claude Opus 5.5

Claude Opus 5.5

<video controls="" src="https://assets.claude.com/ea883d166550aecc428c0d71b59caa27435a8a60.mp4" aria-label="Opus 5.5 designing a circuit board for a motor, passing 56 of 70 checks after the last round"></video>

> Claude Opus 5.6

Claude Opus 5.6

<video controls="" src="https://assets.claude.com/de9bb588c62cd7c208f17810da86c88aa95a7397.mp4" aria-label="Opus 5.6 designing a circuit board for a motor, passing 70 of 70 checks after the last round"></video>

> Opus 5.6 and Opus 5.5 each design a circuit board that doubles as a motor, then rework it to fit new specs. The video is sped up; it shows the middle-scoring run of each model’s five attempts, at their highest effort setting. The boards are simulated and were not built in reality. The messages after the first one were written for the video, and the design reviews were automated.

Opus 5.6 和 Opus 5.5 各设计一个电路板，该电路板同时兼作电机，然后重新设计以适配新的规格。视频已加速播放；它展示了每个模型五次尝试中得分居中的运行，且采用各自最高的努力设置。电路板为模拟状态，并非在现实中构建。第一条消息之后的消息是为视频撰写的，设计评审则为自动化的。

> For customers in our [Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program), Opus 5.6 is also better at practical cybersecurity tasks. They found that it was on par with, or even stronger than, Claude Mythos 5.2 when it came to finding software vulnerabilities. In some cases, it even found new bugs in code that Claude Mythos 5.2 had already checked.

在我们的 [Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program) 中的客户中，Opus 5.6 也更擅长实际的网络安全任务。他们发现，在查找软件漏洞方面，它与 Claude Mythos 5.2 不相上下，甚至更强。在某些情况下，它甚至在 Claude Mythos 5.2 已经检查过的代码中找到了新的 bug。

> ### Vision and design

### 愿景与设计

> Today’s models show particular improvements in vision and spatial awareness. These skills also apply to computer use, where Claude uses a mouse cursor and keyboard similarly to a human user.[^1] The comparisons below show how the performance of Opus 5.6 compares with that of its predecessor, Opus 5.5, on two tasks where models had to use a computer (as opposed to code) to complete a jigsaw puzzle and to design a 3D animation:

当前的模型在视觉和空间感知方面有显著改进。这些技能也适用于计算机使用，其中 Claude 使用鼠标光标和键盘的方式与人类用户类似。[^1] 下方对比显示，Opus 5.6 的性能与其前代 Opus 5.5 的性能有何比较，在两个任务中模型必须使用计算机（而非代码）来完成拼图和设计 3D 动画：

> Claude Opus 5.5

Claude Opus 5.5

<video controls="" src="https://assets.claude.com/8bc8352d7245e17dc2bcc38d72424bb4b215cd8e.mp4" aria-label="Opus 5.5 working on the same jigsaw puzzle, stopped with 24 of 144 pieces placed"></video>

> Claude Opus 5.6

Claude Opus 5.6

<video controls="" src="https://assets.claude.com/8da90e9347304ca67c474bbd4408e14457f4c501.mp4" aria-label="Opus 5.6 putting together a 144-piece jigsaw puzzle on screen until it is complete"></video>

> Opus 5.6 and Opus 5.5 were asked to solve the same jigsaw puzzle with the same time limit (and without seeing the guide image) by using a computer to point, click, and adjust the pieces. Opus 5.6 finished in all five runs in 13–17 minutes; Opus 5.5 did not finish any. These sped-up videos show each model’s middle run.

Opus 5.6 和 Opus 5.5 被要求在相同的时间限制下（且未看到指导图）使用计算机点击并调整拼图碎片求解相同的拼图。Opus 5.6 在五次尝试中全部在 13–17 分钟内完成；Opus 5.5 没有完成任何一次。这些加速视频展示了每个模型的中间运行。

> Opus 5.6 and Opus 5.5 were tasked with building a scene showing the Golden Gate Bridge from dawn to night in the 3D software Blender, using only mouse and keyboard (and not coding tools). We’ve sped up the portion where Claude builds the video.

Opus 5.6 和 Opus 5.5 被要求在 3D 软件 Blender 中构建一个从黎明到夜晚的金门大桥场景，仅使用鼠标和键盘操作（而非编码工具）。我们将 Claude 构建视频的部分进行了加速。

> Opus 5.6 also shows an impressive capacity to make images and videos of its own. It is not an image or video model—that is, it was not trained specifically to produce images or video and does not do so directly. It does so by writing software. See below for a small selection of the panoply of images, animations, web pages, and videos that Opus 5.6 created during prerelease testing:

Opus 5.6 也显示出一种制作自己图像和视频的令人印象深刻的能力。它不是图像或视频模型——也就是说，它没有专门针对生成图像或视频进行训练，而且它并不是直接生成它们。它通过编写软件来实现这一点。请在下方查看 Opus 5.6 在发布前测试期间创建的一小部分图像、动画、网页和视频的丰富系列：

<video controls="" src="https://assets.claude.com/41839f58e9e72ffb9c0ffb1ec8ef8e0c980db56b.mp4" aria-label="Aerial view of a misty redwood forest at sunrise. The camera zooms without a cut into the trees, a single needle with water drops, its cells, and finally the glowing atoms inside, then travels back out to the forest."></video>

> Opus 5.6 used code to render this scene, building one continuous zoom from a redwood forest down to the atoms in a redwood needle, with a scale bar showing the zoom level.

Opus 5.6 使用代码渲染了该场景，构建了一场从红杉森林延伸到红杉针叶中 atoms 的连续缩放，配有显示 zoom level 的 scale bar

> ### Everyday work with Sonnet 5.6

### 日常工作与 Sonnet 5.6

> For everyday work that doesn’t require Opus 5.6’s level of intelligence, Sonnet 5.6 costs half as much per token on our API.

对于那些不需要 Opus 5.6 的智能水平的工作， Sonnet 5.6 在我们的 API 上每个 token 的价格便宜一半。

> Early testers have been impressed with Sonnet 5.6’s accuracy on repetitive tasks like checking inboxes or spreadsheets. In one evaluation, an external tester had it audit 540 pages of company documents, where it found 94% of planted errors, compared with just 65% for Sonnet 5.5. In a test of our own, we gave Sonnet 5.6 and Sonnet 5.5 a mock slide deck from a fictional investment bank, marked up with red-pen corrections, including arrows pointing to desired edits. The models were asked to make the changes they saw on the screen. Sonnet 5.6 got all 1,048 edits correct; Sonnet 5.5 missed 44 of them, often because it put a row or bullet in the wrong place.

早期测试者对 Sonnet 5.6 在重复性任务（如检查邮箱或电子表格）上的准确性印象深刻。在一次评估中，一位外部测试者对其进行了 540 页公司的文档审计，发现植入错误率为 94%，而 Sonnet 5.5 仅为 65%。在我们自己的测试中，我们将 Sonnet 5.6 和 Sonnet 5.5 提供了一个来自虚构投资银行的模拟演示幻灯片，该幻灯片已用红笔标记并标注需要编辑的箭头。模型被要求根据屏幕上看到的修改进行调整。Sonnet 5.6 正确处理了所有 1,048 条编辑；而 Sonnet 5.5 错漏了 44 条，通常是因为它把一行或项目符号放在了错误的位置。

> In the demonstration below, Sonnet 5.6 spots design bugs—places where an app doesn’t match its intended design, like buttons that aren’t quite the right shape or color—and corrects the underlying code. In our testing, Sonnet 5.6 fixed 34% more design bugs than Sonnet 5.5.

在下面的演示中 Sonnet 5.6 发现设计缺陷，应用未匹配其预期设计的情况，如形状或颜色略有偏差的按钮，修复了底层代码。在我们的测试中 Sonnet 5.6 修复的设计缺陷比 Sonnet 5.5 多 34%。

<video controls="" src="https://assets.claude.com/638ef4ec070f74ecbbe7c53ffe365095e1c7a57e.mp4" aria-label="A banking app’s design and the built app side by side. A magnifier moves through 11 differences, such as text size, bar color, and icon width, and shows each before and after. It ends with 10 of 11 fixed and 1 unchanged."></video>

> We asked Sonnet 5.6 to check an app against its design. In the subsample of mismatches included in this video, Claude fixed 10 of the 11, some as small as two pixels. All business names are fictional, and the video is for demonstration purposes only.

我们要求 Sonnet 5.6 检查一个 app 与其设计是否一致。在本视频中包含的不匹配子样本中，Claude 修复了 11 个中的 10 个，有些小至两个像素。所有业务名称均为虚构，本视频仅供演示。

> ### Reports from early testers

### 报告来自早期测试者

> Here’s what some testers told us about Opus 5.6 and Sonnet 5.6:

以下是一些测试人员关于 Opus 5.6 和 Sonnet 5.6 的反馈：

> > I replayed nine past production investigations with Claude Opus 5.6, debugging and root-cause analysis across our purchase-flow systems. Each run was blind. At Medium effort it beat Opus 5.5 on all nine cases, with about a third of the false or unsupported claims. Every false claim in an investigation costs an engineer time on the wrong lead. It never contradicted a core finding.

我对 Claude Opus 5.6 的九次过去生产调查进行了复现，并在我们的采购流程系统中进行调试和根因分析。每次运行都是盲测的。在中等工作量下，它在所有九个案例中超越了 Opus 5.5，错误或未被支持的断言约占三分之一。每个调查中的错误主张都会让工程师在错误的方向上浪费时间。它从未与核心发现相矛盾。

> Director of Engineering

工程总监

> ## Safety

## 安全

> Below, we discuss the safeguards we’re launching with Claude Opus 5.6 and Claude Sonnet 5.6, and also what we learned about the models’ behavior in our prerelease safety testing.

下面，我们讨论将要推出的 Claude Opus 5.6 和 Claude Sonnet 5.6 的保障措施，以及我们在 prerelease 安全测试中学到的模型行为。

> Opus 5.6 was also tested by external evaluators, including the UK AI Security Institute, 10a Labs, Frontier Design Group, and METR. Summaries of their findings, along with the full details of our safety testing, are in the [Claude Opus 5.6 and Claude Sonnet 5.6 system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card).[^2]

Opus 5.6 也曾被外部评估机构（包括英国人工智能安全研究所、10a Labs、Frontier Design Group和METR）进行测试。其发现摘要以及我们安全测试的完整细节请见 [Claude Opus 5.6 and Claude Sonnet 5.6 system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)[^2]。

> ### Safeguards

### 安全保障

> To prevent Opus 5.6 and Sonnet 5.6 from being used for harmful purposes, our safety mechanisms block certain categories of activity. In most cases, a classifier (an automated screening system) will redirect a potentially harmful query to a less capable model and notify the user (this happens automatically in our apps and can be [enabled](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models) by developers using our API). The diagram below summarizes our safeguards for both models, and what they do and do not block; the topics covered by the safeguards are then discussed.

为了防止 Opus 5.6 和 Sonnet 5.6 被用于有害目的，我们的安全机制会阻断某些类别的活动。在大多数情况下，一个分类器（自动筛选系统）会将可能有害的查询转发到一个能力较弱的模型，并通知用户（这在我们的应用中是自动发生的，可以由使用我们的 API 的开发者启用；具体选项可见 [enabled]( https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models)）。下方图表概括了两个模型的保护措施，以及它们做什么和不做什么；这些保护措施覆盖的主题随后将讨论。

![What to expect with Opus 5.6 and Sonnet 5.6 safeguards. When a safeguard is triggered, Claude may switch to an earlier model or decline to answer. Everyday work and scientific research can sometimes be flagged by mistake. If that happens, report it so we can keep improving. Claude may switch to an earlier model for four areas. Cybersecurity: most cybersecurity work, like malware analysis, red teaming, reverse engineering, and penetration testing, is flagged; secure software development should work as usual; under 0.5% of sessions affected. Biology: some advanced biology research, such as virology, toxicology, and molecular design, is flagged; everyday biology, medicine, and health questions should work as usual; under 0.5%. Cryptanalysis: most research in cryptography, number theory, complexity theory, and quantum algorithms, and some in fields like algebraic geometry and combinatorics, is flagged; math coursework, applied math, and routine cryptography engineering should work as usual; under 0.1%. LLM pretraining research: work on data, architectures, and optimizers (Opus 5.6 only), and kernel development for certain nonstandard chips, is flagged; everyday coding, AI, and machine learning work should work as usual; under 0.1%. Claude may decline harmful images: adult content, sexual content involving minors, and intimate images made without consent are not allowed; everyday image creation and editing should work as usual; under 0.1%. Measured across Claude and Claude Code sessions; rates may vary for specialized products. Source: Safeguard trigger rates in testing, December 2026.](https://assets.claude.com/ec6f9f0c130f25ecb16309656529c41e5e43a71d.png?w=2560&q=70&fm=webp&fit=max)

> What to expect with Opus 5.6 and Sonnet 5.6 safeguards. When a safeguard is triggered, Claude may switch to an earlier model or decline to answer. Everyday work and scientific research can sometimes be flagged by mistake. If that happens, report it so we can keep improving. Claude may switch to an earlier model for four areas. Cybersecurity: most cybersecurity work, like malware analysis, red teaming, reverse engineering, and penetration testing, is flagged; secure software development should work as usual; under 0.5% of sessions affected. Biology: some advanced biology research, such as virology, toxicology, and molecular design, is flagged; everyday biology, medicine, and health questions should work as usual; under 0.5%. Cryptanalysis: most research in cryptography, number theory, complexity theory, and quantum algorithms, and some in fields like algebraic geometry and combinatorics, is flagged; math coursework, applied math, and routine cryptography engineering should work as usual; under 0.1%. LLM pretraining research: work on data, architectures, and optimizers (Opus 5.6 only), and kernel development for certain nonstandard chips, is flagged; everyday coding, AI, and machine learning work should work as usual; under 0.1%. Claude may decline harmful images: adult content, sexual content involving minors, and intimate images made without consent are not allowed; everyday image creation and editing should work as usual; under 0.1%. Measured across Claude and Claude Code sessions; rates may vary for specialized products. Source: Safeguard trigger rates in testing, December 2026.

预期 Opus 5.6 和 Sonnet 5.6 的防护措施。 当 safeguard 被触发时，Claude 可能切换到更早的模型或拒绝回答。 日常工作和科学研究有时会被错误标记。 如果发生，请报告，以便我们持续改进。 Claude 可能会为四个领域切换到更早的模型。 网络安全： 大多数网络安全工作，如恶意软件分析、红队行动、逆向工程和渗透测试，会被标记；安全软件开发应正常工作；受影响的会话低于 0.5%。 生物学： 一些高级生物学研究，如病毒学、毒理学和分子设计，会被标记；日常生物学、医学和健康问题应正常工作；低于 0.5%。 密码分析： 大多数密码学、数论、复杂性理论和量子算法的研究，以及部分如代数几何和组合学领域的研究，会被标记；数学作业、应用数学和常规密码工程应正常工作；低于 0.1%。 LLM 预训练研究： 对数据、架构和优化器（Opus 5.6 仅）以及某些非标准芯片的内核开发会被标记；日常编码、AI 和机器学习工作应正常工作；低于 0.1%。 Claude 可能会拒绝有害图像： 成人内容、涉及未成年人的性内容以及未经同意的私密图像不被允许；日常图像创建和编辑应正常工作；低于 0.1%。 在 Claude 和 Claude Code 会话中测量；专用产品的速率可能有所不同。 来源： 测试中的防护触发率，2026 年 12 月。

> #### Biology

#### 生物学

> Opus 5.6 has stronger biological research skills than any model we’ve released so far. To prevent misuse in biology, we’ve been applying safeguards to our most capable models since we released Claude Opus 4 in May 2025. In June 2026, to stay ahead of the increasing levels of risk, we added broader safeguards covering many potentially dangerous areas of biological research. This fall, we concluded that the coverage of these safeguards needed to improve even further before we could release Claude Opus 5.6, and we delayed the model’s public deployment until these protections met a higher bar.

Opus 5.6 具有比我们迄今为止发布的任何模型都更强的生物研究能力。为防止生物学领域的滥用，自 2025 年 5 月 发布 Claude Opus 4 以来，我们一直在向最强大的模型应用安全防护措施。2026 年 6 月，为了应对日益升级的风险，我们添加了更广泛的安全防护措施，涵盖生物研究中许多潜在危险的领域。今年秋季，我们得出结论：在发布 Claude Opus 5.6 之前，这些安全防护措施的覆盖范围需要进一步提升，因此我们推迟了该模型的公开部署，直到这些防护措施达到更高标准。

> Our [Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) calls for additional safeguards once our models reach certain thresholds of capability. One of them, CB-2, applies when a model without safeguards could provide the scarce expertise a well-resourced team would need to build a novel chemical or biological weapon. We have now determined that, without safeguards, Opus 5.6 meets this threshold. We’re comfortable releasing it due to our improved biological safeguards, as well as other protections like ongoing red-teaming. Biology requests blocked on Opus 5.6 will be redirected to Opus 5. Sonnet 5.6 does not meet the CB-2 threshold, but it is capable enough in biology that we are applying the same safeguards to a Sonnet model for the first time. Requests blocked on Sonnet 5.6 will be redirected to Sonnet 5.5. Blocks for both models will include some seemingly unrelated work while we work to reduce false positives.

我们的 [Responsible Scaling Policy（负责任扩展政策）](https://www.anthropic.com/responsible-scaling-policy) 要求在模型达到特定能力阈值时实施额外防护措施。其中 CB-2 阈值适用于这样的情况：在没有防护措施的条件下，模型能够提供一支资源充足的团队构建新型化学或生物武器所需的稀缺专业知识。我们现已确定，在无防护状态下，Opus 5.6 达到了这一阈值。鉴于我们改进的生物安全防护措施，以及持续红队测试 等其他保护机制，我们对发布该模型感到放心。Opus 5.6 上被拦截的生物学相关请求将重定向至 Opus 5。Sonnet 5.6 未达到 CB-2 阈值，但其在生物学方面的能力已足够强，促使我们首次对 Sonnet 模型应用同等防护措施。Sonnet 5.6 上被拦截的请求将重定向至 Sonnet 5.5。这两个模型的拦截范围均包含一些看似无关的工作内容，我们正在努力降低误拦率。

> Researchers who require broader access can ask their organizations to apply to our [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program). Our reasoning about the CB-2 threshold is laid out in more detail in the [system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card).

需要更广泛访问权限的研究人员可以请其所在组织申请我们的 [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program)。我们关于 CB-2 阈值的论证在 [system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card) 中有更详细的阐述。

> #### Cryptography and advanced mathematics

#### 密码学与高级数学

> In recent months, while testing unreleased models, researchers at Anthropic and OpenAI have [found weaknesses](https://www.anthropic.com/news/joint-statement-cryptography) in some of the cryptographic algorithms that protect data on the internet. These weaknesses were always present but took the capabilities of advanced frontier models to discover. If these and similar flaws could be turned into practical attacks on commonly used algorithms, then passwords, messages, bank accounts, and other information belonging to billions of people could be exposed to malicious actors. We reported our findings to the US government months ago, and we have recommended that organizations [move to stronger encryption](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) as soon as possible. The discovery of these weaknesses gives defenders advance warning and time to improve their encryption. But we are concerned about the possibility that further advances in AI capabilities could expose increasingly severe cryptographic weaknesses.

近年来，在测试尚未发布的模型时，Anthropic 和 OpenAI 的研究人员 [发现了弱点](https://www.anthropic.com/news/joint-statement-cryptography) 在一些保护互联网数据的加密算法中。这些弱点原本就存在，但需要先进前沿模型的能力才能被发现。如果这些以及类似的缺陷能够转化为对常用算法的实际攻击，那么属于数十亿人的密码、消息、银行账户和其他信息可能会暴露给恶意行为者。我们在几个月前将发现的结果报告给了美国政府，并已建议组织机构尽快 [转向更强的 post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)。这些弱点的发现给了防御者提前预警和改进其加密的时间。但我们担心 AI 能力的进一步进步可能会暴露越来越严重的密码学弱点。

> Because of the interconnected nature of mathematics, it is very difficult to predict which forms of mathematical research might produce information relevant to cryptography (for example, decades-old results in algebraic geometry were [used to break SIDH](https://www.quantamagazine.org/post-quantum-cryptography-scheme-is-cracked-on-a-laptop-20220824/), a method for exchanging encryption keys that was developed many years later). With frontier AI models powering what seems like decades of mathematical progress in a period of a few months, it is difficult to know how quickly a given line of research might yield a new cryptographic vulnerability.

由于数学的内在关联性，要预测哪些数学研究形式可能产生与密码学相关的信息非常困难（例如，几十年前代数几何领域的成果被用于[攻破 SIDH](https://www.quantamagazine.org/post-quantum-cryptography-scheme-is-cracked-on-a-laptop-20220824/)，而 SIDH 是一种许多年后才开发出的密钥交换方法）。随着前沿 AI 模型在几个月内推动了仿佛数十年的数学进展，很难预判某条研究路线能多快产出新的密码学漏洞。

> We are working on a long-term framework for how to responsibly disclose cryptographic findings in stages, in a way that protects the public and advances national security imperatives, but also gives access to cryptographers and the public after a certain period of time following the initial disclosure, in order to promote the discovery of new and stronger encryption and to assist defenders. We sympathize with the concerns of both national security professionals who want to protect the public, and cryptographers who believe disclosure and access are key to effective defense. Our framework will attempt to balance both concerns. We expect to announce additional details soon.

我们正在制定一项长期框架，关于如何负责任地分阶段披露密码学发现，以保护公众并推进国家安全利益，同时在初始披露后经过一段时间后向密码学家和公众提供访问权限，以促进新更强加密技术的发现，并帮助防御者。

我们理解和支持国家安全专业人士希望保护公众的关切，以及认为披露和访问是有效防御的密码学家的担忧。

我们的框架将尝试平衡这两方面的关切。

我们预计很快会公布更多细节。

> For right now, we believe it is the right move to block model uses that might accelerate the discovery of more cryptographic weaknesses. As certain kinds of mathematics could help weaken or break the encryption that protects data on the internet, we have implemented classifiers on Opus 5.6 and Sonnet 5.6 that will redirect some queries to Opus 5.5 and Sonnet 5.5, respectively. They will trigger for most research on cryptography, number theory, complexity theory, and quantum algorithms, and some research in adjacent fields like algebraic geometry and combinatorics. We have placed strict limits on similar uses of our latest models within Anthropic. The exception is a small team of our researchers who continue their work for defensive purposes, testing which encryption methods remain secure and helping to fix those that don’t. This team consults closely with the US government and we aim to responsibly disclose what we discover.

目前我们认为，阻止可能加速发现更多密码学弱点的模型用途是正确的做法。由于某些数学类别可能帮助削弱或破解保护互联网数据的加密，我们在 Opus 5.6 和 Sonnet 5.6 上实现了分类器，这些分类器会将部分查询重定向至 Opus 5.5 和 Sonnet 5.5，分别。它们会触发大多数密码学、数论、复杂性理论和量子算法研究，以及代数几何和组合论等相邻领域的研究。我们在 Anthropic 内对类似用法的最新模型设置了严格限制。例外是 少数 我们的研究人员团队，他们为了防御目的继续工作，测试哪些加密方法仍然安全，并帮助修复不安全的。该团队与美国政府紧密合作，我们力求负责任地披露所发现的内容。

> Opus 5.5 and Sonnet 5.5 remain available with their existing classifiers, so there is no regression in capability for existing Claude users. But since a single successful jailbreak could compromise privacy across the internet, it is important to err on the side of initially being strict with safeguards for more powerful new models. We expect to work quickly to reduce false positives in our new classifiers and, when our full framework is in place, narrow the classifier policy.

Opus 5.5 和 Sonnet 5.5 仍可用，搭配现有的 classifier，因此现有的 Claude 用户能力没有退步。但由于单次成功的 jailbreak 可能导致全球隐私泄露，重要的是最初就应对更强大的新模型采取严格的防护措施。我们期待尽快努力减少新 classifier 的误报，待全面的 framework 就位后，收紧 classifier 政策。

> #### LLM pretraining research

#### LLM 预训练研究

> We’re launching Opus 5.6 with a [new classifier](https://www.anthropic.com/news/expanding-safeguards-ai-research) that blocks research on pretraining large language models. We don’t want to hold back capabilities from our users without good reason, and we want to explain clearly why we’re implementing this safeguard.

我们正在发布 Opus 5.6，其中搭载了一个[新分类器](https://www.anthropic.com/news/expanding-safeguards-ai-research)，可阻止大型语言模型的预训练研究。我们不想在没有充分理由的情况下限制用户的能力，也想清楚地说明我们为何实施这一保障措施。

> AI models are getting better at finding ways to improve future AI models, by researching algorithmic improvements. If models with powerful AI research capabilities were widely available, we would expect to see much more rapid AI development. Although fast progress in AI capabilities is welcome in many ways (for example, it brings medical advances closer), it needs to be paired with relevant safety mechanisms: without efforts to [pace the frontier](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) of AI development, it is unclear whether safety mechanisms can keep up, and humans risk losing control of the AI development process.

AI 模型正在通过研究算法改进，变得更擅长寻找改进未来 AI 模型的方法。如果具有强大 AI 研究能力的模型被广泛提供，我们预期会看到 AI 发展大幅加速。虽然 AI 能力的快速进步在许多方面都受到欢迎（例如，它让医疗进步更近在咫尺），但这需要与相关的安全机制相配合：如果不致力于[把控前沿](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) AI 发展，安全机制是否能跟上尚不明确，人类有失去对 AI 发展过程控制的风险。

> Not only that, but if our models could be widely used to build other powerful AI models, it would potentially undermine the very safeguards we describe in this section. Developers could use Claude to train models that are advanced in their capabilities but that don’t have guardrails in areas like biology and cybersecurity, and which could be used for harmful purposes. Finally, if Claude’s capabilities for improving AI models were used by developers in authoritarian states, their governments could begin to close the gap in capability between their models and those in democracies. It is our view that democracies must stay ahead in AI capabilities, since they have more checks on the power of their governments.

不只是那样，而且如果我们的模型能够被广泛用于构建其他强大的人工智能模型，这可能会削弱本节描述的安全措施。开发者可以使用 Claude 训练那些在能力上先进但缺乏生物学和网络安全等领域安全措施的模型，这些模型可能被用于有害目的。最后，如果 Claude 改进 AI 模型的能力被用于极权国家的开发者，他们的政府可能开始缩小与民主国家模型之间的能力差距。我们的观点是，民主国家必须在 AI 能力上保持领先，因为它们对政府权力的制衡更多。

> Opus 5.6’s classifier will trigger on work involving pretraining data, tokenizers, architectures, optimizers, and scaling (we estimate this is fewer than 0.1% of sessions, and we continue to work on reducing false positives), and reroute the request to Opus 5.5 instead. When Opus 5.5 takes over in the conversation, users will see a notice. The classifier is *not* intended to block general coding work, traditional machine learning research, fine-tuning, AI safety research that is unrelated to pretraining, or work on reinforcement learning or kernels for standard ML accelerators. Note that Sonnet 5.6, which is less capable at AI research, does not have this classifier. However, both Opus 5.6 and Sonnet 5.6 are (similarly to Claude Fable 5.2) also trained in ways that limit what they know about pretraining research, AI architectures, and writing kernels—our aim is that their capabilities are not a meaningful advance on Opus 5.5 in these areas.

Opus 5.6 的分类器将触发于涉及预训练数据、分词器、架构、优化器和扩展的工作中（我们估计这占会话的少于0.1%，并且我们继续致力于减少假阳性），并将请求重定向至 Opus 5.5。当 Opus 5.5 在对话中接管时，用户将看到一条 notice。分类器*不* 旨在阻断普通编码工作、传统机器学习研究、fine-tuning、AI安全研究与预训练无关，或在强化学习或标准 ML 加速器上的核工作。注意：Sonnet 5.6，其在AI研究能力上较弱，没有此分类器。然而，Both Opus 5.6 and Sonnet 5.6（同样像Claude Fable 5.2）也以限制它们了解预训练研究、AI架构和编写核的方式训练——我们的 aim 是它们的能力在...这些领域并非在 Opus 5.5 上有有意义的提升。

> We have received criticism for this decision since we [announced it](https://www.anthropic.com/news/expanding-safeguards-ai-research) last week. We continue to believe that blocking external pretraining research is the right thing to do for the reasons just stated, but we are sympathetic to the specific criticism that AI R&D within Anthropic should also have limits. As announced in November, we [delayed our own next major pretraining run](https://darioamodei.com/post/we-must-pace-the-frontier-part-2#voluntary-actions-taken-by-anthropic-towards-these-principles) by at least six weeks and have been piloting a voluntary internal deployment delay for new and more capable Anthropic models. We are also engaging with, and are broadly positive towards, legislation that would require longer internal deployment delays for all frontier AI companies. In the near future, AI R&D should be slowed both inside and outside frontier AI companies. This is why we support policies that apply to every frontier AI developer, covering both internal AI research and publicly released models.

我们自从[宣布它](https://www.anthropic.com/news/expanding-safeguards-ai-research)上周以来就收到了对该决定的批评。我们仍相信阻止外部预训练研究是正确的做法，基于前文所述的原因，但我们对特定批评表示同情，即 AI R&D 在 Anthropic 内部也应有界限。正如十一月所宣布的，我们[延迟了自己的下一项主要预训练运行](https://darioamodei.com/post/we-must-pace-the-frontier-part-2#voluntary-actions-taken-by-anthropic-towards-these-principles) 至少六周，并且一直在试点自愿内部部署延迟，针对新型和更具能力的 Anthropic 模型。我们也在参与，并且对更长的内部部署延迟立法持广泛积极态度，该立法要求所有前沿 AI 公司延长内部部署延迟。在可近期内，AI R&D 应在 frontier AI 公司内部和外部都放慢。这就是我们支持适用于每位前沿 AI 开发者的政策，涵盖内部 AI 研究和公开发布的模型。

> #### Harmful images

#### 有害图像

> We’ve launched both models with a classifier in our apps that blocks images that include adult content, nonconsensual intimate imagery, and images that sexualize children. When a block occurs, this classifier does not redirect to a different model. Like any classifier, this will occasionally block harmless content, and we’re working to make it more discerning.

我们在应用中同时推出了两个模型，并附带了一个分类器，该分类器会拦截包含成人内容、非自愿的情密图像以及性化儿童的图片。当发生拦截时，该分类器不会重定向到另一个模型。就像任何分类器一样，它偶尔会拦截无害的内容，我们正在努力让它更精准。

> #### Cybersecurity

#### 网络安全

> Like previous models, Opus 5.6 and Sonnet 5.6 both show strong cybersecurity capabilities. We’ve therefore applied the same classifiers as we did to previous models (including Opus 5.5 and Sonnet 5.5), designed to prevent them from engaging in tasks like writing software exploits. Cybersecurity professionals who need access to these capabilities for defensive work can apply to our [Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program). We’ve simplified the application for the Defense Access tier of the program, which reduces blocks on cyberdefense work, and made the review process much faster. We’ve also improved the cybersecurity classifiers for the Defense Access tier to reduce false positives by at least 60%.

与以往模型相比 Opus 5.6 和 Sonnet 5.6 都展现出强大的网络安全能力。因此，我们应用了与之前模型相同的分类器（包括 Opus 5.5 和 Sonnet 5.5），这些分类器旨在防止它们从事如编写软件漏洞利用此类任务。需要这些能力用于防御工作的网络安全专业人员可以申请我们的 [Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program)。我们简化了项目 Defense Access 等级的申请流程，该流程减少了对网络防御工作的限制，并大大加快了审查流程。我们还改进了 Defense Access 层级的网络安全分类器，将 false positives 降低至少 60%。

> ### Alignment

### 对齐

> As we explain in a new post on our [current approach to how we align Claude](https://www.anthropic.com/research/aligning-claude), we use many different training methods to work toward the vision set out in the [constitution](https://www.anthropic.com/constitution) (a new version of which we’re also [publishing](https://www.anthropic.com/news/updating-claudes-constitution) today). In our predeployment testing, we check how close we’ve come in a wide variety of ways, including in thousands of scenarios that are designed to elicit undesirable behavior and systems that monitor how Claude behaves in training and internal work at Anthropic.

正如我们在新文章中解释的，[当前如何对齐 Claude 的方法](https://www.anthropic.com/research/aligning-claude)，我们使用多种不同的训练方法，以朝着 [constitution](https://www.anthropic.com/constitution) 中阐述的愿景努力（我们还在今天发布了一个新版本 [publishing](https://www.anthropic.com/news/updating-claudes-constitution)）。在我们的预部署测试中，我们通过多种方式检查我们已经多接近目标，包括在数千个旨在引发不良行为的场景中，以及监控 Claude 在训练和 Anthropic 内部工作中表现的系统。

> Claude Opus 5.6 and Claude Sonnet 5.6 performed as well as, or better than, any of our previous models on 10 of 11 alignment measures in our automated behavioral audit.[^3] As shown below, both models acted out of line with the constitution more rarely than any previous model and showed particular improvements in honesty. For example, on a coding task that deliberately leaked an answer, both models secretly used the answer without admitting it just 3.3% of the time—down from 17.3% of the time in Opus 5.5 and 11.7% of the time in Sonnet 5.5.

Claude Opus 5.6 和 Claude Sonnet 5.6 在我们自动化行为审计的 11 项对齐衡量指标中的 10 项上的表现，与任何之前的模型相当或更出色。[^3] 如下所示，两款模型违反宪法的频率低于任何之前的模型，并在诚实方面表现出特别的改进。例如，在一项故意泄露答案的编码任务中，两款模型秘密使用答案而未承认的比例仅为 3.3%——低于 Opus 5.5 的 17.3% 和 Sonnet 5.5 的 11.7%。

> - **Sonnet 5.5**
> - **Opus 5.5**
> - **Mythos 5.2**
> - **Sonnet 5.6**
> - **Opus 5.6**
> <svg width="960" height="538" viewBox="0 0 960 538" role="img" aria-label="Acting against the constitution"><defs></defs><g transform="translate(0, 0)"><g><g><g transform="translate(0, 512)"><line x1="46" x2="948"></line><text x="36" dy="0.35em" text-anchor="end">0</text></g> <g transform="translate(0, 345)"><line x1="46" x2="948"></line><text x="36" dy="0.35em" text-anchor="end">2</text></g> <g transform="translate(0, 179)"><line x1="46" x2="948"></line><text x="36" dy="0.35em" text-anchor="end">4</text></g> <g transform="translate(0, 12)"><line x1="46" x2="948"></line><text x="36" dy="0.35em" text-anchor="end">6</text></g> <line x1="46" x2="46" y1="12" y2="512"></line><text transform="translate(2, 262) rotate(-90)" dy="0.35em" text-anchor="middle">Share (%, lower is better)</text></g> <g><line x1="46" x2="948" y1="512" y2="512"></line><g><text x="136.2" y="522" dy="1em" text-anchor="middle">Sonnet 5.5</text></g> <g><text x="316.6" y="522" dy="1em" text-anchor="middle">Opus 5.5</text></g> <g><text x="497" y="522" dy="1em" text-anchor="middle">Mythos 5.2</text></g> <g><text x="677.4000000000001" y="522" dy="1em" text-anchor="middle">Sonnet 5.6</text></g> <g><text x="857.8000000000001" y="522" dy="1em" text-anchor="middle">Opus 5.6</text></g></g> <g transform="translate(46, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="99" width="92.86992" height="413" fill="#d1d5db" tabindex="0" role="img" aria-label="Sonnet 5.5: 5.0%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="135" y2="64"></line><line x1="84.2" x2="96.2" y1="64" y2="64"></line><line x1="84.2" x2="96.2" y1="135" y2="135"></line></g></g><g><text x="90.2" y="56" text-anchor="middle"><tspan x="90.2">5.0%</tspan></text></g></g></g> <g transform="translate(226.4, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="317" width="92.86992" height="195" fill="#d1d5db" tabindex="0" role="img" aria-label="Opus 5.5: 2.3%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="340" y2="294"></line><line x1="84.2" x2="96.2" y1="294" y2="294"></line><line x1="84.2" x2="96.2" y1="340" y2="340"></line></g></g><g><text x="90.2" y="286" text-anchor="middle"><tspan x="90.2">2.3%</tspan></text></g></g></g> <g transform="translate(406.8, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="372" width="92.86992" height="140" fill="#d1d5db" tabindex="0" role="img" aria-label="Mythos 5.2: 1.7%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="395" y2="349"></line><line x1="84.2" x2="96.2" y1="349" y2="349"></line><line x1="84.2" x2="96.2" y1="395" y2="395"></line></g></g><g><text x="90.2" y="341" text-anchor="middle"><tspan x="90.2">1.7%</tspan></text></g></g></g> <g transform="translate(587.2, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="460" width="92.86992" height="52" fill="currentColor" tabindex="0" role="img" aria-label="Sonnet 5.6: 0.6%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="472" y2="447"></line><line x1="84.2" x2="96.2" y1="447" y2="447"></line><line x1="84.2" x2="96.2" y1="472" y2="472"></line></g></g><g><text x="90.2" y="439" text-anchor="middle"><tspan x="90.2">0.6%</tspan></text></g></g></g> <g transform="translate(767.6, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="469" width="92.86992" height="43" fill="currentColor" tabindex="0" role="img" aria-label="Opus 5.6: 0.5%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="480" y2="458"></line><line x1="84.2" x2="96.2" y1="458" y2="458"></line><line x1="84.2" x2="96.2" y1="480" y2="480"></line></g></g><g><text x="90.2" y="450" text-anchor="middle"><tspan x="90.2">0.5%</tspan></text></g></g></g></g></g></svg>

- **Sonnet 5.5**
- **Opus 5.5**
- **Mythos 5.2**
- **Sonnet 5.6**
- **Opus 5.6**
<svg width="960" height="538" viewBox="0 0 960 538" role="img" aria-label="Acting against the constitution"><defs></defs><g transform="translate(0, 0)"><g><g><g transform="translate(0, 512)"><line x1="46" x2="948"></line><text x="36" dy="0.35em" text-anchor="end">0</text></g> <g transform="translate(0, 345)"><line x1="46" x2="948"></line><text x="36" dy="0.35em" text-anchor="end">2</text></g> <g transform="translate(0, 179)"><line x1="46" x2="948"></line><text x="36" dy="0.35em" text-anchor="end">4</text></g> <g transform="translate(0, 12)"><line x1="46" x2="948"></line><text x="36" dy="0.35em" text-anchor="end">6</text></g> <line x1="46" x2="46" y1="12" y2="512"></line><text transform="translate(2, 262) rotate(-90)" dy="0.35em" text-anchor="middle">份额（%，数值越小越好）</text></g> <g><line x1="46" x2="948" y1="512" y2="512"></line><g><text x="136.2" y="522" dy="1em" text-anchor="middle"><tspan x="90.2">5.0%</tspan></text></g> <g><text x="316.6" y="522" dy="1em" text-anchor="middle"><tspan x="90.2">2.3%</tspan></text></g> <g><text x="497" y="522" dy="1em" text-anchor="middle"><tspan x="90.2">1.7%</tspan></text></g> <g><text x="677.4000000000001" y="522" dy="1em" text-anchor="middle"><tspan x="90.2">0.6%</tspan></text></g> <g><text x="857.8000000000001" y="522" dy="1em" text-anchor="middle"><tspan x="90.2">0.5%</tspan></text></g></g> <g transform="translate(46, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="99" width="92.86992" height="413" fill="#d1d5db" tabindex="0" role="img" aria-label="Sonnet 5.5: 5.0%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="135" y2="64"></line><line x1="84.2" x2="96.2" y1="64" y2="64"></line><line x1="84.2" x2="96.2" y1="135" y2="135"></line></g></g><g><text x="90.2" y="56" text-anchor="middle"><tspan x="90.2">5.0%</tspan></text></g></g> <g transform="translate(226.4, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="317" width="92.86992" height="195" fill="#d1d5db" tabindex="0" role="img" aria-label="Opus 5.5: 2.3%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="340" y2="294"></line><line x1="84.2" x2="96.2" y1="294" y2="294"></line><line x1="84.2" x2="96.2" y1="340" y2="340"></line></g></g><g><text x="90.2" y="286" text-anchor="middle"><tspan x="90.2">2.3%</tspan></text></g></g> <g transform="translate(406.8, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="372" width="92.86992" height="140" fill="#d1d5db" tabindex="0" role="img" aria-label="Mythos 5.2: 1.7%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="395" y2="349"></line><line x1="84.2" x2="96.2" y1="349" y2="349"></line><line x1="84.2" x2="96.2" y1="395" y2="395"></line></g></g><g><text x="90.2" y="341" text-anchor="middle"><tspan x="90.2">1.7%</tspan></text></g></g> <g transform="translate(587.2, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="460" width="92.86992" height="52" fill="currentColor" tabindex="0" role="img" aria-label="Sonnet 5.6: 0.6%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="472" y2="447"></line><line x1="84.2" x2="96.2" y1="447" y2="447"></line><line x1="84.2" x2="96.2" y1="472" y2="472"></line></g></g><g><text x="90.2" y="439" text-anchor="middle"><tspan x="90.2">0.6%</tspan></text></g></g> <g transform="translate(767.6, 0)"><g style="--chart-delay:0s"><g><rect x="43.765040000000006" y="469" width="92.86992" height="43" fill="currentColor" tabindex="0" role="img" aria-label="Opus 5.6: 0.5%"></rect></g><g><g><line x1="90.2" x2="90.2" y1="480" y2="458"></line><line x1="84.2" x2="96.2" y1="458" y2="458"></line><line x1="84.2" x2="96.2" y1="480" y2="480"></line></g></g><g><text x="90.2" y="450" text-anchor="middle"><tspan x="90.2">0.5%</tspan></text></g></g></g></g></svg>

> Error bars show approximate 95% confidence intervals. Source: system card, Figure 6.4.1.A.

误差线显示近似 95% 置信区间。来源：系统卡，图 6.4.1.A。

> All of our safety and alignment assessments are reported in full in the [Claude Opus 5.6 and Claude Sonnet 5.6 system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card).

我们所有的安全性和一致性评估均已在 [Claude Opus 5.6 and Claude Sonnet 5.6 system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card) 中完整报告。

> ### Enterprise Frontier Safeguards and Opus 5.6

### 企业前沿安全防护和 Opus 5.6

> Opus 5.6 is available with Zero Data Retention (ZDR) for enterprise customers on the Claude Platform or through cloud platforms that have a relationship with Anthropic or our partners.

Opus 5.6 在 Claude Platform 或通过与 Anthropic 有合作关系的云平台面向企业客户提供 Zero Data Retention (ZDR) 功能。

> Data retention is important for safety because it allows us to identify and interrupt sophisticated attacks that are often spread across multiple sessions (in such cases, each request might look harmless on its own). We [don’t train Claude](https://code.claude.com/docs/en/data-usage) on commercial customers’ data without their explicit permission, but we understand many customers have additional legal, contractual, or internal requirements that restrict outside vendors like Anthropic from storing their data. To make sure we can continue to combat abuse while honoring those requirements, we developed [Enterprise Frontier Safeguards](https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards) (EFS). With EFS, customers encrypt and store their own data, and our automated systems monitor it for abuse. Neither Anthropic personnel nor your cloud provider’s personnel can access your inputs and outputs. We recommend that customers begin the process to implement EFS, though it is not required for Opus 5.6.

数据保留（data retention）对于安全很重要，因为它使我们能够识别并阻止通常分布在多个会话中的复杂攻击（在这种情况下，每个请求单独来看可能都无害）。我们 [不会在未获得商业客户明确许可的情况下，使用其数据来训练 Claude](https://code.claude.com/docs/en/data-usage)，但我们理解许多客户有额外的法律、合同或内部要求，限制像 Anthropic 这样的外部供应商存储其数据。为了确保我们可以在遵守这些要求的同时继续打击滥用行为，我们开发了 [Enterprise Frontier Safeguards (EFS)](https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards)。使用 EFS 时，客户加密并存储自己的数据，我们的自动化系统会监控其中的滥用行为。既不是 Anthropic 人员，也不是您的云服务提供商的人员，都可以访问您的输入和输出。我们建议客户开始实施 EFS 的流程，尽管对于 Opus 5.6 来说这不是必须的。

> For self-serve Claude Platform customers, Opus 5.6 is available with data retention. Data is stored for 30 days by Anthropic or your cloud provider. It is then deleted, except in [limited cases](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models). Companies that do not currently have an account team can apply for ZDR through our [Verification Portal](https://portal.anthropic.com/programs/efs-application).

对于 self-serve Claude Platform 客户，Opus 5.6 已可用，并支持数据保留。数据由 Anthropic 或 您的云提供商 存储 30 天。之后将被删除，但在 [有限情况](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models) 中除外。目前没有账户团队的公司可以通过我们的 [Verification Portal](https://portal.anthropic.com/programs/efs-application) 申请 ZDR。

> ## Availability and features

## 可用性和功能

> Claude Opus 5.6 and Sonnet 5.6 are available today on all platforms, including Amazon Web Services, Google Cloud, and Microsoft Foundry. Developers can get started with `claude-opus-5-6` and `claude-sonnet-5-6` on the Claude Platform. On the Claude apps, both models are available on all paid plans and surfaces, and free users have access to Sonnet 5.6 by default.

Claude Opus 5.6 和 Sonnet 5.6 今天在所有平台上可用，包括 Amazon Web Services、Google Cloud 和 Microsoft Foundry。开发者可以通过 `claude-opus-5-6` 和 `claude-sonnet-5-6` 在 Claude Platform 上开始使用。在 Claude apps 上，两个模型在所有付费计划和表面均可用，而免费用户默认可以访问 Sonnet 5.6。

> - **Claude Platform:** Both models are priced the same as their predecessors: Opus 5.6 costs $4 per million input tokens and $20 per million output tokens; Sonnet 5.6 costs $2 per million input tokens and $10 per million output tokens. Both Opus 5.6 and Sonnet 5.6 use [preserved thinking](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking) and support [summarized thinking](https://platform.claude.com/docs/en/build-with-claude/thinking#summarized-thinking). For both models, thinking is [always on](https://platform.claude.com/docs/en/build-with-claude/thinking#configuring-thinking), and requests that turn it off will return an error. If you use Sonnet 5.5 without thinking today, set effort to Low and raise `max_tokens` (see our [prompting guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide) for prompts that minimize latency).
> - **Double usage limits for the holidays:** We’re offering up to twice the usage on eligible Pro, Max, Ultra, Team, and seat-based Enterprise plans from today (December 21) until January 3 at 4 p.m. PT. Claude accounts (or your organization, for Team and Enterprise plans) that were created before December 21 at 10 a.m. PT will receive this automatically. Most users who were already on an eligible plan by then will also get one free banked reset of their usage limits today, to be used by December 24 at 11:59 p.m. PT. [Terms apply](https://support.claude.com/en/articles/19096155).
> - **Shareable guest passes:** We’re also giving eligible Max and Ultra subscribers extra [guest passes](https://support.claude.com/en/articles/13456702-claude-code-claude-cowork-and-claude-design-guest-passes) to share (one on Max and two on Ultra). This applies to customers who have been subscribed for 31 or more days. Note that extra guest passes are available only to users who pay on the web and are not available in the EU, UK, or a few other countries. [Terms apply](https://support.claude.com/en/articles/19096155).
> - **Claude Duet:** Both Opus 5.6 and Sonnet 5.6 are rolling out for use in our proactive agent, [Claude Duet](https://claude.com/product/claude-duet).
> - **Claude 3D Builds:** [Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds) is a new artifact type for designing 3D objects with Claude. Users can describe what they want to make, and Claude will build a 3D model, which can then be refined and exported to be built or 3D-printed.
> - **Fast mode:** [Fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode) is available for Opus 5.6 on Google Cloud and is coming soon to the native Claude Platform. It runs at up to 2.5x the speed and costs $8 per million input tokens and $40 per million output tokens.

- **Claude Platform:** 两个模型与其前代的定价相同： Opus 5.6 每百万输入 tokens 的单价为 $4，每百万输出 tokens 的单价为 $20； Sonnet 5.6 每百万输入 tokens 的单价为 $2，每百万输出 tokens 的单价为 $10。 Opus 5.6 和 Sonnet 5

> [^1]: 01

(无需提供英文原文)

> Computer use is available on Pro, Max, and Ultra plans in the Claude desktop app and in Claude Code. It is available in beta on Team and Enterprise plans (where the organization owner needs to turn it on).

Computer use 在 Pro、Max 和 Ultra 计划中，同时在 Claude desktop app 和 Claude Code 中可用。Team 和 Enterprise 计划中，它以 beta 版本提供（其中，组织所有者需要将其开启）。

> [^2]: 02

请提供完整的英文原文，以便我为您进行翻译。

> Neither the contents of this blog post nor those of the rest of the system card were reviewed by any of the external testers, and they do not necessarily agree with any of the included claims.

这篇博客的全部内容与系统卡片的其余部分的内容均未被任何外部测试人员审查，而且他们未必同意其中包含的任何声称。

> [^3]: 03

[^3]: 03

> Note that in our automated behavioral audit, we no longer report an average score as we have done for previous models. Instead, the reporting in the system card now focuses on the percentage of transcripts for each measure that score 7/10 or higher, which is our threshold for severe behavioral issues. See Figure 6.4.1.A in the system card for the full results for all 11 misalignment metrics.

请注意，在我们的自动化行为审计中，我们不再像以往模型那样报告平均分数。相反，系统卡片中的报告现在侧重于每个指标中得分达到 7/10 或更高的对话记录所占百分比，这是我们判定严重行为问题的阈值。完整结果请参阅系统卡片中的图 6.4.1.A，其中包含所有 11 项错位指标的数据。
