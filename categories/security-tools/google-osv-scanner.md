# google/osv-scanner

| 项 | 值（2027-01-02 GitHub API 实测） |
|---|---|
| 仓库 | https://github.com/google/osv-scanner |
| ⭐ | 12,632（forks 978，fork 率 7.7%） |
| 语言 / 协议 | Go / Apache-2.0 |
| Open Issues | 123 |
| 最近推送 | 2027-01-01（创建 2022-11-14） |
| Topics | osv, osv-scanner, osv-schema, scanner, security-audit, security-tools, vulnerability-scanner |
| 官网 | https://google.github.io/osv-scanner/ |
| 收录 | GitHub Trending 每日精选 2027-01-02（今日 +144） |

## 一句话
Go 写的依赖漏洞扫描器——数据源是 Google 的 **osv.dev**（OSV 数据库），一条命令扫 lockfile / SBOM / 容器 / 源码目录。

## 为什么值得关注
- 与已收录的 `aquasecurity/trivy` 互补：trivy 走广度（容器/IaC/密钥/SBOM），osv-scanner 走数据权威（OSV schema 已被广泛采纳）。
- 单二进制 + JSON/SARIF 输出 + 退出码驱动，放 CI 里就是一道「依赖有 CVE 就红」的闸门。
- 4 年老仓 12,632 星、123 issues、当日仍在推送——能当生产依赖的稳态。
- ⚠️ 基于已知 advisory，0-day 与未收录漏洞扫不出来；供应链安全需配 SBOM 生成一起做。
