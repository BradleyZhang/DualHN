---
title: 'HashiCorp HCP Terraform 在周末后仍处于停机状态'
date: 2026-12-16T00:31:48+08:00
draft: false
source: "Hacker News"
originalTitle: 'HashiCorp Services Status'
originalUrl: "https://status.hashicorp.com/"
hnUrl: ""
points: 
comments: 
---

> We’re currently experiencing issues[We are providing an update on the HCP Terraform environment (previously known as Terraform Cloud, Terraform SaaS).](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

我们目前遇到了一些问题[我们正在提供关于 HCP Terraform 环境的最新信息 (此前称为 Terraform Cloud, Terraform SaaS)。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> [We have fully restored service of HCP Terraform and customers can resume operations.

[我们已完全恢复 HCP Terraform 的服务，客户可以恢复操作了。

> Required Customer Actions:  
> To support a controlled resumption of operations following the service suspension, we have turned off auto-apply on all runs and workspaces. This will allow customers to resume operations at their discretion.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

需要客户执行的操作：  
为了支持在服务暂停后受控恢复运营，我们已在所有 runs 和 workspaces 上关闭 auto-apply。这将允许客户自行决定恢复运营。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> - [Upon restoration customers will need to log into HCP Terraform and re-enable auto approve at their discretion.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

- [恢复后，客户需要登录 HCP Terraform，并自行决定是否重新启用 auto approve。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> [For your investigation purposes, we extended audit logging retention for Standard or Premium Tier customers to include logging data dating back to, and including, November 26th, 2026. Extended retention will expire on December 28th, 2026 and we will resume the normal 14 day retention period at that time.  
> Standard or Premium Tier customers can access their audit trails via the Audit trails API.

为便于您进行调查，我们已延长 Standard 或 Premium Tier 客户的审计日志保留期限，现已包含可追溯至 2026 年 11 月 26 日（包含当日）的日志数据。延长后的保留期限将于 2026 年 12 月 28 日到期，届时我们将恢复正常的 14 天保留期限。
Standard 或 Premium Tier 客户可通过 Audit trails API 访问其审计记录。

> If you need assistance, please contact customer support at https://www.ibm.com/mysupport/s/?language=en\_US.

如果您需要帮助，请联系客户支持：https://www.ibm.com/mysupport/s/?language=en\_US。

> What Have We Done  
> We initiated an investigation under our established incident response process and subsequently validated certain security hardening actions and system integrity. We conducted security hardening and resilience improvements based on investigation findings to date.

我们已经做了什么

我们按照既定的事件响应流程启动了调查，并随后验证了某些安全加固措施和系统完整性。基于迄今为止的调查结果，我们进行了安全加固和韧性改进。

> We have taken a number of proactive security hardening measures within the HCP Terraform environment.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

[我们已在 HCP Terraform 环境中采取了一系列主动的安全加固措施。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> - [Rotation within the HCP Terraform environment of all cloud access credentials; internal service-to-service credentials; source control related credentials; and internal cryptography keys.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)
> - [Updates to network segmentation between HCP Terraform services; service access policies; and service trust policies.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)
> - [Rebuilt the hosting infrastructure and deployment infrastructure for HCP Terraform.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)
> - [We have removed all bots from the HashiCorp GitHub organization.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

- [轮换 HCP Terraform 环境中的所有云访问凭据；内部服务间凭据；源代码控制相关凭据；以及内部加密密钥。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)
- [更新 HCP Terraform 服务之间的网络分段；服务访问策略；以及服务信任策略。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)
- [重建了 HCP Terraform 的托管基础设施和部署基础设施。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)
- [我们已从 HashiCorp GitHub 组织中移除了所有机器人。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> [What Have We Verified  
> Our investigation and validation activities have produced the following findings:

[我们验证了什么
我们的调查和验证活动得出了以下结论：

> Signing Keys: Our investigation into the exposure of the signing keys is complete and did not identify evidence that the keys were compromised or exfiltrated.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

[签名密钥：我们对签名密钥暴露事件的调查已完成，未发现密钥已被攻破或被窃取的证据。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> [Release-signing activity: Our review of recorded release-signing activity from December 4, 2026, through December 12, 2026, identified no unauthorized successful release-signing activity.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

[发布签名活动：我们对 2026 年 12 月 4 日至 2026 年 12 月 12 日记录的发布签名活动进行的审查，未发现未经授权的成功发布签名活动。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> [Repository integrity: We completed our review of identified public and private repository commits and merges affecting main and release branches, together with associated GitHub Actions and workflow logs. Based on this review, there was no evidence that any published release was compromised.](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

[仓库完整性：我们已完成对已识别的公开和私有仓库提交与合并的审查，这些提交与合并影响了 main 和 release 分支，并同时审查了相关的 GitHub Actions 和工作流程日志。根据此次审查，没有证据表明任何已发布的版本遭到破坏。](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> [Software releases: We completed integrity verification of the HashiCorp published Vault, Terraform, Packer, Boundary, Consul, Nomad, Vagrant, Terraform Providers, Vault Credential Engines/Plugins, Container images, and distribution package releases have been verified as authentic. Third-party, community, and partner providers that are not maintained or released by HashiCorp do not participate in our CI or signing processes and are considered out-of-scope.

[软件发布：我们已完成对 HashiCorp 发布的 Vault、Terraform、Packer、Boundary、Consul、Nomad、Vagrant、Terraform Providers、Vault Credential Engines/Plugins、容器镜像和发行包版本的完整性验证，已确认这些版本真实可信。未由 HashiCorp 维护或发布的第三方、社区及合作伙伴的 providers 不参与我们的 CI 或签名流程，被视为不在验证范围内。

> Official release channels: We assessed the following official release channels for software integrity and did not identify evidence of any tampering:](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

官方发布渠道：我们评估了以下官方发布渠道的软件完整性，未发现任何篡改的证据：](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> - [https://releases.hashicorp.com/](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)
> [- https://www.ibm.com/software/passportadvantage/pao\_download\_software.html
> - https://github.com/hashicorp/terraform/releases
> - https://registry.terraform.io/browse/providers?tier=official
> - https://registry.terraform.io/namespaces/hashicorp
> - https://hub.docker.com/u/hashicorp/
> - https://helm.releases.hashicorp.com/
> - https://images.releases.hashicorp.com/
> - https://github.com/hashicorp/homebrew-tap
> - https://rpm.releases.hashicorp.com/
> - https://apt.releases.hashicorp.com/
> - https://gallery.ecr.aws/hashicorp
> - https://catalog.redhat.com/software/containers/search?p=1&vendor\_name=HashiCorp
> - https://rubygems.org/profiles/hashicorp-engserv
> - https://rubygems.org/profiles/hashicorp-vagrant
> - https://www.nuget.org/profiles/hashicorp](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)
> [

- [https://releases.hashicorp.com/](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)
[- https://www.ibm.com/software/passportadvantage/pao\_download\_software.html
- https://github.com/hashicorp/terraform/releases
- https://registry.terraform.io/browse/providers?tier=official
- https://registry.terraform.io/namespaces/hashicorp
- https://hub.docker.com/u/hashicorp/
- https://helm.releases.hashicorp.com/
- https://images.releases.hashicorp.com/
- https://github.com/hashicorp/homebrew-tap
- https://rpm.releases.hashicorp.com/
- https://apt.releases.hashicorp.com/
- https://gallery.ecr.aws/hashicorp
- https://catalog.redhat.com/software/containers/search?p=1&vendor\_name=HashiCorp
- https://rubygems.org/profiles/hashicorp-engserv
- https://rubygems.org/profiles/hashicorp-vagrant
- https://www.nuget.org/profiles/hashicorp](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> We recognize the importance of the security and integrity of HashiCorp products and the trust our customers and community place in us.

我们认识到 HashiCorp 产品的安全性和完整性，以及客户和社区对我们的信任的重要性。

> ](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> [Monitoring·

[监控·

> Ongoing for 10 hours

已持续 10 小时

> ](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

> ## System status

## 系统状态

> Sep 2026-Dec 2026

2026 年 9 月 - 2026 年 12 月
