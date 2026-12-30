---
title: '从 Claude 中移除反欺诿测试'
date: 2026-12-30T10:26:40+08:00
draft: false
source: "Hacker News"
originalTitle: 'Removing a fraud prevention test from Claude'
originalUrl: "https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude"
hnUrl: ""
points: 
comments: 
---

> We've updated Claude Desktop to remove a recent fraud prevention test we ran across fewer than 10% of Free, Pro, Max, and Ultra accounts. We did not run this test on Team or Enterprise accounts. The test did not read your chats, documents, or anything you typed. Additionally, we are deleting the information collected as part of this test.

我们已更新 Claude Desktop，移除了最近针对 Free、Pro、Max 和 Ultra 账户中少于 10% 的账户运行的反欺诈测试。我们没有对 Team 或 Enterprise 账户运行此测试。该测试不会读取您的聊天记录、文档或您输入的内容。此外，我们正在删除此测试收集的信息。

> This test has been turned off for all users. Additionally, to remove the inactive code, update Claude Desktop to the [latest version](#h_aced00771d).

此测试已对所有用户停用。此外，要移除非活动代码，请将 Claude Desktop 更新至 [最新版本](#h_aced00771d)。

> Claude Desktop will automatically update, unless you use Linux or your organization manages your updates. If you use Linux and installed Claude with apt, run “sudo apt update && sudo apt upgrade” to get the latest version. If your organization manages your updates, ask your IT team to install it. You can also download updates at [claude.ai/download](https://claude.ai/download).

Claude Desktop 会自动更新，除非你使用 Linux 或你的组织管理更新。如果你使用 Linux 并通过 apt 安装 Claude，请运行 “sudo apt update && sudo apt upgrade” 以获取最新版本。如果你的组织管理更新，请向你的 IT 团队请求安装。你也可以在 [claude.ai/download](https://claude.ai/download) 下载更新。

> ## About this update

## 关于本次更新

> In recent months we observed a spike in account abuse, including concerted efforts to create fake accounts in bulk and resell them to people who've been banned or live in regions we don't support. In December 2026, we ran a test designed to help us better identify the accounts behind this activity and help keep your account secure.

在最近几个月，我们观察到账户滥用激增，包括有组织的大规模创建假账户并将其转售给已被禁言或居住在我们不支持的地区的人员。在 December 2026，我们进行了一项测试，旨在更好地识别背后的账户活动，并帮助保持您的账户安全。

> We've ended the test for everyone, are deleting the data we collected as part of it, and are removing the code from the app.

我们已结束针对所有人的测试，正在删除作为测试一部分收集的数据，并正在从应用中移除代码。

> Preventing fraud is important, but with this test we added code to our app that led to confusion about what data we were collecting, and why. While our intention was only to gather limited data that would help us prevent abuse, this code was broader than the test required, and could have allowed for access to data that we **did not** collect. We will find ways to be more transparent with users when conducting similar tests in the future.

防止欺诈很重要，但在此次测试中，我们在应用中添加了代码，导致人们对我们收集什么数据以及为何收集产生了困惑。尽管我们的初衷仅是收集有限数据，以帮助我们防止滥用，但这段代码的范围超出了测试所需，并可能允许访问我们**并未**收集的数据。我们将在未来进行类似测试时，寻找与用户更透明沟通的方式。

> ## What this means for you

## 这对你意味着什么？

> The test ran in Claude Desktop from December 15 to 27 and reached fewer than 10% of Free, Pro, Max and Ultra accounts using the app. It never ran on Team or Enterprise plans, API accounts, or Claude Code in the terminal. You may have been included if you used a personal plan, even on a work device.

该测试于 12 月 15 日至 27 日在 Claude Desktop 中运行，覆盖了使用该应用的 Free、Pro、Max 和 Ultra 账户中不到 10% 的用户。该测试从未在 Team 或 Enterprise 计划、API 账户或终端中的 Claude Code 上运行。如果你使用的是个人计划，即使是在工作设备上，也可能已被纳入测试范围。

> **What we collected as part of this test**

**本次测试中收集的内容**

> The details varied by device, but included:

细节因设备而异，但包括：

> - **Device identifiers:** Machine IDs, hardware serial numbers, and public keys from the computer's security chip (TPM). These were hashed (converted to a scrambled code) on your computer before the report was sent. The one exception is a public key that our app created, which we hashed before storing it.
> - **Hardware:** Processor, memory, graphics card, and disk model.
> - **System and security settings:** Operating system version, disk encryption status, and antivirus status.
> - **Network settings:** Connection type, including whether a VPN or proxy was in use.
> - **Region settings:** Time zone, language, and country.
> - **Device setup:** Whether the computer was accessed remotely or managed by an employer or school.
> - **Specific tools:** Whether certain tools were present, such as ones used to disguise a device.

- **设备标识符：** 计算机安全芯片（ TPM ）中的机器 ID、硬件序列号和公钥。它们在您电脑上之前被哈希处理（转换为混乱编码），发送报告前完成。唯一例外是我们应用创建的公钥，我们也在存储前对其进行了哈希处理。

- **硬件：** 处理器、内存、显卡及磁盘型号。

- **系统与安全设置：** 操作系统版本、磁盘加密状态以及防病毒状态。

- **网络设置：** 连接类型，包括是否使用了 VPN 或代理服务器。

- **区域设置：** 时区、语言和国家。

- **设备配置：** 电脑是否通过远程访问，或者由雇主或学校管理？

- **特定工具：** 是否存在某些工具，比如用于伪装设备的工具？

> **What we did not collect:** As part of this test, we did not read your chats, your documents, or anything you typed.

**我们未收集的内容：** 作为本次测试的一部分，我们未读取您的聊天记录、文档，也未读取您输入的任何内容。

> Updating your desktop app removes the inactive code from your device and we are deleting the data we collected during this test.

更新您的桌面应用将从您的设备中移除非活动代码，且我们正在删除在此次测试期间收集的数据。

> ## FAQ

## 常见问题

> ### Was my account included?

我的账户是否包含在内？

> The test ran on fewer than 10% of Free, Pro, Max and Ultra accounts using Claude Desktop between December 15 and 27. We are deleting the data collected as part of this test.

此测试于 12 月 15 日至 27 日期间，在不足 10% 的 Free、Pro、Max 和 Ultra 账户的 Claude Desktop 上运行。我们正在删除此次测试收集的数据。

> ### What version of Claude Desktop includes the reversal of the test code?

### Claude Desktop 的哪个版本包含测试代码的逆转？

> Version 20.3155.2 on the “stable” [release channel](https://support.claude.com/en/articles/10065433-install-claude-desktop#h_ac219b3bde) (the default channel). For the “latest” release channel, use version 20.9373.0 or higher. For the “[staggered](https://claude.com/docs/third-party/claude-desktop/updates#switch-to-a-slower-release-channel)” release channel, use 19.39161.8 or higher.

Version 20.3155.2 位于 “stable” [发布渠道](https://support.claude.com/en/articles/10065433-install-claude-desktop#h_ac219b3bde)（默认渠道）。对于 “latest” 发布渠道，请使用 20.9373.0 或更高版本。对于 “[staggered](https://claude.com/docs/third-party/claude-desktop/updates#switch-to-a-slower-release-channel)” 发布渠道，请使用 19.39161.8 或更高版本。

> ### Were Team or Enterprise accounts included?

团队或企业账户被包含在内吗？

> No. The test didn't run on Team, Enterprise, or API accounts. If you used a personal account on a work device, that personal account may have been included. The data collected as part of this test is being deleted.

否。测试未在 Team、 Enterprise 或 API 账户上运行。如果您在工作设备上使用了个人账户，则该个人账户可能已被包含。本次测试收集的数据正在被删除。

> ### Does this affect third-party installs or Claude for Government?

### 这是否会影响第三方安装还是 Claude for Government？

> No. This test never ran on [third-party Claude](https://claude.com/docs/third-party/claude-desktop/overview) nor [Claude for Government](https://claude.com/docs/government/overview).

不。此测试从未在 [third-party Claude](https://claude.com/docs/third-party/claude-desktop/overview) 也未在 [Claude for Government](https://claude.com/docs/government/overview) 运行过。

> ### Did you read my chats or documents?

### 你读过我的聊天或文档吗？

> No. The check didn't read your chats or the contents of your documents.

没有。该检查并未读取您的聊天记录或文档内容。

> ### Could this be used to control my computer?

这能用于控制我的电脑吗？

> No. The check only collected the information described above. It couldn't control your device.

否。该检查仅收集上述信息，无法控制您的设备。

> ### How do I make sure my data is deleted?

### 如何确保我的数据被删除？

> You don't need to do anything. We're deleting the data collected during this test, except in limited circumstances where we're legally required to keep it, in accordance with our [Privacy Policy](https://www.anthropic.com/legal/privacy).

我们无需您采取任何行动。我们将删除本次测试期间收集的数据，除非在极少数情况下我们根据我们的 [隐私政策](https://www.anthropic.com/legal/privacy) 在法律上被要求保留该数据。

> ### Does this affect the Claude app on my phone?

### 这会影响我手机上的 Claude 应用吗？

> Our iOS and Android apps also included code related to a similar test. Those are also turned off and no longer collecting data. We’re also deleting the associated data collected. Upcoming iOS and Android app updates will remove the related code from our mobile apps. You don't need to do anything right now. When the update is available, install it from the App Store or Google Play, or your phone will install it for you if automatic updates are on.

我们的 iOS 和 Android 应用也包含了与类似测试相关的代码。  
这些代码也已关闭，且不再收集数据。  
我们也正在删除已收集的相关数据。  
即将发布的 iOS 和 Android 应用更新将从我们的移动应用中移除相关代码。  
你目前无需做任何事。  
当更新可用时，请从 App Store 或 Google Play 安装它，或如果自动更新已开启，您的手机会为您安装。

> ### If I see a file named Umber Finch, is that a sign that my data has been collected?

如果我看到 Umber Finch 的文件，是否意味着我的数据已被收集？

> No. Having this file on your computer does not mean that the device check ran or that any data was collected. Claude Desktop created it when it asked our servers for permission to run the check, before collecting anything. For Team and Enterprise plans the check did not run. This test ran across fewer than 10% of Free, Pro, Max, and Ultra accounts.

不。在您的计算机上存在此文件，并不意味着设备检查已运行，或者收集了任何数据。 Claude Desktop 在向我们的服务器请求运行检查的权限时创建了该文件，此时尚未收集任何数据。 对于 Team 和 Enterprise 计划，检查未运行。 此测试在 Free、Pro、Max 和 Ultra 账户中的覆盖率低于 10%。
