---
title: '未修改的 748B DeepSeek-v4.1-Flash 在单张 RTX 4090 上运行'
date: 2026-12-05T11:26:09+08:00
draft: false
source: "Hacker News"
originalTitle: 'Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090'
originalUrl: "https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090"
hnUrl: ""
points: 
comments: 
---

> We ran the full 748-billion-parameter DeepSeek-V4.1-Flash model on one machine with a single active 24 GB RTX 4090 and one AMD EPYC 9534 CPU socket. The official release is 510.3 GB, so host memory is a substantial part of this result. The Axel Engine used 468.1 GiB of resident host RAM while serving the original FP8 + MXFP4 weights at their release precision.

我们在单台机器上运行了完整的 7480 亿参数 DeepSeek-V4.1-Flash 模型，该机器配备单张活跃的 24 GB RTX 4090 和一个 AMD EPYC 9534 CPU 插槽。官方发布版本为 510.3 GB，因此主机内存是这一结果的重要部分。Axel Engine 在以其发布精度提供原始 FP8 + MXFP4 权重服务时，使用了 468.1 GiB 的常驻主机 RAM。

> For the recorded run, we asked DeepSeek to draw an animated SVG of a pelican riding a bicycle with an RTX 4090 strapped to its back. It generated 6,862 output tokens in 91.61 seconds, averaging 78.76 tokens per second during decode and 74.91 tokens per second end to end, including the 4.50-second wait for the first token.

在记录的运行中，我们要求 DeepSeek 绘制一个动画 SVG，内容是一只背部绑着 RTX 4090 的骑自行车鹈鹕。它在 91.61 秒内生成了 6,862 个输出 tokens，解码期间平均每秒生成 78.76 个 tokens，端到端平均每秒生成 74.91 个 tokens，其中包括等待第一个 token 的 4.50 秒。

> The recording shows the live generation at its original speed. The final eight seconds show the exact SVG from that response, rendered after the run.

录制显示实时生成在原始速度下进行。最后八秒显示出该回复的精确 SVG，已在运行后渲染。

> ## Hardware and run numbers

## 硬件和运行编号

> Model

模型

> `deepseek-ai/DeepSeek-V4.1-Flash-1017`, 748B parameters. All 52 files in the pinned release manifest passed SHA-256 verification. We used the official FP8 + MXFP4 weights without re-quantization.

`deepseek-ai/DeepSeek-V4.1-Flash-1017`，748B 参数。固定发布清单中的全部 52 个文件均通过了 SHA-256 验证。我们使用了官方 FP8 + MXFP4 权重，未进行重新量化。

> Mode

模式

> One chat request, thinking off. The model stopped naturally after generating the closing `</svg>` tag.

一次 chat 请求，thinking 关闭。模型在生成闭合的 `</svg>` 标签后自然停止。

> GPU

图形处理器 (GPU)

> One active NVIDIA GeForce RTX 4090. The filmed dashboard shows 22.7 of 24.0 GiB of VRAM in use. The other three installed GPUs show 1 MiB each and zero utilization.

一块处于活动状态的 NVIDIA GeForce RTX 4090。录制的仪表盘显示 24.0 GiB VRAM 中有 22.7 GiB 正在使用。其他三块已安装的 GPU 各显示 1 MiB 且利用率为零。

> Host

主机

> One AMD EPYC 9534 socket. The engine process showed 468.1 GiB of resident host memory and 0 B of swap.

一个 AMD EPYC 9534 socket。引擎进程显示了 468.1 GiB 的驻留主机内存和 0 B 的 swap。

> Output

输出

> 6,862 committed tokens in 91.61 seconds. This counts the tokens delivered to the client.

6,862 已提交 tokens 在 91.61 秒内完成。此计数指传送到客户端的 tokens。

> Time to first token

首 Token 时间

> 4.50 seconds.

4.50 秒。

> Throughput

吞吐量

> 78.76 tokens per second during decode and 74.91 tokens per second end to end.

在 decode 阶段为 78.76 tokens per second，端到端为 74.91 tokens per second。

> ### How we measured throughput

### 我们如何测量吞吐量

我们使用包含 10,000 条查询的基准数据集对系统进行评估，测量每秒处理的 tokens 数量，批量大小为 32 。

> The client received one token in the first delivery. The remaining 6,861 arrived over 87.1076 seconds, giving the 78.76 tok/s decode rate. The end-to-end calculation includes all 6,862 tokens and the full 91.6069 seconds from request to completion. Both figures are averages over the filmed request.

客户在首次交付中收到了一个 token。其余 6,861 在 87.1076 秒内到达，得到 78.76 tok/s 的解码速率。端到端计算包含所有 6,862 token 和完整的 91.6069 秒从请求到完成。两个数值均为录制请求的平均值。

> Workload matters. In a separate benchmark on the same machine, 18 shorter prose and coding requests, each with a 256-token output limit, averaged 42.81 committed decode tok/s in aggregate. We include both results in the receipt so readers can distinguish the speed of this particular SVG generation from performance across the broader prompt set.

工作负载很重要。在同一台机器上的另一项基准测试中，18 个较短的散文和编码请求，每个输出限制为 256 token，总计平均达到 42.81 个提交解码 tok/s。我们在收据中同时包含了这两组结果，以便读者能够将该特定 SVG 生成的速度与更广泛提示词集上的性能区分开来。

> ## Exact prompt

## 精确提示

> prompt.txt

请提供 prompt.txt 文件的具体内容，以便我为您翻译。

```
Generate an SVG of a pelican riding a bicycle. Show a white pelican in profile on a classic diamond-frame bike, tucked low over the handlebars. Its long orange bill points straight ahead, throat pouch visible, feathers swept back in the wind.
An absurdly large RTX 4090 is strapped to its back. Face the three spinning fans and the “RTX 4090” label toward us. Green light catches its feathers.
Keep both wheels in frame and the background simple. Its webbed feet drive opposite pedals through a fast, seamless sprint as the spokes spin and road markings fly past.
Make this 100x better than any lame pelican demo put out by the frontier models.
Return raw animated SVG. Start with <svg and end at </svg>. No scripts, Markdown, or commentary.
```

> The eight-second pelican animation, rendered from the SVG in that response.

那个回答中 SVG 渲染出的八秒鹈鹕动画。

> ## Retrieving three exact values from a 128K-token log

从128K-token log中检索三个精确值

> The pelican run measured how quickly the engine could generate a long answer. For a second test on the same RTX 4090 and EPYC socket, we gave DeepSeek a synthetic engineering log containing 127,993 tokens and asked it to return three specific values as JSON. The primary calibration checksum appeared near the beginning, the thermal interlock token near the middle, and the verification sign-off key near the end.

pelican run 测试衡量了引擎生成长答案的速度。在相同的 RTX 4090 和 EPYC 平台上进行的第二次测试中，我们向 DeepSeek 提供了一份包含 127,993 个 token 的合成工程日志，并要求它以 JSON 形式返回三个特定值。主校准校验和位于开头附近，热互锁 token 位于中间附近，而验证签收密钥则位于末尾附近。

> With thinking enabled, DeepSeek returned all three values exactly, each under the correct JSON key. The first token arrived after 196.90 seconds. The run produced 183 output tokens across reasoning and the final JSON, averaging 59.69 tokens per second over the remaining 3.05 seconds of decode. The complete request took 199.95 seconds.

在启用 thinking 的情况下，DeepSeek 准确返回了全部三个值，且每个值都位于正确的 JSON 键下。首个 token 在 196.90 秒后到达。本次运行在推理过程和最终 JSON 中总共产生 183 个输出 token，在剩余 3.05 秒的解码时间内平均为 59.69 token/秒。完整请求耗时 199.95 秒。

> The recording runs at original speed with two cuts where the terminal stopped showing the run: 16 seconds before the prompt appeared, while it froze building and sending the 128K-token request, and 22 seconds in which it twice replayed its intro screen. The run continued through both, and the timer on screen counts the real wait. Jump to the answer to watch the reasoning and the JSON arrive, with all three values matched by 2:56.

录制以原始速度运行，包含两次切割，期间终端停止显示运行： 16 秒在 prompt 出现前，而它在构建和发送 128K-token 请求时冻结，另外 22 秒它两次重播了启动画面。运行通过两次切割继续进行，屏幕上的计时器计算实际等待时间。跳转到答案观看推理过程和 JSON 到达，所有三个值均由 2:56 匹配。

> ## Pelican run proof packet

## Pelican 运行证明包

> The packet contains four files. You can open the SVG directly in a browser and use the receipt to reproduce both throughput calculations.

该包裹包含四个文件。  
您可以在浏览器中直接打开 SVG 文件，并使用收据复现两个吞吐量计算。

> [Download the pelican run proof packet](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090/axel-engine-pelican-proof.zip) ZIP · 5 KB

[下载 pelican run proof packet](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090/axel-engine-pelican-proof.zip) ZIP · 5 KB

> | File | Contents |
> | --- | --- |
> | `prompt.txt` | The exact prompt sent to the model |
> | `pelican.svg` | The complete model response, saved byte for byte |
> | `receipt.json` | The checkpoint revision and verification result, hardware, token counts, elapsed times, and separate short-prompt benchmark |
> | `SHA256SUMS.txt` | SHA-256 checksums for the prompt, SVG, and receipt |

| File | Contents |
| --- | --- |
| `prompt.txt` | 发送到模型的精确提示 |
| `pelican.svg` | 完整的模型响应， SVG，逐字节保存 |
| `receipt.json` | 检查点修订和验证结果、 elapsed times、 以及单独的短提示基准 |
| `SHA256SUMS.txt` | prompt、 SVG 和 receipt 的 SHA-256 校验和 |

> ## Why we built this

## 为什么我们要构建这个

> An idea you set aside six months ago can become worth pursuing because of a conversation you had this morning. You might never think to put the two in the same prompt. We started Mynd because we wanted an intelligence that could make that connection, understand why the idea mattered to you in the first place, and help you act on it.

六个月前被你搁置的一个想法，可能因为今天早上的一次对话而变得值得继续推进。你可能永远不会想到把两者放进同一个 prompt 中。我们创立 Mynd，是因为我们想要一种智能，能够建立这种联系，理解这个想法最初为何对你重要，并帮助你付诸行动。

> That’s the ambition behind Axel. Mynd is our living model of a person’s world. It brings what it learns about someone’s circumstances, judgment, and ambitions into the decisions Axel makes with them. When Axel takes on work, what actually happens should deepen that understanding. The same idea matters for organizations, where the person who made a commitment, the person who knows why, and the person who knows what changed are often three different people.

Axel 的野心就是这种设想。Mynd 是我们一个人世界的活模型。它将学习到的关于某人境况、判断和野心的知识，带入 Axel 与他们的决策中。当 Axel 接手工作时，实际发生的事情应该加深这种理解。同样的理念对组织而言，其中做出承诺的人、知道为什么的人以及知道发生了什么变化的人，往往是三个人。

> We want that whole system to run privately on hardware the person or organization controls. An agent that works this way has an unusual workload. It needs to answer you while earlier work is still underway. It may need one consequential detail from a much longer history. And what it learns from the outcome of today’s work needs to be available when a related decision comes up months later.

我们希望整个系统在个人或组织可控的硬件上私有运行。以这种方式工作的 Agent 具有不寻常的工作负载。它需要在早前的工作仍在进行时回答你。它可能需要来自一个远比当前更长的历史中的一项关键细节，而且它从今天的工作结果中学到的内容，必须在相关决策在数月后出现时保持可用。

> Those requirements are why we’re building our own agent harness and runtime alongside Mynd, fine-tuning our own models for that work, and adapting models to use a new form of sparse attention we’re developing. They’re also why we’re building the Axel Engine and designing a compute architecture of our own. A model’s attention pattern changes which parts of its context the machine needs to read. Where that data lives, and how far it has to move, changes how quickly Axel can respond. We’re designing the models, software, and hardware together because those decisions depend on one another.

正是这些需求促使我们在 Mynd 的基础上构建自己的 agent harness 和 runtime，为这项工作 fine-tuning 我们自己的模型，并调整模型以使用我们正在研发的一种全新的 sparse attention 形式。这些需求也促使我们构建 Axel Engine，并设计我们自己的 compute architecture。模型的 attention pattern 决定了机器需要读取其 context 中的哪些部分。而这些数据存放在何处，以及需要移动多远的距离，都会影响 Axel 的响应速度。我们将模型、软件和硬件放在一起协同设计，因为这些决策彼此依赖、相互影响。

> This run gives us a baseline. One 24 GB GPU and one server CPU could serve the full checkpoint interactively, and doing it took 468.1 GiB of host RAM. Our next question is what it would cost to own a machine that can do the same job. We plan to test the same checkpoint on lower-cost DDR4 systems and measure how much of it needs to stay in fast memory. We’ll repeat the workloads above so we can see what a lower whole-machine price means for both the wait for the first token and the speed of the answer that follows.

这次运行给我们提供了一个基准。一张 24 GB 的 GPU 和一台服务器 CPU 可以交互式地服务完整的检查点，这样做消耗了 468.1 GiB 的主机 RAM。我们下一步想知道拥有一台能执行相同工作的机器需要多少成本。我们计划在较低成本的 DDR4 系统上测试相同的检查点，并测量有多少需要保留在快速内存中。我们将重复上述工作负载，以便了解较低的整机价格对首个 token 的等待时间和后续答案速度的影响。
