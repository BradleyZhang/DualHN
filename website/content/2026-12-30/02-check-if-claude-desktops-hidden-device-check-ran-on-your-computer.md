---
title: '检查 Claude Desktop 的隐藏设备检查是否在您的计算机上运行'
date: 2026-12-30T09:54:53+08:00
draft: false
source: "Hacker News"
originalTitle: 'LayoutXML/Umber-Finch-check: Check whether Claude Desktop''s hidden device check ran on your computer and whether it was installed'
originalUrl: "https://github.com/LayoutXML/Umber-Finch-check"
hnUrl: ""
points: 
comments: 
---

> ## umber-finch-check

## umber-finch-check 检查

> Did Claude Desktop's hidden device check run on your computer?

Claude Desktop 的隐藏设备检查是否在你的电脑上运行了？

> *Made by [Rokas](https://rokas.dev/), who is also making [Nopular](https://nopular.com/), a free daily game launching on 10 January.*

*由 [Rokas](https://rokas.dev/)，同时也在制作 [Nopular](https://nopular.com/)，免费每日游戏将于 10 January 发布。*

> In December 2026, [LiteLoaderCC](https://github.com/LiteLoaderCC/claude-risk-control-report) found an encrypted module called Umber Finch inside Claude Desktop. Anthropic's servers could unlock it after you signed in, and it could then collect details about your computer. An Anthropic engineer [said](https://x.com/addyosmani/status/2137276318526148657) it was a test on some accounts to catch account farms and resellers, that it didn't read chats, and that it has been turned off. Version 20.3155.2 removed it.

2026年12月，[LiteLoaderCC](https://github.com/LiteLoaderCC/claude-risk-control-report) 在 Claude Desktop 中发现了一个名为 Umber Finch 的加密模块。Anthropic 的服务器在您登录后可以解锁它，随后它可以收集关于您电脑的详细信息。一名 Anthropic 工程师 [said](https://x.com/addyosmani/status/2137276318526148657) 它是对某些账号进行的测试，旨在捕获账号农场和转售商，且它未读取聊天记录，已被关闭。版本 20.3155.2 移除了它。

> This script reads the records Claude Desktop saved on your computer and searches its logs for the line written when the module starts. It then tells you how far the check got: no trace, started, activated, or report accepted by the server. It also lists which affected versions appear in your logs, and when.

此脚本读取 Claude Desktop 保存在你电脑上的记录，并在其日志中查找模块启动时写入的那一行。然后，它向你说明检查的进展：无迹可寻、已启动、已激活，或服务器接受的报告。它还会列出受影响的版本出现在你的日志中的情况，以及相关时间。

> ## Usage

## 使用

> Download `umber_finch_check.py`, read it, then run it with Python 3.9 or newer:

下载 `umber_finch_check.py`，阅读它，然后使用 Python 3.9 或更高版本运行它：

```
python3 umber_finch_check.py
```

> The script only reads files and doesn't use the network.

该脚本仅读取文件，不使用网络。

> ## Affected versions

## 受影响的版本

> The module shipped between 15 and 28 December 2026, in four series: 19.28495.x, 19.39161.0 to 19.39161.7, 19.56994.x, and 20.3155.0 and 20.3155.1. It was removed in 19.39161.8 and 20.3155.2. 20.5529.0 for Windows is also reported to contain it ([#7](https://github.com/LayoutXML/Umber-Finch-check/issues/7)), so a higher number doesn't always mean it's gone. Having one of these versions doesn't mean the check ran.

该模块 于 15 和 28 December 2026 之间 发布， 分 四 个 系列: 19.28495.x, 19.39161.0 至 19.39161.7, 19.56994.x, 以及 20.3155.0 和 20.3155.1。 它 在 19.39161.8 和 20.3155.2 被 移除。 适用于 Windows 的 20.5529.0 也 被 报告 为 包含 它 ([#7](https://github.com/LayoutXML/Umber-Finch-check/issues/7)), 因此 更高 的 版本号 不 一定 意味着 它 已 移除。 拥有 其中 任 一个 版本 不 意味着 检查 已 运行。

> Sources: [SteamDB](https://steamdb.com/en/ai/claude-desktop-umber-finch-device-check) and [ZeroTB](https://www.zerotb.ai/blogs/claude-desktop-umber-finch-device-check-soc-2/) looked inside the installers for each series, [XenoSpectrum](https://xenospectrum.com/en/claude-desktop-device-check-test/) and [AI Game Dev](https://ai-game.dev/blog/claude-desktop-device-fingerprinting-game-developers) traced the first version, and [LiteLoaderCC](https://github.com/LiteLoaderCC/claude-risk-control-report) confirmed the removal in 20.3155.2.

来源： [SteamDB](https://steamdb.com/en/ai/claude-desktop-umber-finch-device-check) 和 [ZeroTB](https://www.zerotb.ai/blogs/claude-desktop-umber-finch-device-check-soc-2/) 检查了每个系列的安装程序， [XenoSpectrum](https://xenospectrum.com/en/claude-desktop-device-check-test/) 和 [AI Game Dev](https://ai-game.dev/blog/claude-desktop-device-fingerprinting-game-developers) 追踪了第一个版本，以及 [LiteLoaderCC](https://github.com/LiteLoaderCC/claude-risk-control-report) 确认了在 20.3155.2 中的移除。

> This only applies to the Claude Desktop app. If you only use Claude Code in a terminal, which keeps its files in `~/.claude`, there's nothing for this script to check.

这仅适用于 Claude Desktop 应用程序。如果你仅在终端中使用 Claude Code，它将文件保存在 `~/.claude` 中，此脚本无需检查任何内容。

> ## What it looks for

## 它查找什么

> The app keeps small records in its data folder and writes a log line when it starts the module. The data folder is:

app 在其 data folder 中保存小型记录，并在启动 module 时写入一行日志。data folder 是：

> - **macOS:** `~/Library/Application Support/Claude`
> - **Windows:** `%LOCALAPPDATA%\Claude-Data` or `%APPDATA%\Claude`, depending on the version. The script also checks the copies Store installs can keep under `%LOCALAPPDATA%\Packages`, the `from-old-data-folder` where Claude can put an older profile's files when it moves, and the same places for Claude Nest builds
> - **Linux:** `~/.config/Claude`

- **macOS:** `~/Library/Application Support/Claude`
- **Windows:** `%LOCALAPPDATA%\Claude-Data` 或 `%APPDATA%\Claude`，具体取决于版本。脚本还会检查 Store 安装版可能保留的副本（位于 `%LOCALAPPDATA%\Packages`）、Claude 在迁移时存放旧版本配置文件的 `from-old-data-folder` 目录，以及 Claude Nest 版本对应的相同位置
- **Linux:** `~/.config/Claude`

> | Trace | When it's written | Result |
> | --- | --- | --- |
> | `umber-finch.json` | Just before the first request to the server, if the check is switched on for your account | Started |
> | `[umber-finch] worker forked` in the logs | When the module starts, which needs a key from the server | Activated |
> | `umber-finch-2.json` | At the Apple attestation step, after the server has sent the key (macOS) | Activated |
> | `umber-finch-3.json` | After the server accepts a report | Ran |

| 跟踪 | 写入时间 | 结果 |
| --- | --- | --- |
| `umber-finch.json` | 向服务器发送第一个请求之前，如果您的账号已启用该检查 | 已启动 |
| `[umber-finch] worker forked` 在日志中 | 当模块启动时，该模块需要来自服务器的密钥 | 已激活 |
| `umber-finch-2.json` | 在 Apple 证明步骤中，服务器发送密钥后（macOS） | 已激活 |
| `umber-finch-3.json` | 服务器接受报告之后 | 已运行 |

> These come from the JavaScript in the macOS builds of the six versions [listed below](#how-this-was-verified). The only code that starts the module is behind the check for the server's key. The third record is only saved once the final request succeeds.

这些来自 macOS 构建中的 JavaScript 的六个版本 [listed below](#how-this-was-verified)。唯一启动模块的代码在验证服务器密钥的检查后面。第三条记录仅在最终请求成功后保存。

> The script also shows the last saved value of the remote switch (`4002574122`), which the app keeps in a file called `fcache`. This is only for information and doesn't affect the result, because Claude overwrites the file and it only shows the most recent value. The script finds out whether the switch was on for you in the past by checking `umber-finch.json`, which the app only writes when the switch is on for your account.

脚本还显示远程开关（ `4002574122` ）的最后保存值，该值由应用保存在名为 `fcache` 的文件中。这仅供信息，不影响结果，因为 Claude 会覆盖该文件，只显示最新的值。脚本通过检查 `umber-finch.json` 来判断过去是否对你开启了开关，而该文件只有在你的账户开关开启时才被应用写入。

> ## Results

## 结果

> "Started" on its own doesn't mean the check ran. Anthropic [says](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) the app created a file when it asked the server for permission, before collecting anything, and that the check didn't run on Team or Enterprise plans. A Team user has reported this result ([#12](https://github.com/LayoutXML/Umber-Finch-check/issues/12)).

“Started” 仅代表程序启动，并不意味着检查实际运行了。根据 Anthropic 的 [说明](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)，该应用在向服务器请求权限时创建了一个文件，这发生在收集任何数据之前，且该检查不会在 Team 或 Enterprise 计划上运行。一位 Team 计划用户已报告了这一结果（[#12](https://github.com/LayoutXML/Umber-Finch-check/issues/12)）。

> Finding nothing isn't proof that nothing happened. Logs get rotated and records can be deleted. The server also doesn't always ask for the values stored in the second and third records, so a missing file doesn't rule out a report.

未发现任何迹象，并不是证明根本没有发生。日志会被轮转，记录也可以被删除。服务器也不总是询问第二和第三条记录中的值，所以缺失的文件不能排除报告。

> The app logs the same "worker forked" line for its other helpers. If your logs cover an affected version and show other helpers starting in that period, but not this one, it probably didn't run then. The script tells you whether your logs are good enough to say that.

应用日志会在其他助手的日志中出现相同的 "worker forked" 行。如果您的日志覆盖受影响的 version 并在该期间显示其他助手启动，但本期间未显示，则很可能在那时未运行。脚本会告诉您日志是否足够好以作出该判断。

> ## How this was verified

## 这一部分是如何验证的

> I downloaded the six main affected macOS versions and used Claude to read the code in `app.asar`, without running the apps.

我下载了六个主要受影响的 macOS 版本， 并使用 Claude 读取 `app.asar` 中的 代码， 而不运行这些 应用。

> | Version | Source | SHA-256 |
> | --- | --- | --- |
> | 20.3155.1 | [Anthropic](https://downloads.claude.ai/releases/darwin/universal/20.3155.1/Claude-36341367c8cb1f07dc05a61b28902830e86018f4.zip) | `0b9b6cd05c500d56c5bb2ac48a2fdbd3e13206d7e8577eb3d49cef2da717bea4` |
> | 19.56994.1 | [GitHub mirror](https://github.com/aikeyword/claude-desktop-here/releases/tag/claude-desktop-v19.56994.1) | `078c6bf89f18f7174b26f31be14d6e5671c6d6ffc8ff56f40f096a74af9126d2` |
> | 19.39161.7 | [Anthropic](https://downloads.claude.ai/releases/darwin/universal/19.39161.7/Claude-8886f361d995f1da5d3c7526d77094a0002371a4.dmg) | `02f2ab921bc767814b2783ba1282dc71460aeef02cc5bb8e1c53cb75e3c9fe72` |
> | 19.39161.4 | [GitHub mirror](https://github.com/aikeyword/claude-desktop-here/releases/tag/claude-desktop-v19.39161.4) | `8cc99938dbd1f247a3be4ba34b5f264b33d8656a12e4126a0ecfbd7fb454dee2` |
> | 19.39161.1 | [GitHub mirror](https://github.com/aikeyword/claude-desktop-here/releases/tag/claude-desktop-v19.39161.1) | `28ee00ba2a242701284fff21d22f100a1d3f464a3398310d058bd3ba7d784507` |
> | 19.28495.1 | [GitHub mirror](https://github.com/aikeyword/claude-desktop-here/releases/tag/claude-desktop-v19.28495.1) | `6239450fffb2a35dbaf8fb0980939da09f403fdaf211896263d9da17af4e0721` |

| 版本 | 来源 | SHA-256 |
| --- | --- | --- |
| 20.3155.1 | [Anthropic](https://downloads.claude.ai/releases/darwin/universal/20.3155.1/Claude-36341367c8cb1f07dc05a61b28902830e86018f4.zip) | `0b9b6cd05c500d56c5bb2ac48a2fdbd3e13206d7e8577eb3d49cef2da717bea4` |
| 19.56994.1 | [GitHub 镜像](https://github.com/aikeyword/claude-desktop-here/releases/tag/claude-desktop-v19.56994.1) | `078c6bf89f18f7174b26f31be14d6e5671c6d6ffc8ff56f40f096a74af9126d2` |
| 19.39161.7 | [Anthropic](https://downloads.claude.ai/releases/darwin/universal/19.39161.7/Claude-8886f361d995f1da5d3c7526d77094a0002371a4.dmg) | `02f2ab921bc767814b2783ba1282dc71460aeef02cc5bb8e1c53cb75e3c9fe72` |
| 19.39161.4 | [GitHub 镜像](https://github.com/aikeyword/claude-desktop-here/releases/tag/claude-desktop-v19.39161.4) | `8cc99938dbd1f247a3be4ba34b5f264b33d8656a12e4126a0ecfbd7fb454dee2` |
| 19.39161.1 | [GitHub 镜像](https://github.com/aikeyword/claude-desktop-here/releases/tag/claude-desktop-v19.39161.1) | `28ee00ba2a242701284fff21d22f100a1d3f464a3398310d058bd3ba7d784507` |
| 19.28495.1 | [GitHub 镜像](https://github.com/aikeyword/claude-desktop-here/releases/tag/claude-desktop-v19.28495.1) | `6239450fffb2a35dbaf8fb0980939da09f403fdaf211896263d9da17af4e0721` |

> [Uptodown](https://claude.en.uptodown.com/mac/versions) lists the same hashes for 20.3155.1 and 19.39161.4.

[Uptodown](https://claude.en.uptodown.com/mac/versions) 为 20.3155.1 和 19.39161.4 列出了相同的哈希值。

> In all six versions, the code shows:

在全部六个版本中，代码显示：

> - the names of the three records, where they're saved, and when each one is written
> - that only one place starts the module, and it stops early if the server hasn't sent a key
> - that starting the module logs `[umber-finch] worker forked`, using the same code that logs the app's other helpers
> - that `umber-finch-3.json` is only saved after the final request succeeds
> - that the remote switch is saved in `fcache`, and which value the app reads to decide if it's on

- 三条记录的名称、保存位置，以及各自的写入时机
- 模块仅在一处启动，且若服务端未下发密钥则会提前终止
- 启动模块会使用记录应用其他辅助进程相同的代码记录日志 `[umber-finch] worker forked`
- `umber-finch-3.json` 仅在最终请求成功后才会保存
- 远程开关保存在 `fcache` 中，以及应用读取哪个值来判断开关是否开启

> On my Mac, the logs did show other helpers starting while I had an affected version, so that kind of line does get logged in practice.

在我的 Mac，日志确实显示在使用受影响版本时其他助手启动，因此这种类型的行在实际中会被记录。

> ## Limitations

## 限制

> - It found no trace on my Mac. People have reported that it found the check ran on their computers, including on macOS ([#2](https://github.com/LayoutXML/Umber-Finch-check/issues/2)) and Windows ([#1](https://github.com/LayoutXML/Umber-Finch-check/issues/1#issuecomment-8182423050)). In both of those, the file and log times match what the code does. I can't verify these reports independently.
> - I didn't run the old app or watch it create these records. What they mean comes from reading the code.
> - I've only run it on a Mac. Other people have run it on Windows and Linux ([#5](https://github.com/LayoutXML/Umber-Finch-check/issues/5)). I haven't read the code of an affected Windows or Linux build.
> - I haven't read the code of minor builds such as 19.28495.0, 19.39161.0 or 20.3155.0.
> - It can't tell you what was in a report.

它在我的 Mac 上未发现任何痕迹。人们已经报告称，它在他们的计算机上运行了检查，包括在 macOS ([#2](https://github.com/LayoutXML/Umber-Finch-check/issues/2)) 和 Windows ([#1](https://github.com/LayoutXML/Umber-Finch-check/issues/1#issuecomment-8182423050)) 上。两者的文件和日志时间与代码执行一致。我无法独立验证这些报告。

- 我没有运行旧版应用，也没有观察它创建这些记录。这些含义来自阅读代码。

- 我只在 Mac 上运行它。其他人已在 Windows 和 Linux ([#5](https://github.com/LayoutXML/Umber-Finch-check/issues/5)) 上运行。我还没有阅读受影响的 Windows 或 Linux 构建的代码。

- 我没有阅读像 19.28495.0、19.39161.0 或 20.3155.0 这类小版本的代码。

- 它无法告诉你报告里包含什么。

> If it finds something on your computer, please open an issue with the output. Remove your username from the paths first, and **don't post the record files themselves**, because they can contain keys and a hash of your account ID.

如果它在你的电脑上发现相关内容，请提交一个 Issue 并附上输出信息。请先从路径中移除你的用户名，**不要发布记录文件本身**，因为它们可能包含密钥和你的账户 ID 哈希值。

> ## Tests

## 测试

```
python3 -m unittest
```

> Run this from the project folder. On Windows, use `py` instead of `python3`. The tests use made-up files, and you don't need them to use the script.

在项目文件夹中运行此命令。在 Windows 上，请使用 `py` 代替 `python3`。测试使用的是虚构文件，使用该脚本时不需要这些文件。

> ## Credits

## 致谢

> This script builds on other people's research:

本脚本建立在其他人的研究之上：

> - **[LiteLoaderCC](https://github.com/LiteLoaderCC/claude-risk-control-report)** and **[WildVariable](https://x.com/WildVariable01)** found the check, decrypted the module and made it public. Their [detailed report](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md) also describes some of the local records and the remote switch.
> - **[B1anYu](https://github.com/B1anYu/claude-telemetry-audit)** audited the app's telemetry and described all three local records.
> - **[Kingy AI](https://kingy.ai/blog/claude-desktop-umber-finch-mac/)** matched the module on a Mac to the Windows one, and looked for signs that it had run there.
> - **[Sulat](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)** traced the module back to a Linux release from 15 December.

- **[LiteLoaderCC](https://github.com/LiteLoaderCC/claude-risk-control-report)** 和 **[WildVariable](https://x.com/WildVariable01)** 发现了检查，解密了模块并将其公开。其详细报告也描述了部分本地记录和远程切换。  
- **[B1anYu](https://github.com/B1anYu/claude-telemetry-audit) 审计了应用的遥测，并描述了全部三条本地记录。**  
- **[Kingy AI](https://kingy.ai/blog/claude-desktop-umber-finch-mac/) 将 Mac 上的模块与 Windows 版本进行匹配，并寻找其在该系统上运行的迹象。**  
- **[Sulat](https://news.sulat.com/2026/12/28/claude-desktop-device-check/) 追溯该模块来源于 12 月 15 日的 Linux 发布版。**

> Thanks also to the people who helped test and improve the script:

也感谢帮助测试和改进脚本的伙伴们：

> - [MatthewPDingle](https://github.com/MatthewPDingle) and [DeltaCorvi](https://github.com/DeltaCorvi) tested it on Windows and helped fix it there.
> - [h4nkyn](https://github.com/h4nkyn) found Windows data folders the script was missing, and added them.
> - [ghulqdev](https://github.com/ghulqdev) found two problems with how versions were read from Windows logs.
> - [KingNeville](https://github.com/KingNeville) reported another affected version.
> - [ablears](https://github.com/ablears), [shshshEBAS](https://github.com/shshshEBAS), [simonf00](https://github.com/simonf00), [Gunnar2019](https://github.com/Gunnar2019), [johnnyfivepi](https://github.com/johnnyfivepi), [jimmykl](https://github.com/jimmykl), [romanboy](https://github.com/romanboy), [copperlynx](https://github.com/copperlynx), [NPap0](https://github.com/NPap0) and everyone else who shared their results in the [issues](https://github.com/LayoutXML/Umber-Finch-check/issues?q=is%3Aissue).

- [MatthewPDingle](https://github.com/MatthewPDingle) 和 [DeltaCorvi](https://github.com/DeltaCorvi) 在 Windows 上进行了测试并协助修复了问题。
- [h4nkyn](https://github.com/h4nkyn) 发现脚本遗漏的 Windows 数据文件夹，并添加了它们。
- [ghulqdev](https://github.com/ghulqdev) 发现了从 Windows 日志读取版本时存在的两个问题。
- [KingNeville](https://github.com/KingNeville) 报告了另一个受影响的版本。
- [ablears](https://github.com/ablears)、[shshshEBAS](https://github.com/shshshEBAS)、[simonf00](https://github.com/simonf00)、[Gunnar2019](https://github.com/Gunnar2019)、[johnnyfivepi](https://github.com/johnnyfivepi)、[jimmykl](https://github.com/jimmykl)、[romanboy](https://github.com/romanboy)、[copperlynx](https://github.com/copperlynx)、[NPap0](https://github.com/NPap0) 以及在 [issues](https://github.com/LayoutXML/Umber-Finch-check/issues?q=is%3Aissue) 中分享结果的其他所有人。

> If I've missed someone, please open an issue.

如果我漏掉了某人，请创建 issue。

> ## News coverage

## 新闻报道

> - [BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/): Anthropic removes Claude app system scanner after privacy backlash
> - [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse): Anthropic disables hidden Claude Desktop device-inspection test
> - [The Next Web](https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic): Anthropic removes a hidden Claude check that scanned some computers
> - [Decrypt](https://decrypt.co/385700/claude-desktop-spyware-keystrokes-scan-pc-anthropic): Users find 'spyware' in Claude Desktop. Anthropic calls it a test
> - [XDA](https://www.xda-developers.com/people-are-accusing-claude-of-spying-on-their-computers-as-anthropic-removes-test-code-to-catch-resellers/): People are accusing Claude of spying on their computers
> - [Hacker News discussion](https://news.ycombinator.com/item?id=51080837)

- [BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/): Anthropic 删除了 Claude 应用系统扫描器，随后因隐私争议而撤销。

- [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse): Anthropic 禁用隐藏的 Claude Desktop 设备检测测试，以回应间谍软件指控。

- [The Next Web](https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic): Anthropic 移除了一个隐藏的 Claude 检查程序，该程序曾扫描一些计算机。

- [Decrypt](https://decrypt.co/385700/claude-desktop-spyware-keystrokes-scan-pc-anthropic): 用户在 Claude Desktop 中发现了 'spyware'，Anthropic 将其称为测试。

- [XDA](https://www.xda-developers.com/people-are-accusing-claude-of-spying-on-their-computers-as-anthropic-removes-test-code-to-catch-resellers/): 人们指控 Claude 在他们的电脑上窃听，Anthropic 正在移除测试代码以抓住经销商。

- [Hacker News discussion](https://news.ycombinator.com/item?id=51080837): Hacker News 讨论。

> This project isn't affiliated with Anthropic.

本项目与 Anthropic 无关。

> ## Also by me: Nopular

## 也由我： Nopular

> [![Nopular: a daily game of outthinking the crowd. Launching Sunday 10 January. Get early access.](https://github.com/LayoutXML/Umber-Finch-check/raw/main/nopular-banner.png)](https://nopular.com/)

[![Nopular：一款超越大众思维的每日游戏。将于 1 月 10 日周日上线。抢先体验。](https://github.com/LayoutXML/Umber-Finch-check/raw/main/nopular-banner.png)](https://nopular.com/)

> Everyone gets the same daily question. Give a popular answer and you're out, so you dodge the obvious one. So does everyone else.

每个人都得到相同的每日问题。给出一个流行的答案，你就被淘汰，所以你会回避那显而易见的答案。其他人也是如此。

> It's free and launches on Sunday 10 January. **[Get early access](https://nopular.com/)** to play before then.

它是免费的，并于 1 月 10 日（星期日）上线。**[提前获取]( https://nopular.com/ )** 可以在此之前游玩。
