# Requirements Specification: French Immersion Screen Observer (FISO)
# 需求规格说明书：法语沉浸屏显观察器 (FISO)

**Version:** 1.0  
**Date:** 2026-03-27  
**Author:** Business Analyst Agent (for Mr. Jovi)  
**Status:** Draft / Awaiting Approval

---

## 1. Executive Summary | 执行摘要
**Objective:** To develop a native Windows desktop application that functions as an AI-powered "French Immersion Tutor." The software continuously observes the user's screen in real-time, utilizing a multimodal AI model to silently extract, translate, and analyze French language content (text and audio) without interrupting the user's workflow.

**目标:** 开发一款 Windows 原生桌面应用，作为 AI 驱动的“法语沉浸导师”。该软件利用多模态 AI 模型实时持续观察用户屏幕，静默地提取、翻译和分析法语内容（文本与音频），且不中断用户的工作流。

**Core Philosophy:** "Silent Scholar." The system observes, logs, and analyzes in the background. It never interrupts with pop-ups or unnecessary questions.
**核心理念:** “静默学者”。系统在后台观察、记录和分析。绝不打断用户（无弹窗、无多余提问）。

---

## 2. User Persona & Context | 用户画像与背景
- **User:** Mr. Jovi (He/Him)
- **Timezone:** America/Toronto
- **Primary Goal:** French language acquisition through immersive, real-world screen content (news, videos, documents).
- **Language Requirements:** The system must support **French** (target), **Chinese** (native), and **English** (secondary).
- **Platform:** Windows Desktop (Native).

---

## 3. Functional Requirements | 功能需求

### 3.1 Screen Observation Engine | 屏幕观察引擎
- **FR-01 Real-time Capture:** The application must capture the primary monitor's screen content at a configurable interval (e.g., every 5 seconds) or upon significant change.
  - *FR-01 实时捕获:* 应用程序必须以可配置的间隔（如每 5 秒）或在屏幕发生显著变化时捕获主显示器内容。
- **FR-02 Low Latency:** Capture mechanism must be optimized for low overhead (using `Windows.Graphics.Capture` or equivalent).
  - *FR-02 低延迟:* 捕获机制必须针对低开销进行优化（使用 `Windows.Graphics.Capture` 或同等技术）。
- **FR-03 Audio Capture (Optional/Future):** Capability to capture system audio or microphone input for transcription.
  - *FR-03 音频捕获 (可选/未来):* 具备捕获系统音频或麦克风输入以进行转录的能力。

### 3.2 Multimodal AI Integration | 多模态 AI 集成
- **FR-04 Trilingual Support:** The connected AI model must demonstrate high proficiency in **French, Chinese, and English**.
  - *FR-04 三语支持:* 连接的 AI 模型必须在**法语、中文和英语**方面表现出高水平能力。
- **FR-05 Contextual Analysis:** The model must analyze screen images to identify French text, cultural context, and UI elements.
  - *FR-05 情境分析:* 模型必须分析屏幕图像，识别法语文本、文化背景及 UI 元素。
- **FR-06 Silent Processing:** All AI inference must occur in the background. No "Thinking..." indicators or blocking UI.
  - *FR-06 静默处理:* 所有 AI 推理必须在后台进行。无“思考中”指示器或阻塞式 UI。

### 3.3 "Silent Scholar" Logic (Behavioral Constraints) | “静默学者”逻辑 (行为约束)
- **FR-07 Zero-Interruption Policy:** The system shall **NOT** display pop-ups, modals, or dialogs asking "Do you want to save this word?" during active observation.
  - *FR-07 零打断策略:* 系统在主动观察期间**不得**显示弹窗、模态框或对话框询问“是否保存此单词？”。
- **FR-08 Passive Logging:** All findings (new words, translations, corrections) must be silently logged to a local session file (`session_log.json`) with timestamps.
  - *FR-08 被动记录:* 所有发现（生词、翻译、纠正）必须带时间戳地静默记录到本地会话文件 (`session_log.json`) 中。

### 3.4 Dual-Extraction Engine | 双重提取引擎
- **FR-09 Vocabulary Cross-Reference:** The system must compare extracted French words against a user-provided vocabulary list (`my_vocabulary_list.txt`).
  - *FR-09 词汇交叉引用:* 系统必须将提取的法语单词与用户提供的词汇表 (`my_vocabulary_list.txt`) 进行比对。
  - **Output:** Tag matches as "Reinforcement Opportunities" (e.g., "You saw 'liberté' from Page 42").
    - *输出:* 将匹配项标记为“强化机会”（例如：“您看到了第 42 页的 'liberté'"）。
- **FR-10 Structural Gold Mining:** The system must identify and extract high-value sentence structures, idioms, and representative expressions suitable for memorization.
  - *FR-10 结构挖金:* 系统必须识别并提取值得背诵的高价值句型、习语和典型表达。
  - **Output:** Tag as "High-Value Expression" with grammatical notes.
    - *输出:* 标记为“高价值表达”并附带语法注释。

### 3.5 User Interface (UI) | 用户界面
- **FR-11 Minimalist Dashboard:** A non-intrusive overlay or side-panel (WPF/WinUI) showing:
  1. Live status indicator (e.g., "Watching...").
  2. Counter of captured items (e.g., "5 items logged").
  3. Access to "Session Reports."
  - *FR-11 极简仪表盘:* 一个非侵入式的覆盖层或侧边栏 (WPF/WinUI)，显示：
    1. 实时状态指示器（如“观察中..."）。
    2. 捕获项目计数器（如“已记录 5 项”）。
    3. “会话报告”入口。
- **FR-12 Report Generation:** Ability to view and export the session log (Markdown/JSON) containing extracted words, sentences, and AI explanations.
  - *FR-12 报告生成:* 能够查看和导出会话日志 (Markdown/JSON)，包含提取的单词、句子和 AI 解释。

---

## 4. Technical Architecture | 技术架构

| Component | Technology Choice | Rationale |
| :--- | :--- | :--- |
| **OS** | Windows 10/11 | Target Platform |
| **Framework** | .NET 8 / WPF or WinUI 3 | Native performance, MS ecosystem alignment |
| **Language** | C# | Primary development language |
| **Screen Capture** | `Windows.Graphics.Capture` (WGC) | Low-latency, OS-native API |
| **AI Model (Cloud)** | GPT-4o / Claude 3.5 Sonnet (API) | Best trilingual fluency (Fr/En/Zh) |
| **AI Model (Local)** | Ollama / LM Studio (Qwen-VL / LLaVA) | Privacy-focused, offline capability |
| **Data Storage** | JSON (Local File System) | Simple, portable session logs |

---

## 5. Data Flow | 数据流
1. **Capture:** App grabs screen frame (Image).
2. **Pre-process:** Image resized/compressed.
3. **Inference:** Image + Prompt ("Analyze for French learning...") sent to AI.
4. **Extraction:** AI returns JSON with:
   - `transcription`: "Le chat est sur la table."
   - `translation`: "猫在桌子上。"
   - `type`: "reinforcement" (if in vocab list) OR "new_expression".
   - `note`: "Grammar: Preposition 'sur'."
5. **Log:** Data appended to `session_log.json`.
6. **UI Update:** Counter incremented. No pop-up.

---

## 6. Open Questions / Decisions Required | 待决事项
1. **Model Provider:** Will Mr. Jovi use a Cloud API (Higher quality, cost) or Local Host (Private, free, hardware-dependent)?
   - *建议:* Start with Cloud API for best French nuance; switch to Local if privacy is paramount.
2. **Vocabulary List Format:** What is the preferred format for `my_vocabulary_list.txt`? (Plain text, CSV, JSON?)
   - *建议:* Simple newline-separated text or CSV (Word, PageNumber).

---

## 7. Next Steps | 后续步骤
1. **Approve:** Mr. Jovi reviews and approves this specification.
2. **Scaffold:** Generate Visual Studio Solution (`.sln`) and C# project files.
3. **Implement Core:** Code the `ScreenObserver` class using WGC.
4. **Integrate AI:** Connect to chosen Model Provider.
5. **Test:** Verify "Silent Scholar" behavior (no interruptions).

---
*Document generated based on voice directives from Mr. Jovi (2026-03-27).*
