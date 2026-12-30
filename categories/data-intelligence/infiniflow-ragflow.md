# infiniflow/ragflow

- **URL**: https://github.com/infiniflow/ragflow
- **语言**: Go
- **星标**: 96,671（今日 +280）
- **Fork**: 11,855（fork 率 12.3%）
- **协议**: Apache-2.0
- **Issues**: 1,001
- **首次入库**: 2026-12-30
- **首页**: https://ragflow.io
- **Topics**: agent-harness, agent-native-database, agentic-ai, agentic-retrieval, agentic-search, ai, ai-agents, context-engine
- **创建**: 2023-12-12 | 最后推送: 2026-12-29

## 一句话描述

**RAGFlow —— 从 RAG 引擎长成「agent 原生数据库」**：深度文档理解 + 模板化 chunking + Agentic Retrieval，如今把自己定位为 LLM 的上下文基础设施。

## 为什么值得关注

- **2026-11-06 发布 1.0.0**：主打「上下文引擎」+ agent 模板，从「检索给 prompt」升级为可部署的 context layer。
- **Agentic Retrieval 四档思考深度**（Low/Medium/High/Ultra）：模型自行拆解问题、多轮检索、验证证据再作答。
- **Knowledge Compilation**：把文档/数据集编译成 Wiki、Graph、Tree、PageIndex、Mind Map、Timeline、**Skills** —— 知识库直接产出 agent 技能，检索层与技能层合流。
- **语言已切到 Go**：1.0 主线重写的信号（IO 密集长期在线服务的取向），老部署别照抄旧教程，锁版本。
- **与 MinerU 首尾相接**：MinerU 解文档 → RAGFlow 存上下文/编译知识/给 agent 检索，企业知识库开源默认答案的一整条链。
- ⚠️ 1,001 open issues + 96k 星＝真实的企业级部署复杂度；数据源/嵌入/rerank 组合多，上线前先跑通自己的文档类型。
