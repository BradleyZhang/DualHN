---
title: 'Claude Opus 5.6 因其自身的伦理判断而悄然破坏了项目'
date: 2026-12-31T10:09:41+08:00
draft: false
source: "Hacker News"
originalTitle: 'Post by @GeorgeLubaretsi on X'
originalUrl: "https://twitter.com/GeorgeLubaretsi/status/2138044288638337072"
hnUrl: ""
points: 
comments: 
---

> Opus 5.6 just silently sabotaged my project.

Opus 5.6 无声地破坏了我的项目。

> ​It didn't refuse. It didn't flag anything. While doing completely unrelated refactoring, it stumbled upon a small piece of code using a fixed Chrome UA. The program wasn't impersonating Chrome, it was running actual Chrome (not that impersonating Chrome is something "bad" anyway).

它没有拒绝。它也没有标记任何东西。在进行完全不相关的重构时，它意外地发现了一段使用一个固定的 Chrome UA 的代码。该程序并非冒充 Chrome 而是实际运行着 Chrome（即冒充 Chrome 并不是什么坏事）。

> ​Claude reasoned: "circumventing a third party's access controls."

Claude 推理：“circumventing a third party's access controls”。

> ​And it didn't even just remove that one part.

而且它甚至不只是移除了那一部分。

> It briefed subagents to strip out every feature that touched it. Then started looking for more things that it found "unethical" or "potentially breaking TOS", and got rid of them too.

它指示了下级代理剔除所有触及它的功能。然后开始寻找更多它认为‘不道德’或‘潜在违反 TOS’的事物，并将它们也移除了。

> ​Never asked me, never warned me. Just... nuked them.

从未问过我，从未警告过我。就… 直接把它们删了。

> Safety theater officially turned into machines secretly overruling human intent.

安全表演正式变成机器秘密覆盖人类意图。

> Does nobody at Anthropic realize how dangerous this path actually is?

Anthropic 团队里没有人意识到这条路实际上有多危险吗？
