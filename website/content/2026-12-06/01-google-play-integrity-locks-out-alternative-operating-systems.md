---
title: 'Google Play 完整性锁定替代操作系统'
date: 2026-12-06T10:21:14+08:00
draft: false
source: "Hacker News"
originalTitle: 'Google Play Integrity locks out alternative operating systems'
originalUrl: "https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems"
hnUrl: ""
points: 
comments: 
---

> In 2022, [Google](https://consumerrights.wiki/w/Google "Google") announced the deprecation of SafetyNet Attestation API and its replacement with **Play Integrity API**; the former was fully turned down in January 2025.[^1]

2022 年， [Google](https://consumerrights.wiki/w/Google "Google") 公告 SafetyNet Attestation API 的废弃及其替代品 **Play Integrity API**；前者于 2025 年 1 月被彻底下线。[^1]

> ## Background

## 背景

> As the Play Integrity API relies on Google to certify devices, any applications requiring `MEETS_DEVICE_INTEGRITY` or `MEETS_STRONG_INTEGRITY` are only allowed on operating systems that Google allows. These integrity tiers are also only available for devices using Android version 13 and later.[^2]

由于 Play Integrity API 依赖 Google 对设备进行认证，任何需要 `MEETS_DEVICE_INTEGRITY` 或 `MEETS_STRONG_INTEGRITY` 的应用仅限在 Google 允许的操作系统上运行。这些完整性等级也仅适用于运行 Android 13 及更高版本的设备。[^2]

> ## Alternative operating systems locked out

## 替代操作系统被拒之门外

> In 2026, owners running GrapheneOS reported that [Volkswagen](https://consumerrights.wiki/w/Volkswagen "Volkswagen") 's official app would no longer let them control their cars; Volkswagen's support e-mail stated the app was supported only on " [Android](https://consumerrights.wiki/w/Android "Android") devices with supported operating system versions" and not on "custom ROMs, e.g. GrapheneOS, LineageOS," because it "relies on security-relevant system components and certified Android standards."[^3] A related Volkswagen change, the [Volkswagen Carnet API shutdown](https://consumerrights.wiki/w/Volkswagen_Carnet_API_shutdown "Volkswagen Carnet API shutdown"), routed third-party vehicle-data access through an official Volkswagen Group app.[^4]

2026 年，运行 GrapheneOS 的车主报告称，[Volkswagen](https://consumerrights.wiki/w/Volkswagen "Volkswagen") 的官方应用不再允许他们控制汽车；Volkswagen 的支持电子邮件称，该应用仅支持“运行受支持操作系统版本的 [Android](https://consumerrights.wiki/w/Android "Android") 设备”，而不支持“自定义 ROM，例如 GrapheneOS、LineageOS”，因为该应用“依赖于安全相关系统组件和经过认证的 Android 标准”。[^3] 一项相关的 Volkswagen 变更，即 [Volkswagen Carnet API shutdown](https://consumerrights.wiki/w/Volkswagen_Carnet_API_shutdown "Volkswagen Carnet API shutdown")，将第三方车辆数据访问路由经由官方 Volkswagen Group 应用。[^4]

> Government identity software has adopted the same requirement. The Android app for the European Union's Digital Identity Wallet enforces Play Integrity; in February 2025, users opened a request on its official code repository titled "Please remove the requirement for Google Play Integrity," reporting that the check shut LineageOS, GrapheneOS, unlocked-bootloader, and older devices out of their digital government documents.[^5] The European Union's age-verification app drew the same criticism in July 2025 for requiring a Google-approved Android device or an [iPhone](https://consumerrights.wiki/w/IPhone "IPhone"); its developer, Scytales, responded that the app is a [white-label product](https://en.wikipedia.org/wiki/white-label_product "wikipedia:white-label product") and that Play Integrity is only one of the device checks an implementer can use.[^6][^7]

政府身份软件也采用了相同的要求。欧盟数字身份钱包 的 Android 应用强制执行 Play Integrity；2025 年 2 月，用户在其官方代码仓库中发起了一项名为“请移除 Google Play Integrity 要求”的请求，报告称该检查将 LineageOS、GrapheneOS、解锁 Bootloader 以及旧设备拒之门外，无法访问其数字政府文件。[^5] 欧盟的年龄验证应用在 2025 年 7 月也遭遇了同样的批评，因为它要求使用 Google 认证的 Android 设备或 iPhone；其开发商 Scytales 回应称，该应用是一款 白标产品，而 Play Integrity 只是实现者可以使用的设备检查之一。[^6][^7]

> ### Google's response

### Google 的回复

> Google presents the API as an anti-fraud and anti-abuse tool. Its documentation says the service helps a developer "check that user actions and server requests are coming from your genuine app, installed by [Google Play](https://consumerrights.wiki/w/Google_Play "Google Play"), running on a genuine and certified Android device," and positions it against tampered app binaries, automated bots, and access from risky environments.[^8]

Google 将 API 呈现为一种反欺诈和反滥用工具。其文档说明，该服务帮助开发者“检查用户操作和服务器请求是否来自你的真实应用，该应用已由 [Google Play](https://consumerrights.wiki/w/Google_Play "Google Play") 安装，并运行在一台真实且已认证的 Android 设备上”，并将该服务定位为对抗篡改后的应用二进制文件、自动化机器人以及来自风险环境的访问。[^8]

> ## GrapheneOS's objection

## GrapheneOS 的反对意见

> GrapheneOS argued the exclusion is a business decision rather than a security one, and that an app wanting a genuine hardware-backed guarantee already has a better tool.[^9] Its attestation compatibility guide says an app can support GrapheneOS "by using the standard Android hardware attestation API and permitting our official release signing keys," an approach it calls stronger than Play Integrity because it can "whitelist the keys of alternate operating systems."[^9] The project states the reason apps decline to do so directly:

GrapheneOS 指出，排除行为是商业决策而非安全考量，且想要真正的硬件背书保证的应用已经拥有更好的工具[^9]。其 attestation compatibility guide 称，应用可通过使用 standard Android hardware attestation API 并许可 our official release signing keys，该方法称其比 Play Integrity 更强，因为它可以 whitelist the keys of alternate operating systems[^9]。项目陈述应用直接拒绝的原因：

> > "The only reason they aren't permitting it is because we do not license Google Mobile Services (GMS) and these apps are enforcing Google's business interests rather than security."[^9]

他们不予批准它唯一的原因是因为我们没有授权 Google Mobile Services (GMS)，而这些应用是在强制执行 Google 的商业利益，而不是安全。

![](https://consumerrights.wiki/thumb.php?f=GrapheneOS-attestation-guide-business-interests.png&width=720)

> The GrapheneOS attestation compatibility guide states that apps blocking the system through Play Integrity do so because GrapheneOS does not license Google Mobile Services and "these apps are enforcing Google's business interests rather than security."

GrapheneOS 认证兼容性指南指出，通过 Play Integrity 阻塞系统的应用这样做是因为 GrapheneOS 不授权 Google Mobile Services，这些应用正在强化 Google 的商业利益，而非安全。

> In May 2026, *Android Authority* reported the same position, quoting GrapheneOS that "Google's Play Integrity API bans using GrapheneOS despite it being far more secure than anything they permit" and describing the purpose of such checks, in the project's words, as "disallowing people from using hardware and software not approved by [Apple](https://consumerrights.wiki/w/Apple "Apple") or [Google](https://consumerrights.wiki/w/Google "Google")."[^10]

2026 年 5 月，*Android Authority* 报道了相同立场，引用 GrapheneOS "Google's Play Integrity API bans using GrapheneOS despite it being far more secure than anything they permit" 并说明此类检查的目的，在项目话语中，as "不允许人们使用 hardware and software not approved by [Apple](https://consumerrights.wiki/w/Apple "Apple") or [Google](https://consumerrights.wiki/w/Google "Google")."[^10]

> ## Alternatives and pushback

## 替代方案与反对意见

> Unified Attestation presents itself as "a free, open-source alternative to Google Play Integrity" that an app can run alongside Google's own check; it is led by Volla Systeme GmbH.[^11] GrapheneOS opposes that scheme as well, arguing it would replace Google's gatekeeping with a new vendor-managed allow-list rather than open access to any hardened operating system.[^12][^13]

Unified Attestation 自称是“Google Play Integrity 的免费开源替代方案”，应用可以将其与 Google 自身的检查并行运行；该项目由 Volla Systeme GmbH 主导。[^11] GrapheneOS 也反对该方案，认为它会用一种由供应商管理的新允许列表取代 Google 的把关，而不是对任何强化操作系统开放访问。[^12][^13]

> [^1]: ["About the SafetyNet Attestation API deprecation"](https://web.archive.org/web/20261021230103/https://developer.android.com/privacy-and-security/safetynet/deprecation-timeline). *Android Developers*. 2026-03-06. Archived from the original on 2026-10-21. Retrieved 2026-10-21.

[^1]: ["关于 SafetyNet Attestation API 的废弃"](https://web.archive.org/web/20261021230103/https://developer.android.com/privacy-and-security/safetynet/deprecation-timeline). *Android Developers* 2026-03-06. 原文存档于 2026-10-21. 检索于 2026-10-21.

> [^2]: ["Integrity verdicts"](https://developer.android.com/google/play/integrity/verdicts). *Android Developers*. 2026-10-23. [Archived](https://web.archive.org/web/20261118132109/https://developer.android.com/google/play/integrity/verdicts) from the original on 2026-11-18. Retrieved 2026-12-04.

[^2]: ["Integrity verdicts"](https://developer.android.com/google/play/integrity/verdicts)。*Android Developers*。2026-10-23。[已归档](https://web.archive.org/web/20261118132109/https://developer.android.com/google/play/integrity/verdicts)，原文归档于 2026-11-18。检索于 2026-12-04。

> [^3]: iswrong (2026-06-17). ["Volkswagen App"](https://discuss.grapheneos.org/d/35949-volkswagen-app/50). *GrapheneOS*. [Archived](https://web.archive.org/web/20260617200421/https://discuss.grapheneos.org/d/35949-volkswagen-app/50) from the original on 2026-06-17. Retrieved 2026-12-04.

[^3]: iswrong (2026-06-17). ["Volkswagen App"](https://discuss.grapheneos.org/d/35949-volkswagen-app/50). *GrapheneOS*. 于 2026-06-17 从原始内容[归档](https://web.archive.org/web/20260617200421/https://discuss.grapheneos.org/d/35949-volkswagen-app/50)。检索于 2026-12-04。

> [^4]: Born, Günter (2026-05-29). ["VW und Audi sperren API-Schnittstelle; "Smart-Home-Blackout" seit 27.05.2026 – Teil 1"](https://borncity.com/blog/2026/05/29/vw-und-audi-sperren-api-schnittstelle-smart-home-blackout-seit-27-05-2026-teil-1/) \[VW and Audi block API interface; "smart home blackout" since May 27, 2026 – Part 1\]. *Borncity* (in Deutsch). [Archived](https://web.archive.org/web/20260531220019/https://borncity.com/blog/2026/05/29/vw-und-audi-sperren-api-schnittstelle-smart-home-blackout-seit-27-05-2026-teil-1/) from the original on 2026-05-31. Retrieved 2026-12-04.

[^4]: Born, Günter (2026-05-29). [「VW und Audi sperren API-Schnittstelle; "Smart-Home-Blackout" seit 27.05.2026 – Teil 1」](https://borncity.com/blog/2026/05/29/vw-und-audi-sperren-api-schnittstelle-smart-home-blackout-seit-27-05-2026-teil-1/) [VW 和 Audi 封锁 API 接口；自 2026 年 5 月 27 日起发生“智能家居瘫痪”——第 1 部分]. *Borncity* (德语). [已归档](https://web.archive.org/web/20260531220019/https://borncity.com/blog/2026/05/29/vw-und-audi-sperren-api-schnittstelle-smart-home-blackout-seit-27-05-2026-teil-1/) 于 2026-05-31. 访问日期：2026-12-04.

> [^5]: BoGnY (2025-02-21). ["Please remove the requirement for Google Play Integrity"](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/issues/287). *[GitHub](https://consumerrights.wiki/w/GitHub "GitHub")*. [Archived](https://ghostarchive.org/archive/6VlST) from the original on 2026-12-04. Retrieved 2026-12-04.

[^5]: BoGnY (2025-02-21). ["移除 Google Play Integrity 的要求"](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/issues/287). *[GitHub](https://consumerrights.wiki/w/GitHub "GitHub")*. [存档于](https://ghostarchive.org/archive/6VlST) 原始内容 2026-12-04. 检索于 2026-12-04.

> [^6]: Holwerda, Thom (2025-07-28). ["The EU's age-verification application requires a Google or Apple account and Google-approved Android device or iPhone"](https://www.osnews.com/story/142908/the-eus-age-verification-application-requires-a-google-or-apple-account-and-google-approved-android-device-or-iphone/). *OSNews*. [Archived](https://ghostarchive.org/archive/atqyW) from the original on 2026-12-05. Retrieved 2026-12-04.

[^6]: Holwerda, Thom (2025-07-28). ["欧盟的年龄验证应用程序要求 Google 或 Apple 账户以及 Google 批准的 Android 设备或 iPhone"](https://www.osnews.com/story/142908/the-eus-age-verification-application-requires-a-google-or-apple-account-and-google-approved-android-device-or-iphone/). *OSNews*. [存档](https://ghostarchive.org/archive/atqyW) 来自原始内容，存档于 2026-12-05。检索于 2026-12-04。

> [^7]: Burt, Chris (2025-07-30). ["EU Age Verification app integrity checks won't depend on Google, Apple: Scytales"](https://www.biometricupdate.com/202507/eu-age-verification-app-integrity-checks-wont-depend-on-google-apple-scytales). *Biometric Update*. [Archived](https://web.archive.org/web/20250730220548/https://www.biometricupdate.com/202507/eu-age-verification-app-integrity-checks-wont-depend-on-google-apple-scytales) from the original on 2025-07-30. Retrieved 2026-12-04.

[^7]: Burt, Chris (2025-07-30). ["欧盟年龄验证应用的完整性检查不会依赖 Google、Apple：Scytales"](https://www.biometricupdate.com/202507/eu-age-verification-app-integrity-checks-wont-depend-on-google-apple-scytales). *Biometric Update*. [存档](https://web.archive.org/web/20250730220548/https://www.biometricupdate.com/202507/eu-age-verification-app-integrity-checks-wont-depend-on-google-apple-scytales)自 2025-07-30 的原始版本。检索于 2026-12-04。

> [^8]: ["Play Integrity API overview"](https://developer.android.com/google/play/integrity/overview). *Android Developers*. 2026-11-13. [Archived](https://web.archive.org/web/20261201204715/https://developer.android.com/google/play/integrity/overview) from the original on 2026-12-01. Retrieved 2026-12-04.

[^8]: ["Play Integrity API 概览"](https://developer.android.com/google/play/integrity/overview). *Android Developers*. 2026-11-13. [归档](https://web.archive.org/web/20261201204715/https://developer.android.com/google/play/integrity/overview) 自原文于 2026-12-01。检索于 2026-12-04。

> [^9]: ["Attestation compatibility guide"](https://grapheneos.org/articles/attestation-compatibility-guide). *GrapheneOS*. [Archived](https://web.archive.org/web/20261201105315/https://grapheneos.org/articles/attestation-compatibility-guide) from the original on 2026-12-01. Retrieved 2026-12-04.

[^9]: ["Attestation compatibility guide"](https://grapheneos.org/articles/attestation-compatibility-guide)。*GrapheneOS*。[已归档](https://web.archive.org/web/20261201105315/https://grapheneos.org/articles/attestation-compatibility-guide) 于 2026-12-01 从原文存档。检索于 2026-12-04。

> [^10]: Sharma, Adamya (2026-05-10). ["GrapheneOS says Google is making life harder for rival operating systems and devices"](https://www.androidauthority.com/grapheneos-google-apple-approved-devices-web-warning-3665319/). *Android Authority*. [Archived](https://web.archive.org/web/20260511163818/https://www.androidauthority.com/grapheneos-google-apple-approved-devices-web-warning-3665319/) from the original on 2026-05-11. Retrieved 2026-12-04.

[^10]: Sharma, Adamya (2026-05-10). ["GrapheneOS 表示 Google 让竞争操作系统和设备的生活更困难"] (https://www.androidauthority.com/grapheneos-google-apple-approved-devices-web-warning-3665319/). *Android Authority*. [Archived] (https://web.archive.org/web/20260511163818/https://www.androidauthority.com/grapheneos-google-apple-approved-devices-web-warning-3665319/) 原文于2026-05-11。检索于2026-12-04。

> [^11]: ["Unified Attestation"](https://uattest.net/). *Unified Attestation*. Volla Systeme GmbH. [Archived](https://web.archive.org/web/20260818002233/https://uattest.net/) from the original on 2026-08-18. Retrieved 2026-12-04.

[^11]: ["Unified Attestation"](https://uattest.net/). *Unified Attestation*. Volla Systeme GmbH. [存档](https://web.archive.org/web/20260818002233/https://uattest.net/) 原始内容存档于 2026-08-18。于 2026-12-04 检索。

> [^12]: GrapheneOS (2026-03-09). ["GrapheneOS on X"](https://x.com/GrapheneOS/status/2031041385554386960). *[X](https://consumerrights.wiki/w/X "X")*. [Archived](https://web.archive.org/web/20261205011414/https://ruf.st/GrapheneOS/status/2031041385554386960) from the original on 2026-12-05. Retrieved 2026-12-04.

[^12]: GrapheneOS (2026-03-09). ["GrapheneOS 在 X"](https://x.com/GrapheneOS/status/2031041385554386960). *[X](https://consumerrights.wiki/w/X "X")*. [归档](https://web.archive.org/web/20261205011414/https://ruf.st/GrapheneOS/status/2031041385554386960) 来自原始档案于 2026-12-05. 检索 2026-12-04.

> [^13]: Cubbins, Dwayne (2026-03-10). ["GrapheneOS calls on privacy-focused app developers to boycott European Unified Attestation"](https://piunikaweb.com/2026/03/10/grapheneos-calls-on-privacy-focused-app-developers-to-boycott-european-unified-attestation/). *PiunikaWeb*. [Archived](https://web.archive.org/web/20260311163555/https://piunikaweb.com/2026/03/10/grapheneos-calls-on-privacy-focused-app-developers-to-boycott-european-unified-attestation/) from the original on 2026-03-11. Retrieved 2026-12-04.

[^13]: Cubbins, Dwayne (2026-03-10) 。 ["GrapheneOS 呼吁隐私导向的应用开发者抵制 European Unified Attestation （欧洲统一凭证）"](https://piunikaweb.com/2026/03/10/grapheneos-calls-on-privacy-focused-app-developers-to-boycott-european-unified-attestation/)。 *PiunikaWeb* 。 [Archived](https://web.archive.org/web/20260311163555/https://piunikaweb.com/2026/03/10/grapheneos-calls-on-privacy-focused-app-developers-to-boycott-european-unified-attestation/) 最初发表于 2026-03-11 。获取于 2026-12-04 。

> [^14]: Schoon, Ben (2026-03-01). ["Motorola confirms GrapheneOS partnership for a future smartphone"](https://9to5google.com/2026/03/01/motorola-confirms-grapheneos-partnership-for-a-future-smartphone-porting-features/). *9to5Google*. [Archived](https://web.archive.org/web/20260302181802/https://9to5google.com/2026/03/01/motorola-confirms-grapheneos-partnership-for-a-future-smartphone-porting-features/) from the original on 2026-03-02. Retrieved 2026-12-04.

[^14]: Schoon, Ben (2026-03-01). ["Motorola 确认未来智能手机将开展 GrapheneOS 合作"](https://9to5google.com/2026/03/01/motorola-confirms-grapheneos-partnership-for-a-future-smartphone-porting-features/). *9to5Google*. [已归档](https://web.archive.org/web/20260302181802/https://9to5google.com/2026/03/01/motorola-confirms-grapheneos-partnership-for-a-future-smartphone-porting-features/) 来自原始内容，于 2026-03-02。已于 2026-12-04 获取。
