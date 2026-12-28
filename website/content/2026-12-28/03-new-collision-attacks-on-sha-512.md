---
title: 'SHA-512的新碰撞攻击'
date: 2026-12-28T10:35:18+08:00
draft: false
source: "Hacker News"
originalTitle: 'New Collision Attacks on SHA-512'
originalUrl: "https://eprint.iacr.org/2026/3595"
hnUrl: ""
points: 
comments: 
---

> #### Paper 2026/3595

#### 论文 2026/3595

> ### New Collision Attacks on SHA-512

### SHA-512 的新碰撞攻击

> ##### Abstract

##### 摘要

> SHA-512 is the 64-bit member of the NIST SHA-2 hash family (FIPS PUB 180-4). Evaluating collision resistance on step-reduced SHA-512 is essential for understanding its remaining security margin. Previous practical standard-IV collisions on SHA-512 reached 36 steps, while attacks on 37-, 38-, and 39-step SHA-512 remained theoretical at $2^{75.2}$, $2^{99.0}$, and about $2^{101}$ compressions. In this paper, we present the first practical standard-IV collision attacks on 37- and 38-step SHA-512, together with an improved theoretical collision attack on 39-step SHA-512. First, for 37 and 38 steps, we construct new message-difference structures that end one step earlier than previous work. We pair them with a SAT-based characteristic search that fixes early $A$-word differences to zero and controls the step-12--17 conditions at 38 steps. Second, we design dedicated message-modification and table-matching algorithms for both step counts: fast early-abort filtering on $CV\[0\]$ at 37 steps, and cache-grouped window-bitmap matching at 38 steps. These methods reduce the collision search complexity to $2^{52.39}$ compressions ($99.29\text{ MiB}$) at 37 steps and $2^{53.58}$ compressions ($7.06\text{ GiB}$) at 38 steps, verified by concrete colliding message pairs. Finally, for 39-step SHA-512, we extend two-word ($W_{16}, W_{17}$) pinning to 64-bit words by pairing a targeted SAT characteristic search with a free $A_3$ choice and a bucketed bit-by-bit search, reducing the collision complexity to $2^{93.01}$ compressions ($40\text{ MiB}$, zero precomputation), verified by a concrete 39-step semi-free-start collision matching the exact fixed intermediate state of our attack.

SHA-512 是 NIST SHA-2 哈希家族中的 64 位成员（FIPS PUB 180-4）。

对步骤缩减版 SHA-512 进行抗碰撞性评估，对于理解其剩余安全边际至关重要。

此前 SHA-512 的实际标准-IV 碰撞攻击已达到 36 步，而针对 37 步、38 步和 39 步 SHA-512 的攻击仍停留在理论层面，复杂度分别约为 $2^{75.2}$、$2^{99.0}$ 和约 $2^{101}$ 次压缩运算。

本文提出了针对 37 步和 38 步 SHA-512 的首个实际标准-IV 碰撞攻击，并给出了针对 39 步 SHA-512 的改进理论碰撞攻击。

首先，针对 37 步和 38 步，我们构建了比前人工作提前一步结束的新消息差分结构。

我们将其与基于 SAT 的特征搜索相结合，该搜索将早期 $A$-字差分固定为零，并在 38 步时控制第 12--17 步条件。

其次，针对两种步骤数设计了专用的消息修改和表匹配算法：37 步时在 $CV[0]$ 上进行快速早期终止过滤，38 步时进行缓存分组窗口位图匹配。

这些方法将 37 步的碰撞搜索复杂度降低至 $2^{52.39}$ 次压缩运算（$99.29\text{ MiB}$），38 步降低至 $2^{53.58}$ 次压缩运算（$7.06\text{ GiB}$），并通过具体的碰撞消息对进行了验证。

最后，针对 39 步 SHA-512，我们将双字（$W_{16}, W_{17}$）锁定扩展到 64 位字，通过将有针对性的 SAT 特征搜索与自由的 $A_3$ 选择和分桶逐位搜索相结合，将碰撞复杂度降低至 $2^{93.01}$ 次压缩运算（$40\text{ MiB}$，零预计算），并通过一个具体的 39 步半自由起点碰撞进行了验证，该碰撞与我们攻击的精确固定中间状态匹配。

> **BibTeX** ![](https://eprint.iacr.org/img/copy-outline.svg)

**BibTeX** ![](https://eprint.iacr.org/img/copy-outline.svg)

```
@misc{cryptoeprint:2026/3595,
      author = {Sitong Yuan and Hongbo Yu},
      title = {New Collision Attacks on {SHA}-512},
      howpublished = {Cryptology {ePrint} Archive, Paper 2026/3595},
      year = {2026},
      url = {https://eprint.iacr.org/2026/3595}
}
```
