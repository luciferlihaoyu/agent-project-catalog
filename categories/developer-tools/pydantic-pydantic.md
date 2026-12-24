# pydantic/pydantic

- **URL**: https://github.com/pydantic/pydantic
- **语言**: Python
- **协议**: MIT
- **星标**: 30,133（今日 +34）
- **Fork**: 3,401（fork 率 11.3%）
- **Issues**: 662
- **首次入库**: 2026-12-24
- **首页**: https://pydantic.dev/docs/validation
- **Topics**: hints, json-schema, parsing, pydantic, python, python310, python311, python312
- **创建时间**: 2017-05-03 | 最后推送: 2026-12-22

## 一句话描述

**Data validation using Python type hints** —— 用类型注解做数据校验，FastAPI 的校验内核，也是 Python 侧「结构化输出」的默认管道。

## 关键数据

| 指标 | 值 |
|---|---|
| 星标 | 30,133（+34） |
| Fork | 3,401（11.3% —— 低，「当依赖用不改源」） |
| Open Issues | 662 |
| 协议 | MIT（商用最省心档） |
| 上传能力 | 内置 JSON Schema 导出 |

## 为什么值得关注

- **LLM 结构化输出的落地点**：几乎所有 agent / tool-calling 框架都用 Pydantic 模型约束模型返回值，schema 一写，校验 + 报错 + 重试全自动。
- **FastAPI 的隐形地位**：装 FastAPI 必装 Pydantic，30k 星背后是 10 万星的生态依赖量。
- **低 fork + 低 issues 是健康信号**：11.3% fork 说明大家把它当依赖；662 issues 对 3 万星属常态。⚠️ v1→v2 的迁移历史包袱仍在，老文档/老教程代码很多，别照抄。
