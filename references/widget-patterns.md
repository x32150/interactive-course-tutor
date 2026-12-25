# Interactive Widget & Visual Diagram Patterns

Use these patterns when building inline HTML widgets for `interactive-course-tutor`. Always follow the `generative_ui` skill constraints (transparent body, semantic CSS tokens, `<= 450px` inline height, min `12px` font size, no nested scroll containers).

## Visual Style Principles
- **Clean & airy**: rounded cell boxes (`rx="5"`/`rx="6"`), clear directional arrows, monospaced data/hex/binary labels.
- **Consistent semantic color coding** (works in both light & dark themes via opacity/CSS vars):
  - Source / Input / Active control: `var(--primary)`
  - Destination / Match / Success / Active row: `var(--success)`
  - Carry / Intermediate / Special register (`CF`, `AL`): `var(--warning)` or `var(--accent)`
  - Mismatch / Error / Trap: `var(--error)`
  - Inactive / Sleeping / Unselected: `var(--border)` with `opacity: 0.4`

---

## Pattern 1: Bit-Cell / Register Movement Diagram (Before → After)
Best for: shift & rotate instructions (`SHL`, `SHR`, `SAR`, `ROL`, `ROR`, `RCL`, `RCR`), binary encoding, IEEE 754 fields, carry flag (`CF`) tracing.
- Layout: two horizontal rows of square monospaced bit boxes (Top = `执行前`, Bottom = `执行后`), plus a separate `CF` box on the left/right.
- Arrows: crisp right-angle colored arrows showing exactly which bit enters `CF` and which bit fills the vacated position (with a short Chinese label like `最高位进入 CF`, `原 CF 进入最低位`).
- Interactive control: `执行一次` / `重置` or step toggle (`第1次` / `第2次`).

## Pattern 2: Memory-Cell & Pointer Trace Diagram
Best for: string instructions (`MOVSB`, `LODSB`, `STOSB`, `SCASB`, `CMPSB`), repeat prefixes (`REP`, `REPE`, `REPNE`), array/stack/queue/cache traversal, address range mapping.
- Layout: horizontal row of memory cells (`[A][B][C][D][E]` or `[?][?][?][?][?]`) with hex addresses underneath (`2000H`, `2001H`, ...) and a pointer arrow (`SI↓` or `DI↓`) above the current cell.
- Highlighting: matched/written cells in `var(--success)`, mismatched cells in `var(--error)`, current pointer cell in `var(--primary)`.
- Interactive control: `上一步` / `下一步` buttons + step indicator (`初始` → `第1次` → `第2次` → `第3次`) + live `CX` / `DI` / `ZF` readout strip.

## Pattern 3: Data-Flow & Concept Relationship Diagram
Best for: showing how 2–3 related instructions or hardware blocks connect (e.g., `DS:SI --LODSB--> AL --STOSB--> ES:DI` with `MOVSB` arching across the top; or CPU ↔ Bus ↔ Memory; or 2×4 Decoder → 4×16 DRAM Array).
- Layout: 2–3 rounded block cards connected by labeled arrows, with optional clickable tabs or `0`/`1` switch pills to light up the active path.

## Pattern 4: Scored Interactive Quiz Card (`随堂检查`)
Best for: end-of-lesson `3–5` question objective checks.
- Layout: compact numbered question list with clickable radio-option pills, a single primary `提交批改` button, and a `重置` button.
- Behavior: upon click, computes score (`X / N 分`), marks each item `✓` / `✗` inline, shows a 1-line reason for any wrong choice, and keeps height compact (use 3–5 tight questions or paginate 1-by-1 if longer so inline height stays `<= 450px`).

## Pattern 5: Learning Progress Tracker (`学习进度跟踪`)
Best for: immediately after grading a lesson (`第X课批改：5/5分`).
- Layout: compact vertical list of lessons with status icons (`✓` mastered in `var(--success)`, `●` in progress in `var(--primary)`, `○` upcoming in `var(--muted-foreground)`), score badges (`5/5`, `7/10`), and a horizontal progress bar showing overall course completion percentage.

## Pattern 6: Guided Hint Ladder + Self-Check (For Calculation Problems)
Best for: tutorial numeric problems (memory capacity, chip count, hex address range `End - Start + 1`, CPI/speedup).
- Controls: compact input boxes + `核对` button (pinpoints exact mistake), two-step hint buttons (`提示 1 思路` → `提示 2 线索`), and hidden `查看完整解析` toggle.
