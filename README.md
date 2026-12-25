# Interactive Course Tutor

An Antigravity skill that turns a folder of PDF/PPTX course materials into a step-by-step, lesson-by-lesson interactive tutoring experience — with plain-language analogies, strict response-length discipline, and rich inline interactive HTML diagrams (powered by `generative_ui`).

---

## Features

- **Auto-split into lessons**: Recursively scans PDF/PPTX course folders, notes duplicate/missing weeks, and builds a compact ordered roadmap.
- **Strict length budget**: Keeps every tutoring turn concise (120–280 Chinese words outside the widget), focusing on **1 concept or 1 problem** per turn.
- **Plain-language teaching flow**: Analogy first → map to exact slide terms & page citations → 1-line rule of thumb → 1 common trap alert.
- **Adaptive recovery**: When the learner says "看不懂", drops one abstraction level with a smaller micro-example and fresh analogy.
- **Rich inline interactive UI** (see [`references/widget-patterns.md`](references/widget-patterns.md)):
  - Step-by-step walkthrough bars (`上一步` / `下一步`)
  - Interactive binary/bit switch labs (`0` / `1` toggles lighting up active paths)
  - Focus layer highlights (dim irrelevant wires/blocks)
  - Graded hint ladders (`提示 1` → `提示 2` → `查看解析`) + targeted self-check feedback
  - Live formula/parameter explorers

## Installation (Antigravity)

```bash
git clone https://github.com/x32150/interactive-course-tutor.git ~/.gemini/config/skills/interactive-course-tutor
```

Restart or start a new conversation in Antigravity so it discovers the skill automatically.

## Usage

Open your course folder and say:

```text
用 interactive-course-tutor 扫描当前文件夹，自动分课，然后从第 1 课开始带我学。
```

Or jump straight to a specific tutorial:

```text
用 interactive-course-tutor 带我刷 Week 3 的 Tutorial 第 4 到 6 题。
```

---

## 中文简介

把 PDF/PPTX 课程文件夹变成**分课互动私教体验**：

1. **自动分课**：扫描全部课件，合并重复周次、标注缺失内容，生成简洁路线图。
2. **控制篇幅**：每次讲解正文控制在合理长度（约 6–12 行），不一次性堆砌大段文字。
3. **先说人话**：生活类比 → 对照原图与英文术语（带页码）→ 一句话口诀 → 1 个高频易错点。
4. **互动图解**：配合 Antigravity 内置 `generative_ui`，生成可点击切换、分步动画、高亮、分级提示与自测核对的内联 HTML 小组件。

### 安装

```bash
git clone https://github.com/x32150/interactive-course-tutor.git ~/.gemini/config/skills/interactive-course-tutor
```

在 Antigravity 中新建对话即可自动加载。
