---
title: 'Dav1d 1.6.0 康德'
date: 2026-12-28T11:50:21+08:00
draft: false
source: "Hacker News"
originalTitle: 'dav1d 1.6.0 Concorde'
originalUrl: "https://jbkempf.com/blog/2026/dav1d-1.6.0/"
hnUrl: ""
points: 
comments: 
---

> ## Faster than Sonic, Concorde

## 更快 than Sonic, Concorde

> We just released **dav1d 1.6.0**, the first release of the **Concorde** series.

我们刚刚发布了 **dav1d 1.6.0**，这是 **Concorde** 系列的首个版本。

> For those who don’t know, **[dav1d](https://code.videolan.org/videolan/dav1d)** is the [AV1](https://jbkempf.com/blog/tag/av1/) decoder of the [VideoLAN](https://jbkempf.com/blog/tag/VideoLAN/) community: small, fast, portable and correct. It is used in [VLC](https://jbkempf.com/blog/tag/VLC/), [FFmpeg](https://jbkempf.com/blog/tag/FFmpeg/), the browsers, and in a lot of phones.

对于不了解的人 **[dav1d](https://code.videolan.org/videolan/dav1d)** 是 [AV1] 解码器，属于 [VideoLAN] 社区：小、快、便携且准确。它被用于 [VLC]、[FFmpeg]、主流浏览器以及许多手机。

> Yes, the series is named after the plane. After Road Runner and [Sonic](https://jbkempf.com/blog/2025/dav1d-1.5/), we could not find a faster animal.:D

是的，这部系列是以飞机命名的。 Road Runner 和 [Sonic](https://jbkempf.com/blog/2025/dav1d-1.5/) 之后，我们找不到更快的动物了.:D

> Less than a month ago, [1.5.5](https://jbkempf.com/blog/2026/dav1d-1.5.5/) was mostly about assembly. This one is mostly about C, and notably about **threading**: **137 commits**, from 8 contributors, and more than 100 of those are from **Henrik Gramner**.

不到一个月前 [1.5.5](https://jbkempf.com/blog/2026/dav1d-1.5.5/) 它主要关于汇编。本文主要关于 C 语言，特别是关于 **线程**：**137 个提交**，来自 8 位贡献者，其中超过 100 来自 **Henrik Gramner**。

> ## Too many threads, not enough work

## 线程过多，工作不足

> A bit of history first. At the beginning, dav1d had 3 different ways of using threads: on the frames, on the tiles and on the filters, and you had to tune them yourself. In 1.0, we merged all that in one single pool: every frame is cut in a lot of small tasks, and the threads take the next one that is ready. You give the number of threads, and that’s all.

首先，简要回顾历史。起初，dav1d 有 3 种不同的线程使用方式：在 frames 上、在 tiles 上和在 filters 上，你需要自己进行调优。在 1.0 版本中，我们将所有这些合并到一个单一的线程池中：每个 frame 被切分成许多小任务，线程会获取下一个就绪的任务。你只需指定线程数量，就全部完成了。

> This works very well, except for one thing.

这很有效，除了一个问题之外。

> In 1.5.5, every time a thread took a task, it woke up another thread. That one took the lock, looked at the queue, found nothing to do most of the time, and went back to sleep.

在 1.5.5 中，每当线程获取任务时，它都会唤醒另一个线程。该线程获取锁，查看队列，大多数时候发现无事可做，于是重新进入休眠。

> With 4 threads, nobody cares. With 64, the threads spend a lot of their time fighting for the same lock.

使用 4 个线程时，没人关心。使用 64 个线程时，线程花了大量时间争抢同一个锁。

> In 1.6.0, Henrik reworked the scheduler to be **mostly lock-free**. We only wake up a thread when there is some work for it, the pending tasks are in a lock-free stack, the mutex per frame is gone, and the memory ordering is explicit everywhere.

在 1.6.0 版本中， Henrik 重新设计了调度器，使其 **大部分是无锁的**。 我们只有在线程有工作时才唤醒它，待处理任务位于一个无锁栈，每个帧的互斥锁已被移除，并且内存顺序在所有地方都显式地表达。

> With 64 threads, this gives **20 times fewer** context switches.

使用 64 线程，这将导致 **20 倍** 更少的上下文切换。

> And is it faster? This is the decoding speed on a 1080p clip, before and after the new scheduler:

而且它更快吗？这是 1080p 片段的解码速度，在新调度器之前和之后：

> [![Decoding speed by number of threads: with 64 threads, about 1,500 fps before and 2,120 fps after the new scheduler](https://jbkempf.com/medias/dav1d-1.6.0/throughput.svg)](https://jbkempf.com/medias/dav1d-1.6.0/throughput.svg)

[![解码速度按线程数：使用64线程时，约 1,500 fps 之前，以及新调度器后 2,120 fps](https://jbkempf.com/medias/dav1d-1.6.0/throughput.svg)](https://jbkempf.com/medias/dav1d-1.6.0/throughput.svg)

> *Decoding speed by number of threads, before and after the new scheduler.*

*解码速度按线程数，在新调度器之前和之后*

> Before, the speed almost stopped growing after 12 threads, and went down after 32. Now, it keeps growing, and it never goes down.

之前，速度在 12 个线程后几乎不再增长，并在 32 个线程后下降。现在，它一直持续增长，从不下降。

> With 32 threads, this is about **12% faster**. With 64, about **40% faster**. And if you only have 4 or 8 threads, you still get 2 to 3%, for free.

使用 32 线程时，这大约**快 12%**。使用 64 线程时，大约**快 40%**。而如果你只有 4 或 8 个线程，仍然可以免费获得 2% 到 3% 的提升。

> Victorien Le Couviour--Tuffet, who wrote the thread pool of 1.0 with Ronald, also simplified the way the frames are tracked, and fixed the order in which they are scheduled.

Victorien Le Couviour--Tuffet 曾与 Ronald 一起编写了 1.0 的线程池，他还简化了帧的跟踪方式，并修正了它们的调度顺序。

> ## Two passes

## 两次遍历

> We also moved some work around.

我们也移动了一些工作。

> With frame threading, a frame is decoded in two passes. The first one is the *entropy decoding*: reading the bits, to know what is in every block. The second one is the *reconstruction*: creating the pixels.

在帧线程中，帧分两次解码。第一次是 *entropy decoding*，读取比特，以知晓每个块中包含什么。第二次是 *reconstruction*，创建像素。

> The second pass can run on many frames at the same time. But the first one needs the result of the previous frame, so it is almost serial, and this is the bottleneck. And this is where we were creating the masks of the loop filter, for no good reason. In 1.6.0, they are created in the second pass:

第二次 pass 可以并行处理许多帧。但第一次 pass 需要获取上一步帧的结果，因此几乎是串行执行，这就是主要瓶颈。这正是我们之前为了循环滤波器创建掩码而做出的不必要之举。在 1.6.0 中，它们是在第二次 pass 中创建的：

> [![Frame threading: in 1.5.5 the loop filter masks delay the next frame, in 1.6.0 they do not](https://jbkempf.com/medias/dav1d-1.6.0/frame-threading.svg)](https://jbkempf.com/medias/dav1d-1.6.0/frame-threading.svg)

![帧线程： 在 1.5.5 中，loop filter 会掩蔽下一帧的延迟，在 1.6.0 中它们不再](https://jbkempf.com/medias/dav1d-1.6.0/frame-threading.svg)(https://jbkempf.com/medias/dav1d-1.6.0/frame-threading.svg)

> *The loop filter masks move from the first pass to the second one.*

*循环滤波器的掩码从第一次通过移动到第二次。*

> The next frame can start earlier. This is a small change in the code, but the more cores you have, the more it matters.

下一帧可以更早开始。这是代码中的一处小改动，但你拥有的核心越多，这项改动就越重要。

> We also fixed a few rare bugs in the scheduling, that could stall or deadlock the decoder. Those were not fun to find.

我们还修复了调度中少数罕见的 Bug，这些 Bug 可能导致解码器停滞或死锁。找到它们并不容易。

> ## Less memory

## 更少内存

> With frame threading, we need to keep the information of every block between the two passes. Until now, we kept one full structure for every 4x4 block, even when one block was covering a large part of the picture. Not very smart.

使用 frame threading 时，我们需要在两个 pass 之间保留每个块的信息。到目前为止，我们为每个 4x4 block 保留一个完整的结构，即使某个块覆盖了画面的大部分区域。这并不聪明。

> Now, the blocks are packed one after the other, in 8, 16 or 24 bytes, and this buffer is **4 times smaller**. The palettes, the loop filter levels and the CDFs also got their diet.

现在，块紧密排列，大小为 8、16 或 24 bytes，该缓冲区 **小了 4 倍**。调色板、环路滤波器级别和 CDFs 也进行了瘦身。

> Most of the memory is still the pictures themselves, so don’t expect miracles. But Henrik measured between 6% and 17% less memory in 1080p:

大多数内存仍然是图片本身，所以不要指望奇迹。但 Henrik 在 1080p 上测得内存减少了 6% 到 17%:

> [![Peak memory saved with frame threading: 6% to 17% in 1080p, 4% to 13% in 4K, 2.5% to 11% in 8K](https://jbkempf.com/medias/dav1d-1.6.0/memory.svg)](https://jbkempf.com/medias/dav1d-1.6.0/memory.svg)

[![使用帧线程时的峰值内存节省：1080p 6% 至 17%，4K 4% 至 13%，8K 2.5% 至 11%](https://jbkempf.com/medias/dav1d-1.6.0/memory.svg)](https://jbkempf.com/medias/dav1d-1.6.0/memory.svg)

> *Peak memory saved with frame threading, by resolution.*

*峰值内存通过帧线程节省， 由分辨率决定。*

> And less memory means fewer cache misses, so this is also 2 to 3% faster, on a Ryzen 7950X.

而且，内存占用更少意味着缓存未命中更少，因此在 Ryzen 7950X 上也快 2% 到 3%。

> ## Of course, some assembly

## 当然，一些组装

> On **[x86](https://jbkempf.com/blog/tag/x86/)**, Ronald S. Bultje removed the gathers from the AVX2 film grain. They are slow on many CPUs, so slow that our AVX2 code was slower than the SSSE3 one! With simple loads, those functions are now around **2 to 3 times faster**. Timothy Herchen optimized the computation of the inter masks and the palettes, and removed some stalls in the entropy decoder.

在 [x86](https://jbkempf.com/blog/tag/x86/) Ronald S. Bultje 删除了 AVX2 电影颗粒中的 gathers。 它们在许多 CPU 上很慢，慢到我们的 AVX2 代码比 SSSE3 更慢！通过简单的加载，这些函数现在大约快 2 到 3 倍。 Timothy Herchen 优化了 inter masks 和 palettes 的计算，并移除了 entropy decoder 中的若干 stalls。

> On **[ARM64](https://jbkempf.com/blog/tag/ARM/)**, Arpad Panyik made the film grain a lot faster on the big cores. For the small ones, in 10-bit, the motion compensation now prefetches the reference frames, thanks to Andreas Pastor. This matters a lot on in-order cores, like the Cortex-A53 and A55, which are in a ton of cheap phones and TVs:

在 **[ARM64](https://jbkempf.com/blog/tag/ARM/)**, Arpad Panyik 让 film grain 在大核上运行得更快。对于小核，在 10-bit 中，motion compensation now prefetches the reference frames, 多亏 Andreas Pastor。这在 in-order 核心上意义重大，如 Cortex-A53 和 A55，广泛应用于大量廉价手机和电视中：

> [![Decoding time saved in 10-bit with 4 threads: 24% and 11% on Cortex-A53, 31% and 20% on Cortex-A55](https://jbkempf.com/medias/dav1d-1.6.0/arm-in-order.svg)](https://jbkempf.com/medias/dav1d-1.6.0/arm-in-order.svg)

[![使用 4 线程在 10-bit 下节省的解码时间：Cortex-A53 上为 24% 和 11%，Cortex-A55 上为 31% 和 20%](https://jbkempf.com/medias/dav1d-1.6.0/arm-in-order.svg)](https://jbkempf.com/medias/dav1d-1.6.0/arm-in-order.svg)

> *Decoding time saved in 10-bit, with 4 threads.*

*解码时间在 10 位 时节省，使用 4 个 线程。*

> This is on the full decoding, not on one function. On the big cores, you will not see much of a difference on this one.

这在全解码中，而不是在一个函数上。在大核心上，在这一项上你不会看到明显的差别。

> Andreas also made us skip CDEF completely on the frames that don’t use it, and the loop filter when there is no edge to filter.

Andreas 还让我们在不使用 CDEF 的帧上完全跳过 CDEF，并在没有边缘需要滤波时跳过环路滤波器。

> ## Fixes

## 修复

> There are a lot of fixes in this release. The main ones:

本次发布包含大量修复。主要包括：

> - the output of the spatial layers is now correct, even without temporal delimiters,
> - all the decoding errors are now reported, with the right data props,
> - a crash on 32-bit x86, mostly on Windows, in high bit-depth,
> - a few out-of-bounds accesses, with negative strides,
> - if you use your own picture allocator, giving different strides to similar pictures is now an error, and not an out-of-bounds access,
> - the frames that are larger than what the sequence header says are now rejected.

- 空间层的输出现在是正确的，即使没有时间分隔符。
- 所有解码错误现在都已报告，并附带正确的数据属性。
- 在 32 位 x86 系统上（主要在 Windows）的高比特深度下出现崩溃。
- 有少数越界访问，步长为负。
- 如果你使用自己的图片分配器，对相似图片提供不同的步长现在是错误，而不是越界访问。
- 超过序列头信息所述大小的帧现在被拒绝。

> And, after 8 years, the `dav1d` command line finally has a `--help`:)

而且，8年后， `dav1d` 命令行 终于有了 `--help` :)

> ## What’s next?

## 接下来是什么？

> I wrote that dav1d was in maintenance mode. Well, yes and no. Most of our work is now on [dav2d](https://jbkempf.com/blog/2026/dav2d/), and what we learn on one is useful for the other. But AV1 will be there for a very long time, so dav1d will be too.

我写道， dav1d 处于维护模式。 嗯，是的，也不是。 我们现在大部分工作都在 [dav2d]( https://jbkempf.com/blog/2026/dav2d/) 上，而在一个上学到的东西对另一个很有用。 但 AV1 将会在很长一段时间里存在，所以 dav1d 也会如此。

> ## Thanks

## 谢谢

> Most of this release was done by **Henrik Gramner**. Huge thanks to him, and to Andreas Pastor, Ronald S. Bultje, Victorien Le Couviour--Tuffet, Arpad Panyik, Timothy Herchen and Martin Storsjö.

本次发布版的大部分工作由 **Henrik Gramner** 完成。特别感谢他，以及 Andreas Pastor、Ronald S. Bultje、Victorien Le Couviour--Tuffet、Arpad Panyik、Timothy Herchen 和 Martin Storsjö。

> The complete list of changes is in the [NEWS](https://code.videolan.org/videolan/dav1d/-/blob/master/NEWS).

完整的变更列表位于 [NEWS](https://code.videolan.org/videolan/dav1d/-/blob/master/NEWS) 中。

> Enjoy 1.6.0. Patches welcome, as usual.:)

享受 1.6.0。欢迎提交补丁，如往常一样：)

> *From VideoLAN, with love.*

*来自 VideoLAN，带着爱。*

> *Note: the decoding speed is from the [merge request](https://code.videolan.org/videolan/dav1d/-/merge_requests/2040) of the new scheduler, the memory numbers from Henrik’s [merge request](https://code.videolan.org/videolan/dav1d/-/merge_requests/2085), and the film grain and ARM ones from the commits of Ronald and Andreas. Your machine will give you different numbers, hopefully better ones: try it, and tell us!*

*注：解码速度数据来自新调度器的[合并请求](https://code.videolan.org/videolan/dav1d/-/merge_requests/2040)，内存数据来自 Henrik 的[合并请求](https://code.videolan.org/videolan/dav1d/-/merge_requests/2085)，胶片颗粒和 ARM 相关数据则来自 Ronald 和 Andreas 的提交。你的机器上得到的数字可能会有所不同，希望会更好：不妨一试，并告诉我们！*
