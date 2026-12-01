# 纯代码制作 61 秒卡点视频提示词（Opus 5.5 & Gemini 4）

> 整理自实战对比工程 by **梭哈.AI ([@SUOHA_AI](https://x.com/SUOHA_AI))**

一段纯提示词，要求 AI Coding Agent **严禁调用任何视频、图像或音乐生成模型**，完全使用 `HTML / Canvas / SVG / Three.js` 逐帧渲染画面、用 Python (`numpy / scipy`) 从零合成 120 BPM 音效与配乐，再通过 `Playwright + FFmpeg` 合成为 `1920×1080 / 30fps / 61.0s (1830 帧)` 的卡点视频。

---

## 📦 版本选择（点击直达全文）

| 版本 | 适用模型 / 场景 | 文件路径 | 一键查看 Raw 原文 |
| :--- | :--- | :--- | :--- |
| **Opus 5.5 原版** | Claude Opus 5.5 等原生对照测试 | [prompts/opus-5.5.md](./prompts/opus-5.5.md) | [Raw 原文](https://raw.githubusercontent.com/suoha888/code-video-prompt/main/prompts/opus-5.5.md) |
| **Gemini 4 适配版** | Gemini 4 等模型对齐对比测试 | [prompts/gemini-4.md](./prompts/gemini-4.md) | [Raw 原文](https://raw.githubusercontent.com/suoha888/code-video-prompt/main/prompts/gemini-4.md) |

---

## 💡 两个版本的核心差异

Gemini 4 适配版保留了全部技术管线、11 轮风格描述、八连闪、120 BPM 配乐合成参数与质检规范，仅对品牌署名和统计口径做了 4 处适配：

1. **标题**：`《Opus 5.5 视频风格展示》` → `《Gemini 4 视频风格展示》`
2. **开场第 1 句**：`「Hello，我是 Opus 5.5。」（"Opus 5.5"为珊瑚色）` → `「Hello，我是 Gemini 4。」（"Gemini 4"为蓝色）`
3. **赛博故障段标题**：`Orbitron「OPUS 5.5」` → `Orbitron「GEMINI 4」`
4. **片尾落版**：`「Opus 5.5」` → `「Gemini 4」`，统计由 `19 种风格` 调整为与 11 轮展示对应的 `11 种风格`

---

## 🚀 使用方式

1. 点开上方对应版本的 `.md` 文件（或点击 **Raw 原文** 全选复制）。
2. 直接完整粘贴给具备代码执行与无头浏览器能力的 AI Agent（如 Gemini 4、Opus 5.5、Codex、Claude Code 等）。
3. 如需切换为你自己的模型名称或品牌水印，只需修改开场、赛博段与结尾三处文字即可。
