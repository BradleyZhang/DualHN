---
title: '桌面投影仪：用于桌面棋盘游戏的氛围投影映射'
date: 2026-12-13T17:55:07+08:00
draft: false
source: "Hacker News"
originalTitle: 'McFredward/TableTop-Beamer: Atmospheric projection mapping for tabletop board games.'
originalUrl: "https://github.com/McFredward/TableTop-Beamer"
hnUrl: ""
points: 
comments: 
---

> [![TableTop Beamer logo](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/tt-beamer-logo.svg)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/tt-beamer-logo.svg)

[![TableTop Beamer logo](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/tt-beamer-logo.svg)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/tt-beamer-logo.svg)

> ## TableTop Beamer

## TableTop Beamer

> [![Buy me a coffee](https://camo.githubusercontent.com/c965a2ebad9b862b281c288cf0e52d0f1078c9c873fa133fccfd5c893b3692c6/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4275792532306d6525323061253230636f666665652d6666646430302e7376673f6c6f676f3d6275796d6561636f66666565266c6f676f436f6c6f723d626c61636b)](https://buymeacoffee.com/mcfredward)

[![Buy me a coffee](https://camo.githubusercontent.com/c965a2ebad9b862b281c288cf0e52d0f1078c9c873fa133fccfd5c893b3692c6/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4275792532306d6525323061253230636f666665652d6666646430302e7376673f6c6f676f3d6275796d6561636f66666565266c6f676f436f6c6f723d626c61636b)](https://buymeacoffee.com/mcfredward)

> **Atmospheric projection mapping for tabletop board games.**

**用于桌面棋盘游戏的氛围 projection mapping。**

> A short-throw ceiling projector beams animations onto your board — alarms, lights, intruders, space backdrops — and you trigger them from your phone, room by room, in real time. In Nemesis and Nemesis: Lockdown, a board camera can also align the projection, trigger effects from the state of the physical game, and optionally power an AI-controlled Xeno Player.

一台短焦天花板投影仪将动画投射到你的棋盘上——警报、灯光、入侵者和太空背景——而你可以从手机端逐房间实时触发这些效果。在 Nemesis 和 Nemesis: Lockdown 中，棋盘摄像头还可以对齐投影位置、根据实体游戏的状态触发特效，并可选地驱动一个由 AI 控制的 Xeno Player。

> [![License: GPL v3](https://camo.githubusercontent.com/50c9ebd21f97e60ef1ef1cd1e87289ccb6ba49c3dcea2ae154e61c5fa16c8981/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4c6963656e73652d47504c5f76332d626c75652e737667)](https://github.com/McFredward/TableTop-Beamer/blob/master/LICENCE) [![Platform](https://camo.githubusercontent.com/0a532f1c78487a0ece70dfa1bf15528653ad07dee355240223885740099d1e5b/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f706c6174666f726d2d4c696e757825323025374325323057696e646f77732532302537432532305250692d6f72616e67652e737667)](#requirements) [![Node.js](https://camo.githubusercontent.com/e8defb64e277c8366fffcc92bba6bc25a2ddbf98a6d5557abdbb5586909e2ef8/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4e6f64652e6a732d32322532304c54532d3333393933333f6c6f676f3d6e6f64652e6a73266c6f676f436f6c6f723d7768697465)](https://nodejs.org/) [![Version](https://camo.githubusercontent.com/3cda34a54741c3a43a6723768207a84237e9a314ee6ca6d73c9cd8b2a6ebb051/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f76657273696f6e2d322e322e312d3763336165642e737667)](https://github.com/McFredward/TableTop-Beamer/blob/master/CHANGELOG.md)

[![License: GPL v3](https://camo.githubusercontent.com/50c9ebd21f97e60ef1ef1cd1e87289ccb6ba49c3dcea2ae154e61c5fa16c8981/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4c6963656e73652d47504c5f76332d626c75652e737667)](https://github.com/McFredward/TableTop-Beamer/blob/master/LICENCE) [![Platform](https://camo.githubusercontent.com/0a532f1c78487a0ece70dfa1bf15528653ad07dee355240223885740099d1e5b/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f706c6174666f726d2d4c696e757825323025374325323057696e646f77732532302537432532305250692d6f72616e67652e737667)](#requirements) [![Node.js](https://camo.githubusercontent.com/e8defb64e277c8366fffcc92bba6bc25a2ddbf98a6d5557abdbb5586909e2ef8/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4e6f64652e6a732d32322532304c54532d3333393933333f6c6f676f3d6e6f64652e6a73266c6f676f436f6c6f723d7768697465)](https://nodejs.org/) [![Version](https://camo.githubusercontent.com/3cda34a54741c3a43a6723768207a84237e9a314ee6ca6d73c9cd8b2a6ebb051/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f76657273696f6e2d322e322e312d3763336165642e737667)](https://github.com/McFredward/TableTop-Beamer/blob/master/CHANGELOG.md)

> [Board camera](#board-camera) · [AI Xeno Player](#ai-xeno-player-optional) · [Quick start](#quick-start) · [Training and contributions](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/BOARD-VISION.md)

棋盘摄像头 · AI Xeno Player · 快速开始 · [训练与贡献](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/BOARD-VISION.md)

> [![TableTop Beamer setup showing the USB camera and projector connected to the Raspberry Pi. The Pi sends camera frames to the PC for detection and auto calibration, and the PC streams rendered effects back to the Pi.](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/tt-beamer-readme.png)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/tt-beamer-readme.png)

[![TableTop Beamer 搭建方案，展示了连接到 Raspberry Pi 的 USB 摄像头和投影仪。Raspberry Pi 将摄像头采集的帧发送到 PC 进行检测和自动校准，PC 则将渲染好的效果流式传输回 Raspberry Pi。](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/tt-beamer-readme.png)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/tt-beamer-readme.png)

> > [!note] Note
> > Hobby project, not a perfectly polished product. AI was used heavily during development. Bugs exist 🕷️ — suggestions and PRs welcome.

> [!note] 注意
> 爱好项目，并非完美打磨的产品。开发过程中大量使用了 AI。存在 Bug 🕷️ —— 欢迎提出建议和 PR。

> ---

---

> ## What is it?

## 这是什么？

> TableTop Beamer turns a ceiling-mounted short-throw projector into an interactive atmosphere layer for board games. You define **rooms** (polygons painted onto the board), assign **animations** (alarms, fires, scanners, intruders, MP4 loops…), group rooms into **clusters**, and trigger everything from your phone during play.

TableTop Beamer 将一台吸顶安装的短焦投影仪转变为桌游的交互式氛围层。你可以定义 **rooms**（绘制在棋盘上的多边形区域），分配 **animations**（警报、火焰、扫描器、入侵者、MP4 循环播放等），将 rooms 分组为 **clusters**，并在游戏过程中通过手机触发全部内容。

> [![TableTop Beamer overview](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/example_board.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/example_board.gif)Two browsers run side-by-side:

[![TableTop Beamer 概览](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/example_board.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/example_board.gif)两个浏览器并排运行：

> - **Control dashboard** (`/`) — on your phone or tablet. Tap rooms to fire effects, manage what's running, alter speed/opacity/sound on the fly.
> 	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/tab_animations.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/tab_animations.gif)
> - **Output view** (`/output`) — fullscreen on a Raspberry Pi connected to the projector. No UI, just the rendered animations warped to fit your physical board.
> 	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/output_mode.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/output_mode.gif)

- **控制面板** (`/`) — 在你的手机或平板上使用。点击房间即可触发特效、管理当前运行的内容，并可实时调整速度/透明度/声音。
	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/tab_animations.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/tab_animations.gif)
- **输出视图** (`/output`) — 在连接了投影仪的 Raspberry Pi 上全屏显示。无 UI 界面，仅显示经变形处理以适配实体棋盘的渲染动画。
	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/output_mode.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/output_mode.gif)

> Both browsers stay in sync through the server: a change made on one client appears on every other within a frame. Multiple controllers can be connected at once.

两个浏览器通过服务器保持同步：在一个客户端上所做的更改会在一帧内出现在其他所有浏览器上。可以同时连接多个控制器。

> ---

---

> ## Board camera

## 板载相机

> A USB camera on the Raspberry Pi sends images to the TT-Beamer PC for local processing.

Raspberry Pi 上的 USB 摄像头将图像发送到 TT-Beamer PC 进行本地处理。

> > [!important] Important
> > **All current Nemesis training images come from my setup**, including my table, camera angle, lighting, and projector. The recognition model may miss or misclassify more pieces on other setups. Images from your table can help improve recognition across different setups. [How to contribute your own camera images](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/BOARD-VISION.md#submit-labeled-camera-scenes)

> [!important] 重要
> **当前所有 Nemesis 训练图像都来自我的设置环境**，包括我的桌子、相机角度、光照和投影仪。识别模型在其他设置环境中可能会漏检或误分类更多棋子。来自你的桌面的图像可以帮助提高在不同设置环境下的识别效果。[如何贡献你自己的相机图像](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/BOARD-VISION.md#submit-labeled-camera-scenes)

> - **Auto calibrate.** The camera watches a series of projected patterns while TT-Beamer aligns the projection to the board. The result is saved as `autocalibrated` and activated immediately. Clear the board before calibrating.
> - **Camera effects on Nemesis & Nemesis: Lockdown (Boards A & B).** The 24-class local EdgeCrafter detector reads miniatures, tokens, damage cubes, Lockdown power slots, the moving Elevator, and the round / time / self-destruct tracks. Fire, malfunction, power, alert, and ship-wide finale sequences can all respond automatically. In the animation editor, each count condition can be scoped to **Anywhere on board**, the board's **Time Track only** (configured via `cameraTracks`), or **Selected rooms / zones only**.
> - **Game observations.** On the TT-Beamer PC, open the dashboard via `localhost` to switch between the live image and labeled detections. Zoom in, filter the bounding boxes by class, and inspect the track readings and observed effects.

- **自动校准。** 相机观察一系列投影图案，同时 TT-Beamer 将投影与棋盘对齐。结果保存为 `autocalibrated`，并立即激活。校准前请清空棋盘。
- **Nemesis 和 Nemesis: Lockdown（棋盘 A 和 B）上的相机特效。** 本地 EdgeCrafter 检测器（24 类）可识别微缩棋子、指示物、伤害方块、Lockdown 电源插槽、移动中的电梯，以及回合 / 时间 / 自毁轨道。火灾、故障、电力、警报和全舰终局序列均可自动响应。在动画编辑器中，每个计数条件的作用范围都可以设置为 **棋盘任意位置**、**仅棋盘的时间轨道**（通过 `cameraTracks` 配置），或 **仅选定的房间 / 区域**。
- **游戏观察。** 在 TT-Beamer PC 上，通过 `localhost` 打开仪表盘，即可在实时画面和带标签的检测结果之间切换。放大查看，按类别筛选边界框，并检查轨道读数和观察到的效果。

> [![Game observations showing miniatures and tokens on a real Nemesis table and the round counter at 9, 1, and 0](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/camera-recognition.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/camera-recognition.gif)

[![游戏观察画面，展示了真实 Nemesis 桌面上的微缩模型和标记，以及回合计数器显示的 9、1 和 0](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/camera-recognition.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/camera-recognition.gif)

> *Three recorded sequences from a real Nemesis table, with model detections under active projection and both track readings in the sidebar.*

*来自真实 Nemesis 桌面的三段录制序列，包含主动投影下的模型检测结果，以及侧边栏中显示的两种轨迹读数。*

> ---

---

> ## Highlights

## 亮点

> - 📐 **Automatic projection calibration.** TT-Beamer uses the board camera and projected test patterns to align the projection to the board. It fine-tunes the fit against the printed room outlines, then saves and applies the new calibration profile. Tested on Nemesis (A & B) and Nemesis: Lockdown (A & B).
> 	[![Nemesis auto-calibration recording cutting from projected measurement points to the illuminated room outlines](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/auto-calibration.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/auto-calibration.gif)
> - 📦 **Pre-shipped boards.** `Nemesis` (both base-game boards) and `Nemesis Lockdown` (both boards) & `Frostpunk the board game` are included with hand-crafted polygons and a starter animation library. Both Lockdown sides have high-resolution artwork aligned to the printed boards, with editable Outside areas for the exposed terrain. [Lockdown A board reference](https://awakenrealms.com/images/download/Nemesis_Lockdown/DE/DE_Nemesis_LD_Rulebook_280x280mm_bleed3mm-32-pages.pdf#page=4) [Lockdown B board reference](https://www.nemesisgames.eu/documents/lockdown/Rulebook.pdf#page=31)
> - 🎯 **In-browser projection mapping.** A WebGL-accelerated mesh-warp grid you drag, rotate, and scale until the projection sits perfectly on the physical board. Profiles are saved per-board on the server. Corner scale handles stay reachable even at extreme zoom (they clamp into the viewport rather than disappearing off-screen).
> 	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/align_mode.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/align_mode.gif)
> - 📱 **Mobile-first control UI.** Designed for one-thumb operation during a game.
> - 🪐 **Animation editor.** Built-in coded effects, plus your own GIF / MP4 / audio uploads. Per-scope library (Room / Inside / Outside) with drag-and-drop reorder. The same coded-effect catalog is offered in every scope.
> 	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/edit_animations.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/edit_animations.gif)
> - ❄️ **Rich coded effects.** Decode-free, resolution-independent effects that never hitch like a video: **Snow** — with a menacing, gusting **Snowstorm** blizzard mode and density / speed / mean-flake-size controls — plus **City Workers** (lantern-carrying figures, configurable count, size, and stronger-lighting mode), **Heat**, scanners, alarms, hull-flicker, solid colour, and parallax space.
> - 🎚️ **Fade & live editing.** Fade-in / fade-out for any animation, and live editing of a running coded effect's settings straight from the Active Animations list — tweak it on the fly, then keep it as the new default.
> - 🎬 **Per-animation playback modes.** Each GIF or MP4 can be set to loop, play-once-disappear, play-then-freeze, or boomerang. Freeze mode supports re-trigger to reverse: tap again and the animation plays backward, freezing at the first frame or disappearing. An initial direction control lets you start any animation in reverse. Works on room, inside, and outside scopes, for single rooms and clusters, on dashboard and `/output/` alike. Re-triggering flips direction mid-play — no need to wait for the freeze.
> - 🧩 **Rooms, play areas, clusters.** Paint any polygonal region. Group rooms so one tap fires across many at once.
> 	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/edit_polygons.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/edit_polygons.gif)
> - 🔊 **Per-animation sounds & dynamic Ambience** with loop and volume controls, a global master volume, and configurable **Ambience** (including camera-driven distant alien shrieks on Nemesis boards). Nemesis announcements are available in German and English.
> - 🛗 **Movable projection objects.** Drag pieces like the Lockdown Elevator on the dashboard or let the board camera follow them live on the table.
> - 💾 **Self-contained board packages.** Export everything as a single `.zip`; re-import on another machine, nothing else required.
> - 🥧 **Raspberry Pi management & Server-Side Rendering.** Pair and launch `/output/` fullscreen over SSH from **Projection → Pi output** (including **Refresh browser** and **Restart Pi**), with verified one-click GitHub release updates. Adaptive video quality (default on) automatically downswitches playing MP4 instances to a 480p proxy under sustained frame-drop pressure, with position-preserving mid-play swaps, and recovers to full resolution once load drops.

- 📐 **自动投影校准。** TT-Beamer 使用棋盘摄像头和投影测试图案将投影与棋盘对齐。它根据印刷的房间轮廓微调贴合效果，然后保存并应用新的校准配置文件。已在 Nemesis（A & B）和 Nemesis: Lockdown（A & B）上测试。
	[![Nemesis 自动校准录制，画面从投影测量点切换至点亮的房间轮廓](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/auto-calibration.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/auto-calibration.gif)
- 📦 **预置棋盘。** `Nemesis`（两块基础游戏棋盘）、`Nemesis Lockdown`（两块棋盘）和 `Frostpunk the board game` 已预置，包含手工绘制的多边形和入门动画库。Lockdown 的两面棋盘均采用与印刷棋盘对齐的高分辨率美术资源，并设有可编辑的 Outside 区域，用于裸露地形。[Lockdown A 棋盘参考](https://awakenrealms.com/images/download/Nemesis_Lockdown/DE/DE_Nemesis_LD_Rulebook_280x280mm_bleed3mm-32-pages.pdf#page=4) [Lockdown B 棋盘参考](https://www.nemesisgames.eu/documents/lockdown/Rulebook.pdf#page=31)
- 🎯 **浏览器内投影映射。** 一个 WebGL 加速的 mesh-warp 网格，你可以拖动、旋转和缩放它，直到投影完美贴合实体棋盘。配置文件按棋盘分别保存在服务器上。即使在极端缩放下，四角缩放手柄仍可触及（它们会被限制在视口范围内，而不是消失在屏幕之外）。
	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/align_mode.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/align_mode.gif)
- 📱 **移动优先的控制 UI。** 设计为在游戏过程中单手拇指操作。
- 🪐 **动画编辑器。** 内置代码特效，同时支持上传自备的 GIF / MP4 / 音频。每个作用域都有独立的库（Room / Inside / Outside），可通过拖放重新排序。每个作用域中提供的代码特效目录相同。
	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/edit_animations.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/edit_animations.gif)
- ❄️ **丰富的代码特效。** 无需解码、与分辨率无关的特效，不会像视频那样卡顿：**Snow** —— 带有阴森阵风的 **Snowstorm** 暴风雪模式，并提供密度 / 速度 / 平均雪花大小控制 —— 以及 **City Workers**（提灯人物，数量、大小和更强照明模式均可配置）、**Heat**、扫描器、警报、舰体闪烁、纯色填充和视差空间。
- 🎚️ **淡入淡出与实时编辑。** 支持任何动画的淡入 / 淡出，并且可以直接在 Active Animations 列表中实时编辑正在运行的代码特效设置 —— 即时调整，然后将其保留为新的默认设置。
- 🎬 **每个动画的播放模式。** 每个 GIF 或 MP4 都可以设置为循环播放、播放一次后消失、播放后定格或来回播放（boomerang）。定格模式支持重新触发反向播放：再次点按，动画将反向播放，最终定格在第一帧或消失。初始方向控制可让任何动画从反向开始。适用于 room、inside 和 outside 作用域、单个房间和房间组，在 dashboard 和 `/output/` 上均可使用。重新触发可在播放中途切换方向 —— 无需等待定格。
- 🧩 **房间、游戏区域、房间组。** 绘制任意多边形区域。将房间分组，以便一次点按同时触发多个房间。
	[![](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/edit_polygons.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/edit_polygons.gif)
- 🔊 **每个动画的声音与动态 Ambience**，带有循环和音量控制、全局主音量，以及可配置的 **Ambience**（包括在 Nemesis 棋盘上由摄像头驱动的远处外星生物尖叫声）。Nemesis 公告提供德语和英语版本。
- 🛗 **可移动的投影对象。** 在 dashboard 上拖动部件，例如 Lockdown Elevator，或者让棋盘摄像头在桌面上实时跟随它们。
- 💾 **自包含的棋盘包。** 将所有内容导出为单个 `.zip` 文件；在另一台机器上重新导入即可，无需其他任何内容。
- 🥧 **Raspberry Pi 管理与服务器端渲染。** 通过 SSH 从 **Projection → Pi output** 配对并全屏启动 `/output/`（包括 **Refresh browser** 和 **Restart Pi**），并支持经过验证的一键 GitHub 发行版更新。自适应视频质量（默认开启）会在持续出现掉帧压力时，自动将正在播放的 MP4 实例切换到 480p 代理版本，切换过程中保留播放位置，并在负载降低后恢复全分辨率。

> ---

---

> ## AI Xeno Player (optional)

## AI Xeno Player （可选）

> > [!note] Note
> > **100% optional and off by default.** Prefer classic tabletop Nemesis? Leave the **AI Xeno Player** switch off — or hide the option completely under **Settings → AI** (activating the AI requires a connected board camera).

> [!note] 提示
> **100% 完全可选，默认关闭。** 偏好经典桌面 Nemesis？将 **AI Xeno Player** 开关保持关闭 —— 或者在 **Settings → AI** 中完全隐藏该选项（激活 AI 需要连接棋盘摄像头）。

> For **Nemesis** and **Nemesis: Lockdown** (Boards A & B, when playing with normal Intruders), TT-Beamer includes an optional AI module that plays the official *Xeno Player* variant (Rulebook p. 27) right on your table:

对于 **Nemesis** 和 **Nemesis: Lockdown** (Boards A & B，使用普通 Intruders 时)，TT-Beamer 包含一个可选的 AI 模块，它可以直接在您的桌面上运行官方的 *Xeno Player* 变体 (Rulebook p. 27)：

> [![Live tabletop demo of the AI Xeno Player: dropping a red cube triggers a projected board scan, the AI highlights Intruder movement and special-effect targets directly on the Nemesis Lockdown board, and scans physical Event cards laid on the table](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/ai-xeno-player.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/ai-xeno-player.gif)

[![AI Xeno Player 的桌面实时演示：放下红色方块触发投影棋盘扫描，AI 直接在 Nemesis Lockdown 棋盘上高亮显示 Intruder 的移动和特殊效果目标，并扫描放置在桌面上的实体 Event 卡牌](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/ai-xeno-player.gif)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/ai-xeno-player.gif)

> *Live tabletop play on Nemesis: Lockdown — dropping a red cube triggers a full-board camera scan, the AI projects its chosen card and highlights Intruder moves/targets directly on the board, and reads physical Event cards laid onto the projected scanner slots.*

*Nemesis: Lockdown 的实时桌面游玩——放入一个红色方块会触发一次全棋盘摄像头扫描，AI 投影出其选择的卡牌，并直接在棋盘上高亮显示 Intruder 的移动/目标，同时读取放置在投影扫描槽中的实体 Event 卡牌。*

> - **Live board awareness & persistent match memory.** Combines overhead camera photos with live piece detections, authentic Intruder/Event card decks, and a continuous stateful CLI session across the entire game to plan legal moves, attacks, and ambushes across three playstyles (*Ruthless*, *Tactical*, *Cinematic Horror*).
> - **Beamed Xeno Hive HUD & board highlights.** Drag and scale the HUD directly on the dashboard; it projects 1:1 alongside your physical board with public hand/discard counts, active card display, dimmed spotlight focus, and glowing room/corridor highlights (including Mars Surface Crossroads on Lockdown B).
> - **Physical cube Trigger Pad & real-card scanner.** Drop a red cube onto the calibrated pad to start the AI turn (or disable the pad to run purely via dashboard buttons). When a card calls for Event/Attack choices, lay the physical cards on the projected slots so the camera scans and matches them automatically.
> - **Bring your own AI subscription or API key.** A built-in 3-step setup wizard in **Settings → AI** automatically installs and connects **Google Antigravity**, **Claude Code**, or **OpenAI Codex** subscriptions — or runs your **Anthropic**, **OpenAI**, or **Google Gemini** API key through its official stateful CLI (`claude`, `codex`, or `gemini`) so sessions always preserve full game history.
> - **Audio, optional neural voice narration & table controls.** Includes sci-fi scanning/action SFX, optional on-the-fly voice narration (local GPU/CPU models like Qwen3-TTS, Chatterbox, Kokoro, Piper, or OpenAI/Gemini TTS — off by default), **Undo / Redo**, a collapsible **Chat with Xeno** panel for mid-game corrections, and saved session resume.

- **实时棋盘感知与持久化对局记忆。** 结合顶视摄像头拍摄的照片与实时棋子检测、原版 Intruder/Event 卡组，以及贯穿整场游戏的连续有状态 CLI 会话，来规划合法移动、攻击与伏击，支持三种玩法风格 (*Ruthless*、*Tactical*、*Cinematic Horror*)。
- **投射式 Xeno Hive HUD 与棋盘高亮。** 可直接在仪表盘上拖动和缩放 HUD；它以 1:1 比例与实体棋盘并排投影，显示公开的手牌/弃牌计数、当前激活卡牌显示、暗色聚光灯焦点，以及发光的房间/走廊高亮（包括 Lockdown B 上的 Mars Surface Crossroads）。
- **实体方块 Trigger Pad 与真实卡牌扫描器。** 将红色方块放到校准后的触发垫上即可开始 AI 回合（或禁用触发垫，纯通过仪表盘按钮运行）。当卡牌要求进行 Event/Attack 选择时，将实体卡牌放在投影槽位上，摄像头会自动扫描并匹配。
- **自带 AI 订阅或 API key。** 内置的 3 步设置向导位于 **Settings → AI**，可自动安装并连接 **Google Antigravity**、**Claude Code** 或 **OpenAI Codex** 订阅——或者通过其官方有状态 CLI (`claude`、`codex` 或 `gemini`) 运行你的 **Anthropic**、**OpenAI** 或 **Google Gemini** API key，确保会话始终保留完整的游戏历史记录。
- **音频、可选的神经语音旁白与桌面控制。** 包括科幻扫描/动作音效、可选的实时语音旁白（如 Qwen3-TTS、Chatterbox、Kokoro、Piper 等本地 GPU/CPU 模型，或 OpenAI/Gemini TTS——默认关闭）、**Undo / Redo**、可折叠的 **Chat with Xeno** 面板（用于游戏中的修正），以及已保存会话的恢复功能。

> Full setup and gameplay guide: [**docs/USAGE.md — AI Xeno Player**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/USAGE.md#ai-xeno-player-optional).

完整的设置和玩法指南：[**docs/USAGE.md — AI Xeno Player**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/USAGE.md#ai-xeno-player-optional)。

> ---

---

> ## Requirements

## 需求

> |  |  |
> | --- | --- |
> | 🎥 **Projector** | Short-throw, DLP, ceiling-mounted |
> | 🖥️ **Output device** | Raspberry Pi 4/5 (or any Linux mini PC) connected to the projector |
> | 🌐 **Server** | Any 64-bit Linux (Debian/Ubuntu) or Windows 10/11 machine on the same LAN. A GPU is recommended if you use camera-driven effects. |
> | 📱 **Controller** | Phone / tablet / desktop with a modern browser |
> | 📷 **Board camera (optional)** | USB camera with 4K (3840 × 2160) resolution or higher, connected to the Raspberry Pi for auto calibration and camera-driven effects. Position it so the whole board is visible. |

|  |  |
| --- | --- |
| 🎥 **投影仪** | 短焦、DLP、吸顶安装 |
| 🖥️ **输出设备** | Raspberry Pi 4/5（或任何 Linux mini PC），连接至投影仪 |
| 🌐 **服务器** | 任意 64 位 Linux（Debian/Ubuntu）或 Windows 10/11 设备，位于同一 LAN。如果使用摄像头驱动的效果，推荐使用 GPU。 |
| 📱 **控制设备** | 手机 / 平板 / 桌面设备，需配备现代浏览器 |
| 📷 **板面摄像头（可选）** | USB 摄像头，分辨率为 4K（3840 × 2160）或更高，连接至 Raspberry Pi，用于自动校准和摄像头驱动的效果。请将其放置在可完整看到整个板面的位置。 |

> **Reference setup** I use: BenQ TH671ST projector, ONKRON ceiling holder, Raspberry Pi 5 (8 GB), and an SVPRO IMX678 4K USB camera (`SV-USB4KCAM678U3-IB(5-50B)`) with a 5–50 mm CS-mount lens.

**参考配置** 我使用：BenQ TH671ST 投影仪、ONKRON 吊顶支架、Raspberry Pi 5 (8 GB)，以及一款 SVPRO IMX678 4K USB camera (`SV-USB4KCAM678U3-IB(5-50B)`)，配有 5–50 mm CS-mount 镜头。

> [![Ceiling-mounted BenQ short-throw projector with a USB board camera on an adjustable arm](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/projector-camera-setup.jpg)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/projector-camera-setup.jpg)  
> *The short-throw projector and board camera in the reference setup.*

[![安装在天花板上的 BenQ 短焦投影仪，配有安装在可调节支臂上的 USB 板载相机](https://github.com/McFredward/TableTop-Beamer/raw/master/readme-assets/projector-camera-setup.jpg)](https://github.com/McFredward/TableTop-Beamer/blob/master/readme-assets/projector-camera-setup.jpg)  
*参考配置中的短焦投影仪和板载相机。*

> ---

---

> ## Quick start

## 快速开始

> [Download the latest release](https://github.com/McFredward/TableTop-Beamer/releases/latest) or clone the repository.

[下载最新版本](https://github.com/McFredward/TableTop-Beamer/releases/latest) 或克隆该仓库。

```
git clone https://github.com/McFredward/TableTop-Beamer
cd TableTop-Beamer
./start.sh             # Linux
# Windows: double-click start.bat in File Explorer
```

> The launcher downloads a portable Node 22, installs system deps (with one `sudo`/UAC prompt), runs `npm ci`, boots the server, and opens the dashboard.

启动器会下载便携版 Node 22，安装系统依赖（会触发一次 `sudo` / UAC 提示），运行 `npm ci`，启动服务器，并打开仪表盘。

> The console prints the LAN URLs to open from your phone + Pi:

控制台会打印出需要从你的手机 + Pi 打开的 LAN URL：

```
TT-Beamer is running.
  Dashboard (open on phone/tablet):  http://192.168.x.x:4173/
  Output view (open on the Pi):      http://192.168.x.x:4173/output/
```

> For camera setup, connect the Pi to the projector and USB camera. Open **Projection → Pi output** on the server PC. Pair a Pi with SSH enabled from the dialog, or use **Manual setup command** and run the command in the Pi desktop terminal. The starter opens the projection fullscreen and installs **TT-Beamer Output** in the Pi's application menu. Clear the board, choose **Projection → Auto calibrate**, then turn on **Camera effects**.

对于摄像头设置，将 Pi 连接到投影仪和 USB 摄像头。在服务器 PC 上打开 **Projection → Pi output**。通过对话框配对已启用 SSH 的 Pi，或者使用 **Manual setup command** 并在 Pi 桌面终端中运行该命令。启动程序会全屏打开投影，并在 Pi 的应用程序菜单中安装 **TT-Beamer Output**。清空画板，选择 **Projection → Auto calibrate**，然后开启 **Camera effects**。

> Full walkthrough, manual setup, and troubleshooting: [**docs/INSTALL.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/INSTALL.md).

完整指南、手动设置和故障排除：[**docs/INSTALL.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/INSTALL.md)。

> ---

---

> ## Documentation

## 文档

> |  |  |
> | --- | --- |
> | 📘 [**INSTALL.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/INSTALL.md) | Click-and-run launcher, manual / dev setup, troubleshooting |
> | 📗 [**USAGE.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/USAGE.md) | Aligning the projection, dashboard + settings reference, animation editor, camera event regions, AI Xeno Player, boards, export/import, data layout |
> | 🛠️ [**UTILITIES.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/UTILITIES.md) | Optional helper scripts — hardware-level `xrandr` cropping, seamless video looping |
> | 📷 [**BOARD-VISION.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/BOARD-VISION.md) | Optional EdgeCrafter fine-tuning and how to submit labeled camera scenes as a pull request |

|  |  |
| --- | --- |
| 📘 [**INSTALL.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/INSTALL.md) | 一键运行启动器，手动 / 开发环境配置，故障排除 |
| 📗 [**USAGE.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/USAGE.md) | 投影对齐，dashboard + 设置参考，动画编辑器，相机事件区域，AI Xeno Player，棋盘，导出 / 导入，数据布局 |
| 🛠️ [**UTILITIES.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/UTILITIES.md) | 可选辅助脚本 — 硬件级别 `xrandr` 裁剪，无缝视频循环 |
| 📷 [**BOARD-VISION.md**](https://github.com/McFredward/TableTop-Beamer/blob/master/docs/BOARD-VISION.md) | 可选 EdgeCrafter fine-tuning，以及如何将已标注的相机场景以 pull request 形式提交 |

> [Nemesis camera dataset on Hugging Face](https://huggingface.co/datasets/McFredward/tt-beamer-nemesis-board-vision)

[Nemesis camera dataset on Hugging Face](https://huggingface.co/datasets/McFredward/tt-beamer-nemesis-board-vision)

> ---

---

> ## Performance tips

## 性能提示

> - **Keep `/output/` in the foreground** on the projector Pi. Chromium throttles background tabs, which causes spurious "lost connection" cycles. Fullscreen-kiosk mode on the projector display avoids this entirely.
> - **Default stream settings** (H.264, 1080p, 30 fps source / 60 fps stream cap, 16 Mbit/s) are tuned for a Pi 5 + a 1080p projector on a quiet LAN. In Settings → System (Server Side Rendering) you can set the **codec mode** (Board-specific / Force H.264 / Force VP9), pick a content-hint (detail / motion / auto), and step the bitrate up to Maximum (30 Mbit) or down to Low (3 Mbit) if you see jitter. The codec is **per board** in Board-specific mode (Settings → Board) — Nemesis boards default to VP9, Frostpunk to H.264. **Keep boards on H.264 unless your server has a hardware VP9 encoder** — software VP9 only sustains ~15 fps at 1080p and makes fast effects (e.g. the Snow blizzard) stutter on `/output/`; H.264 reaches the full ~30 fps. Use **Force H.264** to override every board at once.
> - **Adaptive video quality** — when multiple play-then-freeze MP4 rooms are active simultaneously, the runtime automatically downswitches to 480p proxy variants under frame-drop pressure. The toggle is in Settings → System ("Adaptive video quality (auto 480p on frame drops)") and is on by default. You can disable it if you prefer consistent full resolution regardless of load.
> - **Dashboard preview budget** — in **Settings → System → Dashboard preview**, cap the operator dashboard preview frame rate and resolution to reduce CPU/GPU load on the controller without affecting the projector output.

- **让 `/output/` 在投影仪 Pi 上保持前台显示**。Chromium 会限制后台标签页的运行，这会导致反复出现假性的 "lost connection" 循环。在投影仪显示屏上使用全屏 kiosk 模式可以完全避免此问题。
- **默认推流设置** (H.264，1080p，30 fps 源 / 60 fps 推流上限，16 Mbit/s) 针对在负载较低的 LAN 网络中使用 Pi 5 + 1080p 投影仪的场景进行了调优。在 Settings → System (Server Side Rendering) 中，您可以设置 **codec 模式** (Board-specific / Force H.264 / Force VP9)，选择 content-hint (detail / motion / auto)，并在出现抖动时将码率调高至 Maximum (30 Mbit) 或调低至 Low (3 Mbit)。在 Board-specific 模式下，codec 为按板卡设置 (**per board**) (Settings → Board) —— Nemesis 板卡默认使用 VP9，Frostpunk 默认使用 H.264。**除非您的服务器配备了硬件 VP9 编码器，否则请保持板卡使用 H.264** —— 软件 VP9 在 1080p 下只能维持约 15 fps，会导致 `/output/` 上的快速特效 (例如 Snow blizzard) 出现卡顿，而 H.264 则可以达到完整的约 30 fps。使用 **Force H.264** 可以一次性覆盖所有板卡的设置。
- **自适应视频质量** — 当多个 play-then-freeze MP4 房间同时处于活动状态时，运行时会在帧丢失压力下自动切换到 480p 代理版本。该开关位于 Settings → System ("Adaptive video quality (auto 480p on frame drops)") 中，默认开启。如果您希望无论负载如何都保持一致的全分辨率，可以将其关闭。
- **Dashboard 预览预算** — 在 **Settings → System → Dashboard preview** 中，可以限制操作员 Dashboard 预览的帧率和分辨率，以降低控制器上的 CPU/GPU 负载，同时不影响投影仪输出。

> ---

---

> ## Known issues

## 已知问题

> - **Camera recognition can miss or misclassify pieces**, especially when they are partly hidden or washed out by projector light. In one replay test, the round counter was read correctly in 327 of 350 recorded camera frames.
> - Mediasoup ships **no prebuilt worker for ARM64 Windows** — the click-and-run launcher bails fast on ARM64 Windows with a clear message. AMD64 (Intel/AMD 64-bit) is fully supported.

- **相机识别可能会漏检或误分类棋子**，尤其是在它们被部分遮挡或被投影仪光线冲淡的情况下。在一次回放测试中，圆形计数器在 350 帧录制的相机画面中有 327 帧被正确读取。
- Mediasoup **不提供 ARM64 Windows 的预构建 worker** — 点击即运行的启动器在 ARM64 Windows 上会快速退出，并显示明确的提示信息。AMD64 (Intel/AMD 64 位) 得到完全支持。

> ---

---

> ## Roadmap

## 路线图

> - More pre-shipped boards: `Twilight Imperium IV`, `This War of Mine`, …
> - Per-cluster live editor (long-press a cluster pad to open it).

- 更多预置棋盘：`Twilight Imperium IV`、`This War of Mine`，……
- 按集群划分的实时编辑器（长按某个集群面板即可打开）。

> ---

---

> If you want to fork or extend, the full architecture + decision history is documented under `.planning/phases/`. Open a [GitHub issue](https://github.com/McFredward/TableTop-Beamer/issues) for suggestions, or reach me as **McFredward** on Discord.

如果你想进行 fork 或扩展，完整的架构 + 决策历史记录在 `.planning/phases/` 下。打开一个 [GitHub issue](https://github.com/McFredward/TableTop-Beamer/issues) 提出建议，或者在 Discord 上通过 **McFredward** 联系我。

> [GNU General Public License v3.0](https://github.com/McFredward/TableTop-Beamer/blob/master/LICENCE)

[GNU General Public License v3.0](https://github.com/McFredward/TableTop-Beamer/blob/master/LICENCE)
