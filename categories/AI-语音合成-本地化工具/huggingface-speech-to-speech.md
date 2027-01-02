# huggingface/speech-to-speech

| 项 | 值（2027-01-02 GitHub API 实测） |
|---|---|
| 仓库 | https://github.com/huggingface/speech-to-speech |
| ⭐ | 14,753（forks 1,812，fork 率 12.3%） |
| 语言 / 协议 | Python / Apache-2.0 |
| Open Issues | 134 |
| 最近推送 | 2026-12-26（创建 2024-08-07） |
| Topics | ai, assistant, language-model, machine-learning, python, speech, speech-synthesis, speech-to-text |
| 收录 | GitHub Trending 每日精选 2027-01-02（今日 +195） |

## 一句话
Hugging Face 官方开源语音 agent 管线——STT → LLM → TTS 三段用开源模型串起来，含 VAD 断句、首包延迟、打断回调这些工程活。

## 为什么值得关注
- 库里 whisper（ASR）、VoxCPM / VoiceStudio（TTS）、hex / Handy（听写）、MiniCPM-o（端侧全模态）都是单点，**它是把单点串成管线的缺环**。
- fork 率 12.3% 本批最高——真在改着搭自家语音 agent，不是只收藏。
- Apache-2.0 可商用、HF 官方维护。
- ⚠️ 最后推送 2026-12-26，节奏偏慢；端到端首字延迟对 GPU 敏感，落地前先实测。
