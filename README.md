# Interactive Course Tutor

An Antigravity skill that turns a folder of PDF/PPTX course materials into a structured, **lesson-by-lesson interactive course** — combining concept-first explanations, crisp before/after inline diagrams, exam cheat-sheet tables, scored end-of-lesson quizzes, targeted mistake remediation, and visual progress tracking (powered by `generative_ui`).

---

## Teaching Workflow

1. **Auto-Split Into Lessons**: Scans all PDF/PPTX files in your course folder, notes duplicates or missing weeks, and builds an ordered lesson roadmap (`第1课`, `第2课`, ...).
2. **Structured Lesson Delivery (Concept First → Practice)**:
   - **Overview & Classification Table**: Groups key concepts, instructions, registers, or formulas up front.
   - **Concept-by-Concept Deep Dive**: Plain-language/code analogies + concrete worked examples with step-by-step traces + clean inline visual diagrams (`generative_ui`).
   - **Comparison & Exam Cheat Sheet**: Side-by-side distinction tables (`考试速记表` / `A vs B 对比`).
   - **Slide/Tutorial Problem Bridge**: Connects concepts directly to your real course slides with physical page citations.
   - **Scored End-of-Lesson Quiz (`随堂检查`)**: Interactive quiz cards or scored short-answer checks.
3. **Grading + Targeted Remediation + Progress Tracking**:
   - Outputs a structured grading table (`题目 | 你的答案 | 正确答案 | 得分`).
   - **Missed a question?** Automatically triggers **`重点拆解`** (before/after visual diagram + analogy) followed by **`再测你一下`** (1–2 targeted micro-questions) until mastered.
   - **Mastered the lesson?** Renders a **`学习进度跟踪` progress bar widget** + next-lesson preview.

## Visual Patterns (`references/widget-patterns.md`)

- **Bit-Cell / Register Movement Diagrams** (before/after bit boxes + colored carry/shift arrows)
- **Memory-Cell & Pointer Trace Diagrams** (`SI↓` / `DI↓` step-by-step playback with match/mismatch highlights)
- **Data-Flow & Relationship Diagrams** (e.g., `DS:SI → AL → ES:DI`, `2×4 Decoder → 4×16 DRAM Array`)
- **Interactive Scored Quiz Cards (`随堂检查`)**
- **Learning Progress Tracker (`学习进度跟踪`)**
- **Guided Hint Ladder + Calculation Self-Check**

## Installation (Antigravity)

```bash
git clone https://github.com/x32150/interactive-course-tutor.git ~/.gemini/config/skills/interactive-course-tutor
```

Start a new conversation in Antigravity so it automatically discovers the skill.

## Usage

```text
用 interactive-course-tutor 扫描当前文件夹，自动分课，然后从第 1 课开始，按“先讲知识+图解+速记表+随堂检查”的节奏带我学。
```

---

## 中文简介

把 PDF/PPTX 课程文件夹变成一套**结构化互动私教课**：

1. **自动分课**：扫描全部课件，合并重复周次、标注缺失内容，按顺序生成课程路线图。
2. **完整单课节奏（先讲知识，再做题）**：
   - 知识总览 / 分类表
   - 逐个概念精讲（大白话/代码类比 + 完整例子逐步追踪 + 清爽内联图解）
   - 横向对比 / 考试速记表
   - 对应课件/Tutorial 题目衔接（带物理页码）
   - 随堂检查（带分值，支持互动选择题卡或计算题作答）
3. **批改 + 错题可视化拆解 + 补测 + 进度条**：
   - 交卷后给出逐题得分表（`题目 | 你的答案 | 正确答案 | 得分`）
   - 有错题立刻做**前后状态对比图解拆解** + **1–2 道变式补测**，真正搞懂再进下一课
   - 通过后展示**学习进度跟踪条**和下一课预告

### 安装

```bash
git clone https://github.com/x32150/interactive-course-tutor.git ~/.gemini/config/skills/interactive-course-tutor
```

在 Antigravity 中**新建对话**即可自动加载。
