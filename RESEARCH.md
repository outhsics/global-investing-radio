# Global Investing Radio — 开源项目调研报告

> 目标：将英文投资文章、播客、YouTube 视频、PDF 转换成中文投资笔记和中文 MP3

---

## 一、候选项目总表（20 个项目，按适合度排序）

### Top 3 推荐（详细分析见下文）

| # | 项目 | Stars | 主项目改造分 | Worker接入分 |
|---|------|-------|-------------|-------------|
| 1 | **pyvideotrans** | 17,900 | 9/10 | 8/10 |
| 2 | **podcastfy** | 6,400 | 8/10 | 7/10 |
| 3 | **lingopod** | 54 | 8/10 | 6/10 |

### 完整对比表

| 项目 | Stars | 更新 | License | 栈 | Whisper | TTS | LLM总结 | 中文 | 本地 | Docker | 改造分 | Worker分 |
|------|-------|------|---------|-----|---------|-----|---------|------|------|--------|--------|----------|
| **pyvideotrans** | 17.9k | 活跃 | GPL-3.0 | Python/PySide6 | ✅faster-whisper | ✅Edge-TTS+多TTS | ✅DeepSeek/Ollama等 | ✅原生 | ✅ | ❌ | 9 | 8 |
| **podcastfy** | 6.4k | 活跃 | Apache-2.0 | Python | ❌ | ✅Edge-TTS+OpenAI+ElevenLabs | ✅100+模型 | ✅ | ✅ | ✅ | 8 | 7 |
| **lingopod** | 54 | 停更 | MIT | Python/FastAPI/Flutter | ❌ | ✅Edge-TTS+OpenAI | ✅OpenAI兼容 | ✅原生 | ✅ | ✅ | 8 | 6 |
| **ai-podcast-studio** | 0 | 极活跃 | CC BY-NC⚠️ | Kotlin Spring Boot/Next.js | ❌ | ✅OpenAI+ElevenLabs | ✅多阶段pipeline | ⚠️ | ⚠️ | ❌ | 7 | 4 |
| **summarize** | 189 | 活跃 | MIT | Python/Streamlit | ✅Whisper | ❌ | ✅LiteLLM/OpenRouter | ⚠️ | ✅ | ✅ | 7 | 7 |
| **podcast-transcriber** | 229 | 活跃 | Apache-2.0 | Node.js/Python | ✅faster-whisper | ❌ | ✅GPT-4o | ✅原生 | ✅ | ❌ | 7 | 7 |
| **podcast-creator** | 116 | 活跃 | MIT | Python/LangGraph | ❌ | ✅ElevenLabs+OpenAI+Google | ✅多provider | ✅ | ✅ | ❌ | 7 | 6 |
| **Whisper-WebUI** | 2.8k | 活跃 | Apache-2.0 | Python/Gradio | ✅faster-whisper | ❌ | ❌ | ✅ | ✅ | ✅ | 5 | 9 |
| **PDF2Audio** | 1.4k | 停更 | Apache-2.0 | Python/Gradio | ❌ | ✅OpenAI TTS | ✅GPT | ⚠️ | ✅ | ❌ | 6 | 5 |
| **pyvideotrans**中提取的引擎 | — | — | — | — | — | — | — | — | — | — | — | — |
| **whishper** | 3.0k | 停更 | AGPL-3.0 | Svelte/Go/Python | ✅faster-whisper | ❌ | ❌ | ⚠️ | ✅ | ✅ | 4 | 6 |
| **youtube-auto-dub** | 286 | 停更 | MIT | Python | ✅Whisper | ✅Edge-TTS | ❌ | ✅ | ✅ | ❌ | 5 | 5 |
| **AutoDub** | 12 | 停更 | 无 | Python | ✅Whisper | ✅Edge-TTS+XTTS | ✅Ollama | ✅ | ✅ | ❌ | 5 | 5 |
| **NVIDIA pdf-to-podcast** | 843 | 活跃 | Apache-2.0 | Python/FastAPI/Docling | ❌ | ✅ElevenLabs | ✅NVIDIA NIM | ⚠️ | ⚠️ | ✅ | 4 | 3 |
| **video-translator** | 2 | 活跃 | MIT | TypeScript/Electron | ✅Whisper.cpp | ✅Edge-TTS | ❌ | ✅ | ✅ | ❌ | 4 | 4 |
| **rss2podcast** | 0 | 活跃 | MIT | Python | ❌ | ✅Piper | ❌ | ⚠️ | ✅ | ✅ | 4 | 4 |
| **papercast** | 25 | 停更 | MIT | Python | ❌ | ✅ChatTTS | ✅GPT | ⚠️ | ✅ | ❌ | 3 | 3 |
| **ai-post-transformers** | 0 | 活跃 | MIT | Python | ❌ | ✅ElevenLabs+Kokoro | ✅GPT多pass | ⚠️ | ✅ | ❌ | 4 | 3 |
| **gmail-to-podcast** | 6 | 停更 | MIT | Python | ❌ | ✅Gemini TTS | ✅Gemini | ⚠️ | ✅ | ❌ | 2 | 2 |
| **the-ai-podcast** | 18 | 停更 | MIT | Python | ❌ | ✅ElevenLabs | ✅多LLM | ⚠️ | ✅ | ❌ | 2 | 2 |
| **PersonaPod** | 7 | 低活跃 | MIT | Python | ❌ | ✅MaskGCT(语音克隆) | ✅llama.cpp/Qwen | ⚠️ | ✅ | ✅ | 3 | 2 |

---

## 二、Top 3 详细分析

### 🥇 #1 jianchang512/pyvideotrans

**GitHub:** https://github.com/jianchang512/pyvideotrans  
**Stars:** 17,900 | **License:** GPL-3.0 | **语言:** 中文原生  

**技术栈:** Python + PySide6 GUI + FFmpeg

**核心能力：**
- ✅ **转录**: Faster-Whisper（默认推荐）+ WhisperX + Qwen-ASR
- ✅ **翻译**: DeepSeek / ChatGPT / Claude / Gemini / Ollama（本地）+ Google翻译
- ✅ **TTS**: Edge-TTS（免费默认）+ OpenAI TTS + Azure TTS + F5-TTS + CosyVoice + GPT-SoVITS + ChatTTS
- ✅ **输入**: 本地视频 + 本地音频（支持 30+ 格式）
- ✅ **输出**: 翻译配音视频 / 字幕文件 / 音频
- ✅ 1,278 commits，极其活跃（20 小时前更新）
- ✅ CLI + GUI 双模式
- ✅ 语音克隆、多人配音

**主要优点：**
- 转录+翻译+TTS 全流程最完整
- Edge-TTS 免费高质量中文
- 中文原生，不需要汉化
- 社区活跃，文档齐全
- 支持几乎所有 LLM provider
- GPL-3.0 允许个人使用和修改

**主要缺点：**
- ❌ GPL-3.0 许可证（如果分发需要开源）
- ❌ 主要面向视频配音，不是播客生成
- ❌ 无内置文章/PDF 输入
- ❌ 无 RSS/URL 抓取能力
- ❌ 无 Docker
- ❌ 翻译 prompt 不够灵活（主要是翻译用途）

**改造为"中文投资电台"需要：**
1. 剥离 PySide6 GUI，只保留核心引擎（转录+翻译+TTS）
2. 添加 URL/RSS/PDF/YouTube 输入模块
3. 添加 LLM 总结模块（投资笔记生成）
4. 替换翻译 prompt 为"投资内容总结+中文播报"
5. 添加 edge-tts 的中文投资播报 prompt
6. 输出中文 MP3 + 中文投资笔记 Markdown

---

### 🥈 #2 souzatharsis/podcastfy

**GitHub:** https://github.com/souzatharsis/podcastfy  
**Stars:** 6,400 | **License:** Apache-2.0 | **语言:** Python  

**技术栈:** Python + LiteLLM + edge-tts

**核心能力：**
- ✅ **输入**: 网站 URL / PDF / YouTube / 图片 / 主题文本
- ✅ **TTS**: Edge-TTS + OpenAI TTS + Google TTS + ElevenLabs + Microsoft TTS
- ✅ **LLM**: 100+ 模型（通过 LiteLLM），支持 156+ HuggingFace 本地模型
- ✅ **输出**: 多语言对话式播客音频
- ✅ 多语言支持（含中文）
- ✅ Docker + pip install
- ✅ 自定义 prompt（conversation_custom.md）
- ✅ 短格式/长格式播客

**主要优点：**
- Apache-2.0 最宽松
- 多输入源（网站/PDF/YouTube/图片）
- 已有完整的 LLM→TTS pipeline
- 代码结构清晰，pip 包
- 支持对话式播客生成（类似 NotebookLM）
- 轻量，容易扩展

**主要缺点：**
- ❌ **无内置音频转录**（不能处理播客/视频的音频内容）
- ❌ 不生成"投资笔记"，只生成播客脚本
- ❌ 对话式播客格式可能不适合"投资电台"
- ❌ 中文播客质量取决于 LLM prompt

**改造为"中文投资电台"需要：**
1. 添加 Whisper/Faster-Whisper 转录模块（处理播客/视频音频）
2. 自定义 prompt：英文投资内容 → 中文投资总结 + 中文播报稿
3. 替换对话式模板为"投资分析播报"模板
4. 添加 RSS 抓取模块（监控投资播客/博客）
5. 输出中文 MP3 + 中文投资笔记 Markdown

---

### 🥉 #3 linshenkx/lingopod

**GitHub:** https://github.com/linshenkx/lingopod  
**Stars:** 54 | **License:** MIT | **语言:** 中文原生  

**技术栈:** Python + FastAPI + Flutter + React + LangChain

**核心能力：**
- ✅ **输入**: URL 网页 + RSS 订阅 + 微信公众号文章
- ✅ **TTS**: Edge-TTS（默认，免费）+ OpenAI TTS
- ✅ **LLM**: OpenAI 兼容接口（支持 qwen2.5-7b 等免费模型）
- ✅ **输出**: 中英双语播客 + 双语字幕
- ✅ 中文原生
- ✅ Docker 支持
- ✅ FastAPI RESTful API
- ✅ React 管理后台 + Flutter 客户端
- ✅ RSS 自动监控 + 定时抓取
- ✅ 多级英语难度（A2-C1）
- ✅ MIT 许可

**主要优点：**
- MIT 许可，最自由
- 中英双语播客，核心功能完全匹配
- 已有 RSS 监控 + 定时抓取
- 已有 FastAPI 后端 + 管理后台
- 已有 Docker 部署
- 代码结构清晰（前后端分离）
- Edge-TTS 免费中文 TTS
- 已支持微信公众号文章

**主要缺点：**
- ❌ 21 commits，项目较初期
- ❌ 已停更约 1 年
- ❌ 无内置音频转录
- ❌ 无 PDF 输入
- ❌ 无 YouTube 输入
- ❌ 无投资领域特定的 prompt 设计
- ❌ Flutter 客户端可能不需要

**改造为"中文投资电台"需要：**
1. 添加 Whisper/Faster-Whisper 转录（处理播客/视频音频）
2. 添加 PDF 输入（投资报告）
3. 添加 YouTube 输入（yt-dlp）
4. 自定义 prompt：英文投资内容 → 中文投资笔记 + 中文播报
5. 调整双语播客为纯中文投资播报
6. 输出中文 MP3 + 中文投资笔记 Markdown

---

## 三、结论与建议

### A. 最推荐 fork 的主项目

**推荐: lingopod（LingoPod）** 🏆

理由：
1. **MIT 许可** — 最自由，无 GPL 传染风险，无商业限制
2. **中英双语播客是核心** — 与"中文投资电台"目标高度吻合
3. **已有 FastAPI + RSS 监控 + 管理后台** — 架构完善
4. **已有 Edge-TTS + OpenAI TTS** — 免费中文 TTS
5. **Docker 就绪** — 部署方便
6. **代码量适中** — 21 commits，不会太重，容易理解和改造
7. **微信公众号支持** — 额外加分

次选: **podcastfy**（Apache-2.0，功能更丰富但无 RSS 监控和中文原生）

**不推荐 fork pyvideotrans 的原因**: GPL-3.0 许可证有传染性，且它是视频配音工具不是播客生成器，代码量巨大（1278 commits），改造工作量反而更大。

### B. 适合作为 Worker 接入的项目

| Worker 角色 | 推荐项目 | 用途 |
|-------------|---------|------|
| **转录 Worker** | Whisper-WebUI (jhj0517) | API 服务，faster-whisper 转录，Docker 就绪 |
| **转录 Worker** | pyvideotrans 核心引擎 | 提取其 faster-whisper + Edge-TTS 翻译流水线 |
| **多源下载 Worker** | summarize (martinopiaggi) | YouTube/X/Reddit/本地文件 → 转录 + 总结 |
| **Podcast 转录** | podcast-transcriber (wendy7756) | Podcast RSS → faster-whisper 转录 + GPT 总结 |
| **视频配音 Worker** | youtube-auto-dub (mangodxd) | YouTube → Whisper + Edge-TTS，轻量脚本 |
| **PDF 处理** | Docling (NVIDIA 方案) | PDF 提取 |

### C. 只适合参考，不建议 fork

| 项目 | 原因 |
|------|------|
| **ai-podcast-studio** | CC BY-NC 4.0 非商用限制 + Kotlin 技术栈 + TTS 全依赖云端 API |
| **pyvideotrans** | GPL-3.0 + 代码量太大 + 面向视频配音不是播客 |
| **whishper** | 已停更 + 只有转录无 TTS/LLM |
| **PDF2Audio** | 已停更 + 只有 OpenAI TTS |
| **NVIDIA pdf-to-podcast** | 依赖 NVIDIA NIM API + PDF only |
| **papercast** | 已停更 + ChatTTS 质量不稳定 |
| **the-ai-podcast** | 已停更 + 简单脚本 |
| **gmail-to-podcast** | Gmail 专用，太小众 |
| **PersonaPod** | 需要 15-24GB VRAM + hobby 阶段 |
| **video-translator** | Electron 桌面应用，不适合服务端 |

### D. 推荐架构方案

如果觉得 lingopod 太初级，建议 **自己写薄壳**：

```
global-investing-radio (自写薄壳，Python + FastAPI)
│
├── 输入层
│   ├── RSS Monitor (自写/参考 ai-podcast-studio)
│   ├── URL Crawler (trafilatura + Mozilla Readability)
│   ├── YouTube Downloader (yt-dlp)
│   ├── PDF Parser (PyMuPDF / Docling)
│   └── File Upload (FastAPI 内置)
│
├── 转录层
│   └── faster-whisper (pip install faster-whisper)
│
├── 处理层
│   ├── LLM Summary (OpenAI-compatible API / Ollama)
│   ├── Investment Note Generator (自定义 prompt)
│   └── Chinese Script Generator (自定义 prompt)
│
├── TTS 层
│   └── edge-tts (pip install edge-tts) — 免费，中文质量好
│
├── 输出层
│   ├── Chinese MP3 (FFmpeg 合成)
│   ├── Investment Notes (Markdown)
│   └── Podcast RSS Feed (feedgen)
│
└── 调度层
    └── APScheduler / Cron — 定时抓取 + 自动生成
```

**依赖的开源组件（全部 pip install）：**
- `faster-whisper` — 转录（MIT）
- `edge-tts` — 中文 TTS（免费，GPL-3.0 但仅用作库调用）
- `trafilatura` — 网页内容提取（Apache-2.0）
- `yt-dlp` — YouTube 下载（Unlicense）
- `PyMuPDF` — PDF 解析（AGPL-3.0 / 商用需另行授权）
- `openai` — LLM 调用（MIT）
- `feedgen` — RSS 生成（BSD）
- `fastapi` — API 框架（MIT）
- `ffmpeg-python` — 音频处理（Apache-2.0）

**预估代码量**: 500-800 行 Python（不含前端），参考 lingopod 和 podcastfy 的 prompt 设计。

---

*报告生成时间: 2026-06-10*
*调研项目数: 20*
*数据来源: GitHub API / 浏览器抓取 / Web Search*
