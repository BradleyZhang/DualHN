---
title: '在新服务器上的第一步'
date: 2026-12-14T17:57:08+08:00
draft: false
source: "Hacker News"
originalTitle: 'First Steps on a New Server'
originalUrl: "https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/"
hnUrl: ""
points: 
comments: 
---

> Over the last decade I’ve been playing with dozens of servers from multiple providers. These are the steps I’ve been perfecting to get up to speed fast and feel right at home on a new machine. Wrote it down here mostly as a personal reference, but hopefully useful to someone else too.

在过去十年里，我用过来自多家服务商的几十台服务器。以下是我一直在完善的步骤，帮助我在新机器上快速上手并得心应手。我把这些写在这里主要是作为个人参考，希望也能对其他人有所帮助。

> ## Hardware, distro, and DNS

## 硬件、发行版和 DNS

> Clean Linux install with one large root partition plus big swap.<sup>1</sup> <sup>1</sup> Predicting future partitioning needs is easy for a desktop, but can be difficult for a server. One large root filesystem is easier to manage. While I run Arch on my laptop, Debian tends to be a better fit for servers because of its stability and long support window.

干净的 Linux 安装，使用一个大的 root 分区和一个大的 swap 分区。<sup>1</sup> <sup>1</sup> 对于桌面机来说，预测未来的分区需求很简单，但对服务器来说可能会很困难。一个大的 root 文件系统更易于管理。虽然我在笔记本上运行 Arch，但由于稳定性和较长的支持周期，Debian 通常更适合服务器。

> Point your domain<sup>2</sup> <sup>2</sup> This post uses my domain alvarezrosa.com as an example. to your server’s IP at your DNS provider: an A record for IPv4 and an AAAA record for IPv6. Wait a few minutes, then verify both.

在您的 DNS 提供商处，将您的域名<sup>2</sup> <sup>2</sup> 本文中以我的域名 alvarezrosa.com 为例。指向您服务器的 IP：IPv4 使用 A 记录，IPv6 使用 AAAA 记录。等待几分钟，然后验证两者。

```sh
$ dig alvarezrosa.com A +short
213.32.19.229
$ dig alvarezrosa.com AAAA +short
2001:41d0:305:2100::febc
```

> Hardware doesn’t matter: a VPS, a Raspberry Pi, or a dedicated box will do.

硬件并不重要：使用 VPS、Raspberry Pi 或专用服务器都可以。

> ## First login

## 首次登录

> Log in as root, change the password, and update.

以 root 身份登录，更改密码，然后更新。

```sh
$ ssh root@alvarezrosa.com
$ passwd
$ apt update && apt full-upgrade
```

> Create a non-root user with sudo privileges.

创建一个具有 sudo 权限的非 root 用户。

```sh
$ useradd --create-home --groups sudo david
$ passwd david
```

> Log out, then reconnect as the new user.

退出登录，然后以新用户身份重新连接。

```sh
$ ssh david@alvarezrosa.com
```

> From here on, stay on this account and use sudo when you need it.

从现在开始，请保持在此账户登录，需要时使用 sudo。

> ## Dotfiles

## Dotfiles

> I like to set up dotfiles early. Debugging on an unfamiliar shell is its own kind of miserable.<sup>3</sup> <sup>3</sup> These commands treat the home directory as a Git repository, which lets you track dotfiles without symlink gymnastics. GitHub access can be configured shortly after this.

我喜欢尽早设置 dotfiles。在不熟悉的 shell 上调试本身就是一种痛苦。<sup>3</sup> <sup>3</sup> 这些命令将主目录作为 Git 仓库处理，这样你无需进行 symlink 方面的繁琐操作即可跟踪 dotfiles。GitHub 访问权限可以在这之后很快进行配置。

```sh
$ git init
$ git remote add origin https://github.com/david-alvarez-rosa/dotfiles.git
$ git fetch origin
$ git checkout -t origin/main
$ git submodule update --init --recursive
$ git config status.showUntrackedFiles no
```

> Switch to zsh and install starship.<sup>4</sup> <sup>4</sup> Oh My Zsh is a common shell add-on, but it isn’t required for the server itself. starship is a fast cross-shell prompt.

切换到 zsh 并安装 starship。<sup>4</sup> <sup>4</sup> Oh My Zsh 是一款常见的 shell 插件，但服务器本身并不需要它。starship 是一款快速的跨 shell 提示符。

```sh
$ sudo apt install zsh starship
$ chsh --shell $(which zsh)
```

> Log out and back in to confirm the shell loads correctly.

注销并重新登录，以确认 shell 能正确加载。

> ## SSH keys

## SSH 密钥

> Copy your public key to the server from your local machine.<sup>5</sup> <sup>5</sup> If you don’t have a key on your local machine yet, generate one first with `ssh-keygen`.

从本地计算机将您的公钥复制到服务器。<sup>5</sup> <sup>5</sup> 如果您的本地计算机上还没有密钥，请先使用 `ssh-keygen` 生成一个。

```sh
$ ssh-copy-id david@alvarezrosa.com
```

> Confirm you can get in without a password.

确认您可以无需密码进入。

```sh
$ ssh david@alvarezrosa.com
```

> If you need root access over SSH, install the key there too.

如果你需要通过 SSH 访问 root 权限，也请在那里安装密钥。

```sh
$ sudo install -d -m 700 /root/.ssh
$ sudo install -m 600 ~/.ssh/authorized_keys /root/.ssh/authorized_keys
```

> Once that’s working, disable password auth at least for root.<sup>6</sup> <sup>6</sup> Debian’s default is already `PermitRootLogin prohibit-password`, which only allows key-based root logins.

一旦正常工作后，至少禁用 root 的密码认证。<sup>6</sup> <sup>6</sup> Debian 的默认配置已经是 `PermitRootLogin prohibit-password`，这仅允许基于密钥的 root 登录。

> ## Timezone, locale, and hostname

## 时区、区域设置和主机名

> Set the timezone and verify with `date`.

设置时区，并使用 `date` 进行验证。

```sh
$ timedatectl list-timezones
$ sudo timedatectl set-timezone Europe/Madrid
$ date
```

> Then enable `en_US.UTF-8` locale and make it the default.

然后启用 `en_US.UTF-8` locale 并将其设置为默认项。

```sh
$ sudo vim /etc/locale.gen  # Uncomment en_US.UTF-8
$ sudo locale-gen
$ sudo update-locale LANG=en_US.UTF-8
```

> Set a sensible hostname and make sure `/etc/hosts` matches.

设置一个合理的主机名，并确保 `/etc/hosts` 与之匹配。

```sh
$ sudo hostnamectl set-hostname homelab
$ cat /etc/hosts
127.0.0.1  localhost
::1        localhost  ip6-localhost  ip6-loopback
127.0.1.1  homelab
```

> ## Firewall

## 防火墙

> Deny all inbound traffic and allow only the ports you need.<sup>7</sup> <sup>7</sup> Make sure SSH is allowed before enabling the firewall, or you will lock yourself out of the machine.

拒绝所有入站流量，仅允许你需要的端口。<sup>7</sup> <sup>7</sup> 在启用防火墙之前，请确保允许 SSH，否则你将被锁在机器之外。

```sh
$ sudo apt install ufw
$ sudo ufw default deny incoming
$ sudo ufw allow 22/tcp
$ sudo ufw enable
```

> Add more rules only as services are exposed.

仅在服务对外暴露时才添加更多规则。

> ## Automatic security updates

## 自动安全更新

> Security patches shouldn’t depend on remembering to log in every few days.<sup>8</sup> <sup>8</sup> Logs for unattended updates live in `/var/log/unattended-upgrades/`.

安全补丁不应依赖于记得每隔几天登录一次。<sup>8</sup> <sup>8</sup> 无人值守更新的日志位于 `/var/log/unattended-upgrades/`。

```sh
$ sudo apt install unattended-upgrades apt-listchanges
$ sudo dpkg-reconfigure --priority=low unattended-upgrades
```

> After that, security updates mostly take care of themselves.

此后，安全更新大多会自行完成。

> ## Intrusion prevention

## 入侵防御

> `fail2ban` watches authentication logs and temporarily blocks IPs that look like they’re brute-forcing your services.

`fail2ban` 会监控身份验证日志，并临时封禁那些看起来正在对你的服务进行暴力破解的 IP。

```sh
$ sudo apt install fail2ban
$ sudo systemctl enable --now fail2ban
```

> ## Web server

## Web 服务器

> Install a web server to verify everything works end to end.<sup>9</sup> <sup>9</sup> I’ve been using Apache for quite a few years, but nginx is more lightweight and handles concurrent connections more efficiently.

安装一个 web 服务器来验证一切是否可以端到端正常工作。<sup>9</sup> <sup>9</sup> 我已经使用 Apache 好几年了，但 nginx 更轻量，而且能更高效地处理并发连接。

```sh
$ sudo apt install nginx
$ sudo systemctl enable --now nginx
$ sudo ufw allow 80/tcp
```

> Open your domain in a browser. You should see the default nginx page. Then enable HTTPS with Let’s Encrypt.<sup>10</sup> <sup>10</sup> Certbot obtains free TLS certificates, updates the nginx configuration for you, and sets up automatic renewal.

在浏览器中打开你的域名。你应该能看到 nginx 默认页面。然后使用 Let’s Encrypt 启用 HTTPS。<sup>10</sup> <sup>10</sup> Certbot 会获取免费的 TLS 证书，为你更新 nginx 配置，并设置自动续期。

```sh
$ sudo ufw allow 443/tcp
$ sudo apt install certbot python3-certbot-nginx
$ sudo certbot
```

> Follow the prompts; Certbot rewrites the nginx config and sets up renewal automatically. Confirm your domain loads over HTTPS.

按照提示操作；Certbot 会重写 nginx 配置并自动设置续期。确认你的域名可通过 HTTPS 加载。

> That’s the baseline. From here, the machine is yours—go build on it.

这就是基线。从这里开始，机器归你了——在此基础上继续构建吧。
