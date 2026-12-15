---
title: 'MacBook 能感知你输入的内容：从内置运动传感器读取击键'
date: 2026-12-16T01:07:58+08:00
draft: false
source: "Hacker News"
originalTitle: 'ds-kimi/keytremor: Your MacBook can feel what you type: reads keystrokes from the built-in motion sensor (accelerometer + gyroscope). A browser game, the full evaluation, and defenses.'
originalUrl: "https://github.com/ds-kimi/keytremor"
hnUrl: ""
points: 
comments: 
---

> ## keytremor

## keytremor

> [![test](https://github.com/ds-kimi/keytremor/actions/workflows/test.yml/badge.svg)](https://github.com/ds-kimi/keytremor/actions/workflows/test.yml)

[![test](https://github.com/ds-kimi/keytremor/actions/workflows/test.yml/badge.svg)](https://github.com/ds-kimi/keytremor/actions/workflows/test.yml)

> keytremor reads what you type on a MacBook from the laptop's built-in motion sensor.

keytremor 通过笔记本电脑内置的运动传感器读取你在 MacBook 上输入的内容。

> [![keytremor reading keystrokes from a MacBook's motion sensor in real time](https://github.com/ds-kimi/keytremor/raw/main/docs/media/demo.gif)](https://github.com/ds-kimi/keytremor/blob/main/docs/media/demo.gif)

[![keytremor 实时从 MacBook 的运动传感器读取击键](https://github.com/ds-kimi/keytremor/raw/main/docs/media/demo.gif)](https://github.com/ds-kimi/keytremor/blob/main/docs/media/demo.gif)

> The red line is the motion sensor, live. Each spike is one keystroke, and the tag above it is the letter the model read from that spike's 130 ms of vibration. The clip replays a real typing session the model never trained on. It read the Declaration of Independence back as *"that they are endowed by their creator with"*.

红色线条是运动传感器信号，正在实时显示。每个尖峰对应一次按键，尖峰上方的标签则是模型从该尖峰 130 ms 振动信号中读取到的字母。片段回放的是一次真实的打字会话，模型从未在该会话上进行过训练。它把《独立宣言》还原成了 *"that they are endowed by their creator with"*。

> Apple Silicon MacBooks have an accelerometer and a gyroscope inside. On macOS 26 and macOS 27 any app can read them 800 times a second, with no permission prompt and no indicator. Every keystroke shakes the laptop a tiny bit, and each key shakes it a little differently because it sits at a different spot on the chassis. I trained a small neural network on those vibrations. It needs no microphone, no camera and no keylogger.

Apple Silicon MacBooks 内置了加速度传感器和陀螺仪。在 macOS 26 和 macOS 27 上，任何 app 都可以每秒读取 800 次，无需权限提示，也没有任何指示器。每次按键都会让笔记本电脑产生轻微的晃动，而由于每个按键在机身上的位置不同，其造成的晃动也会略有不同。我基于这些振动训练了一个小型神经网络。它不需要麦克风、摄像头，也不需要键盘记录器。

> On typing sessions it never saw, it recovers 87.9% of the characters when it knows *when* each key went down. An app can get that timing with no permission either: macOS's `HIDIdleTime` counter, the trick [BRUTUS](https://arxiv.org/abs/2609.21569) uses, caught 99.7% of key presses within 3 ms of the keyboard ([details below](#what-these-numbers-assume)). Its first guess is the right key 68% of the time. With 31 keys, guessing blindly gets 3%.

在它从未见过的打字会话上，当它知道每个按键*何时*按下时，它能恢复 87.9% 的字符。一个 app 同样无需任何权限就能获取这一计时信息：macOS 的 `HIDIdleTime` 计数器，即 [BRUTUS](https://arxiv.org/abs/2609.21569) 使用的技巧，捕获了 99.7% 的按键，其时间与键盘按键时间的误差在 3 ms 以内（[详情见下文](#what-these-numbers-assume)）。它的首次猜测有 68% 的概率就是正确的按键。在有 31 个按键的情况下，盲目猜测的准确率只有 3%。

> The attack is not mine. [BRUTUS](https://arxiv.org/abs/2609.21569) described it first, without code. I wanted to know how bad it really is on my own laptop, and whether it can be detected or jammed, so this repo has the attack, the full evaluation and a few defenses.

这个攻击不是我提出的。[BRUTUS](https://arxiv.org/abs/2609.21569) 最先描述了该攻击，但没有提供代码。我想知道它在我的笔记本电脑上实际上有多严重，以及它是否可以被检测或干扰，因此本仓库包含了该攻击、完整的评估以及几种防御方法。

> ## Try it

## 试一试

> You need an Apple Silicon MacBook, Python 3.11+ and the Xcode command line tools (`xcode-select --install`). I tested on a MacBook Air M5 with macOS 26.6.2, and rechecked on macOS 27.3 (build 26C62) on 2026-12-15: both sensors still stream at 800 Hz and `HIDIdleTime` is still readable, with no permission prompt. M1 to M4 are untested, so please report what you get. Apple's `/usr/bin/python3` is 3.9: if `make` complains, `brew install python@3.12` and use `make PY=python3.12 venv helpers`.

你需要一台 Apple Silicon MacBook、Python 3.11+ 以及 Xcode command line tools (`xcode-select --install`)。我在搭载 macOS 26.6.2 的 MacBook Air M5 上进行了测试，并在 2026-12-15 于 macOS 27.3 (build 26C62) 上重新验证：两个传感器仍以 800 Hz 的频率传输数据，`HIDIdleTime` 仍可读取，且未出现权限提示。M1 至 M4 尚未测试，因此请告知你所得到的结果。Apple 的 `/usr/bin/python3` 为 3.9 版本：如果 `make` 报错，请运行 `brew install python@3.12`，并使用 `make PY=python3.12 venv helpers`。

```
git clone https://github.com/ds-kimi/keytremor && cd keytremor
make venv helpers
.venv/bin/keytremor play
```

> Your browser opens a small game with three steps.

你的浏览器打开了一个包含三个步骤的小游戏。

> 1. You teach it. Type the sentences on screen, mistakes and all. 3 minutes unlocks the game, but I recommend 15, because the model improves a lot with more of your typing. (The full evaluation used about 1,200 keystrokes per session, over 7 sessions.)
> 2. It trains, which takes about 10 seconds on the Mac's GPU.
> 3. You play. Type anything. Your keys appear on top and the sensor's guesses below, in white when right and red when wrong. The big number is how much of your typing it is reading.

1. 你来训练它。照着屏幕上的句子进行输入，包括错误在内。输入 3 分钟即可解锁游戏，但我建议输入 15 分钟，因为你的输入越多，模型提升就越大。（完整评估中，每次会话约使用 1,200 次按键输入，共进行了 7 次会话。）
2. 它会进行训练，在 Mac 的 GPU 上大约需要 10 秒。
3. 你来体验。输入任意内容。你的按键会显示在上方，传感器的推测结果会显示在下方，猜对时为白色，猜错时为红色。那个大数字表示它当前读取了你多少输入内容。

> After a short teaching round you will score lower than the numbers on this page, which come from about 30 minutes of recorded typing. "Teach it more" adds another round, and every round you type is kept and used.

经过一轮简短的教学后，你的得分会低于本页面上的数值，这些数值来自约 30 分钟的录制打字记录。“Teach it more” 会再增加一轮，而你输入的每一轮都会被保留下来并加以使用。

> [![The game: what you typed on top, what the motion sensor read below, the score on the right](https://github.com/ds-kimi/keytremor/raw/main/docs/media/hero.png)](https://github.com/ds-kimi/keytremor/blob/main/docs/media/hero.png)

[![游戏：上方是你输入的内容，下方是运动传感器读取的数据，右侧是分数](https://github.com/ds-kimi/keytremor/raw/main/docs/media/hero.png)](https://github.com/ds-kimi/keytremor/blob/main/docs/media/hero.png)

> Everything runs on your Mac and nothing is uploaded. Your recordings stay in `data/`, which is gitignored (see [Privacy](#privacy)). The game needs no permission at all, because it gets key timing from the browser page. By default it uses your keyboard only to know *when* a key went down, so the display lines up, and *which* key it was comes from the motion sensor. `keytremor play --sensor-only` finds the keystrokes from the vibrations too. That is harder and it misses some.

所有内容都在你的 Mac 上运行，不会上传任何数据。你的录音保存在 `data/` 中，该目录已被 gitignore 忽略（参见 [隐私](#privacy)）。这款游戏完全不需要任何权限，因为它从浏览器页面获取按键时序。默认情况下，它仅使用你的键盘来判断按键按下的*时间*，以便显示保持同步，而按下的是*哪个*键则由运动传感器确定。`keytremor play --sensor-only` 还能仅通过振动来检测按键击打，这种方式更困难，而且会遗漏一些按键。

> ## How it works

## 工作原理

> Pressing a key flexes and twists the laptop's body by a few hundredths of a g. The gyroscope picks up the twist and the accelerometer picks up the tap, both at 800 Hz. Reading them takes no root, no prompt, and nothing shows up in Privacy settings.

按下按键会使笔记本电脑的机身弯曲并扭转，幅度达几个百分之一 g。陀螺仪可检测到这种扭转，加速度计可检测到敲击，两者的采样频率均为 800 Hz。读取这些数据不需要 root 权限，不会弹出任何提示，在隐私设置中也不会显示任何相关信息。

> A small residual network learns what each of your keys feels like from a few minutes of your typing. After that it guesses each new key from its 130 ms of vibration, and a language model turns the guesses into words.

一个小型残差网络通过几分钟的打字数据，学习每个按键的感觉。之后，它根据每个新按键 130 ms 的振动信号来猜测，并由语言模型将这些猜测转化为单词。

> The sensors and the keyboard are read by three small Swift helpers in `swift/` (`make helpers`). They stamp everything with the same clock, `mach_absolute_time`, so vibrations and keys line up to the millisecond. The machine learning is Python (PyTorch, scikit-learn).

传感器和键盘由 `swift/` 中的三个小型 Swift 辅助程序读取 (`make helpers`)。它们使用同一个时钟 `mach_absolute_time` 为所有数据打上时间戳，从而使振动和按键在毫秒级精度上保持对齐。机器学习部分使用 Python (PyTorch, scikit-learn)。

> ## Results

## 结果

> One typist (me), one MacBook Air M5, 17,458 labelled keystrokes over 12 short sessions on a desk, a lap and a towel. Every number is measured on whole sessions the model never trained on (leave one session out), so the test session has a different surface and posture from the training ones.

一名打字员（我本人），一台 MacBook Air M5，17,458 次已标注的击键，来自在桌面、腿上和毛巾上进行的 12 次短会话。所有数字均在模型从未训练过的完整会话上测量 (leave one session out)，因此测试会话与训练会话的表面和姿势均不相同。

> The table uses the 7 sessions that also recorded the gyroscope: 8,212 keystrokes, 4 on a lap, 2 on a desk, 1 on a towel, all recorded in one sitting of about an hour. I have not measured cross-day performance yet.

表格使用了同时记录了 gyroscope 的 7 个 sessions：8,212 次击键，其中 4 个在腿上，2 个在桌子上，1 个在毛巾上，全部在约一小时的一次连续记录中完成。我尚未测量跨日性能。

> | sensor channels | right key, 1st guess | in top 3 | characters after the language model |
> | --- | --- | --- | --- |
> | accelerometer only | 38.4% | 63.9% | 55.4% |
> | accelerometer + gyroscope | 67.9% | 88.3% | 87.9% |
> | guessing blindly | 3.2% | 9.7% |  |

| 传感器通道 | 第 1 次猜测即为正确按键 | 进入前 3 名 | 经语言模型处理后的字符 |
| --- | --- | --- | --- |
| 仅加速度计 | 38.4% | 63.9% | 55.4% |
| 加速度计 + 陀螺仪 | 67.9% | 88.3% | 87.9% |
| 盲目猜测 | 3.2% | 9.7% |  |

> Both rows use the same folds, the same seeds and the same model, a residual CNN. That is the architecture nested model selection picked most often on the 12 accelerometer-only sessions. Nested selection itself, on all 12 sessions with the accelerometer only, scores 33.4% right key and 41.9% characters.

两行都使用相同的 folds、相同的 seeds 和相同的模型 residual CNN。这是嵌套模型选择在 12 个仅使用 accelerometer 的 sessions 中最常选出的架构。嵌套选择本身在全部 12 个仅使用 accelerometer 的 sessions 上，right key 准确率为 33.4%，characters 准确率为 41.9%。

> Many papers split keystrokes at random, which puts the test session in the training set too. In that easier setting keytremor recovers 94.0% of characters. I give it for comparison only, and it is not the number I report.

许多论文对击键进行随机划分，导致测试会话也出现在训练集中。在这种更简单的设定下，keytremor 能够恢复 94.0% 的字符。我给出该结果仅用于对比，它并不是我所报告的数字。

> The full report, with confusion matrices, learning curves and per-surface numbers, is in [`reports/attack.md`](https://github.com/ds-kimi/keytremor/blob/main/reports/attack.md).

完整报告（包括混淆矩阵、学习曲线和按表面划分的数值）位于 [`reports/attack.md`](https://github.com/ds-kimi/keytremor/blob/main/reports/attack.md)。

> ### What these numbers assume

### 这些数字所基于的假设

> They measure how well the vibration identifies a keystroke. This is a long way from a finished end-to-end keylogger.

他们测量的是振动在多大程度上能够识别出一次击键。这距离一个完整的端到端 keylogger 还很遥远。

> - In the evaluation, keystroke timing comes from the keyboard. Each 130 ms window is cut at the real key-down time, so no keystroke is missed and none is invented.
> - An attacker gets the same timing without any permission from `HIDIdleTime`, the method [BRUTUS](https://arxiv.org/abs/2609.21569) uses. It is an `IOHIDSystem` registry value, readable by any process, that resets on each key press. The `kt-hidtime` helper reads it about 400,000 times a second and uses `CGEventSourceSecondsSinceLastEventType` to drop trackpad and mouse events. It calls no Input Monitoring or Accessibility API, so there is no prompt and nothing appears in Privacy & Security. Typing 317 keys with both running ([`scripts/compare_onsets.py`](https://github.com/ds-kimi/keytremor/blob/main/scripts/compare_onsets.py)), it found 99.7% of the key presses with 99.7% precision, 84% of them within 1 ms of the keyboard's time and 95% within 2.85 ms (worst 4.4 ms). On this Mac, releasing a key almost never resets the counter, so every non-pointer reset is counted as a key-down.
> - That timing match is why 87.9% should hold with no permission, but it has not yet been measured end to end with `HIDIdleTime` timing. `keytremor record` now saves `hid.csv` beside the keyboard ground truth, and [`scripts/hid_timing.py`](https://github.com/ds-kimi/keytremor/blob/main/scripts/hid_timing.py) scores it. `keytremor play --hid-timing` uses this timing in the game.
> - With keyboard timing, the language model knows how many keys were pressed and where each line ended (Enter is cut at the real key). It is not told where the spaces are. It decodes those itself, and backspaces too.
> - The 87.9% comes from 42 prose lines, about 2,400 characters, which is small. Per-surface right-key rates with the gyroscope are 70.8% on a desk, 70.0% on a lap and 53.5% on a towel.

- 在评估中，按键时序来自键盘。每个 130 ms 窗口都以真实的 key-down 时刻切分，因此不会遗漏任何按键，也不会虚构任何按键。
- 攻击者无需任何权限，即可从 `HIDIdleTime` 获得相同的时序信息，这是 [BRUTUS](https://arxiv.org/abs/2609.21569) 采用的方法。它是 `IOHIDSystem` 的一个 registry 值，任何进程均可读取，并在每次按键时重置。`kt-hidtime` helper 每秒读取它约 400,000 次，并使用 `CGEventSourceSecondsSinceLastEventType` 过滤掉 trackpad 事件和鼠标事件。它不调用任何 Input Monitoring 或 Accessibility API，因此不会弹出提示，Privacy & Security 中也不会出现任何记录。在两个工具同时运行的情况下输入 317 个按键（[`scripts/compare_onsets.py`](https://github.com/ds-kimi/keytremor/blob/main/scripts/compare_onsets.py)），其检出的按键占 99.7%，precision 为 99.7%，其中 84% 与键盘记录的时间相差在 1 ms 以内，95% 相差在 2.85 ms 以内（最差为 4.4 ms）。在当前这台 Mac 上，释放按键几乎不会重置计数器，因此每一次非指针设备的重置都被计为一次 key-down。
- 正是这种时序匹配使得 87.9% 的准确率在无权限情况下也应成立，但目前尚未使用 `HIDIdleTime` 时序进行端到端测量。`keytremor record` 现在会将 `hid.csv` 保存到键盘 ground truth 的旁边，[`scripts/hid_timing.py`](https://github.com/ds-kimi/keytremor/blob/main/scripts/hid_timing.py) 则对其进行评估。`keytremor play --hid-timing` 则在游戏中采用这一时序。
- 使用键盘时序时，语言模型知道按下了多少个按键，以及每一行在何处结束（Enter 在真实按键处切分）。它并不知道空格的位置。空格由它自行解码，退格键也由它自行解码。
- 87.9% 这一数字来自 42 行散文文本、约 2,400 个字符，样本量较小。使用陀螺仪时，不同表面上的 right-key 正确率分别为桌面上 70.8%、腿上 70.0% 和毛巾上 53.5%。

> ### Checking the gyroscope

### 检查陀螺仪

> The gyroscope adds 29.5 points, which is large enough that I suspected a leak and audited it ([`results/gyro_audit.json`](https://github.com/ds-kimi/keytremor/blob/main/results/gyro_audit.json), [`scripts/gyro_audit.py`](https://github.com/ds-kimi/keytremor/blob/main/scripts/gyro_audit.py)).

陀螺仪增加了 29.5 点，这一增幅大到让我怀疑存在数据泄漏，于是我对其进行了审计 ([`results/gyro_audit.json`](https://github.com/ds-kimi/keytremor/blob/main/results/gyro_audit.json), [`scripts/gyro_audit.py`](https://github.com/ds-kimi/keytremor/blob/main/scripts/gyro_audit.py))。

> | control | right key, 1st guess |
> | --- | --- |
> | gyroscope only, no accelerometer | 66.6% |
> | gyroscope moved 7.3 s out of line with the keys | 35.2% |
> | gyroscope shuffled between keystrokes of the same session | 35.0% |

| 对照条件 | 正确按键，第一次猜测 |
| --- | --- |
| 仅陀螺仪，无加速度计 | 66.6% |
| 陀螺仪与按键时间错位 7.3 s | 35.2% |
| 同一会话内按键间的陀螺仪数据被打乱 | 35.0% |

> The gain disappears as soon as the gyroscope stops lining up with the keystrokes, so it comes from the keystrokes themselves and not from some timing or session artefact. It is largest on a desk (+48 points) and smallest on a lap (+21). The chassis twists differently for every key position, and the gyroscope sees that better than the accelerometer does.

一旦陀螺仪与按键输入不再对齐，增益便随即消失，因此增益来自按键输入本身，而不是某种时序或会话伪影。在桌面上时增益最大（+48 点），在膝盖上时增益最小（+21 点）。机身在每个按键位置的扭转方式都不同，而陀螺仪对这种扭转的捕捉效果优于加速度计。

> ## Commands

## 命令

> | command | what it does |
> | --- | --- |
> | `keytremor play` | the browser game above |
> | `keytremor record` | record the sensor and your keystrokes while you type prompts (for research; needs Input Monitoring) |
> | `keytremor eval` | the full evaluation: kNN, CNNs, gradient boosting, nested model selection by session |
> | `keytremor live` | the same decoder as a terminal app |
> | `keytremor whoreads` | defense: list every process that has the motion sensor open, no root needed |
> | `keytremor shield` | defense (experimental): jam the sensor by buzzing the trackpad's haptic motor while you type |
> | `keytremor leakcheck` | how much your setup leaks (needs Input Monitoring) |

| 命令 | 作用 |
| --- | --- |
| `keytremor play` | 上文提到的浏览器游戏 |
| `keytremor record` | 在你输入 prompt 时记录传感器数据和按键（用于研究；需要 Input Monitoring） |
| `keytremor eval` | 完整评估：kNN、CNNs、gradient boosting、按 session 进行嵌套模型选择 |
| `keytremor live` | 以终端应用形式运行的相同解码器 |
| `keytremor whoreads` | 防御：列出所有已打开运动传感器的进程，无需 root 权限 |
| `keytremor shield` | 防御（实验性）：在你输入时通过震动触控板的触觉马达来干扰传感器 |
| `keytremor leakcheck` | 检测你的配置会泄漏多少信息（需要 Input Monitoring） |

> The shield has four jamming modes (noise, burst, decoy, sync). Strength is capped, the motor runs at most 50% of the time, and `keytremor stop` kills it. I have not yet measured any of them against an attacker who retrains with the jamming on, so do not count on them for protection.

该 shield 有四种干扰模式 (noise, burst, decoy, sync)。强度有上限，电机运行时间最多占 50%，且 `keytremor stop` 可以将其停止。我尚未在干扰开启的情况下，针对会重新训练的攻击者对其中任何一种模式进行测量，因此不要指望它们提供保护。

> ## Limits

## 限制

> - The attacker is ordinary code running as you: an app, a script, a package dependency. On macOS 26.6.2 and 27.3 that is enough to read both motion sensors.
> - It needs labelled typing from the same person on the same laptop to train on. There is one typist so far, so I do not know whether one person's model reads another person's typing.
> - This repo is a proof of concept, not the ceiling. An attacker with more resources could train a general model on many typists, keyboards and typing techniques (touch typing, hunt-and-peck, different hand positions) so it works without per-victim training data. Treat the per-person requirement above as a limit of this demo, not a defense.
> - All numbers are from one MacBook Air M5 on macOS 26.6.2 (sensor access rechecked on macOS 27.3, 2026-12-15). Other models and macOS versions may differ. If you try it, please open an issue with yours and include the output of `bin/kt-imu --probe`.
> - keytremor is an independent implementation of the BRUTUS attack, published so the risk and the defenses can be measured in the open. See [`docs/disclosure.md`](https://github.com/ds-kimi/keytremor/blob/main/docs/disclosure.md).

- 攻击者是以你的身份运行的普通代码：一个应用、一个脚本或一个包依赖。在 macOS 26.6.2 和 27.3 上，这就足以读取两种运动传感器。
- 它需要同一名打字者在同一台笔记本电脑上输入的带标签打字数据来进行训练。目前只有一名打字者，因此我不知道一个人的模型是否能读取另一个人的打字内容。
- 本仓库是概念验证，而不是上限。拥有更多资源的攻击者可以基于许多打字者、键盘和打字方式（touch typing、hunt-and-peck、不同的手部位置）训练一个通用模型，使其无需针对每位受害者的训练数据即可工作。将上文所述的针对单个人的要求视为本演示的局限，而不是防御手段。
- 所有数值均来自一台运行 macOS 26.6.2 的 MacBook Air M5（传感器访问权限已于 2026-12-15 在 macOS 27.3 上重新确认）。其他机型和 macOS 版本可能有所不同。如果你尝试运行，请提交一个 issue，并附上你的相关信息以及 `bin/kt-imu --probe` 的输出。
- keytremor 是 BRUTUS 攻击的独立实现，发布它的目的是让风险和防御措施能够在公开环境中得到衡量。参见 [`docs/disclosure.md`](https://github.com/ds-kimi/keytremor/blob/main/docs/disclosure.md)。

> Only run it on your own typing, on your own Mac. Reading what someone else types without their consent is illegal in most countries. See [Legal](#legal).

请仅在您自己的 Mac 上运行它，仅测试您自己的输入。未经他人同意读取他人输入的内容，在大多数国家都是非法的。详见 [法律](#legal)。

> ## Privacy

## 隐私

> keytremor infers keystrokes, so here is exactly what it stores.

keytremor 推断击键，所以下面就是它确切存储的内容。

> - `play` saves your teaching rounds in `data/me/play-*/`: the sensor trace and the characters you typed (`keys.csv`).
> - `record` and `leakcheck --keep` save the same in `data/<typist>/<session>/`. They use a system-wide keyboard tap (Input Monitoring permission), so keys you type in other apps during a recording are saved too. Password fields are protected by macOS secure input.
> - The shield writes logs to `~/.keytremor/`. The `sync` mode log holds keystroke timings, without the characters.

- `play` 会将你的教学轮次保存到 `data/me/play-*/`：传感器轨迹以及你输入的字符 (`keys.csv`)。
- `record` 和 `leakcheck --keep` 会将相同内容保存到 `data/<typist>/<session>/`。它们使用系统级的键盘监听 (Input Monitoring permission)，因此在录制期间你在其他应用中输入的按键也会被保存。密码字段受 macOS secure input 的保护。
- shield 会将日志写入 `~/.keytremor/`。`sync` 模式的日志仅保存击键时间，不包含字符。

> Delete everything with `rm -rf data/ ~/.keytremor/`. Nothing leaves your Mac.

使用 `rm -rf data/ ~/.keytremor/` 删除所有内容。没有任何内容会离开你的 Mac。

> ## Legal

## 法律

> keytremor is non-commercial security research, published so a known side channel can be measured and defended against. It is for your own typing on hardware you own or are authorized to test. You are responsible for how you use it and for following the law where you are. It comes with no warranty and no support, and `shield` drives the trackpad motor at your own risk. It is an independent project, not affiliated with or endorsed by Apple Inc.; Apple, MacBook and macOS are trademarks of Apple Inc.

keytremor 是非商业性的安全研究项目，发布目的是为了让一个已知的侧信道能够被测量并加以防御。本项目仅供你在自己拥有的硬件上，或经授权测试的硬件上，测试自己的打字行为。你需对如何使用它以及遵守所在地的法律承担责任。本项目不提供任何担保或支持，使用 `shield` 驱动触控板马达的风险由你自行承担。本项目为独立项目，与 Apple Inc. 无隶属关系，也未获其认可；Apple、MacBook 和 macOS 是 Apple Inc. 的商标。

> Full text: [DISCLAIMER.md](https://github.com/ds-kimi/keytremor/blob/main/DISCLAIMER.md). Third-party notices: [THIRD\_PARTY\_NOTICES.md](https://github.com/ds-kimi/keytremor/blob/main/THIRD_PARTY_NOTICES.md).

全文：[DISCLAIMER.md](https://github.com/ds-kimi/keytremor/blob/main/DISCLAIMER.md)。第三方声明：[THIRD\_PARTY\_NOTICES.md](https://github.com/ds-kimi/keytremor/blob/main/THIRD_PARTY_NOTICES.md)。

> ## Credits

## 致谢

> - BRUTUS, "Et Tu, MacBook?" ([arXiv:2609.21569](https://arxiv.org/abs/2609.21569)), for describing the attack.
> - [olvvier/apple-silicon-accelerometer](https://github.com/olvvier/apple-silicon-accelerometer) and [taigrr/apple-silicon-accelerometer](https://github.com/taigrr/apple-silicon-accelerometer) (MIT) for the sensor's device and report layout.
> - [os6/nospeaker](https://github.com/os6/nospeaker) (MIT) for driving the trackpad's haptic motor.
> - The language model's word list comes from public-domain Project Gutenberg books ([`corpus/README.md`](https://github.com/ds-kimi/keytremor/blob/main/corpus/README.md)).

- BRUTUS, "Et Tu, MacBook?" ([arXiv:2609.21569](https://arxiv.org/abs/2609.21569))，用于描述该攻击。
- [olvvier/apple-silicon-accelerometer](https://github.com/olvvier/apple-silicon-accelerometer) 和 [taigrr/apple-silicon-accelerometer](https://github.com/taigrr/apple-silicon-accelerometer) (MIT)，用于提供传感器的设备和报告布局。
- [os6/nospeaker](https://github.com/os6/nospeaker) (MIT)，用于驱动触控板的触觉马达。
- 语言模型的单词列表来自公有领域的 Project Gutenberg 书籍 ([`corpus/README.md`](https://github.com/ds-kimi/keytremor/blob/main/corpus/README.md))。

> ## Star history

## Star 历史

> [![Star History Chart](https://camo.githubusercontent.com/e0b4ed31cf2a8b3845d17799f4aa3de7310b9096c7988ea85c013b6bbff1ce5f/68747470733a2f2f6170692e737461722d686973746f72792e636f6d2f7376673f7265706f733d64732d6b696d692f6b65797472656d6f7226747970653d44617465)](https://star-history.com/#ds-kimi/keytremor&Date)

[![Star History Chart](https://camo.githubusercontent.com/e0b4ed31cf2a8b3845d17799f4aa3de7310b9096c7988ea85c013b6bbff1ce5f/68747470733a2f2f6170692e737461722d686973746f72792e636f6d2f7376673f7265706f733d64732d6b696d692f6b65797472656d6f7226747970653d44617465)](https://star-history.com/#ds-kimi/keytremor&Date)

> ## Cite

## 引用

```
@software{keytremor,
  title  = {keytremor: reading keystrokes from a MacBook's motion sensors},
   = {Kuc, Kimi},
  year   = {2026},
  url    = {https://github.com/ds-kimi/keytremor},
  license = {MIT}
}
```

> Made by Kimi Kuc. MIT license, see [LICENSE](https://github.com/ds-kimi/keytremor/blob/main/LICENSE) and [DISCLAIMER.md](https://github.com/ds-kimi/keytremor/blob/main/DISCLAIMER.md).

由 Kimi Kuc 开发。MIT 许可证，见 [LICENSE](https://github.com/ds-kimi/keytremor/blob/main/LICENSE) 和 [DISCLAIMER.md](https://github.com/ds-kimi/keytremor/blob/main/DISCLAIMER.md)。
