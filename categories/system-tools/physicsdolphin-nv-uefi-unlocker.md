# physicsdolphin/nv-uefi-unlocker

| 项 | 值（2026-12-31 GitHub API 实测） |
|---|---|
| 仓库 | https://github.com/physicsdolphin/nv-uefi-unlocker |
| ⭐ | 5,881（forks 457，fork 率 7.8%） |
| 语言 / 协议 | Rust / GPL-2.0 |
| Open Issues | 100 |
| 最近推送 | 2026-12-30（创建 2026-10-26） |
| Topics | ad10x, ada, ampere, ga10x, gpc, gpu-unlock, linux, nv-uefi-unlocker |
| 官网 | https://physicsdolphin.github.io/nv-uefi-unlocker/tools/tflops-ceiling.html |
| 收录 | GitHub Trending 每日精选 2026-12-31（今日 +1,170） |

## 一句话
在 UEFI 驱动加载**之前**解锁 NVIDIA 显卡封印的工具 —— SEC2 scrubber → FWSEC/WPR2 → signed Booter → arbitrary-PLM-attack falcgen payload，改 SS / ReBAR / GPC / TPC，覆盖 Windows/Linux/Hackintosh 等所有 EFI 可启动系统。

## 关键数据
- 两个月 5,881 星，今日 **+1,170（全场增速第一）**；fork 率 7.8%、100 issues
- 作者称 RTX 20/30/40 与 GTX 16 系列大部分型号验证通过；官网挂有 TFLOPS 天花板对照页
- 走 UEFI pre-driver 路径（不是 vbios 改写 / 驱动补丁），抗签名校验与驱动更新的能力更强

## 为什么值得关注
- 「固件层夺回控制权」这条线的硬核代表：与 techo5、microduck、localthings 同属「不换硬件、剥掉厂商限制」，但下沉到了显卡固件与安全配置。
- 目标直指算力天花板（GPC/TPC 解锁）—— 在算力昂贵的 2026 年，这类动机非常直白。
- Rust 写 UEFI 阶段工具链逐渐常态化（无 GC、单二进制、内存安全），比 C 少踩坑。
- ⚠️ 改 UEFI/PLM 属改硬件固件：变砖、保修失效、Secure Boot 签名链被打穿的代价自担；仅在自有硬件、明确理解流程后操作。GPL-2.0 强传染。
