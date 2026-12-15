---
title: '我被黑客攻击了，现在更加重视本地安全'
date: 2026-12-16T01:04:24+08:00
draft: false
source: "Hacker News"
originalTitle: 'How I got hacked and now treat local security with more care'
originalUrl: "https://mrlokans.work/posts/towards-a-more-secure-local-environment/"
hnUrl: ""
points: 
comments: 
---

> ## The email

## 电子邮件

> I was hacked recently.

我最近被黑客攻击了。

> One day I woke up to an OpenAI email notification, telling me that there was suspicious activity in my account.

有一天，我醒来后收到一封 OpenAI 的邮件通知，告知我的账户存在可疑活动。

![Worrying notification](https://mrlokans.work/posts/towards-a-more-secure-local-environment/images/worrying-notification.png)

> It’s the kind of notification where you go, oh, crap, it’s me who’s the fool now, I got hacked.

这是那种会让你想“哦，糟了，这次是我成了傻瓜了，我被黑客攻击了”的通知。

> I quickly logged in to my account, went to the project overview and got hit with the lovely fella of “Hey, you’ve gone beyond your limit, didn’t you know that hard limits are not a default option, moron? Anyway, you owe us 40 bucks now”.

我快速登录了我的账户，进入项目概览页面，结果就被那位“可爱的家伙”迎头痛击了一顿：“嘿，你已经超出你的限额了，你不知道硬性限额不是默认选项吗，蠢货？总之，你现在欠我们 40 美金了”。

![The Bill](https://mrlokans.work/posts/towards-a-more-secure-local-environment/images/the-bill.png)

> Luckily, I use OpenAI only for a handful of custom projects, no real scale, so I was only in a $100 spending tier, thank god. It’s not the largest chunk of money, but enough to quickly understand that the way I used to manage security on my local computer, especially with all the agentic stuff, was not appropriate and ridiculously naive.

幸运的是，我仅将 OpenAI 用于少数几个自定义项目，没有真正的规模化应用，因此我只处于 100 美元的支出层级，谢天谢地。这笔钱虽然不是一笔很大的数目，但足以让我迅速意识到，我过去管理本地计算机安全的方式，尤其是在处理各种 Agent 相关事务时，是多么不合适，而且天真得可笑。

> After digging around the shell history and clauding my way through all things that could happen I was able to pinpoint the likely cause of the API key exposure.

在翻查了 shell 历史记录，并用 Claude 逐一排查所有可能发生的情况后，我终于定位到了 API key 泄露的可能原因。

> ## What happened

## 发生了什么

> See, beyond Claude Code I also use [pi](https://pi.dev/) to access OpenAI models and DeepSeek (to play around and get some idea about the state of different models and their capabilities). To access DeepSeek I use an LLM router that handles a myriad of different models and allows you to use a single API key to access all of them in one go. Convenient, fairly priced, a dream. A dangerous dream, if you think about it. Basically it’s the gateway to get all of the data your agent was able to read to any kind of a provider, and Zero Data Retention may be a difficult thing to tackle and check, what’s more important.

你看，除了 Claude Code 之外，我还使用 [pi](https://pi.dev/) 来访问 OpenAI 的模型和 DeepSeek（用来折腾一番，对不同模型的现状和能力有一个大致了解）。为了访问 DeepSeek，我使用了一个 LLM router，它可以处理众多不同的模型，并允许你使用单个 API key 一次性访问所有这些模型。方便，价格也合理，简直是梦想成真。但如果你仔细想想，这是一场危险的美梦。基本上，它就是将你的 Agent 所读取的全部数据发送给任意提供商的网关，而 Zero Data Retention 可能是很难解决和核查的问题，这一点更为重要。

> I don’t usually run this set-up for anything important, but I was careless and stupid, and did not have any protection for my lovely Pi terminal, so one day, a month before the hacking incident, during one of the Pi sessions a DeepSeek model reached for one of my.env files, that contained an OpenAI key I was using for running some local evals (that, of course, did not have a hard limit, had a pretty long expiration time and was lying in plaintext because comfort).

我通常不会用这套配置处理任何重要的事情，但我当时粗心又愚蠢，没有对我心爱的 Pi 终端做任何防护，于是有一天，在黑客入侵事件发生一个月前的一次 Pi 会话期间，一个 DeepSeek 模型伸手去读取了我的某个 .env 文件，该文件里包含我用于运行一些本地评测的 OpenAI 密钥（这个密钥当然没有设置硬性限额，有效期还很长，而且因为图省事就以明文形式躺在那里）。

> My best guess: the agent read it, it went through the router infrastructure, reached one of the providers for DeepSeek and somewhere along this way was exposed.

我的最佳猜测是：Agent 读取了它，它通过 router 基础设施，到达了 DeepSeek 的某一家 provider，并在沿途的某个环节被泄露了。

> Disclaimer: I can’t prove this was the real path; the agent session reading the.env file is the only exposure I could find in my laptop history (though with everything listed below I can’t rule out other paths). I don’t hold a grudge against the routing provider or any of the model providers, it’s **my** fault anyway to leave the private information lying around unprotected.

免责声明：我无法证明这就是实际路径；读取 .env 文件的 agent session 是我在笔记本电脑的历史记录中唯一找到的暴露情况（不过，考虑到下面列出的所有内容，我也不能排除其他路径）。我并不怨恨路由提供商或任何模型提供商，反正这是**我**的错，是我将私人信息未加保护地随意存放。

> What happened after that is a mystery, but after a month my key became the property of some Chinese guy(s?) doing their not even nasty things with that key for their coding and work purposes. Of course with OpenAI Astra model.

之后发生了什么成了一个谜，但一个月后，我的 key 就成了某个中国人（们？）的财产，他们用这个 key 做编程和工作用途，甚至连坏事都没做什么。当然，还配合了 OpenAI 的 Astra model。

![Definitely not my API comms](https://mrlokans.work/posts/towards-a-more-secure-local-environment/images/chinese-log.png)

> ## Where I was wrong

## 我错在哪里

> Well, I was wrong with a lot of things, in a very stupid manner. I ran coding agents in YOLO mode, able to access almost everything on my machine. I had a bunch of projects with.env files, like I’m vibe-coding an Uber-Tinder clone for horses. I had my SSH private keys lying in plaintext (well, with proper permissions, but who cares if an agent runs with your permissions anyway?), some of them without passphrases. I allowed agents to `curl https://random-cool-shit.sh | bash`. I installed some skills from the internet without checking them first and ran playwright installations and uv / pnpm installations like it’s normal and it’s not 2026. I brew install’ed some weird crap. I have a gazillion local projects I vibed my way out of w/o even knowing the languages and the tooling they were written in. I’m sorry for myself, I was ruthless, and I paid for it, luckily not the largest price. And I consider myself a tech-savvy person, yeah.

嗯，我在很多事情上都错了，而且错得非常愚蠢。我让 coding agents 以 YOLO mode 运行，它们几乎能访问我机器上的所有东西。我有一大堆项目都放着 .env 文件，就像我正在 vibe-coding 一个给马用的 Uber-Tinder 克隆版一样。我把 SSH 私钥明文放在那里（好吧，权限设置倒是正确的，但如果 agent 反正是以你的权限运行的，谁又在乎呢？），其中有些甚至没有 passphrase。我允许 agents 执行 `curl https://random-cool-shit.sh | bash`。我从网上安装了一些 skills，都没先检查就直接装上了，还运行了 playwright 安装和 uv / pnpm 安装，就好像这很正常一样，而且现在都已经是 2026 年了。我用 brew install 装了一些乱七八糟的鬼东西。我有无数个本地项目，是靠 vibe 一路硬糊弄出来的，甚至都不知道它们是用什么语言和工具写出来的。我都替自己感到抱歉了，我当时实在太莽了，也为此付出了代价，好在代价还不算最大。而我还自以为自己是个很懂技术的人，唉。

![Yeah](https://mrlokans.work/posts/towards-a-more-secure-local-environment/images/sad-yea.gif)

> ## The redemption arc

## 救赎之弧

> > Chronic remorse, as all the moralists are agreed, is a most undesirable sentiment. If you have behaved badly, repent, make what amends you can and address yourself to the task of behaving better next time. On no account brood over your wrongdoing. Rolling in the muck is not the best way of getting clean.

> 长期懊悔——正如所有道德学家一致认为的那样——是一种极其不可取的情感。如果你做错了事，就应该悔改，尽力弥补，并且致力于下一次表现得更好。无论如何都不要沉湎于对自己过错的自责之中。在污秽中打滚，并不是让自己干净起来的好办法。

> As Aldous Huxley once wrote.

正如 Aldous Huxley 曾经写道的那样。

> I spent the next several days auditing my machine, building and executing a plan for a better, more secure me (w/ Claude Code by my side OF COURSE).

接下来的几天里，我审计了我的计算机，并制定和执行了一份让自己变得更好、更安全的计划（当然，Claude Code 一直陪伴在我身边）。

> What I was able to accomplish:

我所完成的工作：

> ### Damage control

### 损害控制

> - OpenAI support confirmed the leak and replied no to a refund. Fair enough, it’s a $40 lesson.
> - Every OpenAI key that was on my or any other machine (especially in any.env file or agent transcript) is revoked.
> - Hard limits are now on for the organization and for every project. There’s also a model allow-list, so even a stolen key can only call the handful of models. At least no more Astra for you, my lovely hacker.
> - My router key has a guardrail: an allow-list of providers, zero data retention only, and a budget. The old keys are gone.
> - I logged out of Claude Code everywhere and logged back in. During the audit I found a little menu-bar usage tracker that kept my Claude OAuth tokens in a plaintext configuration. In itself it’s not scary, but no more plaintext secrets.

- OpenAI 客服确认了泄露事件，并回复拒绝退款。也算公平，这是一个 $40 的教训。
- 所有位于我的机器或任何其他机器上的 OpenAI key 都已撤销（尤其是任何 .env 文件或 Agent transcript 中的 key）。
- 现在组织和每个项目都启用了硬限制。还有一个模型 allow-list，因此即使 key 被盗，也只能调用少数几个模型。至少你以后别想再用 Astra 了，我亲爱的黑客。
- 我的 router key 设置了一道 guardrail：provider allow-list、仅限 zero data retention，以及预算上限。旧的 key 都已删除。
- 我已在所有设备上退出 Claude Code 并重新登录。在审计过程中，我发现一个小型的菜单栏用量追踪器，它将我的 Claude OAuth tokens 保存在明文配置中。这本身并不吓人，但以后不能再出现明文 secret 了。

> ### No secrets on disk

### 不在磁盘上存储机密

> - **1Password is the only place secrets live.** Every project’s `.env` became a `.env.tpl` that only holds `op://` references, and secrets get [injected](https://www.1password.dev/cli/secrets-config-files) at runtime with `op run` / `op inject`. Deploy configs are rendered straight to the server and never touch the disk in plaintext. (I will think how to harden servers themselves later). I’ve already been paying for 1Password for years, so it was only logical to proceed with it. It’s a SPOF, but at least a trusted one.
> - **SOPS/age**. For some infra projects where I use Ansible I also use [SOPS](https://github.com/getsops/sops) + [age](https://github.com/filosottile/age), but I stored my private encryption key locally. It now lives in 1Password and is protected by Touch ID.
> - **SSH keys** live in the 1Password SSH agent, so the private keys aren’t files on disk anymore. Every use needs Touch ID, once per session.
> - Anything that was plaintext and nearby got rotated: bot tokens, SaaS keys, SSH keys, any keys or credentials. That was really, really, really boring and long.

- **1Password 是 secrets 唯一的存放位置。** 每个项目的 `.env` 都变成了只保存 `op://` 引用的 `.env.tpl`，并且 secrets 会在运行时通过 `op run` / `op inject` [注入](https://www.1password.dev/cli/secrets-config-files)。部署配置会直接渲染到服务器上，从未以明文形式落盘。（我之后再考虑如何加固服务器本身。）我已经付费使用 1Password 多年了，所以继续使用它是最合理的选择。它是一个 SPOF，但至少是一个值得信任的 SPOF。
- **SOPS/age**。对于我使用 Ansible 的一些基础设施项目，我也会使用 [SOPS](https://github.com/getsops/sops) + [age](https://github.com/filosottile/age)，但我之前是把私有加密密钥保存在本地的。现在它存放在 1Password 中，并受 Touch ID 保护。
- **SSH keys** 存放在 1Password SSH agent 中，因此私钥不再是磁盘上的文件了。每次使用都需要 Touch ID 验证，每个 session 只需验证一次即可。
- 任何以明文形式存在且可能已暴露的内容都进行了轮换：bot token、SaaS key、SSH key，以及所有密钥或凭证。整个过程真的是、真的、真的既无聊又漫长。

> ### Agents are on a leash

### Agents 被拴住了

> Well, leash is too strong of a word. These clankers are too smart and can break out of anything, given enough time and effort, so don’t be fooled by any security gates that aren’t a physically separated, network-isolated machine in the bunker.

嗯，用“牵绳”这个词太重了点。这些 clankers 太聪明了，只要有足够的时间和精力，就能突破任何限制，所以除了位于掩体中物理隔离、网络隔离的机器，不要被任何安全门禁所欺骗。

> - **Claude Code** has deny rules for every secret file it could reach: `.env` and its variants, SSH keys, transcripts, auth files, and commands like `op`, `sops` and `security find-generic-password`. I could have sandboxed Claude Code as well, but auto mode combination, lack of secrets access on the machine and deny rules feels enough of a compromise for me right now between the comfort and security.
> - **Pi** only runs inside a sandbox ([`srt`](https://github.com/anthropic-experimental/sandbox-runtime)). It can only touch my personal projects, minus `.env*` and key files, and all of its network traffic goes through a local proxy that logs every host it talks to.

- **Claude Code** 对自己可能接触到的每一个密钥文件都设置了 deny rules：`.env` 及其变体、SSH 密钥、对话记录、认证文件，以及 `op`、`sops` 和 `security find-generic-password` 等命令。我本来也可以把 Claude Code 放进 sandbox 运行，但 auto mode、这台机器上无法访问 secrets，以及 deny rules 这几项的组合，目前对我来说在便利性和安全性之间已经是足够的折衷了。
- **Pi** 只能运行在 sandbox 中 ([`srt`](https://github.com/anthropic-experimental/sandbox-runtime))。它只能访问我的个人项目，但不包括 `.env*` 和密钥文件，而且它所有的网络流量都会经过一个本地 proxy，这个 proxy 会记录它所连接到的每一个 host。

> ### Supply chain

### 供应链

> On top of that in light of all the recent and not so recent supply chain attacks I decided to secure my machine a little bit more as well:

此外，鉴于最近以及之前发生的种种供应链攻击，我也决定再稍微加强一下我机器的安全性：

> - I checked about 30k installed package versions (laptop, dev box, server) against a catalogue of 144 supply-chain incidents from the last year. There were zero exact matches, a few uncomfortably close ones, and no known campaign indicators on disk.
> - **Cooldowns everywhere.** npm has `min-release-age=7` and `strict-allow-scripts=true`, so no install scripts run unless I approve them. pnpm has `minimumReleaseAge`, and uv has `exclude-newer = "7 days"`. Most malicious releases get caught and pulled within days, and I’m fine being a week behind.
> - **MCP servers are pinned** to exact versions. A Claude Code hook blocks `curl | sh` and any unpinned `npx` / `uvx` / `pnpm dlx`, so “just run the latest thing from the internet” isn’t an option anymore.
> - **Homebrew got audited.** Anything I couldn’t explain is gone, sketchy taps are removed, and what’s left is in a `Brewfile`.
> - **SHA pinning for containers.** I self-host a bunch of services and now I pin SHA hashes for all of them.
> - **SHA pinning for GitHub Actions.** Same goes for GitHub Actions.

- 我核查了约 3 万个已安装的软件包版本（笔记本电脑、开发机、服务器），并将它们与过去一年中 144 起供应链事件的目录进行了比对。没有精确匹配，有几个非常接近、令人不安的情况，磁盘上也没有已知的攻击活动指标。
- **各处都设置了冷却期。** npm 设置了 `min-release-age=7` 和 `strict-allow-scripts=true`，因此除非我批准，否则不会运行任何安装脚本。pnpm 有 `minimumReleaseAge`，uv 有 `exclude-newer = "7 days"`。大多数恶意版本都会在几天内被发现并下架，我完全能接受落后一周。
- **MCP 服务器已固定**到确切版本。Claude Code 中的一个 hook 会阻止 `curl | sh`，以及任何未固定版本的 `npx` / `uvx` / `pnpm dlx`，所以“直接从互联网运行最新版本”已经不再是一个选项。
- **Homebrew 已接受审计。** 我无法解释的任何内容都已删除，可疑的 taps 已被移除，剩下的内容都放在一个 `Brewfile` 中。
- **容器使用 SHA pinning。** 我自托管了很多服务，现在我为它们全部进行了 SHA pinning。
- **GitHub Actions 使用 SHA pinning。** GitHub Actions 也是一样。

> ### Guard rails for future me

### 给未来自己的护栏

> - A global **gitleaks** pre-commit hook in every repo (git’s config-based hooks, so repo-local hooks keep working). I also scanned the history of every repo once. It found an ancient Docker Hub password in a public repo from 2018. Dead, thankfully.
> - **Dotfiles are in [chezmoi](https://www.chezmoi.io/)** (private repo): the Brewfile, shell config, the sandbox policy, the package-manager cooldowns, the hook. If the laptop dies tomorrow, the hardened setup comes back with it.
> - Agent transcripts that had secrets in them are deleted.

- 每个仓库中都配置了一个全局的 **gitleaks** pre-commit hook（基于 git 配置的 hooks，因此仓库本地的 hooks 仍能正常工作）。我还对每个仓库的历史记录扫描了一次。它在 2018 年的一个公开仓库中发现了一个历史悠久的 Docker Hub 密码。幸好该密码已经失效。
- **Dotfiles 位于 [chezmoi](https://www.chezmoi.io/)**（私有仓库）：其中包括 Brewfile、shell 配置、sandbox 策略、package manager 的冷却期设置，以及该 hook。如果笔记本明天损坏，加固后的配置也将随之恢复。
- 已删除包含 secrets 的 Agent 对话记录。

> ## Is it enough?

## 够了吗？

> Well, no. 1Password can get hacked. RCE 10 or whatever can be in my macOS kernel. The sandboxes could get their escapes. Human errors are still possible. My remote machines can have crazy backdoors.

嗯，不是的。1Password 可能被黑掉。我的 macOS 内核中可能存在 RCE 10 之类的漏洞。沙箱也可能被突破逃逸。人为错误仍然可能发生。我的远程机器上可能存在各种疯狂的后门。

> But I feel at least a little bit safer against the specific threat I faced. I’ve stopped rolling in muck; I’ve got my bar of soap.

但至少面对我曾遭遇的特定威胁，我感觉稍微安全了一点。我已经不再在污泥中打滚了；我有了我的肥皂。

> Be safe, don’t blindly trust your agents, or the $40 bill could be $4,000.

要注意安全，不要盲目信任你的 Agent，否则 40 美元的账单可能会变成 4,000 美元。
