# keycloak/keycloak

- **URL**: https://github.com/keycloak/keycloak
- **语言**: Java
- **协议**: Apache-2.0
- **星标**: 38,577（今日 +23）
- **Fork**: 9,416（fork 率 24.4%）
- **Issues**: 3,839
- **首次入库**: 2026-12-24
- **首页**: https://www.keycloak.org
- **Topics**: keycloak, oidc, saml
- **创建时间**: 2013-07-02 | 最后推送: 2026-12-23

## 一句话描述

**Open Source Identity and Access Management For Modern Applications and Services** —— 开源身份与访问管理（IAM）默认答案：OIDC / SAML / 用户联邦 / 细粒度授权一站全套。

## 关键数据

| 指标 | 值 |
|---|---|
| 星标 | 38,577（+23） |
| Fork | 9,416（24.4% —— 自部署 + 改主题/SPI 的运维画像） |
| Open Issues | 3,839（功能面宽 + 迭代快，常态偏大） |
| 协议 | Apache-2.0（商用最省心档） |
| 立项 | 2013-07-02 |

## 为什么值得关注

- **agent 授权模型的现成承载**：agent 代表用户调 API 时，「谁授权、授到哪一步、能否撤销」是硬需求；realm/client role + token exchange + 细粒度权限（UMA/Authorization Services）能直接接住。
- **企业 SSO 的省决策成本选项**：Red Hat 背书、身份联邦与目录同步（LDAP/AD）成熟，自托管玩家几乎不用纠结「用哪家」。
- **⚠️ 3,839 open issues 是最大扣分项**：上生产锁版本、主题与 SPI 扩展升级前做回归；社区版核心功能完整，但企业高可用与合规特性会引向 Red Hat 的商业版。
