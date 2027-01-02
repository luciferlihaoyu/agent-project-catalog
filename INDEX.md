# GitHub 项目分类索引

最后更新: 2027-01-02 (共 320 个项目)


## AI Speech & Local Tools (7)
- **[huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech)** - HF 官方开源语音 agent 管线 —— STT→LLM→TTS 三段开源模型串成一条链，含 VAD 断句/首包延迟/打断回调等工程活；14,753 星、今日 +195、fork 率 12.3%（本批最高，真在改）、134 issues、Apache-2.0、最后推送 2026-12-26；库里 whisper/VoxCPM/hex/Handy/MiniCPM-o 都是单点，**它是把单点串起来的缺环**；⚠️ 推送节奏偏慢，端到端首字延迟对 GPU 敏感，落地先实测。
  - 语言: Python | 星标: 14,753 (今日+195)

- **[openai/whisper](https://github.com/openai/whisper)** - OpenAI 的语音识别开山之作 —— 68 万小时弱监督训练的 ASR 多语种模型，本地可跑、MIT，整个本地听写生态的根（Handy / hex / VoiceStudio 底层都是 whisper 系）；116,288 星、今日 +204、fork 率 12.1%、fork 14,113；⚠️ 最后推送 2026-08-31（近四个月未推）+ 229 issues，上游事实停滞，上生产走 faster-whisper / WhisperX / whisper.cpp。


- **[fastrepl/anarlog](https://github.com/fastrepl/anarlog)** - 本地优先的 AI 会议记事本（Granola 开源替代）—— 无 bot 进会、数据落本地 SQLite、BYOK 自带模型 Key，原生 Rust/GPUI 桌面应用 + MCP 接口，押的是法务/医疗/HR 面谈这类云端进不去的合规场景；两年老仓 10,568 星、仅 22 issues、当日仍在推送，MIT。
  - 语言: Rust | 星标: 10,568 (今日+24)

- **[anomalyco/hex](https://github.com/anomalyco/hex)** - 本地语音听写（mac/windows/linux）—— 系统级全局听写、local-first 语音数据不出机，Rust；3 个半月 3.2 千星、今日 +1,179 全场增速第二，MIT。
  - 语言: Rust | 星标: 3,269 (今日+1,179)
- **[cjpais/Handy](https://github.com/cjpais/Handy)** - 完全离线的免费开源语音转文字应用 —— Rust + Tauri v2 跨平台，隐私优先听写，带 accessibility 标签，MIT。
  - 语言: Rust | 星标: 36,547 (今日+339)
- **[OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)** - Tokenizer-Free 多语言 TTS —— 面壁智能 2B 模型 / 200 万小时语料 / 30 语言 + 中文方言，diffusion autoregressive 直出 48kHz，Apache-2.0 可商用。
  - 语言: Python | 星标: 40,257 (今日+150)
- **[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)** - 开源本地化 ElevenLabs 替代品 —— 语音克隆/设计/视频配音/听写/有声书，支持 646 种语言，AGPL-3.0。
  - 语言: Python | 星标: 83,354（2026-10-14 收录）
## Ai Science & Resources (10)
- **[NVIDIA/warp](https://github.com/NVIDIA/warp)** - 用 Python 写 GPU 内核的框架 —— 即时编译 Python 函数为 CUDA kernel，可微分物理仿真 / 机器人学 / ML 前处理，**不是仿真器而是造仿真器的语言层**（physicsnemo 以它为后端，mujoco 是对照面）；3 年 8 个月老仓、8,078 星、今日 +230、fork 率 10.3%、Apache-2.0、当日仍在推送；⚠️ 675 issues（8.3%）属编译器类常态，上生产锁 CUDA/驱动矩阵，非 NVIDIA 硬件价值打折。


- **[google/or-tools](https://github.com/google/or-tools)** - Google 的运筹优化工具箱 —— 线性/混合整数规划、约束规划（CP-SAT）、路径规划（VRP）与调度一站齐全，SCIP/HiGHS/CBC/GLOP 多后端，Python/C++/Java/C# 建模接口对 LLM 生成模型代码几乎零门槛；11 年老仓 15,315 星、今日 +207、fork 率 17.5% 真在改代码、137 issues、Apache-2.0；agent 做「带硬约束的决策」（排班/路径/预算/调度）时它是最稳的可行性裁判。⚠️ 求解时长与规模强相关，NP-hard 问题别让 LLM 凭感觉解。
  - 语言: C++ | 星标: 15,315 (今日+207)


- **[NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)** - NVIDIA 官方 Physics-AI 框架 —— CFD / PDE 求解 / 神经算子 / NVIDIA Warp 后端，从研究到部署一条链；fork 率 23.4% 本批最高（科研框架「真在改」的指纹），物理 AI 与数字孪生的官方入口，Apache-2.0、三年日更；⚠️ 157 issues 属科研常态，上生产先锁 GPU/版本。
  - 语言: Python | 星标: 3,820 (今日+38)

- **[openai/openai-cookbook](https://github.com/openai/openai-cookbook)** - OpenAI API 官方示例与指南大全 —— Agent/RAG/微调/评测场景官方 notebook 教材库，新 API 特性第一现场；fork 率 17% 说明大量团队「抄作业改」，当 recipe 库用别当文档读，MIT。
  - 语言: Jupyter Notebook | 星标: 78,122 (今日+61)

- **[google-research/paper-orchestra](https://github.com/google-research/paper-orchestra)** - Google Research 的多 agent 论文写作框架 —— 调研→大纲→写作→图表→修订流水线式分工，端到端产出论文草稿，Apache-2.0；fork 率 15.7% 今日新收录最高（真在改的人多）。⚠️ 学术诚信自己把握：能起草 ≠ 能署名。
  - 语言: Python | 星标: 1,517 (今日+313)

- **[karpathy/nanochat](https://github.com/karpathy/nanochat)** - 100 美元能买到的最好 ChatGPT —— Karpathy 全栈自训 LLM 教材级实现（预训→微调→评估→部署），MIT；一年 6 万星，⚠️ 已进入维护期。
  - 语言: Python | 星标: 59,890 (今日+321)
- **[public-apis/public-apis](https://github.com/public-apis/public-apis)** - 免费 API 大全 —— GitHub 史上最受欢迎仓库之一，agent/RAG 项目选外部 API 的第一站，MIT；⚠️ 2,507 open issues，条目失效需自行验证。
  - 语言: Python | 星标: 494,609 (今日+324)
- **[kornia/kornia](https://github.com/kornia/kornia)** - 面向 Spatial AI 的几何计算机视觉库 —— 经典 CV 算法 tensor 化进 PyTorch，可微分可 GPU，机器人/AR 热潮带量，Apache-2.0。
  - 语言: Python | 星标: 11,786 (今日+101)

- **[google/GNM](https://github.com/google/GNM)** - Google 开源的参数化人体模型生态（3DMM 路线）—— 从 GNM Head 起步，参数化人体/头部模型 + 配套感知栈，Apache-2.0 附官方文档站；9 个月 2,951 星、今日 +351 加速，42 issues 属早期健康量级，数字人/AR 试妆/虚拟主播/游戏捏脸的底层几何从此不必绑商业 SDK。
  - 语言: Python | 星标: 2,951 (今日+351) | License: Apache-2.0

- **[google-research/harness2](https://github.com/google-research/harness2)** - Recursive Agent Harnessing —— Google Research 把 harness 当递归优化对象：任务级 Propose–Probe–Compose（探行为差异合成新 harness，无需 ground-truth）+ harnessing 级持久 improvement harness 沉淀教训，模型权重不动；两个半月 30,912 星、10% fork、Apache-2.0 附 arXiv/官网/JobBench；⚠️ 最后推送 2026-11-02 论文型发布仓，适合预研底座别当生产依赖。
  - 语言: Python | 星标: 30,912 (今日+352)

## Backend Platform (22)
- **[hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet)** - Go 写的后台任务 / AI agent / 持久工作流编排引擎 —— DAG + 并发 + 事件驱动 + durable execution，对标 Temporal 更轻、带 FastAPI 集成；8,763 星、今日 +35、fork 率 6.8%（当基建用不改源码的画像）、仅 62 issues、3 年老仓当日仍在推送、MIT 可自托管；agent 长任务「挂了能续跑」的执行层，与 deer-flow（骨架）/ LoopForge（交付门）互补。
  - 语言: Go | 星标: 8,763 (今日+35)


- **[apache/kafka](https://github.com/apache/kafka)** - 分布式事件流的事实标准 —— 15 年建仓当日仍在推送，日志总线 / CDC / Kafka Streams+Connect 一条链；34,446 星、fork 率 45.8% 全榜最高档（发行打包与企业私有化修改，不是参与度）；KRaft 去 ZooKeeper 已完成，新版重点在弹性扩缩与分层存储；Apache-2.0，⚠️ 重运维组件，小团队别为了 Kafka 而 Kafka。
  - 语言: Java | 星标: 34,446 (今日+17)

- **[keycloak/keycloak](https://github.com/keycloak/keycloak)** - 开源 IAM 默认答案 —— OIDC/SAML/用户联邦/细粒度授权一站全套，Red Hat 背书、13 年日更；agent 代表用户调 API 时「谁授权、授到哪、能否撤销」的现成承载（realm/client role + token exchange + Authorization Services）；38,577 星、fork 率 24.4%（自部署改主题 SPI 画像）、⚠️ 3,839 issues 偏大，上生产锁版本；Apache-2.0。
  - 语言: Java | 星标: 38,577 (今日+23)



- **[gofiber/fiber](https://github.com/gofiber/fiber)** - Express 风格的 Go Web 框架 —— 基于 Fasthttp，API 心智模型对 Node.js 转型者零成本；4 万星仅 25 open issues 是主流框架里最干净的维护状态之一，MIT 拿来即用；与 fastapi（Python 侧）并列后端轻 API 默认快捷选项。
  - 语言: Go | 星标: 40,684 (今日+33)

- **[abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)** - 单二进制自托管客服台 —— 轻量替代 Intercom/Zendesk/Chatwoot，对话与数据留在自己服务器，Go 单二进制部署运维成本极低，topics 已带 ai-agent/customer-support-automation，AGPL-3.0（⚠️ 对外托管前过法务）。
  - 语言: Go | 星标: 4,203 (今日+134)

- **[ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)** - 自托管 WhatsApp CRM 模板 —— 共享收件箱/联系人/销售管道/群发/no-code 自动化，Next.js 实现、fork 改品牌即用；fork 数 7,356 反超 3,270 星标，垂直模板商用价值的真实信号，MIT。
  - 语言: TypeScript | 星标: 3,270 (今日+167)

- **[Infisical/infisical](https://github.com/Infisical/infisical)** - 开源 Secrets 管理平台全量版 —— 密钥/证书（ACME + PKI）/访问控制 + **AI Agent 凭证**治理收进一套体系，替掉散落的 .env 与 Vault 胶水；31.4k 星、fork 率 8.2%（当基础设施用不改源码），2022 年至今当日仍在推送；⚠️ 888 issues + NOASSERTION 协议，自托管上线前确认授权。
  - 语言: TypeScript | 星标: 31,354 (今日+66)

- **[appwrite/appwrite](https://github.com/appwrite/appwrite)** - The open-source cloud for agents & devs —— Auth/Database/Storage/Functions/Messaging/Hosting/Realtime/WAF 一套自托管后端底座，Firebase 开源替代；定位已换挡为「给 agent 用的云」，多租户+文件+后台任务的 agent 后端最省决策成本选项；BSD-3-Clause 商用最省心档、fork 率 10.1%、733 issues 工程健康。
  - 语言: TypeScript | 星标: 58,226

- **[n8n-io/n8n](https://github.com/n8n-io/n8n)** - fair-code 工作流自动化平台 —— 可视化编排 + 自定义代码双出口、400+ 集成，AI/agent 节点为平台原生能力（不是「加个 LLM 节点」），可自托管或上云；全场体量最大（21.1 万星）且当日仍在推送；⚠️ 协议 Sustainable Use，不能做竞品 SaaS，商用前过法务。
  - 语言: TypeScript | 星标: 211,071

- **[jquery/jquery](https://github.com/jquery/jquery)** - jQuery JavaScript 库 —— 2009 年至今的存量 Web 最大公约数，完全维护态：60k 星仅 95 open issues、两天前仍有推送；今日回榜多为怀旧/教程内容带量，非技术变化。老项目维护、嵌入式管理后台、无构建链静态页仍在用，新项目不必选。
  - 语言: JavaScript | 星标: 60,007


- **[fastapi/fastapi](https://github.com/fastapi/fastapi)** - 高性能 Python API 框架 —— 类型注解直接产出 OpenAPI 文档 + Pydantic 校验 + 异步原生，MIT，生产可用。
  - 语言: Python | 星标: 103,747 (今日+101)
- **[rails/rails](https://github.com/rails/rails)** - MVC 全栈 Web 框架的常青树 —— 约定优于配置，2008 年至今仍是创业公司主力框架，MIT；fork 率 40.4% 深度定制普遍。
  - 语言: Ruby | 星标: 59,025 (今日+142)
- **[symfony/symfony](https://github.com/symfony/symfony)** - PHP 生态的企业级组件化框架 —— Laravel 之外的另一半 PHP 世界，组件可独立复用，MIT；3 万星体量 open issues 仅 266。
  - 语言: PHP | 星标: 31,429 (今日+128)
- **[supabase/supabase](https://github.com/supabase/supabase)** - The Postgres development platform —— 开源 Postgres 应用后端底座：数据库 + Auth + Realtime + Storage + Edge Functions + pgvector 一站式，Apache-2.0 可完全私有化。
  - 语言: TypeScript | 星标: 113,001 (今日+504)
- **[tokio-rs/topcoat](https://github.com/tokio-rs/topcoat)** - Tokio 团队出品的 Rust 全栈 Web 框架 —— "batteries-included" 全家桶开箱即用，把 Rails 式开发体验带进 Rust；7 个月 6.8k 星、今日 +192 全场增速最高档，MIT。
  - 语言: Rust | 星标: 6,811 (今日+192)
- **[twentyhq/twenty](https://github.com/twentyhq/twenty)** - The open alternative to Salesforce, designed for AI —— 开源 CRM：PostgreSQL + NestJS + React + GraphQL，销售线索/客户/商机全栈开源，AGPLv3 主体。
  - 语言: TypeScript | 星标: 59,165 (今日+112)
- **[we-promise/sure](https://github.com/we-promise/sure)** - 开源自托管个人理财应用（Rails）—— "The personal finance app for everyone"，记账/预算/资产追踪一站式，数据不出家门；16 个月 11.9k 星，AGPL-3.0。
  - 语言: Ruby | 星标: 11,946 (今日+159)
- **[coollabsio/coolify](https://github.com/coollabsio/coolify)** - 开源自托管 PaaS（Vercel/Heroku/Netlify 替代）—— 一条 SSH 把 VPS/裸金属/树莓派变成 PaaS，Git 一键构建 + 托管数据库 + 360+ 一键服务，配置留在自己服务器、卸载后服务照常跑，Apache-2.0。
  - 语言: PHP | 星标: 64,380 (今日+152)
- **[macro-inc/macro](https://github.com/macro-inc/macro)** - 团队工作软件的「重做尝试」** —— email + messages + docs + tasks + agents + calls + CRM 统一进一个界面，所有对象 @link 成**双向图谱**、共享团队级记忆，Rust + SolidJS 写的团队「操作系统」，AGPL-3.0。
  - 语言: Rust | 星标: 5,418 (今日+117)

**[nginx/nginx](https://github.com/nginx/nginx)** - NGINX 官方开源仓库 —— 反向代理/负载均衡/静态服务/HTTP3 的行业地基，2015 年建仓至今；fork 率 26% 属典型发行打包型（各 Linux 发行版与容器基础镜像在 fork），今日上榜是发布节奏带量而非技术变化。
  - 语言: C | 星标: 32,334 (今日+73)

**[toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)** - Notion + Miro 的开源合体 —— 文档/白板/数据库三形态互通，CRDT 真多人协作、离线可编辑、隐私优先可自托管 + Electron 桌面端；四年项目进入成熟期，842 issues 属大型协作软件常态；⚠️ 协议 NOASSERTION，二次商业发行前看授权。
  - 语言: TypeScript | 星标: 75,167 (今日+182)

- **[immich-app/immich](https://github.com/immich-app/immich)** - 自托管相册的事实标准（Google Photos 开源替代）—— 时间线 + 人脸/物体识别 + 相册共享 + 移动端自动备份，NestJS + Flutter，一条 compose 起在 NAS 上；四年 122,320 星、7,955 fork、648 issues、最后推送即当日，6.5% 低 fork 率＝成熟基础设施画像；⚠️ AGPL-3.0 对外托管先过法务。
  - 语言: TypeScript | 星标: 122,320 (今日+165)

## Cloud Native (5)

- **[helm/helm](https://github.com/helm/helm)** - The Kubernetes Package Manager —— K8s 包管理事实标准，Chart 版本化/参数化/可回滚；Argo CD、Flux、Rancher 全部以它为分发单元；fork 率 26% 是「必装基建」的典型特征，Apache-2.0。
  - 语言: Go | 星标: 30,729 (今日+23)
- **[fluxcd/flux2](https://github.com/fluxcd/flux2)** - GitOps Toolkit 驱动的 K8s 持续交付 —— Git 仓库即集群唯一真相源，控制器自动收敛到声明状态；与 Argo CD 并列双雄，走纯控制器/全声明式路线，组件按需装、资源占用低，Apache-2.0。
  - 语言: Go | 星标: 8,699 (今日+13)
- **[rancher/rancher](https://github.com/rancher/rancher)** - 容器管理平台 —— 多集群 K8s 纳管 + RBAC + 监控 + 应用商店 + 边缘（K3s/Fleet）一条龙，多云管不过来时的开源答案；⚠️ 3,419 open issues 属大平台常态，上线锁版本，Apache-2.0。
  - 语言: Go | 星标: 26,216 (今日+14)
- **[goharbor/harbor](https://github.com/goharbor/harbor)** - CNCF 毕业的开源容器镜像仓库 —— 不止存镜像：RBAC + Trivy 漏洞扫描 + Cosign 签名 + 复制/保留策略一体的 OCI 制品安全治理，供应链安全最低成本落地，Apache-2.0 可商用。
  - 语言: Go | 星标: 30,034 (今日+24)
- **[grafana/loki](https://github.com/grafana/loki)** - Like Prometheus, but for logs —— 只索引标签不索引正文的日志聚合，LogQL 查询，成本比全文索引低一个数量级，与 Grafana 零成本打通；⚠️ AGPL-3.0，做 SaaS 对外提供需评估开源义务。
  - 语言: Go | 星标: 29,525 (今日+29)

## Content Creation (14)

- **[shinyobjectz/raea](https://github.com/shinyobjectz/raea)** - Render Anything Engine —— 让 AI 写 React/TypeScript 直接渲染视频/动效/3D/游戏，Rust + Bevy 内核 + 自家 GPU，2 个半月 7,789 星、今日 +295、仅 19 issues、fork 率 7.6%；一个 .tsx 既可 render 出片也可 play 当游戏，`--frame`/`check` 让 agent 自己看帧验收；⚠️ 协议 FSL-1.1-ALv2（时滞转 Apache + 禁竞品，非 OSI）、作者自述实验性发布。
  - 语言: TypeScript | 星标: 7,789 (今日+295)
- **[RxinnotRstar/Rxinns-video-museum](https://github.com/RxinnotRstar/Rxinns-video-museum)** - 「收录某些奇怪的视频。」2021 年老仓纯内容收录，今日 +930 突然冲榜（本批第二）、6,321 星、20 issues、协议未标注、无代码可跑；属流量现象条目，仅作趋势观察别当技术信号读。⚠️ 视频版权与 bilibili 条款自核，不建议当素材源引用。
  - 语言: JavaScript | 星标: 6,321 (今日+930)


- **[gohugoio/hugo](https://github.com/gohugoio/hugo)** - Go 写的静态站点生成器 ——「世界最快建站框架」，数万页文档站也能秒级构建，Go 单二进制进 CI 无依赖地狱；90,862 星、fork 率 9.3%（低 fork＝当依赖用）、255 issues、Apache-2.0；⚠️ Go template 学习曲线 + 内容目录无类型约束是已知代价。
  - 语言: Go | 星标: 90,862 (今日+14)



- **[hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)** - 实时换脸 + 单图一键视频深伪 —— 一张照片驱动摄像头/视频换脸，三年 10 万星、今日 +417、仅 54 issues 说明需求强度不需要解释；对人脸对齐/轻量生成模型研究者有代码价值，AGPL-3.0（对外服务需开源衍生）。⚠️ **风险条目**：身份冒用/诈骗/伪造证据都在这条线上，别用于任何未经对方明确同意的场景。
  - 语言: Python | 星标: 100,658 (今日+417)


- **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** - 让 coding agent 当导演的电影级发布片工具 —— 把 Remotion 的视频生产能力包成 agent-skills（claude-code/claude-skills 标签在列），自然语言下指令、渲染 launch film 与动态设计；两个半月 4,018 星、今日 +677 本批第一，仅 10 open issues、fork 率 6.8%（装来就用不改码）、MIT。
  - 语言: TypeScript | 星标: 4,018 (今日+677)

- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** - HeyGen 开源 AI 视频编辑器 —— 写 HTML、渲染 MP4，Claude Code/Codex 直接创作与复刻视频，另有免费 Studio app；9 个月 10.4 万星、今日 +1,514 全场第一，仅 291 open issues + Apache-2.0 工程商用双友好；与 ffmpeg-skill（底层剪辑）、autoclip（存量加工）构成 AI 视频工具链三拼图。
  - 语言: TypeScript | 星标: 104,180 (今日+1,514)

- **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** - 给 coding agent 的本地视频剪辑器 —— 42 个 FFmpeg 能力包成**机器可读契约** + MCP server，剪接/字幕/重构图/响度标准化/平台导出全本地执行，无云、无 API Key；接 Claude Code / Cursor / Codex；两个月 6.7K 星、今日 +367 全场增速第一，MIT。
  - 语言: Python | 星标: 6,724 (今日+367)

- **[storytold/artcraft](https://github.com/storytold/artcraft)** - 艺术家的 IDE —— 在 2D 里构图、在 3D 里布景，先搭好画面再让 AI 生成，把 prompt 变成可控的 crafting，Rust 桌面应用。
  - 语言: Rust | 星标: 7,937 (2026-10-08 收录)
- **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** - 艺术动画 skill —— 35 种艺术风格、9 种解说语法，用代码让画动起来，MIT。
  - 语言: JavaScript | 星标: 2,870 (2026-10-10 收录)
- **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)** - 给一个主题，全自动产出一条 1080P 高清短视频 —— 脚本/素材/配音/字幕/BGM 一条龙，最快一分钟出片，MIT。
  - 语言: Python | 星标: 125.2K (2026-09-23 收录)
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** - 阿里工业级代码 review 基础设施 —— 确定性管道 + LLM Agent 混合架构，行级精准评论，内置多语言规则集（NPE/线程安全/XSS/SQL 注入），Apache-2.0。
  - 语言: Go | 星标: 45,213 (2026-10-10 收录)
- **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)** - AI 把文档或主题变成真正的原生 PowerPoint —— 原生形状/转场/动画、数据支撑的图表与表格、备注转旁白配音、支持自有 .pptx 模板。
  - 语言: Python | 星标: 59,446 (2026-10-11 收录)
- **[gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app)** - 开源版社交媒体排期工具 —— Next.js + Redis，多平台排期/自动化/分析；Public API + NodeJS SDK + n8n 节点 + Make 集成，Agent 可直接调，AGPL-3.0。
  - 语言: TypeScript | 星标: 38,451 (今日+188)

**[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** - 一个链接，一键出片 —— 开源 AI 视频剪辑桌面工具，把播客/访谈/课程等长视频自动剪成短视频，生成字幕/封面/发布文案，一次产出适配抖音/小红书/TikTok/Reels/Shorts；MIT + 17.3% 高 fork 率（真在改着用）、带 MCP 可按 agent 调用；与 MoneyPrinterTurbo 互补（造内容 vs 榨存量）。
  - 语言: Python | 星标: 11,219 (今日+126)

## Agent Skills (48)

- **[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)** - 给 Claude Code / AI agent 的营销职能技能包 —— CRO、文案、SEO、分析、增长工程按职能切开，MIT、独立官网 + Claude Code 插件形态，跨 claude-code/codex 分发；一年 7 万星（69,927）、今日 +313、fork 率 15.0%（这个量级里偏高，说明被改造成自家方法论）、129 issues、2026-12-29 仍在推送。技能包继设计/动效/代码理解之后开到「营销增长」这一格 —— 非工程岗用 agent 的需求被验证。⚠️ 营销/SEO 建议需人工核，算法变动下易过期。
  - 语言: JavaScript | 星标: 69,927 (今日+313)

- **[sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills)** - LinkedIn 内容运营的 Claude skills —— 12 个 Claude Code/Codex 技能：写帖、写评论、分析 feed、排发布节奏，终端里跑完；7,276 星、今日 +71、仅 14 open issues、MIT、跨双 harness 分发，与 agent-sprite-forge/ui-ux-pro-max 同构（技能包按「专业产出物」切细）。⚠️ 生成内容人工核、平台条款与自动化合规自核。
  - 语言: Python | 星标: 7,276 (今日+71)


- **[google-gemini/demolab](https://github.com/google-gemini/demolab)** - 构建并复现 Gemini 模型 demo 的 skills/prompts/脚本 —— 模型厂把「可复现 demo」当资产交付，两个月 9,390 星、今日 +560 本批增速第一，仅 7 open issues、fork 率 6.3%（装来就跑不改码），Apache-2.0；⚠️ 无 topics，内容随模型版本迭代会漂移，当样板抄结构别当稳定 API。
  - 语言: JavaScript | 星标: 9,390 (今日+560)

- **[f/prompts.chat](https://github.com/f/prompts.chat)** - 社区 prompt 分享库（原 Awesome ChatGPT Prompts）—— MDX 内容 + 官网 prompts.chat，可自托管、数据全私有，四年 18.1 万星 / 2.29 万 fork / 123 issues（大仓健康收口）；价值已从「清单」变成「组织自建私有 prompt 库」的现成壳，⚠️ 协议 NOASSERTION 商用前看条款。
  - 语言: MDX | 星标: 181,117 (今日+127)

- **[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** - 把专业 UI/UX 判断压成一个跨平台 AI skill（Claude Code/Codex/Cursor/Copilot/Antigravity）—— 16.7 万星、今日 +432、MIT，产品化路线（官网+多平台+CLI）对打 MengTo/Skills 的个人品牌路线；设计类 skill 市场大于工程类，因为代码有编译器验收、审美没有。⚠️ 十万星量级收藏党极多，效果取决于你给的约束有多具体。
  - 语言: Python | 星标: 167,333 (今日+432)
- **[Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev)** - UI 动效 agent —— 43+ 个手工打磨过渡动画 + 一个适配现有工作流的 skill，让 agent 产出的动效不再生硬淡入淡出；8 个月 7.5k 星、仅 22 issues、4.8% fork 率（装来就用）。设计技能正按「静态审美/动态过渡」继续切分。⚠️ 协议 NOASSERTION 商用前确认，HTML 为主需自包框架层。
  - 语言: HTML | 星标: 7,456 (今日+127)


- **[MengTo/Skills](https://github.com/MengTo/Skills)** - 设计师向 Agent Skills 大合集 —— DesignCode 的 Meng To 出品，给用 Codex/Claude/Cursor 做 UI、动效、搭游戏的设计师与 builder 用的技能包；10 个月 1.24 万星、仅 24 issues 维护收口积极、10.9% fork 率；⚠️ 无 topics、HTML 为主偏教程气质结构松散，当技能原料田抄可以、当规范参考需自己整理。
  - 语言: HTML | 星标: 12,448 (今日+505)

- **[openai/skills](https://github.com/openai/skills)** - OpenAI 官方 Codex Skills 目录 —— Anthropic/Google/OpenAI 三大官方 skills 本体到齐，跨厂商标准化竞赛进入下半场；但近两个月未推送、无协议无 topics，更像宣示存在感的占坑仓，盯格式对齐别盯星标。⚠️ 协议未标注。
  - 语言: Python | 星标: 29,853 (今日+95)

- **[openai/plugins](https://github.com/openai/plugins)** - OpenAI 官方 Plugins 仓库 —— 插件协议规范与示例的官方出口，与 openai/skills 组成 OpenAI 生态两张官方目录；9.2k 星 / 1.2k fork、72 issues 工程干净，做 Agent/插件生态绕不开的规范锚点；⚠️ 协议未标注，参考实现可以，直接搬代码需先看清条款。
  - 语言: JavaScript | 星标: 9,205 (今日+106)

- **[forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills)** - Salesforce 官方 agent skills 合集 —— 为 Agentforce Vibes 优化的应用构建技能包，声明兼容所有 AI 工具，Apache-2.0；仅 1.3k 星但 fork 率 33.8% 全场最高，典型「内部/合作方拿去改」的厂商型仓库；价值不在热度，在你是否用这朵云，以及它是「企业级 skills 如何组织」的参考样本。
  - 语言: Python | 星标: 1,344 (今日+6)

- **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** - Agent skill：把任何流程/想法/问题设计成 ICM workspace（文件夹结构即 agent 架构），或把现有文件夹重构为 ICM workspace —— 零依赖、cp 进 skill 目录即用；今日 +2,723 全场增速第二，7.3k 星仅 16 open issues。⚠️ 最后推送 2026-10-24，热度远高于活跃度。
  - 语言: Python | 星标: 7,309 (今日+2,723)

- **[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)** - 品牌设计系统 DESIGN.md 合集 —— 一份 markdown 丢进项目，coding agent 就产出风格统一的 UI，专治 vibe coding 的审美短板；13.5 万星 + 11% fork 率真被嵌进工程，与 meta/astryx、Nutlope/hallmark 可叠加，MIT。
  - 语言: 无（文档/设计 token） | 星标: 134,814 (今日+1,600)

- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** - 跨六源「近 30 天」主题调研 agent skill —— Reddit / X / YouTube / HN / Polymarket / web 并行抓取再综合出**带出处**的综述，专治 LLM 知识截止；接入 Polymarket 是它不同于普通 deep-research 的杀手锏，MIT，一年 6.8 万星仅 31 个 open issues。
  - 语言: Python | 星标: 68,125 (今日+135)

- **[NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator)** - Agent Skill 评测框架（NVIDIA 官方）—— 多层质量闸门 + 语义重叠检测 + 合成评测数据集生成 + **实测 skill 装上后 agent 行为变化**；与同厂 SkillSpector 组成「扫安全 + 评质量」双闸，Apache-2.0。
  - 语言: Python | 星标: 1,680 (今日+122)
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** - Google Stitch MCP server 配套 Agent Skills 库 —— 遵循 Agent Skills 开放标准，兼容 Antigravity/Gemini CLI/Claude Code/Cursor，Google skills 三件套之一；Apache-2.0，⚠️ 最后推送 2026-08-17 停滞三个月。
  - 语言: TypeScript | 星标: 9,295 (今日+247)
- **[tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)** - 面向股票投资者与交易员的 Claude Code skills —— 市场分析/技术图表/经济日历/选股筛选/策略开发，agent skills「行业化」代表作；fork 率 20.7% 今日最高，真拿去改策略的人多；⚠️ LLM 分析 ≠ 投资建议。
  - 语言: Python | 星标: 4,169 (今日+69)
- **[homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp)** - 用 Claude/ChatGPT 等 AI 助手配置和自动化 Home Assistant 的 MCP 服务器 —— 自然语言即智能家居编排，MIT；fork 率 4.9%、open issues 仅 24，设计成熟拿来即用，HACS 集成 + 官方文档站。
  - 语言: Python | 星标: 5,970 (今日+31)
- **[anthropics/skills](https://github.com/anthropics/skills)** - Anthropic 官方 Agent Skills 仓库 —— Skills 生态的事实标准本体，18.9 万星 / 2.2 万 fork，Google/Android/Cursor 等跨厂商 skills 仓库均在对齐此规范；⚠️ 协议未标注。
  - 语言: Python | 星标: 188,789 (今日+390)
- **[google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)** - Gemini API / SDK / model-agent 交互的官方 Skills 合集 —— Anthropic / OpenAI / Google / Gemini 四大官方 skills 本体至此全部到位，agent 技能格式标准化进入深水区；10.8% fork 真被拿去改，21 issues 工程干净，Apache-2.0。
  - 语言: Python | 星标: 5,952 (今日+265)
- **[google/skills](https://github.com/google/skills)** - Google 官方 Agent Skills 仓库 —— 为 Google 产品与技术发布官方 skills，Skills 生态正式升级为跨厂商标准；Apache-2.0。
  - 语言: Python | 星标: 22,369 (今日+211)
- **[ConardLi/garden-skills](https://github.com/ConardLi/garden-skills)** - ConardLi 开源 Skills 合集 —— Web 设计/RAG/图像生成（gpt-image-2）等中文社区热门 agent 技能包，MIT。⚠️ 最后推送 2026-10-25。
  - 语言: JavaScript | 星标: 14,129 (今日+175)
- **[garrytan/gstack](https://github.com/garrytan/gstack)** - Garry Tan（YC 总裁）本人 Claude Code 工作流完整开源 —— 23 个 opinionated 工具当 CEO/Designer/Eng Manager/Release Manager/Doc Engineer/QA，微型公司式 agent 编排；8 个月 13.9 万星，MIT。
  - 语言: TypeScript | 星标: 139,339 (今日+290)
- **[scenario-labs/skills](https://github.com/scenario-labs/skills)** - 让任意 agent 出生产级图像/视频/音频/3D 的 skills —— 自动选模型、花钱前先报价、跨调用保持角色/品牌一致，走 Scenario MCP，另带 Blender/Maya/ZBrush/Unreal/Unity 专家 skills，MIT。
  - 语言: Python | 星标: 2,437 (今日+224)

- **[Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)** - 把 Claude Code 变成完整游戏开发工作室 —— 49 个 AI agent + 72 个工作流 skill + 完整协调系统，镜像真实 studio 层级（制作人/策划/美术/程序/QA），MIT。
  - 语言: Shell | 星标: 31,359 (今日+742)
- **[aws/agent-toolkit-for-aws](https://github.com/aws/agent-toolkit-for-aws)** - AWS 官方 Agent 工具箱 —— MCP servers + skills + plugins，让 Claude Code/Cursor 直接操作 AWS 资源，Apache-2.0。
  - 语言: Python | 星标: 2,956 (今日+11)
- **[Nutlope/hallmark](https://github.com/Nutlope/hallmark)** - 反 AI-slop 设计 skill —— 给 Claude Code/Cursor/Codex 注入设计品味约束，专治紫渐变圆角卡片千篇一律，MIT。
  - 语言: CSS | 星标: 31,477 (今日+567)
- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** - Cloudflare 官方多阶段安全审计 skill —— 侦察/覆盖台账驱动猎取/候选验证/结构化输出/独立复核六阶段流水线，结论可溯源可证伪，MIT。
  - 语言: JavaScript | 星标: 42,151 (今日+2,716)
- **[SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red)** - 进攻性安全 skills 库 —— 78 个 SKILL.md 覆盖 23 类攻击面（SQLi/RCE/EDR 绕过/ADCS 滥用/提权），按需加载不占 context，MIT。
  - 语言: Python | 星标: 8,491 (今日+226)
- **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** - 让 AI agent 用"最懒的高级工程师"思路工作 —— 最好的代码就是从不写的代码。YAGNI 极简主义 agent skill。
  - 语言: JavaScript | 星标: 169,659 (今日+1,208)
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** - 把任意代码库（含文档/SQL schema/配置/PDF）转成可查询的知识图谱 —— Claude Code/Cursor/Codex/Gemini CLI 通用的 `/graphify` skill，本地确定性 AST 解析、不需向量库。
  - 语言: Python | 星标: 130,242 (今日+802)
- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** - 🪨 why use many token when few token do trick. Viral skill + proxy for coding agents that cuts 65% of tokens ...
  - 语言: Go | 星标: 112,610 (今日+433)
- **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** - 给 coding agent 加耳朵 —— 让 AI 能"听见"代码（review 时输出语音反馈），纯 CPU 可跑。
  - 语言: Python | 星标: 1,954 (今日+1,400+)
- **[aicodeking/leanrea](https://github.com/aicodeking/leanrea)** - 8 KB 极简 skill 替代 REA —— 纯 CLI 工具、不依赖 MCP；官方 benchmark 比 REA 快 38%、省 35% 成本。
  - 语言: Python | 星标: 1,180 (今日+800+)
- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** - The agent harness performance optimization system. Skills, instincts, memory, security, and research-first de...
  - 语言: JavaScript | 星标: 280,454 (今日+1,013)
- **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** - Solution for long term memory for agent coding CLIs and to facilitate handoff between different agent vendors
  - 语言: Rust | 星标: 9,920 (今日+178)
- **[android/skills](https://github.com/android/skills)** - 暂无描述
  - 语言: Kotlin | 星标: 8,072 (今日+36)
- **[anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** - Official, Anthropic-managed directory of high quality Claude Code Plugins....
  - 语言: Python | 星标: 39,181 (今日+307)
- **[cursor/plugins](https://github.com/cursor/plugins)** - Cursor plugin specification and official plugins
  - 语言: TypeScript | 星标: 11,954 (今日+278)
- **[obra/superpowers](https://github.com/obra/superpowers)** - An agentic skills framework & software development methodology that works....
  - 语言: Shell | 星标: 299,948 (今日+582)
- **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** - AAS Core —— 本地、agent-first 控制平面，2600+ agentic skills 的 catalog 发现/选择/技术栈校验/规划；含 CLI、本地 MCP、Workbench。
  - 语言: Python | 星标: 48,091 (今日+83)
- **[wshobson/agents](https://github.com/wshobson/agents)** - 多 harness 的 agentic plugin marketplace —— 一套插件同时支持 Claude Code / Codex / Cursor / OpenCode / GitHub Copilot / Google Antigravity / Pi。
  - 语言: Python | 星标: 41,252 (今日+93)
- **[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)** - 通用 SEO 技能包 —— 26 子技能 + 19 子代理：技术 SEO / E-E-A-T / Schema / GEO·AEO / Agent 就绪度（Lighthouse Agentic Browsing、WebMCP、llms.txt）/ 外链 / 本地 / 跨境电商 / PDF·Excel 报告，MIT。
  - 语言: Python | 星标: 20,863 (今日+197)
- **[alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design)** - Huashu Design 3.0 —— 在 agent 里打一句话拿回可交付设计：网页/App 原型/可编辑 PPTX/动画/信息图；六候选挑三方向 + 84 种带样张风格库 + 只量事实的设计体检 + 外观账本，MIT。
  - 语言: HTML | 星标: 26,749 (今日+251 · 全场增速第一)
- **[elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills)** - 给 AI 编码工具的设计 skill 集 —— 每个 skill 就是一个独立文件夹的 Markdown 规则文件，零依赖分发（cp 到 .claude/skills/ 或 AGENTS.md 即生效）；landing-page-design 覆盖 intake→结构→文案→完整视觉系统，MIT。
  - 语言: Markdown | 星标: 9,331 (今日+1,395 · 全场增速第一 · 仅 5 open issues)
- **[expo/skills](https://github.com/expo/skills)** - Expo 官方 agent skill 集合 —— 构建/部署/升级/调试 Expo 应用的官方教材，Framework（免费 SDK）与 Services（付费 EAS）分组，**免费/付费边界写进 skill 描述**，Claude Code/Codex 走官方插件市场、其余 10+ agent 走 skills CLI，MIT。
  - 语言: Shell | 星标: 3,576 (今日+90)
- **[spotify/portal-ai-plugins](https://github.com/spotify/portal-ai-plugins)** - Spotify 官方 AI 应用门户插件体系脚手架 —— portal + AI plugins 架构的官方参考实现，Apache-2.0；3 个月 3 千星但 fork 率 7.7% 偏低，⚠️ 无描述无 topics、信息饥饿，建议观察 release 节奏再跟进。
  - 语言: TypeScript | 星标: 3,039 (今日+91)

**[tt-a1i/archify](https://github.com/tt-a1i/archify)** - 把想法/计划/代码库变成可交互架构图或一页纸答案的 Agent Skill —— 10 种图型 + Architecture Diagnosis + Story 视频 + PR walkthrough，通吃 Claude Code/Codex/Cursor；8 个月 10.5 万星、fork 率 6.9%（当依赖嵌进工程）、Apache-2.0。⚠️ 十万星量级混杂大量收藏党，结论当草稿用别直接进决策文档；与 graphify、icm-architect 构成三种「结构理解」范式。
  - 语言: JavaScript | 星标: 105,436 (今日+712)
- **[0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)** - 把一句话需求变成 2D 游戏美术的 agent skills —— 角色/动作帧/地图，现在连整个能在浏览器里玩的游戏一起出；8 个月 7,409 星、今日 +142、仅 17 open issues（本批最健康）、9.8% fork 率说明真在改素材管线，跨 harness（claude-code/codex/gemini/grok/antigravity）分发，MIT；技能包按「产出物」切分的新一格；⚠️ 生成素材版权与训练数据来源需自证。
  - 语言: Python | 星标: 7,409 (今日+142)


## Agent Workflow (5)

- **[langbot-app/LangBot](https://github.com/langbot-app/LangBot)** - 生产级多平台智能机器人开发平台 —— 把「哪个 IM + 哪个模型 + 哪个编排」做成可插拔矩阵，一套 agent 同时上 Discord/Slack/LINE/Telegram/微信（企微、公众号）/飞书/钉钉/QQ/Matrix；上游接 ChatGPT/DeepSeek/Dify/n8n/Coze/Claude/Gemini/Ollama/Kimi 甚至 openclaw、hermes agent；2022 年立项至今每日推送，Apache-2.0，74 open issues 对 2 万星极干净。
  - 语言: Python | 星标: 20,611 (今日+265)

- **[punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)** - MCP server 的目录总集 —— 事实上的 MCP 生态索引（配 Glama 在线目录检索），98k 星是入口级位置；4,768 open issues 暴露真实痛点：**没人能判断上万个 server 里哪个是活的、安全的**，这个位置的下一波机会在筛选/评分/供应链审计而非「再收录一个」；收录型仓库无代码可跑。
  - 星标: 98,025


- **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)** - 腾讯出品的 coding-agent 交付编排器 —— 自托管工作流把 CodeBuddy/Codex/Claude Code 产出装进「脚本+人工审批门」，agent 写完过审批门才算交付；3 个半月上 Trending、fork 率 23.2% 今日新收录最高；⚠️ 协议 NOASSERTION 商用前确认。
  - 语言: Go | 星标: 909 (今日+33)
- **[backnotprop/plannotator](https://github.com/backnotprop/plannotator)** - Agent 工作流的「批注决策台」—— 不执行、不代替 agent，横在"agent 提方案"与"agent 动手"之间：shape/decide/plan/annotate/review 一键回传反馈；跨 claude-code/codex/opencode/pi-mono，一年破万星，Apache-2.0。
  - 语言: TypeScript | 星标: 10,451 (今日+108)
- **[Apollo-11](https://github.com/chrislgarry/Apollo-11)** - 阿波罗11号引导计算机（AGC）的原始源代码，登月计划的蓝图。
  - 语言: Assembly | 星标: 74,257

## Ai Agents (45)
- **[bytedance/deer-flow](https://github.com/bytedance/deer-flow)** - 字节开源的 long-horizon SuperAgent harness —— 沙箱 + 记忆 + 工具 + skill + subagent + 消息网关齐备，专吃几分钟到几小时的多阶段任务（调研/写码/创作）；88,285 星、今日 +376（本批第一）、12,643 fork（fork 率 14.3% 真在改）、971 issues 属热点常态、MIT、建仓 2025-05 昨天仍在推送；与 harness2（harness 自优化）、LoopForge（交付审批门）同主线不同切面；⚠️ 上生产锁版本，harness 层接口随时变。
  - 语言: Python | 星标: 88,285 (今日+376)

- **[lusor-ai/lusor](https://github.com/lusor-ai/lusor)** - 把 agent 送上手机 —— 云上规模化部署**真 iPhone / Android 设备**供 agent 操作（不是模拟器）；3 个月 1,743 星、今日 +58、fork 率 14.2%（真在改）、仅 23 issues、MIT、官网 lusor.ai、当日仍在推送；与 scrcpy（本地投屏）、agent-desktop（桌面）拼出「agent 的移动端手脚」；⚠️ 体量小、topics 混噪声，多机并发账号风控自担。


- **[anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)** - Anthropic 官方 Claude Code GitHub Action —— 把 coding agent 塞进 CI/PR 流水线，issue/PR 触发即改代码、跑检查、回评论；1.1 万星、fork 率 22.0%（大批团队真把它嵌进自家 CI 改流程）、1,031 issues 属爆量期噪声、MIT，与 claude-code/sandbox-runtime 同属「模型厂往工作流层下沉」。
  - 语言: TypeScript | 星标: 11,020 (今日+253)

- **[agegr/pi-web](https://github.com/agegr/pi-web)** - pi coding agent 的 Web UI —— 给 earendil-works/pi（12.8 万星）配的浏览器前端；9,299 星、今日 +157、仅 8 open issues、MIT、9 个月建仓当日仍在推送，一个 runtime 长出第三方 UI 说明 pi 已被当事实接口用。⚠️ 跟着 pi 版本演进走，无 topics，接入前确认协议版本兼容。
  - 语言: TypeScript | 星标: 9,299 (今日+157)


- **[anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)** - Anthropic 出品的轻量沙箱 —— OS 层面强制文件系统与网络限制，**不需要容器**，专治「提示词太软、容器太重」的中间层空白；8,363 星、今日 +435、Apache-2.0、fork 率 9.0%；与 pydantic/monty（语言层）、NVIDIA/OpenShell（内核级强制策略）同日上榜，三条沙箱路线竞速；⚠️ 428 open issues 属早期集中灌反馈，落地先确认平台覆盖（seccomp / sandbox-exec）。
  - 语言: TypeScript | 星标: 8,363 (今日+435)

- **[pydantic/monty](https://github.com/pydantic/monty)** - Rust 写的安全 Python 沙箱，为 AI 生成代码而造 —— 受限 Python 子集运行时，无任意文件系统访问、无原生扩展、毫秒级启动，比容器/VM 更贴合 LLM 代码「短、无状态、单次执行」的形态；9,858 星、今日 +118、MIT、fork 率仅 5.9%；⚠️ 320 issues + 子集语义不完整（撞「不支持语法」而非「权限被拒绝」），接入前先用自家真实生成代码试覆盖率。
  - 语言: Rust | 星标: 9,858 (今日+118)

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** - NVIDIA 开源的 Computer-Use Agent + CLI —— 桌面/浏览器/终端三类工作流一个 agent 循环通吃，明确设计跑在**隔离目标机**上；5 个月 8.7k 星、今日 +2,518 全场第一、Apache-2.0 附官方文档站，Computer Use 赛道第一个带厂商背书的开放底座。⚠️ 无 topics、57 issues 但日增两千必然被灌爆，VM 隔离方案两周后再看。
  - 语言: Python | 星标: 8,762 (今日+2,518)
- **[earendil-works/pi](https://github.com/earendil-works/pi)** - 极简 AI agent 工具箱 —— 统一 LLM API + agent loop + TUI + coding agent CLI 一仓齐全，16 个月 12.8 万星、MIT；plannotator / thinkrail 等都以「跨 pi 适配」为卖点，等于给 agent runtime 定了事实接口。⚠️ 无 topics，接入前确认 tool-calling 与 TUI 版本兼容。
  - 语言: TypeScript | 星标: 128,533 (今日+321)


- **[1jehuang/jcode](https://github.com/1jehuang/jcode)** - Rust 写的 coding agent harness —— 一个共享后台进程并行跑多个 agent，主打重多 agent 开发工作流下的性能/资源占用，模型与协议无关（topics 含 claude/llm/mcp）；一年 23,057 星、2,728 fork、MIT、YC S26、当日仍在推送；⚠️ 1,174 open issues 属爆量期遗留，上手先看 issue 分诊。
  - 语言: Rust | 星标: 23,057 (今日+180)

- **[shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** - Claude Code 从 vibe coding 到 agentic engineering 的完整实践手册 —— 上下文工程/CLAUDE.md 组织/子代理编排/hooks/MCP/CI/多代理工作流全覆盖；今日 +753 全场第一，7.1 万星仅 59 open issue，内容型仓库健康度天花板；与 anthropics/claude-code（工具本体）互补，MIT。
  - 语言: HTML | 星标: 71,288 (今日+753)

- **[MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI)** - 完全离线运行的私有 AI agent 框架 —— 面向强监管团队与「AI 只跑我自己电脑上」的人群，air-gapped 是显式卖点，MIT 商用友好；fork 率 18.5% 本批最高档（真被拿去改）；⚠️ 198 open issues 偏多，上生产先看 issue 分诊质量。
  - 语言: Python | 星标: 10,284 (今日+31)

- **[weave-os/router](https://github.com/weave-os/router)** - agentic systems 的模型路由器 —— 每个 prompt <50ms 路由到最合适的模型，仅改一个 endpoint（OpenAI 兼容）省 40-70% 成本，Apache-2.0、当日仍在推送；topics 直写 claude-code/codex，面向 coding agent 账单痛点；⚠️ 491 open issues 偏多，路由决策质量直接决定省不省钱，先小流量灰度再全量。
  - 语言: Go | 星标: 6,307 (今日+293)

- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** - Nous Research 的通用 agent 宿主 —— 口号只有「The agent that grows with you」，270k 星 / 61.7k fork，topics 同时列 anthropic、openai、claude-code、codex，刻意不锁定任何模型，抢的是 harness 位置而非跑分；fork 率 22.8% 说明大量团队拿来当自家 agent 底座；⚠️ NOASSERTION 协议 + 55,294 open issues，上生产前必须摸清分诊质量。
  - 语言: Python | 星标: 270,227 (今日+384)

- **[MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)** - MiniMax 官方开源的 coding harness —— 主题直写「在成本与注意力约束下交付智能」，把省钱与上下文不塞爆当工程目标，MIT 可商用；模型厂自己下场做 harness 是明确信号：卖 token 不如卖工作流，对做 coding agent 的团队是可直接对照的工程样本（上下文压缩/工具选择/失败重试）。
  - 语言: TypeScript | 星标: 2,989 (今日+201)

- **[hindsightai/hindsight](https://github.com/hindsightai/hindsight)** - 给 agent 的「会学习的记忆」—— 不是一次性写入的向量仓库，而是记录 → 检索 → 使用结果反馈回排序/权重的闭环；13 个月 6.84 万星、当日 +1,573 全场第一，fork 率 12% 真在被集成，MIT、209 issues（0.31%）工程卫生上游。赛道痛点抓得准：记忆的问题不是「存不下」，是「记错了还在用」。
  - 语言: Python | 星标: 68,352 (今日+1,573)

- **[PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)** - 桌面端「本地 AI 全家桶」—— 聊天 + 出图 + 出视频 + coding agent 打包成一个 App，Windows/Linux 双击即用，明确 no Docker / no terminal / no cloud；9 个月 6.3 千星、仅 42 open issues，卖的不是模型能力而是把运维复杂度从用户身上拿走；⚠️ AGPL-3.0，二次分发/托管前过法务。
  - 语言: TypeScript | 星标: 6,331 (今日+504)

- **[andrewyng/openworker](https://github.com/andrewyng/openworker)** - 吴恩达下场的 agent 工作台 —— 4 个半月 2 万星、今日 +297 全场增速第一，MIT、fork 率 14.5% 真有人在改；⚠️ 仓库**无描述无 topics** 信息饥饿，差异化得自己读代码，459 issues 队列偏长。
  - 语言: Python | 星标: 20,412 (今日+297)

- **[dream-num/univer](https://github.com/dream-num/univer)** - 开源 AI Office SDK —— Excel/Doc/PDF 的编辑/计算/协作做成可嵌入组件，口号直指 "for people and AI agents"，给 agent 提供结构化办公操作面；今日 +495 增速第一梯队，Apache-2.0，165 issues 极干净。
  - 语言: TypeScript | 星标: 24,497 (今日+495)
- **[ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)** - AG-UI: the Agent-User Interaction Protocol —— agent 事件流与前端状态双向通信的协议层，「agent 走向前端」的事实标准候选；已收录的 CopilotKit/OpenBot 明确依赖它；MIT；593 issues 属规范类常态。
  - 语言: TypeScript | 星标: 17,369 (今日+9)

- **[block/buzz](https://github.com/block/buzz)** - Block（Square/Cash App 母公司）出品的「蜂群思维」通信平台 —— 多 agent/多人共享同一上下文的群聊式协作基础设施，Rust + Apache-2.0，8 个月 3.7 万星；fork 率 13.2% 大量团队自建；⚠️ 3,838 open issues 快速膨胀期。
  - 语言: Rust | 星标: 37,298 (今日+97)
- **[garrytan/gbrain](https://github.com/garrytan/gbrain)** - Garry Tan（YC 总裁）出品的 OpenClaw/Hermes Agent Brain —— 给 agent 装"大脑"（记忆/人格/知识底座），MIT；7 个月 32k 星，与同作者已收录的 gstack 组成 agent 工具矩阵；⚠️ 795 open issues 属快速磨合期。
  - 语言: TypeScript | 星标: 32,145 (今日+216)
- **[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)** - 给 AI agent 的 computer use CLI —— 截屏/键鼠/无障碍 API 三合一，agent 直接操作桌面 GUI，Vercel Labs 出品，Apache-2.0；9 个月近万星、今日 +2,275 全场增速第一。
  - 语言: Rust | 星标: 9,672 (今日+2,275)
- **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** - 管理工作 agent 的开源应用 —— 团队级 agent 编排/任务分配/治理工作台，MIT；8 个月 11 万星、fork 率 16.6%，⚠️ 6,616 open issues 属高速膨胀期。
  - 语言: TypeScript | 星标: 110,393 (今日+412)
- **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** - 开源 AI 同事（AI coworkers）—— 每个 agent 一台专属电脑（浏览器+文件+工具），动作决策在前、执行在后、全程留痕，接任意 AG-UI agent；治理层而非又一个 harness，CopilotKit 官方出品，MIT。
  - 语言: TypeScript | 星标: 9,520 (今日+175)
- **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** - 开源 Grok Bot 替代品 —— 桌面（Electron）+ 移动端（Expo）承载 Claude Code/Codex 等 harness，自带 computer-use 沙箱 VM 供 bot 自主操作环境，Apache-2.0；⚠️ 3 个月大、617 open issues，VM 安全边界早期。
  - 语言: TypeScript | 星标: 9,878 (今日+1,303 · 全场第一)
- **[Orkas-AI/Orkas](https://github.com/Orkas-AI/Orkas)** - 桌面本地优先 AI 团队 —— Commander 把目标拆成 to-do，协调 16 个内置专家 agent + Claude Code/Codex/OpenCode/OpenClaw/Hermes，带项目/定时自动化/connectors，macOS & Windows 免费应用，MIT。
  - 语言: JavaScript | 星标: 6,838 (今日+1,044)
- **[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)** - Google 官方终端 AI Agent —— Gemini 直入终端，MCP client/server 双端支持，与 Claude Code/OpenCode 三足鼎立，Apache-2.0。
  - 语言: TypeScript | 星标: 107,580 (今日+38)
- **[makecindy/cindy](https://github.com/makecindy/cindy)** - 开箱即用全端开源 AI Agent —— Electron + iOS + Android，底层接 Claude Code/Codex，与 orca 同生态位；⚠️ 1,895 open issues 待观察。
  - 语言: TypeScript | 星标: 3,737 (今日+471)
- **[NVIDIA/OpenShell](https://github.com/NVIDIA/OpenShell)** - 自主 AI Agent 的安全私有运行时 —— 内核级强制策略 + 形式化验证策略变更，Agent 只拿得到声明式授权，Apache-2.0。
  - 语言: Rust | 星标: 18,799 (今日+1,119)
- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** - "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/...
  - 语言: Python | 星标: 52,494 (今日+103)
- **[MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search)** - The job search that runs on your machine. AI job application framework built on Claude Code: evaluate postings, tailor CVs, write cover letters, prep interviews. Fork it and own it.
  - 语言: Python | 星标: 48,516 (今日+898)
- **[anomalyco/opencode](https://github.com/anomalyco/opencode)** - The open source coding agent.
  - 语言: TypeScript | 星标: 215,326 (今日+438)
- **[anthropics/claude-code](https://github.com/anthropics/claude-code)** - Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.
  - 语言: TypeScript | 星标: 151,750 (今日+179)
- **[ruvnet/ruflo](https://github.com/ruvnet/ruflo)** - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build...
  - 语言: TypeScript | 星标: 75,160 (今日+147)
- **[stablyai/orca](https://github.com/stablyai/orca)** - Orca is the place for working with a fleet of agents (e.g. Grok Bot, Claude Code). Run any coding agent with your own subscription. Available on desktop, mobile and remote runtime.
  - 语言: TypeScript | 星标: 95,412 (今日+830)
- **[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)** - 多智能体 LLM 金融交易框架 —— 基本面/技术/情绪/新闻分析师 + 研究员 + 交易员 + 风控，辩论式协作出决策；回测只读当日已发布数据（防未来函数），按模型层级配 provider，Apache-2.0。
  - 语言: Python | 星标: 114,605 (今日+381)
- **[nightly-labs/openbot](https://github.com/nightly-labs/openbot)** - 本地优先桌面 AI 队友工作台 —— 每 Agent 独立工作区+会话、FIFO 队列、文件传输、内嵌浏览器、Agent 间消息；Codex/Claude Code 原生 + 其余走 ACP；⚠️ danger-full-access + approvalPolicy never，非商业协议。
  - 语言: TypeScript | 星标: 1,475 (今日+176)
- **[JetBrains/thinkrail](https://github.com/JetBrains/thinkrail)** - JetBrains 孵化的 Agent 宿主 IDE —— 给第三方 `pi` Agent 套真 IDE（Monaco + 终端 + 文件树），git worktree 隔离并行工作区，living specs（SPEC.md 关系图）让意图跨会话存活，PR 为终态，Apache-2.0。
  - 语言: TypeScript | 星标: 1,734 (今日+51)
- **[Usagi-org/ai-goofish-monitor](https://github.com/Usagi-org/ai-goofish-monitor)** - 基于 Playwright + AI 的闲鱼多任务实时/定时监控与智能分析系统 —— 带后台管理 UI，「AI agent + 浏览器自动化」中文场景样本，MIT；fork 率 17.4% 自改自用玩家多，⚠️ 近月无更新、平台合规风险自担。
  - 语言: Python | 星标: 16,364 (今日+228)
- **[anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts)** - Anthropic 官方 Claude API quickstart 合集 —— 帮开发者快速上手构建可部署的 Claude 应用，MIT；fork 率 16.9% 偏高，构建者真的在拿来用而非收藏吃灰。
  - 语言: Python | 星标: 19,416 (今日+32)
- **[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)** - 通义千问官方终端 AI 编码 Agent —— 与 Claude Code / OpenCode / Gemini CLI 同生态位，四家可横向对照；真卖点是 Qwen 系模型单价带来的**成本结构**，长跑自动化任务账单压力小，Apache-2.0；⚠️ 2,220 open issues 属高频迭代噪声，文档站挂 github.io。
  - 语言: TypeScript | 星标: 29,810 (今日+151)

**[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** - agent 的互联网输入层 —— 搜索/抓取/结构化抽取 + 550+ 数据源压成一条 API，18 个月 20.4 万星今日仍 +825 全场体量第一；fork 率仅 5.2%（当服务用不当代码改）；⚠️ AGPL-3.0 做闭源 SaaS 前必须过法务。
  - 语言: TypeScript | 星标: 204,226 (今日+825)

- **[HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)** - 给 agent 之间共享知识的开放框架 —— 知识打成可移植可校验的 **Knowledge Image**、按 digest 钉住、本地经 MCP 挂载、可证明「这次回答用了哪份知识」；不建向量库、确定性检索，fork 率 58.3%（规范类「拿去改」画像）；⚠️ 460 星配 1,098 issues 属早期协议磨合期。
  - 语言: JavaScript | 星标: 460 (今日+21)
- **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** - 港大 HKUDS 出品的个人交易 agent —— 多 agent + 回测 + MCP 接口，8 个半月 40,707 星、仅 26 open issues 工程卫生罕见，fork 率 16.1% 真被拿去改策略；与 TradingAgents 并列「AI 交易」两条路线，MIT；⚠️ LLM 分析 ≠ 投资建议。
  - 语言: Python | 星标: 40,707 (今日+78)
- **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** - 把 DeepSeek Harness（Claude Code/Codex/Antigravity 等 agent）装进口袋 —— 手机本机运行 + 远程遥控电脑，dsh 生态的移动端壳；10 月底建仓两个月 77,642 星、今日 +2,375 本批增速第一、fork 率仅 4.2%；同作者同日 dsh-TUI 也在榜（一人吃下一个生态位）；⚠️ 2,149 open issues 属爆量期灌反馈，AGPL-3.0 对网络服务传染，托管/商业化前过法务。
  - 语言: Dart | 星标: 77,642 (今日+2,375)

## Ai Auditing (1)

- **[ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi)** - Independent Auditing of AI Agents. Run by human or the agent itself, to answer the most crucial ques...
  - 语言: Python | 星标: 27,409 (今日+2,109)

## Data Intelligence (10)

- **[infiniflow/ragflow](https://github.com/infiniflow/ragflow)** - RAG 引擎长成「agent 原生数据库」—— 深度文档理解 + 模板化 chunking + Agentic Retrieval（四档思考深度）+ Knowledge Compilation（编译成 Wiki/Graph/PageIndex/**Skills**）；96,671 星、今日 +280、fork 率 12.3%、Apache-2.0、2026-11-06 发 1.0.0、语言已转 Go；与已收录 MinerU 首尾相接构成企业知识库开源默认链；⚠️ 1,001 issues 属企业级部署复杂度常态。
  - 语言: Go | 星标: 96,671 (今日+280)
- **[opendatalab/MinerU](https://github.com/opendatalab/MinerU)** - 复杂文档（PDF/Office/扫描件）→ LLM 可直接消费的 markdown/JSON —— 版面分析+公式+表格+图片定位一条链，for Agentic workflows；86,318 星、今日 +71、仅 11 open issues、fork 率 8.2%（当依赖用）、当日仍在推送，agent/RAG 落地最贵那一步的开源首选。⚠️ 协议 NOASSERTION（商用/托管前看条款），OCR 复杂版面/手写体有下限。
  - 语言: Python | 星标: 86,318 (今日+71)


- **[mongodb/mongo](https://github.com/mongodb/mongo)** - 文档型 NoSQL 开山之作 —— JSON-like 文档模型 + 聚合管道 + 索引，schema 随 LLM 输出变化的发育期数据极友好，Atlas Vector Search 让 RAG 不必再引向量库；28,777 星、20.4% fork、⚠️ 协议 NOASSERTION（SSPL 非 OSI 开源，对外托管需商业授权）、57 issues 多数问题在 Jira 别误读成低维护量。
  - 语言: C++ | 星标: 28,777 (今日+7)



- **[unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog)** - 开放的 Data & AI 统一目录（Catalog）—— 表/文件/模型资产一套元数据入口，Iceberg REST Catalog 规范 + Delta/Spark 多引擎兼容；lakehouse 阵营分裂时「统一元数据」比统一存储层更值钱，fork 率 18.8% 说明真在做集成，Apache-2.0、Databricks 出品；⚠️ 558 issues，接生产只看自己用到的 connector。
  - 语言: Java | 星标: 4,017 (今日+68)

- **[koala73/worldmonitor](https://github.com/koala73/worldmonitor)** - 开源实时全球情报面板 —— 地缘政治/冲突/航运咽喉/市场/国家风险合成一屏，同时提供 Dashboard + REST API + MCP server，把自己从「人看的板子」变成「agent 可调用的世界状态源」；不到一年 9.2 万星、fork 率 15.7%，今日 +239；⚠️ AGPL-3.0，对外托管需评估开源义务，数据源合规自核。
  - 语言: TypeScript | 星标: 92,275 (今日+239)

- **[ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)** - 跑在你自己 Claude/ChatGPT 套餐上的开源销售外呼平台 —— 找公司 → 找决策人 → 验证邮箱 → 写个性化冷邮件 → 发送 → 处理回信全流程 agent 化；fork 率 20.5% 当日最高（真拿去改着用），不另卖 API 而是复用已有订阅；⚠️ AGPL-3.0 + 冷邮件反垃圾合规自担，150 issues（1.53%）说明边角多。
  - 语言: Python | 星标: 9,802 (今日+264)

- **[ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** - LLM 驱动的多市场股票智能分析系统 —— 多源行情 + 实时新闻 + 决策看板 + 自动推送，零成本定时运行，原生支持 A 股，MIT；10 个月 68.8k 星、fork 率 81.9% 被大量实跑；⚠️ LLM 分析 ≠ 投资建议。
  - 语言: Python | 星标: 68,846 (今日+506)

- **[Thysrael/Horizon](https://github.com/Thysrael/Horizon)** - AI 个人新闻雷达 —— 自动聚合生成中英双语每日简报，自带 feishu-bot 推送 + MCP + webhook，Topics 直接带 openclaw 标签，MIT；"个人助理自动播报"赛道开源自托管样本。
  - 语言: Python | 星标: 12,488 (今日+121)

- **[strelov1/freehire](https://github.com/strelov1/freehire)** - freehire — the open-source search engine for job seekers —— 面向求职者的开源职位搜索：直取各公司招聘官网 330 万+ 实时职位，不经中介转载，Go + Meilisearch + LLM 匹配。
  - 语言: Go | 星标: 2,383 (今日+360)
- **[withmarbleapp/os-taxonomy](https://github.com/withmarbleapp/os-taxonomy)** - Marble 出品的开源分类法，把分散的数据源、agent 输出、网页内容统一到一套可机读、可对齐的标签体系下。
  - 语言: JavaScript | 星标: 6,121 (今日+284)

## Developer Tools (36)
- **[DavidHDev/react-bits](https://github.com/DavidHDev/react-bits)** - React/Next.js 动画与交互组件库 —— 渐变/粒子/3D/滚动触发百余件现成物料，并做成机器可读的组件目录（自述 Built for humans and AI agents）；56,696 星、今日 **+397 本批第一**、fork 率 5.2%、**仅 10 open issues**、创建 2024-08、当日仍在推送；与 ui-ux-pro-max-skill、shadcn 系构成「设计规范 → 组件物料」上下游；⚠️ 协议 NOASSERTION，商用前必读 license。
  - 语言: JavaScript | 星标: 56,696 (今日+397)

- **[LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird)** - 真正独立的浏览器 —— 不从 Chromium/Gecko 分支，LibWeb/LibJS 引擎从零自研并已迁到 Rust；73,620 星、今日 +161、fork 率 4.8%（多为看与学）、979 issues、BSD-2-Clause、2024-05 建仓当日仍在推送；与库里 lightpanda-io/browser 构成「非 Chromium 引擎」两条路（它面向消费者浏览器，lightpanda 面向 headless 自动化）；⚠️ 多年烧钱工程 + 迁移进行中，值得盯别当依赖。
  - 语言: Rust | 星标: 73,620 (今日+161)

- **[HeyPuter/everything](https://github.com/HeyPuter/everything)** - 「从零重写并开源全世界的软件」—— Puter 团队批量重做计划，topics 直点 adobe/photoshop/cad/office/spreadsheet；10-13 建仓 2.5 个月 14,488 星、今日 **+1,529 全场第一**、89 issues、fork 率 10.2%、MIT；⚠️ 是叙事不是交付，最后推送 2026-12-18（10 天前），当方法论与样板仓看，别当生产依赖；同团队 puter 已收录。


- **[pydantic/pydantic](https://github.com/pydantic/pydantic)** - 用类型注解做数据校验 —— FastAPI 的校验内核，也是 LLM 结构化输出 / tool-calling 的默认管道，schema 一写校验+报错+重试全自动；30,133 星、fork 率 11.3%（当依赖用不改源，健康画像）、662 issues、MIT；⚠️ v1→v2 迁移老教程仍在流通，别照抄。
  - 语言: Python | 星标: 30,133 (今日+34)

- **[eslint/eslint](https://github.com/eslint/eslint)** - JS/TS 静态检查默认地基 —— 27,774 星但只有 151 open issues，全榜最干净维护画像之一；Flat Config 迁移已完成，agent 生成代码的「机器验收」入口（eslint --fix 是最便宜的自动修正）；MIT；⚠️ 与 Biome/Oxc 等 Rust 系 linter 的性能竞争在加速。
  - 语言: JavaScript | 星标: 27,774 (今日+4)



- **[kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)** - 把任意网站反向工程成带类型的 API 客户端 —— 抓包→字段模型→生成 SDK 全自动，直接当 Claude Code/Codex/Cursor/OpenCode 的 skill 用；7.8k 星仅 **6 open issues**、正好一年建仓当日仍在推送、MIT，这一批里最干净。⚠️ 只对有权访问的站点用，反爬与 ToS 风险自负，类型可能漏字段需抽样校验。
  - 语言: Python | 星标: 7,833 (今日+324)
- **[twbs/bootstrap](https://github.com/twbs/bootstrap)** - 老牌响应式前端框架 —— 14 年 17.5 万星，fork 率 44.8% 全网最高档（前端模板工业的母版：主题/后台从它 fork 起步）；仍是「给 agent 产出可维护 HTML」时最稳的类名契约与最省决策成本的后台 UI 底座。今日 +22 属长尾复现，不当技术信号读。⚠️ 337 issues 属老仓常态，Sass 链与 v6 计划需跟进。
  - 语言: JavaScript | 星标: 175,394 (今日+22)
- **[vitejs/vite](https://github.com/vitejs/vite)** - 下一代前端构建工具 —— 原生 ESM 极速 dev server + HMR，新框架模板默认第一选项，6 年 8.4 万星、MIT、11% fork 率（当依赖用不改源）。⚠️ 908 open issues 在基础设施仓里偏高：rolldown/rspack 等 Rust 构建链在挤压，技术债与 v8 迁移节奏要盯。
  - 语言: TypeScript | 星标: 84,782 (今日+42)


- **[Zaneris/passenger](https://github.com/Zaneris/passenger)** - 两个月写出的开源跨平台 C#/.NET IDE —— Avalonia 自研（非 VS Code 壳），Roslyn 编辑器 + 自带调试器/Hot Reload + CPU/内存 profiler + XAML 工具链，且内置 MCP server 供 coding agent 调用；「IDE 为 agent 而生」的新品类样本，MIT；⚠️ 161 issues 新项目磨合期。
  - 语言: C# | 星标: 1,891 (今日+523)

- **[zed-industries/gpui](https://github.com/zed-industries/gpui)** - Zed 编辑器的 GPU UI 框架独立开源 —— immediate + retained 混合渲染，不走 WebView 直接 GPU 绘制，2022 年建仓起就在 Zed 内实战；首日进榜今日 +948 全场第一档，但 fork 率仅 3.2% 说明还在「看+学」阶段；Rust 桌面生态最有力的「抢 Electron 体验」候选（topics 已铺 mobile），⚠️ NOASSERTION + 267 issues，适合预研/内部工具而非直接压核心生产。
  - 语言: Rust | 星标: 4,535 (今日+948)

- **[figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)** - Figma 官方 Dev Mode MCP server 配套指南 —— 教 coding agent 读设计稿结构产出代码，把「设计稿→代码」定性为 agent 官方场景；体量小（2.4k 星），⚠️ 协议未标注。
  - 语言: Python | 星标: 2,393 (今日+14)

- **[thesysdev/openui](https://github.com/thesysdev/openui)** - 生成式 UI 开放标准 —— 让 LLM 输出可渲染组件树而非只会吐 markdown，与已收录 ag-ui-protocol/ag-ui 互为上下游（AG-UI 管事件流、openui 管渲染契约）；一年 1.7 万星、fork 率仅 7.0% 说明被当依赖/规范用，MIT，topics 含 langchain。
  - 语言: TypeScript | 星标: 17,186 (今日+231)

- **[solidjs/solid](https://github.com/solidjs/solid)** - 细粒度响应式 UI 库 —— 无虚拟 DOM，状态变更编译成精确 DOM 操作，JSX 语法、性能榜常年靠前；36.5k 星仅 30 open issues 为全榜最干净之一（完全定型、维护极稳），fork 率 3.2% 拿来即用；生态与招人池远小于 React 是已知代价。
  - 语言: TypeScript | 星标: 36,581


- **[sveltejs/svelte](https://github.com/sveltejs/svelte)** - 编译期响应式框架的代表作 —— 无虚拟 DOM、状态变更编译成精确 DOM 操作，Svelte 5 Runes（$state/$derived/$effect）把隐式魔法改成显式声明；单文件组件语法对 AI 生成前端极友好，MIT；⚠️ 1,313 open issues（多为 RFC/feature 讨论），招人池远小于 React。
  - 语言: JavaScript | 星标: 88,992 (今日+115)

- **[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** - Chrome 官方 DevTools MCP server —— 让 coding agent 直接拿性能 trace/网络检查/console/页面快照，Google 把「给 agent 用」变成 DevTools 一等公民场景；5.5 万星仅 116 issues，agent-browser 赛道事实标准，Apache-2.0。
  - 语言: TypeScript | 星标: 55,452 (今日+67)
- **[meta/astryx](https://github.com/meta/astryx)** - Meta 官方开源设计系统 —— 完全可定制且 agent ready，设计 token 体系直接服务 AI 生成 UI，MIT；10 个月 1.45 万星，最后推送即当日维护活跃。
  - 语言: TypeScript | 星标: 14,526 (今日+96)
- **[tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss)** - utility-first CSS 框架事实标准 —— 原子化 class 快速搭 UI，9 年 9.8 万星常青树，AI 生成 UI 的默认目标框架，MIT；open issues 仅 113。
  - 语言: TypeScript | 星标: 98,471 (今日+122)
- **[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)** - 为 AI agent 设计的浏览器自动化 CLI —— Rust 实现，10 个月 45.9k 星；与 lightpanda/browser 同赛道走 CLI 直调路线，fork 率 6.9%。⚠️ 489 open issues。
  - 语言: Rust | 星标: 45,883 (今日+150)
- **[github/spec-kit](https://github.com/github/spec-kit)** - GitHub 官方 SDD（Spec-Driven Development）工具包 —— 先写规格、由规格驱动 AI 实现，把生成代码放进有约束的工程流程；14.7 万星仍日增 800+，MIT。
  - 语言: Python | 星标: 147,304 (今日+808)
- **[The-PR-Agent/pr-agent](https://github.com/The-PR-Agent/pr-agent)** - 开源 PR Reviewer 鼻祖 —— AI 自动审 PR（描述/改进建议/提问），支持自托管与任意模型（含 Ollama）；"去 Qodo 化"独立运营新起点，MIT。
  - 语言: Python | 星标: 14,756 (今日+280)

- **[prettier/prettier](https://github.com/prettier/prettier)** - 有主见的代码格式化器 —— 不给选项直接重排，把风格争论从团队会议里删除；ESLint/VSCode/CI 全链默认集成，10 年仍是新建 JS 项目第一件事，MIT；⚠️ 面对 Biome/Oxc 等 Rust 系替代竞争。
  - 语言: JavaScript | 星标: 52,670 (今日+19)

- **[D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)** - 自适应反爬的 Python 爬虫框架 —— 单请求到全站爬取一个 API 搞定、页面结构变更自动重定位，BSD-3-Clause；两年 9.3 万星、open issues 仅 9 个，维护干净度罕见。
  - 语言: Python | 星标: 92,855 (今日+706)
- **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** - Git worktree 管理 CLI —— 为并行 AI agent 工作流设计（claude-code/codex topics），fork 率 3.6% 拿来就用；⚠️ 协议 NOASSERTION 商用前确认。
  - 语言: Rust | 星标: 10,032 (今日+77)
- **[lightpanda-io/browser](https://github.com/lightpanda-io/browser)** - 为 AI 和自动化设计的无头浏览器 —— Zig 从头写引擎，极低内存/快速启动，原生 CDP server 兼容 Playwright/Puppeteer 零改造成本，AGPL-3.0。
  - 语言: Zig | 星标: 39,403 (今日+929)
- **[feder-cr/git-ai](https://github.com/feder-cr/git-ai)** - 为 AI agent 设计的 Git —— 把 AI agent 的代码改动纳入 Git 工作流（attribution / commit / branch 等），让 agent 像人类开发者一样被版本管理。
  - 语言: Go | 星标: 1,271 (今日+800+)
- **[floci-io/floci](https://github.com/floci-io/floci)** - AWS 本地模拟器的开源新选择 —— EC2/ECS/S3 等整套本地模拟，LocalStack 替代品，MIT；8 个半月 28.8 千星、当日 +482 增速领先，最后推送即当日维护活跃。
  - 语言: Java | 星标: 28,773 (今日+482)
- **[zed-industries/zed](https://github.com/zed-industries/zed)** - Atom 团队用 Rust + 自研 GPUI 重写的高性能多人代码编辑器 —— 为速度与实时协作而生；今日 +306 榜首，⚠️ issues 3,027 偏高、协议 NOASSERTION。
  - 语言: Rust | 星标: 93,624 (今日+306)
- **[microsoft/vscode](https://github.com/microsoft/vscode)** - 微软出品的开源编辑器事实标准 —— TypeScript + Electron，插件生态最大、AI 集成主线加速演进，MIT。
  - 语言: TypeScript | 星标: 195,023 (今日+301)
- **[react/react](https://github.com/react/react)** - Web 与原生 UI 的声明式前端库 —— React 生态核心仓库，React Compiler 等前沿演进的开发主仓，MIT。
  - 语言: JavaScript | 星标: 252,255 (今日+248)
- **[angular/angular](https://github.com/angular/angular)** - Google 出品的企业级 Web 框架 —— TypeScript 原生、路由/表单/依赖注入全家桶开箱即用，MIT。
  - 语言: TypeScript | 星标: 101,360 (今日+135)

- **[shadcn/improve](https://github.com/shadcn/improve)** - 用最贵的模型审计代码库、写改造计划，再用便宜模型照单执行 —— 把「判断力」与「执行力」按模型档位拆开的成本工程，MIT；6 个月 1.09 万星、仅 18 open issues，⚠️ 2026-09-12 后未再推送。
  - 语言: 未标注 | 星标: 10,879 (今日+361)
- **[GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)** - Chrome 团队「现代 Web 开发指引」源仓库 —— 官方维护的现代写法事实来源，适合当 agent 规范输入/RAG 语料治 AI 写前端的「过时病」；Apache-2.0，⚠️ 无描述无 topics。
  - 语言: TypeScript | 星标: 1,749 (今日+159)

**[mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance)** - 把「过审玄学」变成可执行清单 —— 117 条已归档的 App Store/Google Play 拒绝模式及修法、隐私清单与 Data safety 检查、95 条合规死线跟踪（EU AI Act/DSA/COPPA/年龄法），并自带 AI coding agent 的 pre-submission guard skill；单日 +377（涨幅约 26%）说明痛点极硬，是「合规即代码」最落地的样本；⚠️ 协议 NOASSERTION，且清单不构成法律意见。
  - 语言: Shell | 星标: 1,837 (今日+377)

**[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)** - 面向 CI/CD 可靠性的开源 agent —— 流水线失败/告警洪水/值班响应收进一个自动分诊与根因定位的 CLI，接 Datadog/Grafana/GitLab CI；1.3 万星仅 **12 个 open issues** 工程收口极干净，fork 率 14.5% 说明有团队在改造成自家值班流程；SRE 是 agent 落地最值的格子（告警噪音纯消耗，自动分诊=直接省钱）。
  - 语言: Python | 星标: 13,123 (今日+38)

**[jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)** - 把任意网站变成 CLI —— 让 AI agent 复用你已登录的浏览器会话直接调命令，而不是在 DOM 里猜点击；参数化/可 diff/可缓存/可重试，比纯 browser-use 稳一个量级，Playwright 底座、Apache-2.0；8 个月 3.2 万星。⚠️ 362 open issues 说明站点适配是长尾体力活，冷门站点别指望开箱即用；与 agent-browser、chrome-devtools-mcp 构成「agent 上网」三条路。
  - 语言: JavaScript | 星标: 32,192 (今日+124)
- **[ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)** - DSH 官方首推的 TUI 插件 —— Ink + React 写的终端界面，高性能低占用 + 鼠标交互 + 像素鲸鱼吉祥物，npm 一条命令装；4 个月 9,663 星、今日 +83、115 issues、MIT；生态成熟的标志是「有官方首推位」而非「有仓库」；⚠️ 依赖 dsh 主版本节奏，harness 换接口需跟。
  - 语言: TypeScript | 星标: 9,663 (今日+83)


## Games (5)

- **[horizon-rust/horizon](https://github.com/horizon-rust/horizon)** - Minecraft 26.3 的 Rust 重写版 —— 非 mod 非启动器，独立体素引擎完整重实现；两个半月 1.29 万星、fork 率 19.5% 今日全场最高档（真有人在写），1,900+ open issues 印证重写未完成；学 Rust 游戏工程化好教材。⚠️ 协议 NOASSERTION，留意 Mojang EULA 边界。
  - 语言: Rust | 星标: 12,898 (今日+85)

- **[PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)** - 流放之路 2 构建模拟器社区版 —— 老牌 Path of Building 生态的 PoE2 分支，天赋树/DPS/装备离线精确计算；fork 率 41.5% 全批最高（玩家深度参与改公式），游戏工具生态天花板由社区深度决定的样本；⚠️ 协议 NOASSERTION。
  - 语言: Lua | 星标: 2,198 (今日+108)

- **[Meloong-Git/PCL](https://github.com/Meloong-Git/PCL)** - Plain Craft Launcher —— 中文 Minecraft 启动器：一键导入整合包、自动装模组/光影/版本、自动匹配 Java，自定义《PCL 分发有限许可》。
  - 语言: Visual Basic .NET | 星标: 8,692 (今日+119)
- **[Supermedo/uncharted_pc](https://github.com/Supermedo/uncharted_pc)** - 《神秘海域：内森·德雷克合集》在 Windows 上原生运行 —— SuperMedo 出品的 PC 移植项目。
  - 语言: C++ | 星标: 1,725 (今日+1,300+)
- **[ly05010419/MacNativeGames](https://github.com/ly05010419/MacNativeGames)** - Mac 原生游戏合集 —— C 语言实现的可在 macOS 上直接运行的小游戏集合。
  - 语言: C | 星标: 2,846 (今日+1,800+)

## Hardware & Robotics (7)

- **[x119/OpenIHU](https://github.com/x119/OpenIHU)** - Take control of your Volvo —— 沃尔沃车联网控制的开放实现，把远程控制/状态查询从车厂 App 闭环里拿出来；228 星 / 52 fork（fork 率 22.8% 远超体量＝拿到手按自己车型改）、仅 9 issues、当日仍推送；⚠️ 协议未标注，涉及车辆控制安全边界与保修风险，仅在明确授权下研究。
  - 语言: Python | 星标: 228 (今日+37)

- **[HuskerMinion/techo5](https://github.com/HuskerMinion/techo5)** - Echo Show 5 一代/二代的开放固件 —— Alpine Linux 替掉 Android、干掉 Alexa，变成本地 Home Assistant 语音卫星：触摸屏 + 端侧唤醒词 + SSH + A/B OTA；3 个月 1,722 星（今日 +159）、48 issues 工程收口不差、MIT，与 microduck/RuView 同属「固件夺回控制权」线；⚠️ 刷机有变砖风险，先对机型代数与固件版本。
  - 语言: Go | 星标: 1,722 (今日+159)

- **[pollen-robotics/microduck](https://github.com/pollen-robotics/microduck)** - 开源双足小鸭子机器人 🦆 —— Reachy 制造商 pollen robotics 出品，Rust 固件 + 开源硬件，桌面玩具级开源机器人。
  - 语言: Rust | 星标: 10,625 (今日+421)
- **[ruvnet/RuView](https://github.com/ruvnet/RuView)** - 用 WiFi 的 CSI 做空间感知 —— ESP32 抓信道状态信息，**零摄像头**穿墙测存在/人数/呼吸/心率/跌倒/睡眠分期，无摄像头 17 关键点姿态，HA 21 实体 + Matter 打通四大智能家居，自带 MCP 与 claim-check 诚实性校验，MIT。
  - 语言: Rust | 星标: 101,055 (今日+557)
- **[google-deepmind/mujoco](https://github.com/google-deepmind/mujoco)** - DeepMind 出品的多关节动力学通用物理仿真器 —— 机器人 RL 研究事实标准之一，具身智能浪潮核心仿真底座；Apache-2.0，最后推送即当日、维护极健康。
  - 语言: C++ | 星标: 16,418 (今日+41)

- **[commaai/openpilot](https://github.com/commaai/openpilot)** - 开源驾驶辅助/自动驾驶标杆，官方定位已升级为「机器人操作系统」—— 十年验证的感知/规控栈正向通用机器人底座迁移，支持 300+ 车型；17.7% fork 率大量开发者真在适配自家车，2016 年建仓当日仍在推送，MIT。
  - 语言: Python | 星标: 65,323 (今日+218)
- **[Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist)** - 把 Amazon Echo（Dot 3/Dot 2/Echo 2）变成本地 Home Assistant 语音卫星 —— 保留原厂麦克风处理与唤醒词引擎，用一个 C 小 daemon 替掉 Alexa，对外说 ESPHome 或 Wyoming；蓝牙代理 + Music Assistant 多房间音乐、全本地无云；3 个月 3,761 星、今日 +281、137 issues、MIT，与 techo5 / localthings 同属「不换硬件、剥掉云」线；⚠️ 接管设备有账号与保固风险，先对机型代数。
  - 语言: C | 星标: 3,761 (今日+281)

## Learning (18)

- **[jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course)** - Agentic RAG 生产化课程 —— 直指 RAG 从 demo 到生产的鸿沟：agentic 检索/评估/可观测性；fork 率 21.6% 全库罕见档（拿到的人真在跑代码），MIT；⚠️ 2026-06 后停更，学方法论没问题，依赖版本自行对照。
  - 语言: Python | 星标: 10,894 (今日+173)

- **[XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook)** - 「AI 副业赚钱大集合」—— 中文 AI 副业项目/案例/工具选型汇编，带英文版；2 年 9.7 千星仅 18 open issues，维护者筛得严、噪声低；价值在选题与案例筛选而非代码，当目录用别当教程用，⚠️ 收益数字有幸存者偏差。
  - 语言: CSS | 星标: 9,697 (今日+232)

- **[Universidade-Livre/ciencia-da-computacao](https://github.com/Universidade-Livre/ciencia-da-computacao)** - 葡语版计算机科学自学路线图（awesome-list）—— 巴西开源社区维护，结构可直接复用（数学→编程→系统→网络→数据库→项目），与 OSSU/中文路线图互补，说明该品类全球未饱和；4 年半 2.1 万星仅 10 issues，⚠️ 2026-05 后未更新。
  - 星标: 21,312 (今日+59)

- **[MichaelCade/90DaysOfDevOps](https://github.com/MichaelCade/90DaysOfDevOps)** - 90 天 DevOps 公开学习计划 —— 三年沉淀成结构化学习地图（K8s/Terraform/Ansible/网络/备份），配套网站；⚠️ 2026-06 后停更、协议自定义，路线图向仍有效。
  - 语言: Shell | 星标: 30,420 (今日+97)

- **[rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)** - 从零学 AI 工程的实战课 —— 分阶段可跑实现覆盖数据/训练/推理/Agent/CV，以可交付项目收尾；9 个月破 8 万星、fork 率 18.1%（真在改）而 issues 仅 76，当前同类里活跃度最高，MIT。
  - 语言: Python | 星标: 82,385 (今日+219)

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** - 2 小时从零训出 64M 参数 LLM 的教学级全链路实现 —— 预训练→SFT→LoRA→评测→推理一条龙，单卡消费级硬件跑完，数据/分词器/训练脚本全开源无黑盒；fork 率 13.1% 真被拿去改参数重跑，Apache-2.0，仅 64 open issues；⚠️ 最后推送 2026-10-27 偏慢，当原理教材用。
  - 语言: Python | 星标: 65,966 (今日+192)

- **[patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub)** - LLM/RAG/AI Agent 实战教程集 —— notebook 级教程跟新模型节奏走，AI 工程学习第一入口；今日 +1,191 全场增速第一，MIT。
  - 语言: Jupyter Notebook | 星标: 40,241 (今日+1,191)
- **[THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)** - Open Multi-Agent Interactive Classroom —— 清华系开源多智能体互动课堂，一键进入沉浸式 multi-agent 学习体验，MIT；4.2 万星为本次收录最高，热度已过峰值。
  - 语言: TypeScript | 星标: 42,275 (今日+116)
- **[bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises)** - DevOps 面试题库常青树 —— Linux/Jenkins/AWS/SRE/Prometheus/Docker/K8s/Terraform/Ansible/Git/SQL 全覆盖，fork 率 23.9%；⚠️ 自定义协议、已 10 个月未推送。
  - 语言: Python | 星标: 86,125 (今日+342)
- **[jbiaojerry/ebook-treasure-chest](https://github.com/jbiaojerry/ebook-treasure-chest)** - 电子书下载宝库（现象观察收录）—— 聚合帆书/微信读书/京东读书等平台下载链接；零协议、半年未推送，合规风险显著。
  - 语言: Python | 星标: 22,258 (今日+220)
- **[Renhuai123/ziwei-doushu](https://github.com/Renhuai123/ziwei-doushu)** - 紫微斗数开源排盘引擎 —— 倪海厦《天纪》体系，67.5 万命盘 × 13 维 = 877 万段解读（204 亿字），断语逐句可溯源；代码 MIT / 数据 CC BY 4.0。
  - 语言: TypeScript | 星标: 6,858 (今日+546)
- **[luongnv89/claude-howto](https://github.com/luongnv89/claude-howto)** - Claude Code 视觉化实战指南 —— 从基础概念到高级 Agent，图解 + 可复制模板，照抄即用。
  - 语言: Python | 星标: 43,204 (今日+177)
- **[xiaoyang111222/cn-math-taxonomy](https://github.com/xiaoyang111222/cn-math-taxonomy)** - 中小学数学知识图谱 + 自适应前置诊断 —— 课标对齐（人教版），999 知识点、4143 题，覆盖一至九年级 + 高中必修与选择性必修；额外含小学英语。
  - 语言: Python | 星标: 1,593 (今日+900+)
- **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** - 终身个性化辅导的 agent 原生学习工作台 —— 答疑/出题/研究/可视化/掌握度共享同一能力运行时；CLI 输出 NDJSON 事件流可被别的 agent 驱动、headless 安全，L1/L2/L3 记忆可检视，九种 RAG 引擎并行，Apache-2.0。
  - 语言: Python | 星标: 45,895 (今日+1,598)
- **[xiaolai/the-craft-of-selfteaching](https://github.com/xiaolai/the-craft-of-selfteaching)** - 《自学是门手艺》开源全文 —— 李笑来 2019 年写的编程自学方法论，Jupyter Notebook 每章可执行：为什么以编程为入口 / 笨拙与耐心 / 刻意练习 / 写函数；**fork 率 96.7%**，⚠️ 协议未标注。
  - 语言: Jupyter Notebook | 星标: 18,501 (今日+148)

- **[TheAlgorithms/Java](https://github.com/TheAlgorithms/Java)** - 十年不死算法教科书 —— 经典算法与数据结构全部 Java 实现，单文件单算法、结构规整，今天是代码模型微调/评测的高质量语料；2016 年至今 6.7 万星、fork 率 32.1%、仅 29 open issues，MIT。
  - 语言: Java | 星标: 67,018 (今日+51)

**[avelino/awesome-go](https://github.com/avelino/awesome-go)** - Go 生态框架/库/软件索引事实标准 —— 12 年维护、19.8 万星、open issues 稳定压在 100 以内，条目过时率远低于同行；结构化 + 许可证明确的清单可直接当 Go 依赖选型的 agent 检索语料，MIT。⚠️ 收录不等于质量背书。
  - 语言: Go | 星标: 198,202 (今日+219)

**[lukasz-madon/awesome-remote-job](https://github.com/lukasz-madon/awesome-remote-job)** - 远程工作职位与资源精选清单 —— 2015 年至今的「远程办公黄页」，按公司/招聘板/工具/社区分层，目录骨架可直接复用到垂直行业清单；今日 +1,780 全天增速第一，是求职压力在技术榜单上的显影。⚠️ 最后推送停在 2026-09-21、协议未标注，引用前自行核实条目。
  - 星标: 54,263 (今日+1,780)


## Ml Infra (27)
- **[OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o)** - 面壁智能的端侧全模态小模型 —— See, listen, speak while thinking and acting：视觉 + 语音输入 + 语音输出 + 思考/行动串成一条链，Apache-2.0 可商用；28,045 星、今日 +213、fork 率 7.9%、85 issues、2024-01 建仓至今日更；库内 whisper（ASR）/ VoxCPM（TTS）/ hex、Handy（本地听写）之外唯一把「看听说想」合一的小模型，离线语音助手栈已凑齐；⚠️ 显存/量化敏感，落地先测自家设备量化版本。
  - 语言: Python | 星标: 28,045 (今日+213)


- **[future-agi/future-agi](https://github.com/future-agi/future-agi)** - LLM / AI agent 应用的开源端到端平台 —— Tracing · Evals · Simulations · Datasets · Gateway · Guardrails 全栈自托管，把评测从库扩张成「观测→合成数据集→模拟沙箱→护栏」闭环；8 个月 6,479 星、今日 +906 本批增速第一、800 fork（12.3%）、Apache-2.0 附官网 futureagi.com；⚠️ 1,199 issues/6.4k 星偏高、面铺太宽，先只取 evals 与 gateway 两块试。
  - 语言: Python | 星标: 6,479 (今日+906)


- **[mlflow/mlflow](https://github.com/mlflow/mlflow)** - 开源 AI 工程平台（实验追踪 / 模型注册 / 评测 / 线上监控）—— 8 年老仓、今日仍在推送，topics 已换成 agentops / ai-governance / llm-evaluation：agent 时代「可复现 + 可审计 + 可回滚」的记录层还得落回这一格；29,443 星、fork 率 23.1%（真被团队改着跑）、1,288 issues 属巨大维护面；Apache-2.0，自建先定 Postgres + artifact store 与清理策略。
  - 语言: Python | 星标: 29,443 (今日+14)

- **[dmlc/xgboost](https://github.com/dmlc/xgboost)** - 梯度提升树（GBDT）的工业标准实现 —— 单机到 Spark/Dask/Flink 都能跑，表格数据任务（风控/点击/排序）里深度学习还没赢的战场默认基线；29,159 星、fork 率 31.0%（研究界与厂商定制分叉多）、480 issues，Apache-2.0；与 LightGBM/CatBoost 选型按数据量压测。
  - 语言: C++ | 星标: 29,159 (今日+5)



- **[deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)** - DeepSeek 自研的高性能分布式文件系统 —— 专打 AI 训练/推理 IO 痛点：RDMA + 链式复制 + 纠删码，KVCache 直接落盘跨机复用；11,599 星（今日 +396）、10.9% fork 率是「当二进制跑」的健康画像、225 issues、MIT，与 DeepInfer/DeepGEMM 组成 DeepSeek AI infra 全家桶；⚠️ 要 RDMA 多机裸机调优，个人玩家别硬上。
  - 语言: C++ | 星标: 11,599 (今日+396)

- **[vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)** - vLLM 官方组织下的华为昇腾硬件插件 —— 让 vLLM 推理栈原生跑在国产 NPU 上；fork 率 90.8% 全库罕见（几乎每个使用者都在改代码回馈），昇腾生态已是高强度协作开源社区；信创/混合算力部署绕不开，Apache-2.0；⚠️ 5,941 issues 硬件长尾，锁版本上生产。
  - 语言: Python | 星标: 3,364 (今日+6)

- **[AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)** - 本地推理的「合脚尺」—— 一条命令扫硬件，从几百个模型×providers 组合里直接告诉你哪些跑得动，占住本地 AI 链路（选型→下载→运行）最靠前的一格，与 Strata/colibri/llama.cpp 互补，Rust + MIT。
  - 语言: Rust | 星标: 40,188 (今日+202)

- **[jesdga95/basalt](https://github.com/jesdga95/basalt)** - 专为 NVIDIA Blackwell 架构极致优化的本地推理引擎 —— 只押一代新硬件，换取新 Tensor Core 与显存带宽下的最高吞吐；两个月 3.4k 星、fork 率 18.1%、MIT，当日仍在推送。⚠️ 309 open issues 属高速磨合期，硬件换代即面临重写风险。
  - 语言: C++ | 星标: 3,409 (今日+304)

- **[Niko1221/Strata](https://github.com/Niko1221/Strata)** - 消费级硬件一键跑大模型 —— Windows/Linux/Mac 单包安装，Intel/AMD/NVIDIA/Apple 四家全支持；不到 3 个月 5.2 万星、今日 +804 本批增速第一，⚠️ 2,190 open issues 硬件长尾重、生产替代先看 issue 区，MIT。
  - 语言: C++ | 星标: 51,998 (今日+804)
- **[jundot/omlx](https://github.com/jundot/omlx)** - Apple Silicon 上的 LLM 推理服务端 —— MLX 后端 + 连续批处理 + SSD 页缓存，macOS 菜单栏托管，对外暴露 OpenAI 兼容 API；把 vLLM 的 serving 概念搬进 Mac，Apache-2.0。
  - 语言: Python | 星标: 24,482 (今日+81)
- **[unslothai/unsloth](https://github.com/unslothai/unsloth)** - 本地运行与训练 LLM/扩散模型的 UI —— 底层是成名已久的高效微调框架，GGUF + MLX 双路，Qwen4/DeepSeek-V4.1/MiniMax-H3/Gemma 4/FLUX 全跟上；三年老仓日更，Apache-2.0。
  - 语言: Python | 星标: 81,213 (今日+181)

- **[astral-sh/uv](https://github.com/astral-sh/uv)** - 极快的 Python 包与项目管理器 —— Rust 实现，把 pip/pip-tools/virtualenv/pyenv/poetry 职责收进单二进制，解析安装快一个数量级；fork 率仅 4.3% 说明没人拿去改、都在当默认工具用，3,078 open issues 是「被当生产依赖」的排队量；新项目已没必要从 pip + requirements.txt 起步。
  - 语言: Rust | 星标: 92,217

- **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** - Intel 出品的 AI 推理优化与部署工具链 —— 模型转换 + 图优化 + 量化，把训练好的模型高效铺到 CPU/iGPU/NPU；今日仅 +24 仍在榜，是 Intel 硬件路线的长尾存在感，与 vLLM/llama.cpp/TensorFold 构成同战线不同格子；fork 率 31.8% 企业定制转换多，1,161 issues 多为硬件适配长尾。
  - 语言: C++ | 星标: 11,324


- **[ggml-org/ggml](https://github.com/ggml-org/ggml)** - 机器学习张量库 —— llama.cpp 的底座（gguf 量化 + 多硬件后端），本体单独上榜说明有人开始绕过 llama.cpp 直接在 ggml 上搭推理栈（TensorFold/colibri 走的就是这条路）；MIT，四年日更。
  - 语言: C++ | 星标: 15,907 (今日+43)
- **[ranxianglei/billion-context](https://github.com/ranxianglei/billion-context)** - 上下文压缩插件 —— 月级长单会话（十亿 token）/ 100K 小窗口足矣 / 省 5 倍 token，与 headroom、caveman 同赛道，中文开发者出品；⚠️ 909 open issues + 协议 NOASSERTION，成熟度存疑先观望。
  - 语言: TypeScript | 星标: 4,609 (今日+191)
- **[dsx-ai-factory/nvke](https://github.com/dsx-ai-factory/nvke)** - NVIDIA Kubernetes Engine (NVKE) —— 裸金属 GPU K8s 管理面，cluster-api 体系，Apache-2.0 配官方文档站；创建 3 个月即上 Trending，fork 率 15.9% 为当日新收录最高。
  - 语言: Go | 星标: 558 (今日+123)
- **[JustVugg/colibri](https://github.com/JustVugg/colibri)** - 在手头硬件上跑前沿 MoE 大模型 —— 纯 C 零依赖、专家权重从磁盘流式加载，Apache-2.0；4 个月 4.7 万星，「小机器跑大模型」的极简主义路线。
  - 语言: C | 星标: 46,541 (今日+675)
- **[FlashML-org/FreeToken](https://github.com/FlashML-org/FreeToken)** - 把数据中心级模型 serving 搬到桌面 —— 大参数 MoE（deepseek-v4/glm/minimax/qwen）本地跑，3 个半月 1.5 万星，Apache-2.0；⚠️ 470 open issues，硬件适配长尾是持久战。
  - 语言: Python | 星标: 15,402 (今日+242)
- **[Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)** - The most powerful and modular diffusion model GUI, api and backend with a graph/nodes interface. The fastest local inference engine in the world....
  - 语言: Python | 星标: 138,616 (今日+154)
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** - 在数据到达 LLM 之前压缩工具输出、日志、文件和 RAG 块 —— 编程 Agent 省 20% tokens，JSON 省 60-95%。
  - 语言: Python | 星标: 76,245 (今日+310)
- **[lightseekorg/tokenspeed](https://github.com/lightseekorg/tokenspeed)** - TokenSpeed is a speed-of-light LLM inference engine....
  - 语言: Python | 星标: 2,513 (今日+30)
- **[vllm-project/vllm](https://github.com/vllm-project/vllm)** - 高吞吐、低显存的 LLM 推理与服务引擎 —— 开源 LLM serving 事实标准，支持 PagedAttention / continuous batching / AMD·CUDA·TPU。
  - 语言: Python | 星标: 94,436 (今日+128)
- **[deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer)** - DeepSeek 官方高性能大规模推理框架 —— DeepSeek 模型专属优化，承接 DeepSeek-V3/R1 等 MoE 模型的工业级 serving。
  - 语言: Python | 星标: 12,556 (今日+2,400+)
- **[ashhart/TensorFold](https://github.com/ashhart/TensorFold)** - 用 Zig 写的跨后端 LLM 推理引擎 —— 一套内核同时吃 Metal / CUDA / Vulkan，直指 llama.cpp 的后端格局；5 个月 1.9k 星、fork 率 20.2% 全批最高（真编译真跑的人多），Apache-2.0；⚠️ 522 open issues vs 1.9k 星，当实验台别当生产替代。
  - 语言: Zig | 星标: 1,938 (今日+54)
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** - 本地 LLM 推理的绝对基线 —— GGUF 量化 + ggml 后端已成事实标准，硬件覆盖 x86/ARM/Metal/Vulkan/CUDA 全谱，所有推理新秀的公共分母；三年半日更，13 万星仍在榜，MIT。
  - 语言: C++ | 星标: 134,556 (今日+176)

- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** - 把模型权重摊到 GPU/RAM/SSD 三级存储的开源推理引擎 —— 显存不够自动把冷层换到内存与磁盘，Apple Silicon / NVIDIA / AMD / Intel / 纯 CPU 全覆盖，普通 Mac 与 PC 也能跑中大模型；Rust 实现、6 个月 11.7k 星、当日仍在推送，Apache-2.0。⚠️ SSD 换页放大首 token 延迟，适合交互式低频推理而非高并发服务。
  - 语言: Rust | 星标: 11,767 (今日+1,026)

- **[antirez/ds4](https://github.com/antirez/ds4)** - Redis 之父 antirez 手写的 DeepSeek 4 专用本地推理引擎 —— C 语言、Metal/CUDA/ROCm 三后端，只吃 DS4 Flash/PRO 不做通用框架，与 llama.cpp 的「通用 GGUF 基线」分工；7 个月 2.5 万星、9.8% 低 fork 率（装来跑不改码）、MIT；⚠️ 955 issues 不算干净，上生产锁版本。
  - 语言: C | 星标: 24,860 (今日+77)


## Programming Languages (6)

- **[golang/go](https://github.com/golang/go)** - Go 语言本体 —— 138,394 星、今日 +45 本批增速第一；云原生基础设施与 agent 侧 CLI/harness 的默认实现语言（单二进制无运行时依赖，正好匹配 skill 分发）；⚠️ 10,276 open issues 是提案排队常态，真该盯 release note 与 proposal（泛型/迭代器/错误处理）；BSD-3-Clause。
  - 语言: Go | 星标: 138,394 (今日+45)



- **[bitcoin/bitcoin](https://github.com/bitcoin/bitcoin)** - Bitcoin Core 参考实现（2010 年建仓）—— 协议地基，fork 率 43.4% 是「人人 fork 去跑节点」而非改代码；今日 +49 为怀旧/科普带量，无技术变更；读它的超大 C++ 项目 review/共识/发布范式比读代码更值。
  - 语言: C++ | 星标: 91,028 (今日+49)

- **[nodejs/node](https://github.com/nodejs/node)** - Node.js JavaScript runtime —— JS 生态地基，V8 + libuv + 内置 Web 标准 + 运行时权限模型；NOASSERTION（MIT 式 + 第三方段落），v26 将于 2026-10-28 转 LTS。
  - 语言: JavaScript | 星标: 122,865 (今日+66)
- **[chenglou/handwired](https://github.com/chenglou/handwired)** - 把普通 JavaScript 代码变成神经网络 —— TypeScript 实现，让 JS 语义直接被 NN 表达。
  - 语言: TypeScript | 星标: 1,853 (今日+1,300+)
- **[php/php-src](https://github.com/php/php-src)** - The PHP Interpreter —— PHP 官方解释器源码仓库：Zend Engine VM + 扩展系统，C 实现，BSD-3-Clause。
  - 语言: C | 星标: 41,154 (今日+287)
- **[rust-lang/rust](https://github.com/rust-lang/rust)** - Empowering everyone to build reliable and efficient software....
  - 语言: Rust | 星标: 120,031 (今日+207)

## Security Ai (13)

- **[NVIDIA/garak](https://github.com/NVIDIA/garak)** - NVIDIA 出品的 LLM 漏洞扫描器 —— 把 prompt 注入/越狱/数据泄露/毒性/幻觉做成可自动跑的探针集 + 打分器，2023 年建仓的「老基建」今天 +678 回榜，正走向像 trivy 一样默认装进 CI；15.3% fork 率说明社区真在加 probe、但 726 issues 合并偏慢，Apache-2.0；与 SkillSpector/Decepticon/OpenHack 拼出「探针库 + harness + 带证据 PoC」完整三段；⚠️ 仅限合法授权测试，打分≠审计结论。
  - 语言: Python | 星标: 11,891 (今日+678)

- **[openhackai/OpenHack](https://github.com/openhackai/OpenHack)** - 开源 Pentest Harness（本地 AI 安全扫描 + 授权 Web 渗透）—— 源码扫描给每个候选 finding 配对手 agent 质疑判证据、确认必附可运行 PoC；Web 目标在 Docker 沙箱从外向内真打并独立代理复现；数据全落本地、无需账号，5 月建仓 2,954 星（今日 +511 本批第一）、540 fork、56 issues、AGPL-3.0；⚠️ 仅限合法授权测试。
  - 语言: TypeScript | 星标: 2,954 (今日+511)

- **[KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)** - AI 渗透测试员，专盯 Web 应用与 API —— 分析源码、定位攻击面、真跑 exploit「证明可利用」，定位是 CI/CD 里的 DevSecOps 闸门而非一次性扫描器；5.3 万星仅 28 open issues 工程收口罕见地干净；⚠️ AGPL-3.0、仅限合法授权测试。
  - 语言: TypeScript | 星标: 53,399 (今日+83)

- **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** - AI 自主渗透测试系统的社区延续版（Autumn-27/ARTEX 接棒）—— self-hosted、模型无关、发现带证据链（evidence-backed findings，专治安全领域 LLM 幻觉报告）；两个月 3.9 万星、fork 率 36.6%，与本目录已收录原版 mhtsec/ARTEX 互为印证，「AI 自主渗透」需求侧真实旺盛；⚠️ 仅限合法授权测试，AGPL-3.0。
  - 语言: Go | 星标: 39,268 (今日+1,090)

- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** - 红队自主渗透测试 agent —— 「侦察→验证→利用」压成流水线，Apache-2.0；fork 率 20.2% 当日新收录最高档，**仅 5 个 open issues**、当天仍在推送，工程收口远超同赛道爆发型选手；⚠️ 仅限合法授权测试。
  - 语言: Python | 星标: 7,186 (今日+28)

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** - Claude Code 的 bug hunting / 外部红队 skill 包 —— 82 skills + 15 slash commands + **681 份已披露报告**的模式提炼，覆盖 24 类核心漏洞，另附企业身份与基础设施攻击矩阵；fork 率 15.0%、仅 6 issues，与 Claude-Red 正面竞争；⚠️ 仅限合法授权测试。
  - 语言: Python | 星标: 6,441 (今日+98)
- **[p-e-w/heretic](https://github.com/p-e-w/heretic)** - 免训练的 LLM 行为修改工具 —— 移除审查/抑制 slop/减少谄媚，一键 abliteration，AGPL-3.0；⚠️ 仅限自有/开源权重模型研究场景。
  - 语言: Python | 星标: 38,102 (今日+420)
- **[beenuar/AiSOC](https://github.com/beenuar/AiSOC)** - 开源 AI 安全运营中心（SOC）—— 告警融合 + LLM-agent 分诊 + MITRE ATT&CK 调查 + 可回放决策台账，自托管零 API key、LangGraph 驱动、自带 MCP server，MIT。
  - 语言: Python | 星标: 6,218 (今日+446)
- **[vxcontrol/pentagi](https://github.com/vxcontrol/pentagi)** - Fully autonomous AI Agents system capable of performing complex penetration testing tasks...
  - 语言: Go | 星标: 29,464 (今日+1,025)
- **[NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector)** - AI agent skill 安全扫描器 —— 安装前扫出提示注入/数据外泄/提权/供应链/记忆投毒等 71 个模式、17 个类别；官方样本 31,132 个 skill 中 26.1% 含漏洞、5.2% 疑似恶意；已进入 NVIDIA Verified Skills 扫描-签名管线，Apache-2.0。
  - 语言: Python | 星标: 22,187 (今日+214)
- **[togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks)** - 系统提示词/角色锁/工作区策略的策展式收藏 —— 31 份完整可粘贴提示词覆盖 25+ 模型（Big Pickle VANTA、Space Bunny、MiMo、GLM-5.3、Claude Opus/Sonnet、Gemini、Grok…），覆盖 system prompt / AGENTS.md / Ollama Modelfile；自述为 prompt injection 研究样本，⚠️ 协议未标注。
  - 语言: Markdown | 星标: 5,538 (今日+902 · fork 率 14.8%)

- **[openai/codex-security](https://github.com/openai/codex-security)** - OpenAI 官方安全 CLI + TypeScript SDK —— 不止扫漏洞，还强调 validate（证明可利用）+ fix（直接给补丁）压误报，一行接进 CI 或用 SDK 批量扫，Apache-2.0；4 个月 1.17 万星、稳态霸榜。
  - 语言: TypeScript | 星标: 11,729 (今日+52)

- **[0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)** - 给 AI agent 的安全工具总线（MCP server）—— 把 150+ 传统安全工具包成机器可读契约，Claude/GPT/Copilot 自主跑渗透、漏洞发现、bug bounty；15,749 星、fork 率 20.7%、138 issues 工程收口不差，今日 +299 老树回榜；⚠️ 最后推送 2026-08-03 热度高于活跃度，**仅限合法授权测试**。
  - 语言: Python | 星标: 15,749 (今日+299)

## Security Tools (8)
- **[google/osv-scanner](https://github.com/google/osv-scanner)** - Go 写的依赖漏洞扫描器 —— 数据源 osv.dev（OSV schema 已成行业标准），一条命令扫 lockfile/SBOM/容器/源码；12,632 星、今日 +144、fork 率 7.7%、123 issues、Apache-2.0、4 年老仓当日仍在推送；与 trivy 互补（trivy 走广度，它走数据权威），单二进制 + SARIF + 退出码驱动适合当 CI 门禁；⚠️ 基于已知 advisory，0-day 扫不出来。
  - 语言: Go | 星标: 12,632 (今日+144)

- **[soxoj/maigret](https://github.com/soxoj/maigret)** - OSINT 老牌工具 —— 给一个用户名去 3 万个网站排查账号并出档案报告（HTML/PDF），Python CLI + 网页版，MIT；6 年老仓 42,939 星、今日 +152、fork 率 8.3%、97 issues、昨天仍在推送；与 sherlock 互为姊妹（sherlock 数百站、maigret 3 万站+完整报告），个人隐私自查/取证/CTI/合规背调常青件；⚠️ 仅限合法授权场景，不得用于骚扰或未授权画像。
  - 语言: Python | 星标: 42,939 (今日+152)

- **[yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser)** - 给 AI agent 用的开源反检测指纹浏览器 —— patched Chromium + 隔离 profile + 代理 + 本地运行时 + MCP server（面向 Claude / GPT-Codex / Antigravity）；10-25 建仓 1,159 星、今日 +227、**fork 率 19.5% 本批最高**、仅 21 issues、MIT、中文站 moltskin.org；补齐「agent 上网」第三格（标准自动化 / lightpanda 自研引擎 / 真人指纹身份）；⚠️ **红线条目**：anti-detect 贴着绕过风控与平台条款，仅自有账号与授权场景，观察位不当依赖。


- **[aquasecurity/trivy](https://github.com/aquasecurity/trivy)** - 容器/K8s/云/IaC 全场景一体化安全扫描器 —— 漏洞/错误配置/密钥/SBOM 一条命令全扫，7 年 40K 星常青、fork 率 2.6% 是「必装基建」典型画像；Harbor 的镜像扫描后端就是它，CI/CD 安全合规成本最低入口，Apache-2.0。
  - 语言: Go | 星标: 40,485 (今日+48)

- **[antoniaci/blackbird](https://github.com/antoniaci/blackbird)** - OSINT 账号嗅探器 —— 按用户名/邮箱跨社交网络批量排查注册账号，与 sherlock 互为姊妹（多了邮箱维度），个人隐私自查实用工具；⚠️ 协议未标注、最后推送 2026-11-03 热度高于活跃度，仅限合法授权场景。
  - 语言: Python | 星标: 10,860 (今日+67)

- **[martin-olivier/airgorah](https://github.com/martin-olivier/airgorah)** - Rust 写的 WiFi 安全审计软件 —— GUI 化无线安全测试，面向 Kali/Linux，今日 +270 继 sherlock/ghidra 后安全工具再回榜；16 issues 极健康，crates.io 直装；⚠️ 仅限授权测试场景。
  - 语言: Rust | 星标: 5,864 (今日+270)
- **[sherlock-project/sherlock](https://github.com/sherlock-project/sherlock)** - OSINT 经典工具 —— 按用户名跨数百个社交网络排查账号，Python CLI，MIT；7 年 10 万星老树再爆、今日 +1,766 全场增速第一，仅限合法授权场景。
  - 语言: Python | 星标: 100,470 (今日+1,766)
- **[NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)** - Ghidra is a software reverse engineering (SRE) framework...
  - 语言: Java | 星标: 87,505 (今日+1,008)

## System Tools (32)
- **[t8y2/motty](https://github.com/t8y2/motty)** - 把 SSH/SFTP/端口转发/VNC+RDP/AI 助手/MCP 塞进一个原生窗口的 Go 桌面应用 —— 不走 WebView（自家 Viva GUI 框架），也能 Docker 里跑、浏览器访问；2 个多月 6,906 星、今日 +124、fork 率 9.1%、**706 issues（10% 高噪比）**、Apache-2.0、homelab/NAS 遥控中枢定位；与 hex/Handy/rusty-teams/flectar/mail 同属「替代 Electron」线；⚠️ 早期项目 issue 噪声大、GUI 框架生态风险自担。
  - 语言: Go | 星标: 6,906 (今日+124)


- **[physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)** - UEFI pre-driver 的 NVIDIA 显卡解锁器（Rust）—— SEC2 scrubber → FWSEC/WPR2 → signed Booter → arbitrary-PLM-attack falcgen payload，改 SS/ReBAR/GPC/TPC，覆盖 Windows/Linux/Hackintosh 等所有 EFI 可启动系统，作者称 RTX 20/30/40 与 GTX 16 多数型号验证通过；两个月 5,881 星、今日 **+1,170 全场第一**、fork 率 7.8%、100 issues、GPL-2.0。与 techo5/microduck/localthings 同属「不换硬件、剥掉厂商限制」线，但下沉到显卡固件与安全配置。⚠️ 改 UEFI/PLM 属改硬件固件：变砖、保修失效、Secure Boot 签名链风险自担。
  - 语言: Rust | 星标: 5,881 (今日+1,170)

- **[electron/electron](https://github.com/electron/electron)** - 跨平台桌面运行时（Chromium + Node.js）—— VS Code / Slack / Figma 桌面版的地基，也是大量 agent 桌面客户端（Orkas、cindy、openbot）的底层；124,507 星、14.5% fork、840 issues、MIT；⚠️ Tauri / GPUI 等 Rust 系方案在体积与 GPU 渲染上挤压，升级主版本会连带破坏原生模块。
  - 语言: C++ | 星标: 124,507 (今日+17)



- **[danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)** - Rust + gpui 原生 Microsoft Teams 客户端 —— 不走 Electron/WebView，替掉官方臃肿客户端；建仓两个月 1.9k 星、今日 +621，MIT 可商用；196 open issues 热度高但成熟度尚早，与 flectar/mail 同属「原生客户端替代 Electron」路线。⚠️ 第三方客户端，留意微软接口变动。
  - 语言: Rust | 星标: 1,870 (今日+621)

- **[Genymobile/scrcpy](https://github.com/Genymobile/scrcpy)** - Android 设备投屏与控制王者 —— USB/ADB 低延迟显示+控制+录制，无需 root；Genymotion 团队出品、8 年 15.8 万星常青树（今日 +174 仍在上榜），纯 C 单二进制 Apache-2.0，适合嵌进自动化管线的设备控制层。
  - 语言: C | 星标: 157,791 (今日+174)
- **[thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)** - 开源微信客户端替代品（Rust 直连协议）—— 不跑官方微信、不做 GUI 点击/hook，同一后端同时开桌面端 + `wx` CLI + HTTP/WS API + **OpenClaw 插件**（21 个结构化工具，DM/群白名单默认关）；兼容官方 WeChat for Linux profile 可原地读写，纯 Rust `wechat-protocol` 可编 wasm32；11 个月 3,534 星、今日 +841（本批唯一新收录）、fork 率 44.7%（二次开发密度高）、仅 67 issues、MIT。⚠️ 第三方客户端，微信可能限号，只用小号/自有账号；`wx serve` + 历史消息 = 极高敏感面，务必白名单 + 最小权限 + 不暴露公网。
  - 语言: Rust | 星标: 3,534 (今日+841)
- **[qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent)** - 老牌开源 BitTorrent 客户端 —— 14 年 4.3 万星、无广告无捆绑的 uTorrent 替代品事实标准，C++/Qt 跨平台 + WebUI；今日回榜多为教程/怀旧内容带量。⚠️ NOASSERTION（GPL 系自定义），BT 使用遵守地区合规。
  - 语言: C++ | 星标: 42,599 (今日+45)

- **[twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)** - 跨平台成人内容聚合客户端 —— 图集/视频/音声/小说/游戏资源聚合搜索、排行榜、订阅追更、离线下载与隐私保护；今日 +1,618 全场增速第一、两个月近万星仅 32 open issues；⚠️ 纯现象观察收录不作使用推荐，内容合规风险自担，AGPL-3.0。
  - 语言: TypeScript | 星标: 9,870 (今日+1,618)

- **[zeux/meshoptimizer](https://github.com/zeux/meshoptimizer)** - 让网格更小渲染更快的 C++ 优化库 —— 顶点缓存重排/索引压缩/LOD 简化/网格编码四件套，无依赖易集成；10 年老牌杀器，全库仅 6 open issues（今日清单工程健康度第一），three.js/游戏引擎/3D 电商通吃，MIT。
  - 语言: C++ | 星标: 9,311 (今日+27)

- **[ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)** - Android/Linux 上的轻量 LXC 式容器运行时 —— 在 root 后的手机上用 namespace + 内核能力**原生跑完整 Linux 发行版**，与 Termux 用户态方案路线不同；10 个月 3 千星、仅 5 issues，topics 带 kernelsu/rooting；⚠️ GPL-3.0 强传染，刷机风险与保修自担。
  - 语言: Kotlin | 星标: 3,075 (今日+135)

- **[getarcaneapp/arcane](https://github.com/getarcaneapp/arcane)** - Go 写的自托管 Docker 管理面板 —— 容器/镜像/Compose stack/卷网络可视化管理、多主机 agent 接管，单二进制部署，替代 Docker Desktop 那套付费授权；8.7K 星仅 11 个 open issues、fork 率 4.6%，今日清单里工程最干净的一个。⚠️ 管理面板 = 服务器 root 钥匙，公网暴露必须 TLS + 强认证。
  - 语言: Go | 星标: 8,728 (今日+46)

- **[tailscale/tailcat](https://github.com/tailscale/tailcat)** - Tailscale 官方、剥掉控制面的 netcat —— 传输层换成 WireGuard 数据面报文，无账号无协调服务器直连换流；今日 +256 全场增速第一，9.4 千星仅 42 issues 健康度最佳，BSD-3-Clause；⚠️ 最后推送 2026-11-05。
  - 语言: Go | 星标: 9,457 (今日+256)
- **[Likely7/Veyra-NRVideo](https://github.com/Likely7/Veyra-NRVideo)** - Windows 视频/采集卡增强工具 —— 实时预览 + AI 超分 + DLSS 5 增强 + 帧生成，「让 PS5 GTA6 跑上 120FPS」；两个月新仓今日 +256，玩家痛点精准；⚠️ GPL-3.0、成熟度待观察。
  - 语言: C++ | 星标: 1,616 (今日+256)
- **[louislam/uptime-kuma](https://github.com/louislam/uptime-kuma)** - 花哨好用的自托管监控工具 —— Uptime 拨测/状态页一站式，5 年 9.3 万星自托管监控事实标准，与 Prometheus 分工平行（轻量拨测 vs 云原生指标），MIT。
  - 语言: JavaScript | 星标: 93,860 (今日+71)
- **[mbillow/localthings](https://github.com/mbillow/localthings)** - 三星家电 Home Assistant 本地集成 —— 局域网直控（CoAP/DTLS）无云账户断网可用，HA HACS 自定义组件，MIT；4 个月破千星，⚠️ 三星固件升级可能不兼容。
  - 语言: Python | 星标: 1,059 (今日+186)
- **[lz4/lz4](https://github.com/lz4/lz4)** - 极快的无损压缩算法 —— 2014 年至今的数据基础设施压舱石，老经典重回 Trending；issues 仅 6 个、当日仍在推送。
  - 语言: C | 星标: 12,383 (今日+23)
- **[JiaFeiMiao-K-Cat/DiscImageStudio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio)** - 光盘盘面可见图像生成与刻录工具 —— 把图片转成符合 CD/DVD/蓝光物理层约束的数据，刻完盘面呈现肉眼可见图案；三平台 .NET 10，GPL-3.0，今日 +1,778 全场第二。
  - 语言: C# | 星标: 6,607 (今日+1,778)

- **[hyprwm/Hyprland](https://github.com/hyprwm/Hyprland)** - 高颜值动态平铺 Wayland 合成器 —— Linux 桌面美学标杆，fork 率仅 5.4%（拿来就用），BSD-3-Clause。
  - 语言: C++ | 星标: 39,369 (今日+38)
- **[vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils)** - 免费开源 macOS 菜单栏工具箱 —— alt-tab 窗口切换/应用卸载/keep-awake 成套，对标 Raycast/Alfred 生态单个付费小工具，GPL-3.0。
  - 语言: Swift | 星标: 32,046 (今日+501)
- **[Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)** - 通过 Wi-Fi 远程精简 Android/Google TV，让电视变成 Apple TV 风格极简主页 —— 无需 root，跨网段 ADB 操作。
  - 语言: Java | 星标: 11,978 (今日+3,000+)
- **[ntdevlabs/tiny11builder](https://github.com/ntdevlabs/tiny11builder)** - WinUI app for building smaller, customized Windows 11 images....
  - 语言: C# | 星标: 20,222 (今日+139)
- **[simbasjungles/free-my-tv](https://github.com/simbasjungles/free-my-tv)** - Google TV 极速无广告启动器 —— 用 Claude Code 协助开发的开源 TV Launcher，一键回退默认。
  - 语言: Java | 星标: 1,828 (今日+1,200+)
- **[prometheus/prometheus](https://github.com/prometheus/prometheus)** - 云原生监控事实标准 —— 指标采集/告警/时序数据库三位一体，CNCF 毕业项目，Apache-2.0。
  - 语言: Go | 星标: 67,180 (今日+148)
- **[etcd-io/etcd](https://github.com/etcd-io/etcd)** - 分布式 KV 存储 —— Raft 一致性内核，Kubernetes 的元数据基石，CNCF 核心组件，Apache-2.0。
  - 语言: Go | 星标: 52,614 (今日+128)
- **[nushell/nushell](https://github.com/nushell/nushell)** - 把 ls/ps 输出当结构化数据处理的现代 shell —— 管道里流淌的是表格而非文本，Rust + MIT。
  - 语言: Rust | 星标: 40,982 (今日+131)
- **[mpv-player/mpv](https://github.com/mpv-player/mpv)** - 命令行多媒体播放器王者 —— ffmpeg 加持、Lua/JSON IPC 可定制，极简主义影音首选；⚠️ 协议自定义 GPL 系。
  - 语言: C | 星标: 37,875 (今日+37)
- **[pookjw/HermesEnabler](https://github.com/pookjw/HermesEnabler)** - 让任意 Apple Watch 用上爱马仕联名表盘 —— 典型「解锁生态」单点工具，两年老仓今天 +218 上榜，MIT；⚠️ watchOS 大版本升级易打断兼容性，仅限个人使用、勿商业分发。
  - 语言: Objective-C | 星标: 1,538 (今日+218)

**[XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3)** - 「下载器的集大成者」—— Python asyncio 跨平台下载管理器，HTTP/多线程/BT/磁力通吃 + Fluent Design 界面，单仓库替代一堆零散小工具；三年老仓 12.7 千星仅 88 open issues，维护干净度罕见；⚠️ GPL-3.0 强传染、BT 功能自行确认地区合规。
  - 语言: Python | 星标: 12,708 (今日+341)

**[flectar/mail](https://github.com/flectar/mail)** - 从零为速度重写的跨平台邮件客户端 —— 原生性能、瞬间启动、闲置内存约 20MB，另含 CalDAV 日历与通讯录，目标是本地个人信息管理一体化；Rust、3 个月 3k 星、当日仍在推送、52 issues 早期卫生良好。⚠️ AGPL-3.0 分发/托管前过法务，IMAP/Exchange/CalDAV 协议完整性待实测。
  - 语言: Rust | 星标: 3,002 (今日+270)

- **[seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack)** - 用苹果 Find My 网络自建 AirTag 的五年老经典 —— 借全球数亿台苹果设备做蓝牙嗅探中继，自写 nRF/micro:bit 固件 + macOS 端密钥轮换，不买 AirTag 不建网关；14,957 星、fork 率仅 5.0%，今日 +128 属 DIY 内容带量；⚠️ AGPL-3.0，依赖苹果未公开网络行为，仅限自有设备定位。
  - 语言: Swift | 星标: 14,957 (今日+128)


- **[ZigZagBoi1/V14.00-v14.23-Research](https://github.com/ZigZagBoi1/V14.00-v14.23-Research)** - PS5 14.00–14.23 固件越狱研究（Assembly）—— WebKit 用户态执行 + 内核 R/W + 证据分级（PROVEN/ANALYSIS/REPORTED/CLOSED），支持 Fat PS5，作者称 14.00 kernel R/W 已打通；两个月 935 星、仅 5 issues；⚠️ 协议 NOASSERTION、随固件更新失效，仅限自有设备研究。
  - 语言: Assembly | 星标: 935 (今日+42)
- **[armanlife/arman-vpn-client](https://github.com/armanlife/arman-vpn-client)** - 非官方 Firefox VPN 客户端 —— Android/Windows/macOS/Linux 四端，自己的 Mozilla 账号登录，数据面走 MASQUE（HTTP/3）；2 个月 2,482 星、今日 +340 本批第二增速、仅 27 issues、GPL-3.0；想学 MASQUE 客户端实现这是少见的开源参照；⚠️ Unofficial，Mozilla 改接口随时断，当参考实现读别当生产依赖。
  - 语言: Go | 星标: 2,482 (今日+340)

## Dev 合规 (1)

- **[elastic/elasticsearch](https://github.com/elastic/elasticsearch)** - 分布式搜索/日志分析引擎 —— 全文检索 + 聚合 + kNN 向量检索一体，企业搜索十几年默认答案；⚠️ 协议 NOASSERTION（Elastic License 2.0 / SSPL，非 OSI 开源），托管对外服务需商业授权，纯开源需求看 OpenSearch 分叉。
  - 语言: Java | 星标: 79,093 (今日+18)

## 每日精选归档

- [2026-10-15.md](./daily/2026-10-15.md) - 今日精选
- [2026-10-16.md](./daily/2026-10-16.md) - 今日精选
- [2026-10-17.md](./daily/2026-10-17.md) - 今日精选
- [2026-10-18.md](./daily/2026-10-18.md) - 今日精选
- [2026-10-19.md](./daily/2026-10-19.md) - 今日精选
- [2026-10-20.md](./daily/2026-10-20.md) - 今日精选
- [2026-10-21.md](./daily/2026-10-21.md) - 今日精选
- [2026-10-22.md](./daily/2026-10-22.md) - 今日精选
- [2026-10-23.md](./daily/2026-10-23.md) - 今日精选
- [2026-10-24.md](./daily/2026-10-24.md) - 今日精选
- [2026-10-26.md](./daily/2026-10-26.md) - 今日精选
- [2026-10-27.md](./daily/2026-10-27.md) - 今日精选
- [2026-10-28.md](./daily/2026-10-28.md) - 今日精选
- [2026-10-29.md](./daily/2026-10-29.md) - 今日精选
- [2026-11-01.md](./daily/2026-11-01.md) - 今日精选
- [2026-11-02.md](./daily/2026-11-02.md) - 今日精选
- [2026-11-03.md](./daily/2026-11-03.md) - 今日精选
- [2026-11-04.md](./daily/2026-11-04.md) - 今日精选
- [2026-11-05.md](./daily/2026-11-05.md) - 今日精选
- [2026-11-06.md](./daily/2026-11-06.md) - 今日精选
- [2026-11-07.md](./daily/2026-11-07.md) - 今日精选
- [2026-11-08.md](./daily/2026-11-08.md) - 今日精选
- [2026-11-09.md](./daily/2026-11-09.md) - 今日精选
- [2026-11-10.md](./daily/2026-11-10.md) - 今日精选
- [2026-11-11.md](./daily/2026-11-11.md) - 今日精选
- [2026-11-12.md](./daily/2026-11-12.md) - 今日精选
- [2026-11-13.md](./daily/2026-11-13.md) - 今日精选
- [2026-11-14.md](./daily/2026-11-14.md) - 今日精选
- [2026-11-15.md](./daily/2026-11-15.md) - 今日精选
- [2026-11-16.md](./daily/2026-11-16.md) - 今日精选
- [2026-11-17.md](./daily/2026-11-17.md) - 今日精选
- [2026-11-18.md](./daily/2026-11-18.md) - 今日精选
- [2026-11-19.md](./daily/2026-11-19.md) - 今日精选
- [2026-11-20.md](./daily/2026-11-20.md) - 今日精选
- [2026-12-05.md](./daily/2026-12-05.md) - 今日精选
- [2026-12-06.md](./daily/2026-12-06.md) - 今日精选
- [2026-12-07.md](./daily/2026-12-07.md) - 今日精选
- [2026-12-08.md](./daily/2026-12-08.md) - 今日精选
- [2026-12-09.md](./daily/2026-12-09.md) - 今日精选
- [2026-12-10.md](./daily/2026-12-10.md) - 今日精选
- [2026-12-11.md](./daily/2026-12-11.md) - 今日精选
- [2026-12-13.md](./daily/2026-12-13.md) - 今日精选
- [2026-12-14.md](./daily/2026-12-14.md) - 今日精选
- [2026-12-15.md](./daily/2026-12-15.md) - 今日精选
- [2026-12-16.md](./daily/2026-12-16.md) - 今日精选
- [2026-12-17.md](./daily/2026-12-17.md) - 今日精选
- [2026-12-18.md](./daily/2026-12-18.md) - 今日精选
- [2026-12-19.md](./daily/2026-12-19.md) - 今日精选
- [2026-12-20.md](./daily/2026-12-20.md) - 今日精选
- [2026-12-21.md](./daily/2026-12-21.md) - 今日精选
- [2026-12-22.md](./daily/2026-12-22.md) - 今日精选
- [2026-12-23.md](./daily/2026-12-23.md) - 今日精选
- [2026-12-24.md](./daily/2026-12-24.md) - 今日精选
- [2026-12-25.md](./daily/2026-12-25.md) - 今日精选
- [2026-12-26.md](./daily/2026-12-26.md) - 今日精选
- [2026-12-27.md](./daily/2026-12-27.md) - 今日精选
- [2026-12-28.md](./daily/2026-12-28.md) - 今日精选
- [2026-12-29.md](./daily/2026-12-29.md) - 今日精选
- [2026-12-30.md](./daily/2026-12-30.md) - 今日精选
- [2026-12-31.md](./daily/2026-12-31.md) - 今日精选
- [2027-01-01.md](./daily/2027-01-01.md) - 今日精选
- [2027-01-02.md](./daily/2027-01-02.md) - 今日精选
