---
title: '我将 GTA Online 的加载时间缩短了 70%（2021）'
date: 2026-12-16T00:41:57+08:00
draft: false
source: "Hacker News"
originalTitle: 'How I cut GTA Online loading times by 70%'
originalUrl: "https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/"
hnUrl: ""
points: 
comments: 
---

> GTA Online. [Infamous](https://www.reddit.com/r/gtaonline/comments/9vgo0g/how_the_fuck_are_20_minute_load_times_acceptable/) for its slow loading times. Having picked up the game again to finish some of the newer heists I was *shocked* (/s) to discover that it still loads just as slow as the day it was released 7 years ago.

GTA Online 因其缓慢的加载时间而[臭名昭著](https://www.reddit.com/r/gtaonline/comments/9vgo0g/how_the_fuck_are_20_minute_load_times_acceptable/)。为了完成一些较新的抢劫任务，我重新拾起这款游戏，却*震惊* (/s) 地发现，它仍然像 7 年前发布当天一样缓慢加载。

> It was time. Time to get to the bottom of this.

是时候了。是时候弄清这件事了。

> ## Recon

## 侦察

> First I wanted to check if someone had already solved this problem. Most of the results I found pointed towards anecdata about [how the game is so sophisticated](https://metro.co.uk/2017/11/01/why-does-gta-v-take-so-long-to-load-7041927/) that it needs to load so long, stories on how the [p2p network architecture](https://steamcommunity.com/app/271590/discussions/0/217690940938819317/) is rubbish (not saying that it isn’t), some elaborate ways of [loading into story mode and a solo session after that](https://gtaforums.com/topic/908000-fastest-way-to-load-into-gtao-single-player-first-or-straight-in/) and a couple of mods that allowed skipping the startup R\* logo video. Some more reading told me we could save a whopping 10-30 seconds with these combined!

首先，我想确认一下是否已经有人解决了这个问题。我找到的大多数结果都指向一些轶事数据，称[这款游戏如此复杂精密](https://metro.co.uk/2017/11/01/why-does-gta-v-take-so-long-to-load-7041927/)以至于需要如此长的加载时间；还有一些关于[p2p 网络架构](https://steamcommunity.com/app/271590/discussions/0/217690940938819317/)有多糟糕的说法（并不是说事实并非如此）；还有一些先[加载到故事模式，然后再进入单人会话](https://gtaforums.com/topic/908000-fastest-way-to-load-into-gtao-single-player-first-or-straight-in/)的复杂方法；以及几个可以跳过启动时 R\* 标志视频的模组。再多看一些资料后我发现，把这些方法结合起来居然能节省整整 10-30 秒！

> Meanwhile on my PC…

与此同时，在我的 PC 上…

> ## Benchmark

## 基准测试

```
Story mode load time:  ~1m 10s
Online mode load time: ~6m flat
Startup menu disabled, time from R* logo until in-game (social club login time isn't counted).

> Old but decent CPU:   AMD FX-8350
> Cheap-o SSD:          KINGSTON SA400S37120G
> We have to have RAM:  2x Kingston 8192 MB (DDR3-1337) 99U5471
> Good-ish GPU:         NVIDIA GeForce GTX 1070
> ```

老旧但性能尚可的 CPU：AMD FX-8350
廉价的 SSD：KINGSTON SA400S37120G
必备的 RAM：2x Kingston 8192 MB (DDR3-1337) 99U5471
性能还不错的 GPU：NVIDIA GeForce GTX 1070

> I know my setup is dated but what on *earth* could take 6x longer to load into online mode? I couldn’t measure any difference using the story-to-online loading technique [as others have found before me](https://www.reddit.com/r/gtaonline/comments/kycy7a/gtao_loading_times_using_different_methods/). Even if it did work the results would be down in the noise.

我知道我的配置已经过时了，但*到底*什么东西能让进入线上模式的加载时间长达 6 倍？我使用从故事模式加载到线上模式的技巧时没有测出任何差异[其他人此前也发现了这一点](https://www.reddit.com/r/gtaonline/comments/kycy7a/gtao_loading_times_using_different_methods/)。即使它确实有效，结果也会淹没在噪声之中。

> ## I Am (Not) Alone

## 我（不）孤单

> If [this poll](https://www.reddit.com/r/gtaonline/comments/ht4i56/your_average_online_loading_time/) is to be trusted then the issue is widespread enough to mildly annoy more than 80% of the player base. It’s been 7 years R\*!

如果 [这个投票](https://www.reddit.com/r/gtaonline/comments/ht4i56/your_average_online_loading_time/) 可信，那么这个问题已经波及广泛，足以轻微困扰超过 80% 的玩家群体。这都过去 7 年了，R\*！

> Looking around a bit to find who are the lucky ~20% that get sub 3 minute load times I came across [a](https://www.youtube.com/watch?v=RdCqDdjp6iU) [few](https://www.youtube.com/watch?v=pJzr3qfyCyg) [benchmarks](https://www.youtube.com/watch?v=RK7BUFx_NGk) with high-end gaming PCs and an online mode load time of about 2 minutes. I would ~~kill~~ *hack* for a 2 minute load time! It does seem to be hardware-dependent but something doesn’t add up here…

我稍微四处找了找，想看看那幸运的约 20% 加载时间不到 3 分钟的人是谁，结果发现了 [一](https://www.youtube.com/watch?v=RdCqDdjp6iU) [些](https://www.youtube.com/watch?v=pJzr3qfyCyg) [基准测试](https://www.youtube.com/watch?v=RK7BUFx_NGk)，这些测试使用的是高端游戏 PC，在线模式的加载时间约为 2 分钟。我愿意为了 2 分钟的加载时间 ~~杀人~~ *hack*！这似乎确实取决于硬件，但这里有些说不通……

> How come their story mode still takes near a minute to load? (The M.2 one didn’t count the startup logos btw.) Also, loading story to online takes them only a minute more while I’m getting about five more. I know that their hardware specs are a lot better but surely not 5x better.

为什么他们的故事模式加载还是要将近一分钟？（顺便说一下，用 M.2 的那台没有把启动 Logo 的时间算进去。）另外，从故事模式加载到线上模式，他们只需要多花一分钟，而我这边要多花大约五分钟。我知道他们的硬件配置好很多，但肯定没有好 5 倍。

> ## Highly accurate measurements

## 高精度测量

> Armed with such powerful tools as *the Task Manager* I began to investigate what resources could be the bottleneck.

借助 *the Task Manager* 这样的强大工具，我开始着手调查哪些资源可能是瓶颈。

![Can you smell it?](https://nee.lv/images/pasted-1.png)

> After taking a minute to load the common resources used for both story and online modes (which is near on par with high-end PCs) GTA decides to max out a single core on my machine for four minutes and do nothing else.

在花费一分钟加载故事模式和线上模式共用的资源之后（这几乎与高端 PC 持平），GTA 决定让我机器上的单个核心满负荷运行四分钟，而不做任何其他事情。

> Disk usage? None! Network usage? There’s a bit, but it drops basically to zero after a few seconds (apart from loading the rotating info banners). GPU usage? Zero. Memory usage? Completely flat…

磁盘使用率？没有！网络使用率？有一点，但几秒钟后基本降至零（除了加载轮播信息横幅）。GPU 使用率？零。内存使用率？完全平坦……

> What, is it mining crypto or something? I smell code. *Really bad code*.

什么，它在挖 crypto 之类的吗？我闻到了代码的味道。*真的很烂的代码*。

> ## Single thread-bound

## 单线程绑定

> While my old AMD CPU has 8 cores and it does pack a punch, it was made in the olden days. Back when AMD’s [single-thread performance](http://valid.x86.fr/bench/6u7sdy/1) was *way* behind Intel’s. This might not explain all of the load time differences but it should explain most of it.

虽然我的旧 AMD CPU 有 8 个核心，性能确实很强劲，但它毕竟是多年前的产品了。那时候 AMD 的 [单线程性能](http://valid.x86.fr/bench/6u7sdy/1) *远远* 落后于 Intel。这或许不能解释全部的加载时间差异，但应该能解释其中大部分原因。

> What’s odd is that it’s using up *just* the CPU. I was expecting vast amounts of disk reads loading up resources or loads of network requests trying to negotiate a session in the p2p network. But this? This is probably a bug.

奇怪的是，它占用的*只是* CPU。我原本预期的是大量的磁盘读取在占用资源，或者大量的网络请求试图在 p2p 网络中协商建立会话。但这种情况呢？这很可能是一个 bug。

> ## Profiling

## 性能分析

> Profilers are a great way of finding CPU bottlenecks. There’s only one problem - most of them rely on instrumenting the source code to get a perfect picture of what’s happening in the process. And I don’t have the source code. Nor do I need microsecond-perfect readings - I have 4 minutes’ worth of a bottleneck.

性能剖析工具是发现 CPU 瓶颈的绝佳方法。唯一的问题是，大多数性能剖析工具都依赖于对源代码进行插桩，以精确了解进程中正在发生的情况。而我没有源代码。我也不需要精确到微秒级别的读数——我有长达 4 分钟的瓶颈现象可供分析。

> Enter stack sampling: for closed source applications there’s only one option. Dump the running process’ stack and current instruction pointer’s location to build a calling tree in set intervals. Then add them up to get statistics on what’s going on. There’s only one profiler that I know of (might be ignorant here) that can do this on Windows. And it hasn’t been updated in over 10 years. It’s [Luke Stackwalker](http://lukestackwalker.sourceforge.net/)! Someone, please give this project some love:)

Stack sampling 登场：对于闭源应用而言，这也是唯一的选择。按设定的时间间隔，转储正在运行的进程的栈和当前指令指针的位置，以构建调用树。然后将这些采样累加起来，统计正在发生的情况。据我所知（也许是我孤陋寡闻了），只有一个 profiler 能在 Windows 上做到这一点。而且它已经超过 10 年没有更新了。它就是 [Luke Stackwalker](http://lukestackwalker.sourceforge.net/)！谁来给这个项目一些关爱吧:)

![The power of statistics compels you!](https://nee.lv/images/pasted-2.png)

> Normally Luke would group the same functions together but since I don’t have debugging symbols I had to eyeball nearby addresses to guess if it’s the same place. And what do we see? Not one bottleneck but two of them!

通常情况下，Luke 会将相同的函数分组在一起，但由于我没有调试符号，我只能目测附近的地址来猜测它们是否位于同一位置。而我们看到了什么？不是一个瓶颈，而是两个！

> ## Down the rabbit hole

## 深入兔子洞

> Having borrowed *my friend’s* completely legitimate copy of *the industry-standard disassembler* (no, I really can’t afford the thing… gonna learn to [ghidra](https://ghidra-sre.org/) one of these days) I went to take GTA apart.

在借到 *我朋友的* 一份完全合法的 *业界标准反汇编器* 副本之后（不，我真的买不起那玩意儿……总有一天要学会用 [ghidra](https://ghidra-sre.org/)），我就去拆解 GTA 了。

![Gibberish Galore](https://nee.lv/images/pasted-3.png)

> That doesn’t look right at all. Most high-profile games come with built-in protection against reverse engineering to keep away pirates, cheaters, and modders. Not that it has ever stopped them.

这看起来完全不对。大多数知名游戏都内置了防逆向工程保护，以将盗版者、作弊者和 Mod 制作者拒之门外。但这从来没有真正阻止过他们。

> There seems to be some sort of an obfuscation/encryption at play here that has replaced most instructions with gibberish. Not to worry, we simply need to dump the game’s memory while it’s executing the part we want to look at. The instructions have to be de-obfuscated before running one way or another. I had [Process Dump](https://github.com/glmcdona/Process-Dump) lying around, so I used that, but there are plenty of other tools available to do this sort of thing.

这里似乎存在某种混淆/加密机制，它已经将大多数指令替换成了乱码。不过不用担心，我们只需在游戏执行我们想要查看的那部分代码时转储其内存即可。无论如何，指令在运行之前都必须进行去混淆处理。我手头刚好有 [Process Dump](https://github.com/glmcdona/Process-Dump)，所以直接用了它，不过市面上还有很多其他工具可以完成这类任务。

> ## Problem one: It’s… strlen?!

## 问题一：它是…… strlen？！

> Disassembling the now-less-obfuscated dump reveals that one of the addresses has a label pulled out of somewhere! It’s `strlen`? Going down the call stack the next one is labeled `vscan_fn` and after that the labels end, tho I’m fairly confident it’s [`sscanf`](https://github.com/chakra-core/ChakraCore/blob/master/pal/src/safecrt/sscanf.c#L47).

对现在混淆程度较低的转储进行反汇编后发现，其中一个地址的标签不知从何处被提取了出来！是 `strlen`？沿调用栈向下，下一个的标签是 `vscan_fn`，再往后标签就没了，不过我相当确信它是 [`sscanf`](https://github.com/chakra-core/ChakraCore/blob/master/pal/src/safecrt/sscanf.c#L47)。

![A graph a day keeps the skeptics away](https://nee.lv/images/pasted-4.png)

> It’s parsing something. Parsing what? Untangling the disassembly would take forever so I decided to dump some samples from the running process using [x64dbg](https://x64dbg.com/). Some debug-stepping later it turns out it’s… JSON! They’re parsing JSON. A whopping **10 megabytes** worth of JSON with some **63k item entries**.

它正在解析某些东西。解析什么呢？理清反汇编代码将花费很长时间，所以我决定使用 [x64dbg](https://x64dbg.com/) 从正在运行的进程中转储一些样本。经过一番调试单步跟踪后，结果发现，原来是…… JSON！它们正在解析 JSON。一份高达 **10 megabytes** 的 JSON，包含约 **63k** 个条目。

```
...,
{
    "key": "WP_WCT_TINT_21_t2_v9_n2",
    "price": 45000,
    "statName": "CHAR_KIT_FM_PURCHASE20",
    "storageType": "BITFIELD",
    "bitShift": 7,
    "bitSize": 1,
    "category": ["CATEGORY_WEAPON_MOD"]
},
...
```

> What is it? It appears to be data for a “net shop catalog” according to some references. I assume it contains a list of all the possible items and upgrades you can buy in GTA Online.

这是什么？根据一些参考资料，这似乎是“net shop catalog”的数据。我推测它包含所有你可以在 GTA Online 中购买的物品和升级的列表。

> But 10 megs? That’s nothing! And using `sscanf` may not be optimal but surely it’s not that bad? Well…

但 10 MB？那根本不算什么！而且使用 `sscanf` 可能不是最优方案，但肯定不会那么糟吧？嗯……

![Ouch!](https://nee.lv/images/pasted-5.png)

> Yeah, that’s gonna take a while… To be fair I had no idea most `sscanf` implementations called `strlen` so I can’t blame the developer who wrote this. I would assume it just scanned byte by byte and could stop on a `NULL`.

是啊，这得花一段时间了……公平地说，我完全没想到大多数 `sscanf` 实现都会调用 `strlen`，所以我也不能责怪写这段代码的开发者。我原以为它只是逐字节扫描，遇到 `NULL` 就能停下来。

> ## Problem two: Let’s use a Hash- … Array?

## 问题二：让我们使用 Hash- … 数组？

> Turns out the second offender is called right next to the first one. They’re both even called in the same `if` statement as seen in this ugly decompilation:

原来，第二个“肇事者”就紧挨着第一个被调用。甚至两者都在同一个 `if` 语句中被调用，如下面这段难看的反编译代码所示：

![Beggar thy neighbour](https://nee.lv/images/pasted-6.png)

> All labels are mine, no idea what the functions/parameters are actually called.

所有标签都是我自己命名的，不知道这些函数 / 参数实际叫什么。

> The second problem? Right after parsing an item, it’s stored in an array (or an inlined C++ list? not sure). Each entry looks something like this:

第二个问题？在解析一个条目之后，它被存储在一个数组中（或者一个内联的 C++ 列表中？不确定）。每个条目看起来像这样：

```c
struct {
    uint64_t *hash;
    item_t   *item;
} entry;
```

> But before it’s stored? It checks the *entire* array, one by one, comparing the hash of the item to see if it’s in the list or not. With ~63k entries that’s `(n^2+n)/2 = (63000^2+63000)/2 = 1984531500` checks if my math is right. Most of them useless. You have unique *hashes* why not use a *hash map*.

但在存储之前呢？它会逐个检查 *整个* 数组，比较每一项的 hash，看看它是否已在列表中。有约 63k 条条目时，那就是 `(n^2+n)/2 = (63000^2+63000)/2 = 1984531500` 次检查，如果我的计算没错。其中大部分都是无用的。既然已有唯一的 *hashes*，为什么不用 *hash map* 呢？

![Oof!](https://nee.lv/images/pasted-7.png)

> I named it `hashmap` while reversing but it’s clearly `not_a_hashmap`. And it gets even better. The hash-array-list-thing is empty before loading the JSON. And all of the items in the JSON are unique! They don’t even *need* to check if it’s in the list or not! They even have a function to directly insert the items! Just use that! Srsly, WAT!?

我在逆向时把它命名为 `hashmap`，但它显然是 `not_a_hashmap`。而且还有更离谱的。在加载 JSON 之前，这个 hash-array-list-thing 是空的。而且 JSON 中的所有项都是唯一的！他们甚至*不需要*去检查它是否已经在列表中了！他们甚至还有一个可以直接插入这些项的函数！直接用那个不就行了！说真的，WAT！？

> ## PoC

## PoC

> Now that’s nice and all, but no one is going to take me seriously unless I test this so I can write a clickbait title for the post.

不错是挺不错的，但除非我先测试一下，然后才能给这篇文章起一个标题党的标题，否则没人会把我当回事。

> The plan? Write a `.dll`, inject it in GTA, [hook](https://github.com/TsudaKageyu/minhook) some functions,???, profit.

计划？编写一个 `.dll`，注入到 GTA 中，[hook](https://github.com/TsudaKageyu/minhook) 一些函数，???，获利。

> The JSON problem is hairy, I can’t realistically replace their parser. Replacing `sscanf` with one that doesn’t depend on `strlen` would be more realistic. But there’s an even easier way.

JSON 问题很棘手，我实际上无法替换他们的解析器。用一个不依赖 `strlen` 的实现来替换 `sscanf` 会更现实一些。但还有一种更简单的方法。

> - hook strlen
> - wait for a long string
> - “cache” the start and length of it
> - if it’s called again within the string’s range, return cached value

- 对 strlen 进行 hook
- 等待一个长字符串
- “缓存”其起始位置和长度
- 如果再次在该字符串范围内被调用，则返回缓存的值

> Something like:

像这样：

```c
size_t strlen_cacher(char* str)
{
  static char* start;
  static char* end;
  size_t len;
  const size_t cap = 20000;

> // if we have a "cached" string and current pointer is within it
>   if (start && str >= start && str <= end) {
>     // calculate the new strlen
>     len = end - str;

  // 如果我们有一个 "cached" 字符串且当前指针位于其内部
  if (start && str >= start && str <= end) {
    // 计算新的 strlen
    len = end - str;

> // if we're near the end, unload self
>     // we don't want to mess something else up
>     if (len < cap / 2)
>       MH_DisableHook((LPVOID)strlen_addr);

    // 如果接近末尾，则卸载自身
    // 我们不想破坏其他任何东西
    if (len < cap / 2)
      MH_DisableHook((LPVOID)strlen_addr);

> // super-fast return!
>     return len;
>   }

    // 超级快速返回！
    return len;
  }

> // count the actual length
>   // we need at least one measurement of the large JSON
>   // or normal strlen for other strings
>   len = builtin_strlen(str);

  // 计算实际长度
  // 我们需要至少对大型 JSON 进行一次测量
  // 或者对其他字符串使用正常的 strlen
  len = builtin_strlen(str);

> // if it was the really long string
>   // save it's start and end addresses
>   if (len > cap) {
>     start = str;
>     end = str + len;
>   }

  // 如果是特别长的字符串
  // 保存其起始和结束地址
  if (len > cap) {
    start = str;
    end = str + len;
  }

> // slow, boring return
>   return len;
> }
> ```

  // 缓慢、无聊的返回
  return len;
}
```

> And as for the hash-array problem, it’s more straightforward - just skip the duplicate checks entirely and insert the items directly since we know the values are unique.

而对于 hash-array 问题，则更为直接——完全跳过重复检查，直接插入元素，因为我们知道这些值是唯一的。

```c
char __fastcall netcat_insert_dedupe_hooked(uint64_t catalog, uint64_t* key, uint64_t* item)
{
  // didn't bother reversing the structure
  uint64_t not_a_hashmap = catalog + 88;

> // no idea what this does, but repeat what the original did
>   if (!(*(uint8_t(__fastcall**)(uint64_t*))(*item + 48))(item))
>     return 0;

  // 不知道这段代码的作用，但重复原始代码所做的事情
  if (!(*(uint8_t(__fastcall**)(uint64_t*))(*item + 48))(item))
    return 0;

> // insert directly
>   netcat_insert_direct(not_a_hashmap, key, &item);

  // 直接插入
  netcat_insert_direct(not_a_hashmap, key, &item);

> // remove hooks when the last item's hash is hit
>   // and unload the .dll, we are done here :)
>   if (*key == 0x7FFFD6BE) {
>     MH_DisableHook((LPVOID)netcat_insert_dedupe_addr);
>     unload();
>   }

  // 当命中最后一个条目的 hash 时移除 hooks
  // 并卸载 .dll，至此我们的工作就完成了 :)
  if (*key == 0x7FFFD6BE) {
    MH_DisableHook((LPVOID)netcat_insert_dedupe_addr);
    unload();
  }

> return 1;
> }
> ```

```
  return 1;
}
```

> Full source of PoC [here](https://github.com/tostercx/GTAO_Booster_PoC).

PoC 的完整源代码在[此处](https://github.com/tostercx/GTAO_Booster_PoC)。

> ## Results

## 结果

> Well, did it work then?

那，它成功了吗？

```
Original online mode load time:        ~6m flat
Time with only duplication check patch: 4m 30s
Time with only JSON parser patch:       2m 50s
Time with both issues patched:          1m 50s

> (6*60 - (1*60+50)) / (6*60) = 69.4% load time improvement (nice!)
> ```

(6*60 - (1*60+50)) / (6*60) = 69.4% 的加载时间提升（不错！）

> Hell yes, it did!:))

当然有！:))

> Most likely, this won’t solve everyone’s load times - there might be other bottlenecks on different systems, but it’s such a gaping hole that I have no idea how R\* has missed it all these years.

大概率这不会解决所有人的加载时间问题——不同的系统上可能还有其他瓶颈，但这个问题如此明显，我实在不明白 R* 这么多年来怎么会一直没有注意到它。

> ## tl;dr

## tl;dr

> - There’s a single thread CPU bottleneck while starting up GTA Online
> - It turns out GTA struggles to parse a 10MB JSON file
> - The JSON parser itself is poorly built / naive and
> - After parsing there’s a slow item de-duplication routine

- GTA Online 启动过程中存在单线程 CPU 瓶颈
- 原来 GTA 在解析一个 10MB 的 JSON 文件时非常吃力
- JSON 解析器本身实现得非常糟糕 / 过于简单粗暴，而且
- 解析完成后，还存在一个缓慢的物品去重例程

> ## R\* please fix

## R\* 请修复

> If this somehow reaches Rockstar: the problems shouldn’t take more than a day for a single dev to solve. Please do something about it:<

如果这条信息最终能传到 Rockstar：这些问题单个开发者一天内就能解决。请处理一下：

> You could either switch to a hashmap for the de-duplication or completely skip it on startup as a faster fix. For the JSON parser - just swap out the library for a more performant one. I don’t think there’s any easier way out.

你可以选择改用 hashmap 进行去重，或者在启动时直接跳过该步骤，作为一种更快速的修复方式。对于 JSON 解析器，直接换成性能更好的库就行了。我认为没有更简单的办法了。

> ty <3

谢谢 <3

> ## Small update

## 小更新

> I was expecting to get some attention but nowhere near this much! After reaching the top of [HN](https://news.ycombinator.com/item?id=26296339) this post has spread like wildfire! **Thank you for the overwhelming response:)**

我本以为能获得一些关注，但没想到会这么多！这篇文章在冲上 [HN](https://news.ycombinator.com/item?id=26296339) 首页后，就像野火一样迅速传播开来！**非常感谢大家的热烈回应 :)**

> I’ll do more writing if something interesting comes along, but don’t expect anything of this scale soon - there was a lot of luck involved.

如果有有趣的事情出现，我还会继续写，但不要指望我很快能写出这种规模的东西——这其中有很大的运气成分。

> A few people suggested spamming this post to Rockstar’s support - please don’t! I’m sure they’ve seen this by now. Continuing would only bog down support tickets for everyone else. Social media is fair game in my book tho.

有几个人建议把这篇帖子刷屏发给 Rockstar 的支持团队——请不要这样做！我相信他们现在肯定已经看到了。继续这样做只会拖慢其他人的支持工单。不过在我看来，在社交媒体上发是没问题的。

> Several HN comments suggested I add a donate button, as they would like to buy me a beer (thank you!) so I’m ~~placing a link in the footer~~.

几条 HN 评论建议我添加一个捐赠按钮，因为他们想请我喝杯啤酒（谢谢！），所以我 ~~正在页脚添加链接~~。

> Thank you for reading and all the support:)

谢谢您的阅读和所有支持:)

> ## Update 2021-03-15

## 更新 2021-03-15

> - Got confirmation from R\* that this is getting a fix soon
> - Just got awarded $10k through their H1 in-game bounty as an exception:)) (usually only for security issues)
> - Trying to figure out what’s a W8 and how to fill it (lol)
> - I did try asking for more technical details but they couldn’t say anything
> - Will do another benchmark on my same old setup as soon as the update is out, I’m sure their engineers won’t disappoint:)

- 已经得到 R* 的确认，这个问题很快就会修复
- 刚刚作为例外通过他们的 H1 游戏内赏金计划拿到了 $10k：))（通常只针对安全问题）
- 正在搞清楚 W8 是什么、该怎么填 (lol)
- 我试着问了更多技术细节，但他们什么也没法说
- 更新一出来，我就立刻用我那套老配置再跑一次基准测试，我相信他们的工程师不会让我失望:)

> ## Update 2021-03-16

## 更新 2021-03-16

> R\* [released the update](https://support.rockstargames.com/articles/360061161574/)! Downloaded it and got my first run results - same hardware, same measurement - from R\* logo to fully online.

R\* [发布了更新](https://support.rockstargames.com/articles/360061161574/)！下载后我得到了首次运行的结果 —— 相同硬件、相同测量方法 —— 从 R\* logo 到完全上线。

![upload successful](https://nee.lv/images/pasted-8.png)

> Fully fixed! t0st approves!

完全修复了！t0st 表示批准！

> Thanks again for all the coffees, and thanks to R\* for taking the time to look into this and the generous bounty!

再次感谢所有的咖啡，也感谢 R\* 花时间调查此事并给予慷慨的赏金！
