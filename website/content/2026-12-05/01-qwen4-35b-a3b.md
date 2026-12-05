---
title: '通义千问4-35B-A3B'
date: 2026-12-05T10:55:05+08:00
draft: false
source: "Hacker News"
originalTitle: 'Hugging Face'
originalUrl: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
hnUrl: ""
points: 
comments: 
---

> ## / Qwen4-35B-A3B Like 4.36k 121k

## / Qwen4-35B-A3B 点赞 4.36k 121k

> ### Run this model with HF Jobs

### 使用 HF Jobs 运行此模型

> Run `Qwen/Qwen4-35B-A3B` on Hugging Face's managed compute, monitor its progress, and retrieve the results when it's done.

在 Hugging Face 的托管计算上运行 `Qwen/Qwen4-35B-A3B`，监控其进度，并在完成后获取结果。

> Paste one of these prompts into your coding agent:

将以下提示词之一粘贴到你的编码代理中：

> #### Fine-tune on my dataset

#### 在我的数据集上进行 Fine-tune

```
Use HF Jobs and TRL to fine-tune https://huggingface.co/Qwen/Qwen4-35B-A3B. Ask me which dataset to train on, then push the fine-tuned model to a new model repo. Run `hf jobs --help` first to learn the CLI.
```

> #### Run batch inference

#### 批量推理

```
Use HF Jobs to run batch inference with https://huggingface.co/Qwen/Qwen4-35B-A3B on the inputs in a mounted HF Bucket. Ask me which Bucket to use, then write the outputs back to it and keep each input ID. Run `hf jobs --help` first to learn the CLI.
```

> #### Evaluate on a benchmark

#### 在基准上进行评估

```
Use HF Jobs to evaluate https://huggingface.co/Qwen/Qwen4-35B-A3B. Ask me which benchmark to run, then save the scores and the per-example results to a new dataset repo. Run `hf jobs --help` first to learn the CLI.
```

> #### Quantize for lower memory use

#### Quantize 以降低内存使用

```
Use HF Jobs to create a 4-bit version of https://huggingface.co/Qwen/Qwen4-35B-A3B. Push it to a new model repo, then reload it from there and report its memory footprint. Run `hf jobs --help` first to learn the CLI.
```

> ## Qwen4-35B-A3B

## Qwen4-35B-A3B

> > This repository contains model weights and configuration files for the post-trained model in the Hugging Face Transformers format.
> > 
> > These artifacts are compatible with Hugging Face Transformers, vLLM, SGLang, TokenSpeed, etc.

> 此仓库包含以 Hugging Face Transformers 格式提供的后训练模型的权重和配置文件。
> 
> 这些工件与 Hugging Face Transformers、vLLM、SGLang、TokenSpeed 等兼容。

> > For users seeking managed, scalable inference without infrastructure maintenance, the official Qwen API service is provided by [Qwen Cloud](https://www.qwencloud.com/).
> > 
> > In particular, **Qwen4-35B-A3B** is served under the model name `qwen4-35b-a3b`, with more production features, e.g., official built-in tools. For more information, please refer to the [Qwen4-35B-A3B Overview](https://www.qwencloud.com/models/qwen4-35b-a3b).

> 对于希望获得托管、可扩展推理服务且无需维护基础设施的用户，官方 Qwen API 服务由 [Qwen Cloud](https://www.qwencloud.com/) 提供。
> 
> 其中，**Qwen4-35B-A3B** 以模型名称 `qwen4-35b-a3b` 提供服务，并具备更多生产级特性，例如官方内置工具。更多信息请参阅 [Qwen4-35B-A3B 概览](https://www.qwencloud.com/models/qwen4-35b-a3b)。

> Since the release of Qwen3.8-Flash-Next, the community has embraced the Qwen4 architecture with remarkable creativity. Built for efficient inference, the Qwen4 architecture has already found its way into a wide range of new use cases through community-driven work, especially in local, self-hosted deployment.

自 Qwen3.8-Flash-Next 发布以来，社区便以非凡的创造力拥抱了 Qwen4 架构。Qwen4 架构专为高效推理而构建，借助社区驱动的开发工作，已被应用于广泛的新场景，尤其是在本地、自托管部署领域。

> Meanwhile, we've been pushing hard to unlock the full potential of this next-generation architecture, culminating in [Qwen4-Max](https://qwen.ai/blog?id=qwen4-max), the flagship of the Qwen4 series: an ultra-sparse model designed for long-horizon agentic applications, with cost-effectiveness optimized across the board.

与此同时，我们一直在全力释放这一下一代架构的全部潜力，最终推出了 [Qwen4-Max](https://qwen.ai/blog?id=qwen4-max) —— Qwen4 系列的旗舰模型：一种专为长时程 Agentic 应用设计的超稀疏模型，并在全方位上优化了成本效益。

> Building on the same architecture and training techniques, the Qwen4 open model series is now on its way, making the latest advances in Qwen's frontier AI available to an ever-wider community.

在相同的架构和训练技术基础上， Qwen4 开放模型系列即将发布，使得 Qwen 的前沿 AI 的最新进展惠及 更广泛的社区。

> ## Qwen4 Highlights

## Qwen4 亮点

> Qwen4 features the following enhancement:

Qwen4 具有以下增强功能：

> - **Efficient model architecture design**: Built on a hybrid of linear attention and sparse attention, the Qwen4 architecture delivers outstanding efficiency in long-sequence scenarios — with faster inference and a drastically reduced cache footprint, enabling a native 1,000,000-token context window. Combined with n-gram embeddings, the architecture improves model quality without extra compute or accelerator memory overhead.
> - **Significantly enhanced long-horizon agentic capabilities**: Real-world productivity spans virtually every industry and profession. Throughout Qwen4's development, we went deep into the workflows of knowledge work, continually expanding the model's knowledge and capability boundaries, and achieved substantial progress in scenarios that demand sustained, long-term task delivery, with the goal of becoming a truly capable work assistant. Qwen4 also delivers stronger performance in coding for visual and creative deliverables, such as frontend development, 3D modeling, and game development with professional software & tools.
> - **Improved token efficiency**: Qwen4 substantially lowers the overall cost of task completion. Tasks require fewer interaction rounds, and within each round, thinking is markedly more concise across all effort levels, with the levels now clearly better separated. Paired with the architectural gains in inference efficiency, tasks complete faster and at lower cost.

- **高效的模型架构设计**：基于线性注意力与稀疏注意力的混合架构，Qwen4 架构在长序列场景中展现出卓越的效率——推理速度更快且缓存占用大幅降低，从而实现了原生 1,000,000-token 上下文窗口。结合 n-gram Embeddings，该架构在不增加额外计算或加速器内存开销的情况下提升了模型质量。

- **显著增强的长周期 Agent 能力**：现实世界的生产力几乎涵盖每个行业和每个职业。在 Qwen4 的开发过程中，我们深入研究了知识工作的工作流，不断扩展模型的知识与能力边界，并在需要持续、长期任务交付的场景中取得了实质性的进展，目标是成为真正具备实力的工作助手。Qwen4 在视觉与创意交付物的编码方面也能提供更强性能，例如前端开发、3D 建模和游戏开发，并使用专业软件与工具。

- **改进的 Token 效率**：Qwen4 显著降低了任务完成的整体成本。任务所需的交互轮次更少，而在每轮中，思考在所有努力级别上都明显更简洁，各级别之间已清晰区分。结合推理效率方面的架构提升，任务完成得更快且成本更低。

> ## Model Overview

## 模型概览

> - Type: Causal Language Model with Vision Encoder
> - Training Stage: Pre-training & Post-training
> - Language Model
> 	- Number of Parameters: 35B with 3B activated, plus 20B n-gram embedding and 2B MTP
> 		- Hidden Dimension: 2048
> 		- Token Embedding: 248320 (Padded)
> 		- N-gram Embedding: 10,000,000 (bigrams/trigrams at layer 2)
> 		- Number of Layers: 40
> 		- Hidden Layout: 10 × (3 × (Gated DeltaNet → MoE) → 1 × (Qwen Sparse Attention → MoE))
> 		- Gated DeltaNet:
> 		- Number of Linear Attention Heads: 32 for V and 16 for QK
> 				- Head Dimension: 128
> 		- Qwen Sparse Attention:
> 		- Number of Attention Heads: 16 for Q and 2 for KV
> 				- Head Dimension: 256
> 				- Rotary Position Embedding Dimension: 64
> 				- Indexer Structure: MQA with 4 Query Heads and 1 Shared Key Head
> 				- Indexer Head Dimension: 128
> 				- Budget: 512 blocks or 2048 tokens
> 		- Mixture Of Experts
> 		- Number of Experts: 256
> 				- Number of Activated Experts: 8 Routed + 1 Shared
> 				- Expert Intermediate Dimension: 512
> 		- Gated Residual:
> 		- Number of Branches: 4
> 				- Bottleneck Rank: 256
> 		- LM Output: 248320 (Padded)
> 		- MTP: 1 layer, trained with multi-steps
> - Context Length: 1,048,576 natively.

- 类型：带视觉编码器的因果语言模型
- 训练阶段：预训练与后训练
- 语言模型
	- 参数量：35B（激活参数 3B），外加 20B n-gram 嵌入和 2B MTP
		- 隐藏维度：2048
		- Token 嵌入：248320（已填充）
		- N-gram 嵌入：10,000,000（第 2 层的 bigrams/trigrams）
		- 层数：40
		- 隐藏层布局：10 × (3 × (Gated DeltaNet → MoE) → 1 × (Qwen Sparse Attention → MoE))
		- Gated DeltaNet：
		- 线性注意力头数：V 为 32 个，QK 为 16 个
				- 头维度：128
		- Qwen Sparse Attention：
		- 注意力头数：Q 为 16 个，KV 为 2 个
				- 头维度：256
				- 旋转位置嵌入维度：64
				- Indexer 结构：MQA，4 个 Query Head 和 1 个共享 Key Head
				- Indexer 头维度：128
				- 预算：512 个块或 2048 个 token
		- 混合专家模型
		- 专家数：256
				- 激活专家数：8 个路由专家 + 1 个共享专家
				- 专家中间维度：512
		- 门控残差：
		- 分支数：4
				- 瓶颈秩：256
		- LM 输出：248320（已填充）
		- MTP：1 层，采用多步训练
- 上下文长度：原生支持 1,048,576。

> ## Benchmark Results

## 基准测试结果

> [![Qwen4-35B-A3B Benchmark Results](https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png)](https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png)

[![Qwen4-35B-A3B 基准测试结果](https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png)](https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png)

> 1\. Terminal Bench 4.1, FrontierCode-AA 2.0, AA-Briefcase v1.1 and AutomationBench-AA: Scores are cited from [Artificial Analysis](https://artificialanalysis.ai/).  
> 2\. APEX-Agents v1.1: Scores are cited from the [Mercor leaderboard](https://www.mercor.com/apex/apex-agents-leaderboard/).  
> 3\. Work360: Our built-in benchmark for evaluating models' capabilities across industrial and professional workflows.  
> 4\. ChartoGraphy: The scores of our models were obtained with min\_pixels set to 4096×32×32.

1\. Terminal Bench 4.1、FrontierCode-AA 2.0、AA-Briefcase v1.1 与 AutomationBench-AA：分数引自 [Artificial Analysis](https://artificialanalysis.ai/)。

2\. APEX-Agents v1.1：分数引自 [Mercor leaderboard](https://www.mercor.com/apex/apex-agents-leaderboard/)。

3\. Work360：我们内置的 benchmark，用于评估模型在工业与专业工作流程中的能力。

4\. ChartoGraphy：我们模型的分数是在 min\_pixels 设置为 4096×32×32 的条件下获得的。

> ## Quickstart

## 快速开始

> For streamlined integration, we recommend using Qwen4-35B-A3B via APIs.

为了实现更简化的集成，我们推荐使用 Qwen4-35B-A3B，通过 API。

> ### Serving Qwen4-35B-A3B

### 部署 Qwen4-35B-A3B

> > Inference efficiency and throughput vary significantly across frameworks. We recommend using the latest framework versions to ensure optimal performance and compatibility. For production workloads or high-throughput scenarios, dedicated serving engines such as SGLang, vLLM, and TokenSpeed are strongly recommended.

不同框架之间，推理效率和吞吐量差异显著。我们建议使用最新的框架版本以确保最佳性能和兼容性。对于生产工作负载或高并发场景，强烈推荐使用 SGLang、vLLM 和 TokenSpeed 等专用服务引擎。

> Qwen4-35B-A3B can be deployed with popular inference frameworks for production-level serving, e.g.:

Qwen4-35B-A3B 可借助流行的推理框架进行生产级部署与服务，例如：

> - [SGLang](https://www.sglang.io/): [Qwen4-35B-A3B Cookbook](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B)
> - [vLLM](https://vllm.ai/): [Qwen4-35B-A3B Recipe](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B)
> - [TokenSpeed](https://lightseek.org/tokenspeed/): [Qwen4-35B-A3B Recipe](https://lightseek.org/tokenspeed/recipes/models#qwen4-35b-a3b)

- [SGLang](https://www.sglang.io/): [Qwen4-35B-A3B 实战教程](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B)
- [vLLM](https://vllm.ai/): [Qwen4-35B-A3B 教程](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B)
- [TokenSpeed](https://lightseek.org/tokenspeed/): [Qwen4-35B-A3B 教程](https://lightseek.org/tokenspeed/recipes/models#qwen4-35b-a3b)

> For local deployment, model repositories in compatible formats can be found in the model tree on the right. The Qwen4 architecture is supported by general-purpose inference engines such as [llama.cpp](https://huggingface.co/blog/qwen4#llama.cpp), [ollama](https://ollama.com/library/qwen4), [unsloth](https://unsloth.ai/docs/models/qwen4), [mlx-vlm](https://huggingface.co/blog/qwen4#mlx), and [LiteRT-LM](https://huggingface.co/blog/litert-community/qwen4-in-litertlm) as well as by specialized inference engines for Qwen4.

在本地部署时，兼容格式的模型仓库可以在右侧的模型树中找到。 Qwen4 架构由通用推理引擎支持，例如 [llama.cpp](https://huggingface.co/blog/qwen4#llama.cpp)，[ollama](https://ollama.com/library/qwen4)，[unsloth](https://unsloth.ai/docs/models/qwen4)，[mlx-vlm](https://huggingface.co/blog/qwen4#mlx)，以及 [LiteRT-LM](https://huggingface.co/blog/litert-community/qwen4-in-litertlm)，此外还有专门针对 Qwen4 的推理引擎。

> #### Qwen4 Tokenizer

#### Qwen4 Tokenizer

> Along with the model weights, we release a reference implementation of the Qwen4 Tokenizer/Processor. It ships with the original BPE vocabulary and provides methods for formatting messages into token sequences and parsing messages from generated token sequences. The implementation additionally depends on `tiktoken`, and `trust_remote_code=True` is required when creating the tokenizer instance. We recommend using this implementation.

与模型权重一同，我们发布了 Qwen4 Tokenizer/Processor 的参考实现。它附带了原始 BPE 词汇表，并提供将消息格式化为 token 序列以及从生成的 token 序列中解析消息的方法。该实现还依赖 `tiktoken`，创建 tokenizer 实例时需要设置 `trust_remote_code=True`。我们推荐使用此实现。

> For ecosystems that rely on Jinja chat templates, we include one in [`tokenizer-compat/`](https://huggingface.co/Qwen/Qwen4-35B-A3B/tree/main/tokenizer-compat/) for backward compatibility only. Please note that although it produces the same formatted text, the resulting token IDs can be different, since the reference implementation distinguishes control tokens from regular tokens at the ID level.

对于依赖 Jinja chat templates 的生态系统，我们仅在 [`tokenizer-compat/`](https://huggingface.co/Qwen/Qwen4-35B-A3B/tree/main/tokenizer-compat/) 保留一个用于向后兼容。请注意，尽管它生成的格式化文本相同，但输出的 token IDs 可能不同，因为参考实现在 ID 级别上区分 control tokens 与 regular tokens。

> See [`README-tokenizer.md`](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/README-tokenizer.md) for details.

请参阅 [`README-tokenizer.md`](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/README-tokenizer.md) 以获取详细信息。

> ### API Usage

### API 用法

> > We recommend using the following sets of sampling parameters for generation:
> > 
> > - Thinking Mode: `temperature=1.0`, `top_p=0.95`, `top_k=20`, `min_p=0.0`, `presence_penalty=0.0`, `repetition_penalty=1.0`
> > - Non-thinking Mode: `temperature=0.7`, `top_p=0.80`, `top_k=20`, `min_p=0.0`, `presence_penalty=1.5`, `repetition_penalty=1.0`
> > 
> > Please note that the support for sampling parameters varies according to inference frameworks.

建议使用以下采样参数进行生成：

- Thinking Mode: `temperature=1.0`, `top_p=0.95`, `top_k=20`, `min_p=0.0`, `presence_penalty=0.0`, `repetition_penalty=1.0`
- Non-thinking Mode: `temperature=0.7`, `top_p=0.80`, `top_k=20`, `min_p=0.0`, `presence_penalty=1.5`, `repetition_penalty=1.0`

请注意，采样参数的支持因推理框架而异。

> #### Thinking Control

#### 思考控制

> Qwen4 supports controlling thinking behavior via `reasoning_effort` and `preserve_thinking`. By default, Qwen4 operates in thinking mode `reasoning_effort="high"` and `preserve_thinking` enabled.

Qwen4 支持通过 `reasoning_effort` 和 `preserve_thinking` 控制思维行为。默认情况下，Qwen4 在思维模式 `reasoning_effort="high"` 和 `preserve_thinking` 启用下运行。

> The supported reasoning effort levels are:

支持的推理努力等级是：

> - `xhigh`: for complex tasks where quality matters most
> - `high`: for common tasks (default)
> - `low`: for fast responses with minimal thinking
> - `off`: disables thinking entirely

- `xhigh`: 用于质量至关重要的复杂任务
- `high`: 用于常见任务（默认）
- `low`: 用于以最少思考获得快速响应
- `off`: 完全禁用思考

> The `enable_thinking` switch can still be used and `enable_thinking=False` is equivalent to `reasoning_effort="off"`. Please also note that the model may judge a task simple enough to answer directly without thinking, even at non-`off` reasoning effort levels.

`enable_thinking` 开关仍可使用，且 `enable_thinking=False` 等同于 `reasoning_effort="off"`。还请注意，模型可能会判断任务足够简单，可直接作答而无需思考，即使在非 `off` 的推理强度级别下也是如此。

> > In multi-turn agentic tasks, lower reasoning effort does not always reduce overall task completion time. Although it may produce faster per-turn responses, it can also lead to insufficient analysis, more failures, and repeated retries, which may increase total latency and token consumption.

在多轮 Agent 任务中，较低的推理力度并不总能缩短整体任务完成时间。虽然它可能带来更快的单轮响应，但也可能导致分析不充分、失败率上升和重复重试，从而增加总延迟和 Token 消耗。

> #### Chat Completions API

# 聊天完成 API

> The Chat Completions API is available in most inference frameworks, as well as on [Qwen Cloud](https://www.qwencloud.com/). You can call the API directly from your application, or connect it to agentic tools such as Qoder CLI and Qwen Code.

Chat Completions API 可在大多数推理框架中使用，也可在 [Qwen Cloud](https://www.qwencloud.com/) 上使用。你可以直接从应用程序调用该 API，也可以将其连接到 Qoder CLI 和 Qwen Code 等智能体工具。

> Below we show an example of calling the API directly. For connecting agentic applications, please refer to the respective guides for each tool.

下面我们展示直接调用 API 的示例。关于连接代理应用，请参阅各工具的相应指南。

> ---

(无输入内容可翻译)

> Before starting, make sure it is installed and the API key and the API base URL is configured, e.g.:

开始之前，请确保已安装，并配置了 API 密钥和 API 基础 URL，例如：

```shell
pip install -U openai

> # Set the following accordingly
> export OPENAI_BASE_URL="http://localhost:8000/v1"
> export OPENAI_API_KEY="EMPTY"
> ```
> ```python
> from openai import OpenAI
> # Configured by environment variables
> client = OpenAI()

# Set the following accordingly
export OPENAI_BASE_URL="http://localhost:8000/v1"
export OPENAI_API_KEY="EMPTY"
```
from openai import OpenAI
# 通过 环境变量 配置
client = OpenAI()
```

> # Text-only Input
> messages = [
>     {"role": "user", "content": "Write a Python function to merge two sorted linked lists."},
> ]
> # Image Input
> # messages = [
> #     {
> #         "role": "user",
> #         "content": [
> #             {
> #                 "type": "image_url",
> #                 "image_url": {
> #                     "url": "https://qianwen-res.oss-accelerate.aliyuncs.com/Qwen3.5/demo/CI_Demo/mathv-1327.jpg"
> #                 }
> #             },
> #             {
> #                 "type": "text",
> #                 "text": "The centres of the four illustrated circles are in the corners of the square. The two big circles touch each other and also the two little circles. With which factor do you have to multiply the radii of the little circles to obtain the radius of the big circles?\nChoices:\n(A) $\\frac{2}{9}$\n(B) $\\sqrt{5}$\n(C) $0.8 \\cdot \\pi$\n(D) 2.5\n(E) $1+\\sqrt{2}$"
> #             }
> #         ]
> #     }
> # ]

# 纯文本输入
messages = [
    {"role": "user", "content": "Write a Python function to merge two sorted linked lists."},
]
# 图像输入
# messages = [
#     {
#         "role": "user",
#         "content": [
#             {
#                 "type": "image_url",
#                 "image_url": {
#                     "url": "https://qianwen-res.oss-accelerate.aliyuncs.com/Qwen3.5/demo/CI_Demo/mathv-1327.jpg"
#                 }
#             },
#             {
#                 "type": "text",
#                 "text": "The centres of the four illustrated circles are in the corners of the square. The two big circles touch each other and also the two little circles. With which factor do you have to multiply the radii of the little circles to obtain the radius of the big circles?\nChoices:\n(A) $\\frac{2}{9}$\n(B) $\\sqrt{5}$\n(C) $0.8 \\cdot \\pi$\n(D) 2.5\n(E) $1+\\sqrt{2}$"
#             }
#         ]
#     }
# ]

> # Video Input
> # messages = [
> #     {
> #         "role": "user",
> #         "content": [
> #             {
> #                 "type": "video_url",
> #                 "video_url": {
> #                     "url": "https://qianwen-res.oss-accelerate.aliyuncs.com/Qwen3.5/demo/video/N1cdUjctpG8.mp4"
> #                 }
> #             },
> #             {
> #                 "type": "text",
> #                 "text": "How many porcelain jars were discovered in the niches located in the primary chamber of the tomb?"
> #             }
> #         ]
> #     }
> # ]

# 视频输入
# messages = [
#     {
#         "role": "user",
#         "content": [
#             {
#                 "type": "video_url",
#                 "video_url": {
#                     "url": "https://qianwen-res.oss-accelerate.aliyuncs.com/Qwen3.5/demo/video/N1cdUjctpG8.mp4"
#                 }
#             },
#             {
#                 "type": "text",
#                 "text": "在墓室主室的壁龛中发现了多少个瓷罐？"
#             }
#         ]
#     }
# ]

> completion = client.chat.completions.create(
>     model="Qwen/Qwen4-35B-A3B",
>     messages=messages,
>     extra_body={
>         "chat_template_kwargs": {
>             "preserve_thinking": True,  # on by default
>             "reasoning_effort": "high",  # optional; supported levels: "xhigh", "high", "low", "off" (default: high)
>         },
>     },
>     stream=True,
>     stream_options={"include_usage": True},
> )

```python
completion = client.chat.completions.create(
    model="Qwen/Qwen4-35B-A3B",
    messages=messages,
    extra_body={
        "chat_template_kwargs": {
            "preserve_thinking": True,  # 默认开启
            "reasoning_effort": "high",  # 可选；支持等级: "xhigh", "high", "low", "off" (默认: high)
        },
    },
    stream=True,
    stream_options={"include_usage": True},
)
```

> reasoning_content = ""
> answer_content = ""
> is_answering = False
> print("\n" + "=" * 20 + "Reasoning" + "=" * 20 + "\n")

```text

====================Reasoning====================

```

> for chunk in completion:
>     if not chunk.choices:
>         print("\nUsage:")
>         print(chunk.usage)
>         continue

```python
for chunk in completion:
    if not chunk.choices:
        print("\nUsage:")
        print(chunk.usage)
        continue
```

> delta = chunk.choices[0].delta

delta = chunk.choices[0].delta

> if hasattr(delta, "reasoning_content") and delta.reasoning_content is not None:
>         if not is_answering:
>             print(delta.reasoning_content, end="", flush=True)
>         reasoning_content += delta.reasoning_content
>     elif hasattr(delta, "reasoning") and delta.reasoning is not None:
>         if not is_answering:
>             print(delta.reasoning, end="", flush=True)
>         reasoning_content += delta.reasoning

if hasattr(delta, "reasoning_content") and delta.reasoning_content is not None:
        if not is_answering:
            print(delta.reasoning_content, end="", flush=True)
        reasoning_content += delta.reasoning_content
    elif hasattr(delta, "reasoning") and delta.reasoning is not None:
        if not is_answering:
            print(delta.reasoning, end="", flush=True)
        reasoning_content += delta.reasoning

> if hasattr(delta, "content") and delta.content:
>         if not is_answering:
>             print("\n" + "=" * 20 + "Answer" + "=" * 20 + "\n")
>             is_answering = True
>         print(delta.content, end="", flush=True)
>         answer_content += delta.content

```python
    if hasattr(delta, "content") and delta.content:
        if not is_answering:
            print("\n" + "=" * 20 + "Answer" + "=" * 20 + "\n")
            is_answering = True
        print(delta.content, end="", flush=True)
        answer_content += delta.content
```

> messages.append({
>     "role": "assistant",
>     "content": answer_content,
>     "reasoning_content": reasoning_content,
> })
> ```

```python
messages.append({
    "role": "assistant",
    "content": answer_content,
    "reasoning_content": reasoning_content,
})
```

> ## Best Practices

## 最佳实践

> To achieve optimal performance, we recommend the following settings:

为了获得最佳性能，我们推荐以下设置：

> 1. **Sampling Parameters**: We suggest using the following sets of sampling parameters:
> 	- Thinking Mode: `temperature=1.0`, `top_p=0.95`, `top_k=20`, `min_p=0.0`, `presence_penalty=0.0`, `repetition_penalty=1.0`
> 		- Non-thinking Mode: `temperature=0.7`, `top_p=0.80`, `top_k=20`, `min_p=0.0`, `presence_penalty=1.5`, `repetition_penalty=1.0`
> 	For supported frameworks, you can adjust the `presence_penalty` parameter between 0 and 2 to reduce endless repetition. However, using a higher value may occasionally result in language mixing and a slight decrease in model performance.
> 2. **Adequate Output Length**: To optimize performance on agentic tasks, we recommend allocating sufficient output length to allow the model to generate detailed and comprehensive responses. For frameworks that support separate token limits for internal reasoning and final outputs, we suggest the following configuration within the 1M context length:
> 	- Reasoning Content: Set the maximum output length to 262,144 tokens.
> 		- Final Response: Set the maximum output length to 131,072 tokens.
> 	These settings provide the necessary capacity for complex reasoning while ensuring ample space for high-quality final deliverables.
> 3. **Long Video Understanding**: To optimize inference efficiency for plain text and images, the `size` parameter in the released `video_preprocessor_config.json` is conservatively configured. It is recommended to set the `longest_edge` parameter in the video\_preprocessor\_config file to 469,762,048 (corresponding to 224k video tokens) to enable higher frame-rate sampling for hour-scale videos and thereby achieve superior performance. For example,
> 	```json
> 	{"longest_edge": 469762048, "shortest_edge": 4096}
> 	```
> 	Alternatively, override the default values via engine startup parameters. For implementation details, refer to: [vLLM](https://github.com/vllm-project/vllm/pull/34330) / [SGLang](https://github.com/sgl-project/sglang/pull/18467).
> 4. **Video Frame Sampling**: When vLLM is launched with `--media-io-kwargs '{"video": {"num_frames": -1}}'`, video frame sampling can be configured via `extra_body` (e.g., by setting `fps`). This feature is currently supported only in vLLM. By default, `fps=2` and `do_sample_frames=True`.
> 	```python
> 	# With `do_sample_frames=True`, you can customize the `fps` value to set your desired video sampling rate.
> 	chat_response = client.chat.completions.create(
> 	    model="Qwen/Qwen4-35B-A3B",
> 	    messages=messages,
> 	    extra_body={
> 	        "mm_processor_kwargs": {"fps": 2, "do_sample_frames": True},
> 	    }, 
> 	)
> 	```

1. **采样参数**：我们建议使用以下采样参数组合：
	- 思考模式：`temperature=1.0`、`top_p=0.95`、`top_k=20`、`min_p=0.0`、`presence_penalty=0.0`、`repetition_penalty=1.0`
	- 非思考模式：`temperature=0.7`、`top_p=0.80`、`top_k=20`、`min_p=0.0`、`presence_penalty=1.5`、`repetition_penalty=1.0`
	对于支持的框架，您可以将 `presence_penalty` 参数在 0 到 2 之间进行调整，以减少无休止的重复。但请注意，使用过高的值可能偶尔会导致语言混用，并使模型性能略微下降。

2. **充足的输出长度**：为优化 Agentic 任务的性能，我们建议分配足够的输出长度，以便模型生成详尽且全面的回复。对于支持为内部推理和最终输出设置单独 Token 限制的框架，我们建议在 1M 上下文长度内采用以下配置：
	- 推理内容：将最大输出长度设置为 262,144 tokens。
	- 最终回复：将最大输出长度设置为 131,072 tokens。
	这些设置为复杂推理提供了必要的容量，同时确保有充足的空间生成高质量的最终结果。

3. **长视频理解**：为优化纯文本和图像的推理效率，已发布的 `video_preprocessor_config.json` 中的 `size` 参数采用了保守配置。建议将 `video_preprocessor_config` 文件中的 `longest_edge` 参数设置为 469,762,048（对应 224k 视频 tokens），以启用更高帧率的采样来处理小时级视频，从而获得卓越性能。例如：
	```json
	{"longest_edge": 469762048, "shortest_edge": 4096}
	```
	或者，通过引擎启动参数覆盖默认值。实现细节请参考：[vLLM](https://github.com/vllm-project/vllm/pull/34330) / [SGLang](https://github.com/sgl-project/sglang/pull/18467)。

4. **视频帧采样**：当使用 `--media-io-kwargs '{"video": {"num_frames": -1}}'` 启动 vLLM 时，可通过 `extra_body` 配置视频帧采样（例如设置 `fps`）。此功能目前仅在 vLLM 中支持。默认情况下，`fps=2` 且 `do_sample_frames=True`。
	```python
	# 当 `do_sample_frames=True` 时，您可以自定义 `fps` 值以设置所需的视频采样率。
	chat_response = client.chat.completions.create(
	    model="Qwen/Qwen4-35B-A3B",
	    messages=messages,
	    extra_body={
	        "mm_processor_kwargs": {"fps": 2, "do_sample_frames": True},
	    }, 
	)
	```

> ## Citation

请提供需要翻译的英文正文内容。当前只有标题 “## Citation”，没有可翻译的段落。

> If you find our work helpful, feel free to give us a cite.

如果你认为我们的工作有帮助，请随意引用我们的工作。

```
@techreport{qwen2026design,
    title       = {On the Design of {Qwen3.8-Next} Architecture: Evaluation, Efficiency, and Training Stability},
    author      = {{Qwen Team}},
    institution = {Alibaba Group},
    month       = {August},
    year        = {2026}
}

> @misc{qwen4-35ba3b,
>     title  = {{Qwen4-35B-A3B}},
>     author = {{Qwen Team}},
>     month  = {December},
>     year   = {2026},
>     url    = {https://huggingface.co/Qwen/Qwen4-35B-A3B}
> }
> ```

@misc{qwen4-35ba3b,
    title  = {{Qwen4-35B-A3B}},
    author = {{Qwen Team}},
    month  = {12月},
    year   = {2026},
    url    = {https://huggingface.co/Qwen/Qwen4-35B-A3B}
}

> Safetensors

Safetensors

> Model size

模型大小

> 57B params

57B 参数

> Tensor type

Tensor 类型

> BF16 I64

BF16 I64

> ## Model tree for Qwen/Qwen4-35B-A3B

## 模型树 Qwen/Qwen4-35B-A3B

> ## Spaces using Qwen/Qwen4-35B-A3B 11

## 使用 Qwen/Qwen4-35B-A3B 的 Spaces 11

> ## Collection including Qwen/Qwen4-35B-A3B[2 items • Updated • 299](https://huggingface.co/collections/Qwen/qwen4)

## 包含 Qwen/Qwen4-35B-A3B[2 项 • 更新 • 299](https://huggingface.co/collections/Qwen/qwen4)

> ## Evaluation results

## 评测结果

> - [datacurve/deep-swe](https://huggingface.co/datasets/datacurve/deep-swe) · Deep Swe
> 	61.8 <sup>*</sup>
> - [Idavidrein/gpqa](https://huggingface.co/datasets/Idavidrein/gpqa) · Diamond
> 	86.9 <sup>*</sup>
> - [harborframework/terminal-bench](https://huggingface.co/datasets/harborframework/terminal-bench) · Terminalbench 4 1 [source](https://artificialanalysis.ai/models/qwen4-35b-a3b)
> 	21.2 <sup>*</sup>

- [datacurve/deep-swe](https://huggingface.co/datasets/datacurve/deep-swe) · Deep Swe
	61.8 <sup>*</sup>
- [Idavidrein/gpqa](https://huggingface.co/datasets/Idavidrein/gpqa) · Diamond
	86.9 <sup>*</sup>
- [harborframework/terminal-bench](https://huggingface.co/datasets/harborframework/terminal-bench) · Terminalbench 4 1 [来源](https://artificialanalysis.ai/models/qwen4-35b-a3b)
	21.2 <sup>*</sup>
