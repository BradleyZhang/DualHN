---
title: 'CellGemma – 用于加速新癌症疗法发现的模型'
date: 2026-12-03T00:48:31+08:00
draft: false
source: "Hacker News"
originalTitle: 'CellGemma'
originalUrl: "https://deepmind.google/models/gemma/cellgemma/"
hnUrl: ""
points: 
comments: 
---

> Designed to predict how human cells react to medicine, CellGemma helps researchers test thousands of treatment strategies virtually, accelerating the discovery of promising new cancer therapies before a drug ever enters a physical lab.

旨在预测人体细胞对药物的反应，CellGemma 帮助研究人员在虚拟环境中测试数千种治疗策略，在药物进入实体实验室之前，加速有前景的新癌症疗法的发现。

![An infographic showing the CellGemma model processing inputs—such as cellular context and perturbation type—to predict outputs like differential gene expression, perturbation effects, and observed-versus-predicted responses.](https://storage.googleapis.com/gdm-deepmind-com-prod-public/media/original_images/V_BLB6cW_9QfgGRq/cellgemma_dark_cell_studio.gif)

> ---

(无内容)

> ## Model size

## 模型大小

> E4B

E4B

> New

新

> Built on the Gemma 4 E4B architecture, CellGemma’s small footprint means biological scientists around the world can run large-scale virtual screens quickly and affordably, directly on a single modern workstation GPU.

基于 Gemma 4 E4B 架构构建的 CellGemma，其小占用意味着全球生物学家可以快速且经济地在单台现代工作站 GPU 上运行大规模虚拟屏幕。

> ## Capabilities

## 能力

![40ift8quo5g5o](https://lh3.googleusercontent.com/dx8D1AVx4eTs-7c1ZIPeKUgPIcEnb4xjJXrYlbS_caoIxlLWYgv6f40JvHZX9HKwEmqll_PMOpaa0PeyIbxhUcakwEw7v5-sOn0aE13pRuxJl9Db_kw=w1728-h972-n-nu-rw-lo)

> ### A built-in vocabulary of whole genes

### 内置的完整基因词汇表

> Standard AI language models split unfamiliar gene names into smaller pieces. We gave CellGemma nearly 20,000 dedicated tokens for human genes. This preserves each gene's identity and compresses data, allowing CellGemma to hold much richer biological sequences in its memory and represent any cell as a "cell sentence"—an ordered sequence of its active genes.

标准人工智能语言模型将不熟悉的基因名称拆分为更小的片段。我们为 CellGemma 提供了近 20,000 个专用 token 这保留了每个基因的身份并压缩了数据，使 CellGemma 能在其记忆中存储更丰富的生物序列，并将任何细胞表示为 “cell sentence”——一个有序的其活跃基因序列。

![003m5kgv9k800](https://lh3.googleusercontent.com/2K_kJMKi18TIi3ll2woWJFC5zJT9PKZYUE9ukq5R1Lqe4y_CoxtXivjQJFLEUnx9CEmFDbE0EFaeQqfGW7knWda6q3_atQkNnU4QupuBIoCwRglDyQ=w2880-h1620-n-nu-rw-lo)

> ### Built-in biological context

### 内置的生物学上下文

> To predict reactions to brand-new drugs, CellGemma pairs each "cell sentence" with rich biological context, reading the molecular structure for chemical drugs and local protein networks for gene and cytokine targets.

为预测对全新药物的反应， CellGemma 将每个 ‘细胞句子’ 与丰富的生物学上下文配对，读取化学药物的分子结构和针对基因和细胞因子靶点的局部蛋白网络

![186abeqloeh60](https://lh3.googleusercontent.com/y73Q70b1MjGJ9laH_Ym2OkRiWI6ncZDXED9rC-10obNfZ2IwbRMAE-AH3fJRSv8qJfkA3QMKxxTKt_Skle1UPSxCXNOyd0jEzO-48autAnAOgikE=w2880-h1620-n-nu-rw-lo)

> ### Focusing on true treatment-specific changes

### 聚焦真正的治疗特异性变化

> Standard models waste capacity predicting thousands of unchanged background genes or generic cellular stress responses that look the same across drugs. Instead, CellGemma generates a compact list of only the genes that shift upward or downward relative to the expected average response, capturing how specific cells resist treatment or activate backup survival pathways. This makes CellGemma the only model in our study to beat the population average across all 32 benchmark evaluations.

标准模型将建模能力浪费在预测数千个未变化的背景基因或通用的细胞应激反应上，而这些反应在不同药物间高度相似。相比之下，CellGemma 生成一个精简列表，仅包含相对于预期平均响应发生上调或下调的基因，捕捉特定细胞如何抵抗治疗或激活备用生存通路。这使得 CellGemma 成为我们研究中唯一在所有 32 项基准评估中均超越群体平均水平的模型。
