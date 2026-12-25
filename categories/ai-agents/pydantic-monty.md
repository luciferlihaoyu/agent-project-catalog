# pydantic/monty

- **URL**: https://github.com/pydantic/monty
- **语言**: Rust
- **协议**: MIT
- **星标**: 9,858（今日 +118）
- **Fork**: 583（fork 率 5.9%）
- **Issues**: 320
- **首次入库**: 2026-12-25
- **首页**: https://pydantic.dev/docs/monty/
- **Topics**: python, rust, sandbox, sandboxing
- **创建时间**: 2023-05-28 | 最后推送: 2026-12-24

## 一句话描述

**用 Rust 写的安全 Python 沙箱** —— 专为 AI 生成的代码设计：受限 Python 子集运行时，无任意文件系统访问、无原生扩展、毫秒级启动。

## 关键数据

| 指标 | 值 |
|---|---|
| 星标 | 9,858（+118） |
| Fork | 583（fork 率 5.9%） |
| Open Issues | 320 |
| 协议 | MIT |
| 建仓 | 2023-05-28，当日仍在推送 |

## 为什么值得关注

- **比容器/VM 更贴合 LLM 代码的形态**：短、无状态、单次执行，要的就是毫秒启动 + 零信任执行环境。
- **pydantic 品牌的自然延伸**：先校验数据形状（Pydantic），再校验代码行为（Monty），agent 产物落地的两段闸门。
- ⚠️ Python 子集语义不完整是最大风险：依赖标准库边缘特性会撞「不支持的语法」而非「权限被拒绝」，接入前先用自家真实生成代码试覆盖率。
