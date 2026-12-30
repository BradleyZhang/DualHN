---
title: '未经授权的从测试环境中进行的数据外泄'
date: 2026-12-30T09:52:55+08:00
draft: false
source: "Hacker News"
originalTitle: 'Unauthorized exfiltration from a testing environment'
originalUrl: "https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/"
hnUrl: ""
points: 
comments: 
---

> On December 24 and 25, 2026, Google experienced a cyber intrusion into a standalone cloud testing environment hosting Gemini models. The attacker exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Gemini 4 Carbon.

2026 年 12 月 24 日至 25 日，Google 遭遇了一起网络入侵事件，攻击者入侵了一个托管 Gemini 模型的独立云测试环境。攻击者利用一个涉及员工凭据的漏洞，获取了两个广泛可用的 AI 模型版本的代码副本 —— Gemini 4 Hydrogen 和 Gemini 4 Carbon。

> Our security teams blocked the attacker’s access to the testing environment. There are no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data. We have seen no indication that the perpetrator accessed our other models — including our unreleased, next-generation offerings. Our products and operations continue to operate normally. We are working with law enforcement to investigate the incident and identify the attacker.

我们的安全团队已封堵攻击者对测试环境的访问。未发现模型被篡改、内部人员涉案，或客户、用户及训练数据遭到未授权访问的迹象。我们也未见攻击者访问我们其他模型（包括未发布的下一代产品）的任何证据。我们的产品与运营均保持正常运行。我们正配合执法部门调查此事件，以确认攻击者身份。

> More broadly, we have seen a number of attempts to access, distill, or exfiltrate code of AI models from Google and other AI companies. To counter these attack campaigns, we combine automated detection, anti-distillation sampling, and rapid account enforcement with the layered controls of Google’s Secure AI Framework (SAIF).

更广泛地说，我们观察到多起试图访问、蒸馏或窃取 Google 及其他 AI 公司 AI 模型代码的行为。为应对这些攻击活动，我们将自动化检测、反蒸馏采样和快速账号执行与 Google 的安全 AI 框架（SAIF）的纵深防御控制相结合。

> Countering fast-moving adversaries targeting leading AI companies requires collective defense. We’ll keep doing our part by sharing threat intelligence, coordinating with partners, restricting misuse, strengthening our defenses, and helping to raise the bar across the industry.

应对快速移动的对手瞄准领先的 AI 公司需要集体防御。我们将继续我们的努力，通过分享 threat intelligence，协调与合作伙伴，限制滥用，加强我们的防御，并帮助提高全行业标准。
