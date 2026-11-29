---
title: '谷歌的DeepCrossAttention达到可比模型质量，高达3倍更快'
date: 2026-11-29T10:05:35+08:00
draft: false
source: "Hacker News"
originalTitle: 'Supercharging transformer residual connections'
originalUrl: "https://research.google/blog/supercharging-transformer-residual-connections/"
hnUrl: ""
points: 
comments: 
---

> We present DeepCrossAttention (DCA), an architecture that enhances transformer networks by using learnable weights and depth-wise cross-attention to dynamically combine outputs from previous layers, preventing the information dilution seen in traditional residual connections. Presented in our [ICML 2025](https://research.google/conferences-and-events/google-at-icml-2025/) paper, this architectural improvement allows models to achieve the same quality up to three times faster with a negligible increase in parameters.

我们提出了 DeepCrossAttention (DCA)，这是一种通过使用可学习权重和深度可分离交叉注意力来动态组合前几层输出的架构，从而增强 Transformer 网络，防止了传统残差连接中出现的信息稀释现象。该架构改进发表在我们的 [ICML 2025](https://research.google/conferences-and-events/google-at-icml-2025/) 论文中，它使模型能够以微乎其微的参数量增加，实现快达三倍的同等质量训练速度。

> Think of a traditional deep learning model like a giant game of "Telephone": data passes through layer after layer, with each layer changing the information slightly. If a network has dozens or hundreds of layers, the original learning signal can become severely degraded or lost by the time it reaches all layers, which is known as the [vanishing gradient problem](https://en.wikipedia.org/wiki/Vanishing_gradient_problem) in AI.

把传统深度学习模型想作一个巨大的“传话”游戏：数据依次通过层层，每一层都会略微改变信息。如果网络有数十层或上百层，原始学习信号在到达所有层时可能会严重退化或丢失，这在人工智能领域 [vanishing gradient problem](https://en.wikipedia.org/wiki/Vanishing_gradient_problem) （在人工智能领域） in AI。

> To overcome this challenge and enable the training of networks with dozens or hundreds of layers, [transformers](https://en.wikipedia.org/wiki/Transformer_\(deep_learning\)) rely heavily on [residual connections](https://arxiv.org/abs/1512.03385), also known as “skip” connections, which act like an information highway or a shortcut. Instead of forcing the data to pass exclusively through the complicated layer, a duplicate copy of the original input skips right past this layer and is added directly to its output. This ensures that the model always has the original raw data to refer back to.

为了克服这一挑战，并能够训练拥有数十或数百层网络的模型，[transformers](https://en.wikipedia.org/wiki/Transformer_\(deep_learning\)) 严重依赖[residual connections](https://arxiv.org/abs/1512.03385)，也被称为“skip”连接，其作用类似于信息高速公路或快捷方式。并非强迫数据必须仅通过这一层复杂的网络结构，而是原始输入的重复副本会跳过这一层，并直接将其添加到该层的输出中。这确保了模型始终可以回退至原始数据。

> The standard residual connection implements a simple operation: [point-wise summation](https://en.wikipedia.org/wiki/Pointwise) of a layer's output with its input. While computationally efficient, this simple process has a key limitation: it treats all prior representations with equal weight, leading to information dilution in deep networks. As features propagate through many layers, specific, high-resolution details from earlier layers can be averaged out or distorted, making it difficult for the network to selectively retrieve them. This forces the network to recompute them, reducing learning efficiency.

标准残差连接实现了一个简单的操作：将某一层的输出与其输入进行[逐点求和](https://en.wikipedia.org/wiki/Pointwise)。尽管计算高效，这一简单过程存在一个关键局限：它同等对待所有先前的表示，导致深层网络中出现信息稀释。随着特征在许多层中传播，来自较早层的特定高分辨率细节可能会被平均掉或失真，使网络难以有选择地检索它们。这迫使网络重新计算这些细节，从而降低学习效率。

> In our [ICML 2025](https://research.google/conferences-and-events/google-at-icml-2025/) paper, ["DeepCrossAttention: Supercharging Transformer Residual Connections](https://arxiv.org/abs/2502.06785)," we studied the shortcomings of the traditional residual architecture and introduced DeepCrossAttention (DCA), which generalizes residual connections by allowing each layer to dynamically select and route features from the history of preceding layers. By allowing the model to dynamically choose which previous layers are most important at any given moment, DCA achieves comparable or improved learning, while reducing the number of parameters needed by up to 30-40%.

在我们 [ICML 2025](https://research.google/conferences-and-events/google-at-icml-2025/) 的论文 [“DeepCrossAttention: Supercharging Transformer Residual Connections”](https://arxiv.org/abs/2502.06785) 中，我们研究了传统残差架构的不足，并提出了 DeepCrossAttention (DCA)。DCA 通过允许每一层从前序层的历史中动态选择和路由特征，对残差连接进行了泛化。通过允许模型动态选择在任意给定时刻哪些先前层最重要，DCA 实现了相当或更优的学习效果，同时将所需参数量减少最多 30-40%。

> ## How it works

## 工作原理

> Instead of treating skip connections as a rigid, additive pipeline, DCA reframes residual learning as a dynamic routing problem. Rather than passing all prior layers forward with equal weight, DCA introduces a lightweight, layer-wise module that decides how to best combine previous embeddings on a per-token basis.

并非将跳过连接视为一种刚性、加性的流水线， DCA 将残差学习重新定义为一种动态路由问题。并非将所有先前层以相等的权重向前传递， DCA 引入了一个轻量级、逐层的模块，该模块决定如何在 token 级别上最有效地组合之前的嵌入。

![Standard sequential residual connections contrasted with DeepCrossAttention routing with learnable weights](https://storage.googleapis.com/gweb-research2023-media/images/DeepCrossAttention2_NetworkComparison.width-1250.png)

> *Comparison between a standard residual network and DeepCrossAttention (DCA). While a standard residual network uses rigid, additive point-wise connections with equal weighting, DCA introduces dynamic, learned routing weights (W) that allow each layer to selectively route and combine features from across the history of preceding layers.*

*标准残差网络与 DeepCrossAttention (DCA) 的对比。虽然标准残差网络使用带有相等权重的刚性、可加逐点连接，但 DCA 引入了动态、可学习的路由权重 (W)，允许每一层从前序层的历史中选择性地路由并组合特征。*

> The architecture introduces two primary mechanisms:

该架构引入了两种主要机制：

> - **Dynamic layer routing**: For every token processed, DCA computes a unique set of mixing weights using a static, learnable base combined with an input-dependent projection. This allows the network to adaptively shift its processing structure — ranging from purely sequential to fully parallel — based on the specific context of the token.
> - **Depth-wise cross-attention (split Q/K/V)**: While standard transformer attention operates *across tokens* in a sequence, DCA applies attention *across layers* in depth. Each token queries a dynamically weighted mix of all prior layer embeddings, unlocking the model's full historical context without the computational penalty usually required to scale traditional attention.

- **Dynamic layer routing**: 对于每个被处理的 Token，DCA 计算一组由静态、可学习的基础与输入依赖投影组成的独特混合权重。这使得网络能够根据 Token 的具体上下文，自适应地在纯序列和完全并行的处理结构间切换。
- **Depth-wise cross-attention (split Q/K/V)**: 虽然标准 Transformer 注意力*across tokens*在序列中操作，DCA 在*across layers*深度上操作注意力。每个 Token 都查询所有之前层的 Embedding 的动态加权混合，从而解锁模型的完整历史上下文，而无需通常需要的计算开销来扩展传统注意力。

> By allowing the network to dynamically select and retrieve high-resolution features from earlier layers, DCA eliminates the information dilution inherent to classic residual connections.

通过允许网络从早期层动态选择和检索高分辨率特征， DCA 消除了经典残差连接固有的信息稀释。

> ## Experiments and results

## 实验与结果

> To test whether DCA can overcome information dilution in practice, we evaluated our approach across controlled synthetic setups, large-scale language modeling benchmarks, and image classification tasks.

为验证 DCA 是否能在实践中克服信息稀释，我们在受控合成设置、大规模语言建模基准和图像分类任务中评估了我们的方法。

> DCA demonstrated significant improvements in convergence speed, training stability, and final model quality across these experiments.

DCA 在这些实验中展示了在收敛速度、训练稳定性和最终模型质量方面的显著提升。

![Language modeling validation perplexity comparisons on LM1B and C4 benchmarks showing DeepCrossAttention achieving lower perplexity than Transformer, LAUREL-PA, 1x1-DenseFormer, and Hyper-Connections baselines](https://storage.googleapis.com/gweb-research2023-media/images/DeepCrossAttention3_BenchmarkResults.width-1250.png)

> *Perplexity (PPL) — how well a probability model predicts a sample — comparison across language modeling benchmarks. On both the LM1B (top) and C4 (bottom) datasets, DeepCrossAttention (DCA) achieves lower perplexity than standard transformers and alternative connection baselines (such as LAUREL-PA, 1x1-DenseFormer, and Hyper-Connections) under the same parameter and training budgets.*

*困惑度（PPL）——衡量概率模型预测样本能力的指标——在语言建模基准上的对比。在 LM1B (top) 和 C4 (bottom) 两个数据集上，DeepCrossAttention (DCA) 在相同的参数和训练预算下，达到的困惑度低于标准 Transformer 和替代连接基线（例如 LAUREL-PA、1x1-DenseFormer 和 Hyper-Connections）。*

> On the colossal, cleaned version of [Common Crawl's web crawl corpus](https://www.tensorflow.org/datasets/catalog/c4) (C4) and [1 Billion Word Language Model Benchmark](https://www.tensorflow.org/datasets/catalog/lm1b) ([LM1B](https://www.tensorflow.org/datasets/catalog/lm1b)) datasets, DCA reached the performance of standard transformers in up to five times fewer training steps. When trained for the same duration or number of steps, DCA consistently achieved lower perplexity — how well a probability model predicts a sample — than standard residual connections, effectively extracting more representational capacity from the same training budget. To achieve a perplexity of <14 on LM1B, a standard transformer with fixed width required 42 layers, whereas the DCA model achieved a lower perplexity with only 30 layers — a 29% reduction in depth and parameter count.

在规模庞大且经过清洗的 [Common Crawl 网页抓取语料库](https://www.tensorflow.org/datasets/catalog/c4)（C4）和 [1 Billion Word Language Model Benchmark](https://www.tensorflow.org/datasets/catalog/lm1b)（[LM1B](https://www.tensorflow.org/datasets/catalog/lm1b)）数据集上，DCA 的训练步数最多可比标准 transformer 减少至五分之一，即可达到标准 transformer 的性能。在训练时长或训练步数相同的条件下，DCA 的 perplexity（即概率模型对样本的预测效果）始终低于标准残差连接，这意味着 DCA 能够从相同的训练预算中挖掘出更多的表征能力。为了在 LM1B 上达到 <14 的 perplexity，固定宽度的标准 transformer 需要 42 层，而 DCA 模型仅用 30 层便实现了更低的 perplexity，模型深度和参数量减少了 29%。

![Curve showing perplexity decreasing from 15.14 for baseline Transformer down to 14.35 as active routing connections k increase from 1 to 24 in DeepCrossAttention](https://storage.googleapis.com/gweb-research2023-media/images/DeepCrossAttention4_ConnectionsPerplexityResu.width-1250.png)

> *Impact of varying connection history (k) on model perplexity. Performance comparison showing how scaling the number of preceding layer connections in DCA consistently improves language modeling perplexity over the standard Transformer baseline, achieving the lowest perplexity at higher configurations (16-DCA and 24-DCA).*

不同连接历史 (k) 对模型困惑度的影响。性能对比展示了在 DCA 中增加前向层连接数量如何持续降低语言建模困惑度，优于标准 Transformer 基线，并在更高配置（16-DCA 和 24-DCA）下达到最低困惑度。

> One of the most common trade-offs in AI is that better models are often much larger and slower to run. DCA adds a tiny number of parameters — less than 0.2% of the total model size — making it negligible in terms of compute and memory footprint, while increasing memory bandwidth, as representations from different layers are presented intact rather than blended together. Interestingly, because DCA can be initialized to behave identically to a standard residual network, it doesn’t require training from scratch: retrofitting DCA onto an already pre-trained transformer and briefly continuing training reduced perplexity by 0.19 on LM1B, compared to just 0.02 for continued standard training.

AI 中最常见的权衡之一是更好的模型通常更大且运行更慢。DCA 添加了极少数的参数——小于 0.2% 的总模型大小——使其在计算和内存占用上可忽略，同时增加了内存带宽，因为不同层的表示保持完整而非被混合在一起。 有趣的是，由于 DCA 可以初始化为与标准残差网络行为完全相同，它无需从头训练：在已有预训练的 Transformer 上微调 DCA 并继续短暂训练，使困惑度下降了 0.19 在 LM1B，与 0.02 为 继续标准训练的情况相比。

> ## A broader shift toward dynamic residual routing

## 向动态残差路由的更广泛转变

> As large language models (LLMs) are used across a broader range of domains, optimizing their training processes and underlying architectures is critical for scaling and unlocking new capabilities. DCA and similar dynamic residual techniques are already seeing significant adoption and success. The rapid emergence of these methodologies highlights dynamic routing as a highly active and promising area of research.

随着大语言模型（LLM）在更广泛领域的应用，优化其训练流程和底层架构对于扩展和解锁新能力至关重要。DCA 和类似的动态残差技术已获得显著采用和成功。这些方法论的快速涌现将动态路由（dynamic routing）凸显为一个高度活跃且有前景的研究领域。

> ### Attention residuals

# 注意力残差

> Developed by Moonshot AI, [attention residuals](https://arxiv.org/pdf/2603.15031) share DCA's core principles of replacing fixed addition with selective retrieval. Instead of blindly summing every prior layer's output, they use a learnable softmax attention mechanism paired with a layer-specific pseudo-query. This allows each layer to selectively weight and retrieve representations from earlier depths. By preventing the unbounded growth of hidden states and the dilution of early-layer information, this method improves gradient stability and boosts performance on reasoning-heavy tasks like coding and mathematics. To maintain computational efficiency at scale, a "Block AttnRes" variant partitions layers into blocks, recovering the benefits of full attention with significantly less memory overhead. The recent Inkling 2 model developed by Thinking Machines also adopted this design in addition to DCA’s cross attention (Q/K/V split) mechanism.

由 Moonshot AI 开发的 [attention residuals](https://arxiv.org/pdf/2603.15031) 与 DCA 的核心原则一致，即用选择性检索取代固定相加。它们不是盲目地对每一层之前的输出求和，而是使用可学习的 softmax 注意力机制，配合层特定的 pseudo-query。这使得每一层能够从较早的深度中选择性地加权并检索表示。通过防止隐藏状态的无界增长和早期层信息的稀释，该方法提高了梯度稳定性，并增强了在编程和数学等推理密集型任务上的性能。为保持大规模下的计算效率，"Block AttnRes" 变体将层划分为块，在显著降低内存开销的同时，恢复了全注意力的优势。Thinking Machines 最近开发的 Inkling 2 模型也采用了这种设计，此外还采用了 DCA 的交叉注意力（Q/K/V 分割）机制。

> ### Hyper-connections

### 超连接

> [Hyper-connections](https://proceedings.iclr.cc/paper_files/paper/2025/file/f1e8ff97057e0c3f6bcb7018c78d4df1-Paper-Conference.pdf) expand the residual stream into multiple parallel channels, offering a form of memory scaling that goes beyond simply increasing model width or depth. They use a fixed-size stack where layer outputs are aggregated and mixed using learnable mixing matrices. However, this unconstrained mixing breaks the traditional identity mapping property of residual connections, which can cause amplification or attenuation of signals, and lead to training instability at scale.

[Hyper-connections](https://proceedings.iclr.cc/paper_files/paper/2025/file/f1e8ff97057e0c3f6bcb7018c78d4df1-Paper-Conference.pdf) 展开残差流到多个并行通道，提供一种超越单纯增加 model 宽度或深度的内存扩缩能力。它们使用一个固定大小的堆叠，其中层输出被聚合并使用可学习的混合矩阵混合。然而，这种无约束的混合打破了残差连接的传统恒等映射属性，这可能导致信号的放大或衰减，并导致在大规模下的训练不稳定性。

> ### Manifold-constrained hyper-connections

### 流形约束的 Hyper-connections

> To address instability in standard hyper-connections, [manifold-constrained hyper-connections](https://arxiv.org/abs/2512.24880) apply specific constraints to the mixing matrices. By forcing these matrices to live on a defined manifold — specifically, constraining them to be doubly stochastic using the [Sinkhorn-Knopp algorithm](https://en.wikipedia.org/wiki/Sinkhorn%27s_theorem) — manifold-constrained hyper-connections restore stable signal propagation. This approach prevents exploding or vanishing gradients while preserving the rich information flow and expressivity of the widened residual streams, allowing models to scale robustly.

为解决标准 hyper-connections 的不稳定性，[manifold-constrained hyper-connections](https://arxiv.org/abs/2512.24880) 对混合矩阵 施加特定约束。通过强制这些 matrices 位于定义的 manifold 上——具体而言，将它们限制为 doubly stochastic 并使用 [Sinkhorn-Knopp algorithm](https://en.wikipedia.org/wiki/Sinkhorn%27s_theorem)——[manifold-constrained hyper-connections] 实现稳定的 signal propagation。该方法防止梯度爆炸或消失，同时保留宽阔 residual streams 的丰富信息流和表达能力，使模型能够稳健扩展。

> ## Conclusion

## 结论

> DCA demonstrates that transitioning from static residual connections to dynamic, attention-based routing is a powerful strategy for building more efficient models. By leveraging an expanded residual stream and depth-wise cross-attention, DCA empowers deep networks to selectively retrieve and integrate token embeddings across different layers. We expect that next-generation models will dynamically route and weigh past layer representations based on the specific tokens or inputs being processed. This will allow for the effective use of all the model layers as specialized experts working in tandem, with maximum information sharing and no redundancy, leading to more expressivity and deeper interactions. We look forward to seeing how these multi-depth interactions will shape the next generation of transformer architectures.

DCA 表明，从静态 residual connections 转向动态、注意力导向的 路由是构建更高效模型的有力策略。通过扩展的 residual stream 和逐层 cross-attention，DCA 赋能深度网络有选择地检索和整合不同层的 token 嵌入。我们预计下一代模型将根据所处理的具体 token 或输入，动态路由并权衡过去层的表征。这将使所有模型层均可作为协同工作的专门化专家，实现最大化信息共享、无冗余，从而提升表达能力和更深入的交互。我们期待看到这些多层次交互将如何塑造下一代 Transformer 架构。

> ## Acknowledgements

## 致谢

> *This work was a collaboration between researchers at Google and academic partners, including Mike Heddes, Adel Javanmard, MohammadHossein Bateni, and Vahab Mirrokni, whose contributions were critical for the development of this work.*

*本工作是由 Google 的研究人员与学术合作伙伴协作完成的，合作名单包括 Mike Heddes、Adel Javanmard、MohammadHossein Bateni 和 Vahab Mirrokni，他们的贡献对本工作的发展至关重要。*
