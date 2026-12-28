# Interactive Course Tutor

An Antigravity skill that turns a folder of PDF/PPTX course materials — and your official exam syllabus — into a structured, **lesson-by-lesson interactive course** with concept-first explanations, crisp before/after inline diagrams, clickable scored quiz cards, Drawing/Coding exam drills, targeted mistake remediation, optional cross-session progress persistence, and visual progress tracking (powered by `generative_ui`).

---

## Core Capabilities

1. **Exam-Scope-First, Fine-Grained Course Split**:
   - Reads any exam syllabus/guidelines first and crops the roadmap to the exact tested scope.
   - Clearly tags **tested ranges**, **skipped weeks**, **missing local files**, and exam format weights (e.g., Calculations / Drawing / Coding).
   - **Splits generously (1–2 core concepts per lesson)** rather than cramming a full week into a shallow summary.
2. **Dual Pace Modes (`精学模式` vs `速刷模式`)**:
   - **Deep Mastery (default)**: concept + visual diagram → clickable quiz → grading table → targeted visual remediation + re-test → progress update.
   - **Fast Cram (`速刷模式`)**: concise concept + diagram + full worked solution + 1 highest-yield exam trap immediately.
3. **Teacher-Voice, Zero-Skip-Step 5-Part Lesson Blueprint**:
   - **Inline small-text slide citations**: Every key concept, formula, and worked example carries a subtle inline citation (`<sub>（来源：文件名 p. X / Slide Y）</sub>`) right after it so you can verify against the original slides effortlessly.
   - **Deep 6-layer concept teaching (never a 3-line skim)**: Every new method/concept is unpacked thoroughly — Motivation (*why it exists*) → Analogy + Real Underlying Mechanism → Symbol-by-Symbol Definition + Inline Citation → Zero-Skip-Step Worked Example(s) → Edge Cases & "What If?" Contrast → Red-Highlighted Exam Trap + Memory Hook.
   - Overview & classification table (with slide page column)
   - **Brilliant.org-style accurate, smart interactive diagrams (never faked sketches)**: Real JS coordinate mapping (`mapX/mapY`), soft translucent semantic tints (`color-mix`), smooth `0.25s` micro-transitions, `← 上一步 / 下一步 →` + **`▶ 播放`** auto-play, **`🔍 局部放大`** for tight convergence zones, **custom homework-number inputs** ("homework calculator"), synced live formula bars, and top-right `pr-10` anti-collision padding.
   - Comparison / exam cheat-sheet table (`考试速记表`)
   - Exam-type drills (**Calculation** shortcuts, **Drawing** checklists, **Coding** within the allowed instruction subset)
   - **Red highlighting for key points & traps**: Selectively highlights critical formulas, exam rules, and fatal traps in red (via KaTeX `\textcolor{#dc2626}{\textbf{...}}` in prose and `var(--error)` inside interactive widgets) so high-yield points stand out immediately.
   - **High-volume dynamic end-of-lesson quiz (`随堂检查`)**: Scales question count automatically to lesson density (`4–5` for micro concepts, `6–10` for standard lessons, `10–15` for heavy multi-part chapters, `2` fresh variants per weak point for re-tests) with a balanced **30% concept / 40% core calculation & trace / 30% edge-case & trap** mix, delivered inside a paginated **clickable radio / `0`/`1` flag-toggle card attached directly at the bottom of every lesson**.
4. **Smart Grading, Root-Cause Diagnosis, Re-Teaching & Verification Loop**:
   - Generates a per-question grading table (`题目 | 你的答案 | 正确答案 | 得分`).
   - **Minor misses (1 wrong)**: Triggers **`重点拆解`** (before/after diagram + analogy) + **`再测你一下`** (1–2 micro-questions).
   - **Heavy misses (`< 60%` or `≥ 2` core errors)**: Automatically pauses advancing, **infers the underlying weak concepts / missing prerequisites** in a diagnostic table, **re-teaches only those gaps from a simpler angle** (fresh analogy, smaller numbers, zero-skip-step math, new diagram), and embeds a **fresh-variant verification quiz card** to confirm true mastery before unlocking the next lesson! Clickable quiz cards also include a 1-click **`复制错题诊断发给老师`** bridge button when score is low.
   - With your permission, saves a lightweight `study-progress.md` in your course folder (lesson status + `错题本`) so new conversations can seamlessly resume or run **`只刷错题`**.

## Installation (Antigravity)

```bash
git clone https://github.com/x32150/interactive-course-tutor.git ~/.gemini/config/skills/interactive-course-tutor
```

Start a new conversation in Antigravity so it automatically discovers the skill.

## Usage Examples

```text
用 interactive-course-tutor，先按我发给你的考试大纲扫描当前文件夹并裁剪分课，然后从第一课开始带我学。
```

```text
开启速刷模式，直接带我过 Week 4 的画图题和必考题。
```

```text
读取 study-progress.md，继续上次进度 / 只刷错题。
```

---

## 中文简介

把 PDF/PPTX 课程文件夹 + 考试大纲变成一套**按考纲精准裁剪的互动私教课**：

1. **考纲优先 + 精细分课（宁可多分几课，绝不走马观花）**：自动标出 **必考精确范围 / 跳过周次 / 本地缺失课件**；每课只聚焦 **1–2 个核心概念/方法**，把大章节拆细讲透。
2. **精学 / 速刷双节奏**：默认先讲透知识+图解+点选测验+错题拆解补测；赶时间随时切换“速刷模式”直接看带图完整解析。
3. **老师视角 · 6 层深讲绝不几行带过 + 重点标红 + 小字溯源**：每个新方法严格按 **“为什么需要它 → 通俗类比+底层原理 → 逐符号拆解与小字页码出处 → 零跳步完整演练 → 边界/反例对比 → 标红考坑+记忆口诀”** 6 层讲透，进制转换、借位进位、公式代入与前置知识绝不跳步。
4. **教科书级智能互动图解 + 高题量动态测验卡**：真坐标数学绘图 + 柔和语义配色与 `0.25s` 平滑微动画 + **`▶ 自动播放`** + **`🔍 局部放大`** + **自由输入作业数字实时验算**；**随堂测验题量翻倍并随课程体量动态变化**（微型课 `4–5` 题、常规课 `6–10` 题、综合大课 `10–15` 题、复测每个薄弱点配 `2` 道全新变式题），按「30% 概念辨析 + 40% 核心运算/追踪 + 30% 边界考坑」配题；卡片内用紧凑 `Q1..QN` 标签分页不撑爆高度，错题较多时自动汇总薄弱点并支持一键复制发给老师触发重讲。
5. **错题反推 → 降维重讲 → 变式验收闭环**：如果测验得分 `< 60%` 或连错多个核心点，**自动暂停进下一课**，根据错题反推真正没掌握的底层知识点，换更简单的例子+新图解零跳步重讲，再出**全新变式复测题**验收学会后再解锁下一课。
6. **画图题 & 编程题专项套路**：画图题带分步画图清单与得分点自检；编程题严格限定在考纲指定指令集内拆解。
7. **可选跨对话进度本（`study-progress.md`）**：经你同意后在课程目录记录进度和错题本，换新对话也能一键续学或“只刷错题”。

### 安装

```bash
git clone https://github.com/x32150/interactive-course-tutor.git ~/.gemini/config/skills/interactive-course-tutor
```

在 Antigravity 中**新建对话**即可自动加载。
