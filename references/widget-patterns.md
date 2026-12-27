# Interactive Widget & Visual Diagram Patterns

Use these patterns when building inline HTML widgets for `interactive-course-tutor`. Always follow the `generative_ui` skill constraints (transparent body, semantic CSS tokens, `<= 450px` inline height, min `12px` font size, no nested scroll containers).

## Visual Style Principles
- **Clean & airy**: rounded cell boxes (`rx="5"`/`rx="6"`), clear directional arrows, monospaced data/hex/binary labels.
- **Consistent semantic color coding** (works in both light & dark themes via semantic CSS tokens):
  - Source / Input / Active control: `var(--primary)`
  - Destination / Match / Success / Active row: `var(--success)`
  - Carry / Intermediate / Sign bit / Special register (`CF`, `AL`): `var(--warning)` or `var(--accent)`
  - Mismatch / Error / Overflow / Trap: `var(--error)`
  - Inactive / Sleeping / Unselected: `var(--border)` with `opacity: 0.4`

---

## Pattern 1: Bit-Cell / Register Movement & Flags Diagram (Before → After)
Best for: shift & rotate instructions (`SHL`, `SHR`, `SAR`, `ROL`, `ROR`, `RCL`, `RCR`), 8/16-bit binary addition flags (`CF, OF, SF, ZF, PF, AF`), IEEE 754 fields.
- Layout: horizontal monospaced bit boxes (e.g., `b7..b4` [gap] `b3..b0`) with sign bit highlighted in `var(--warning)`, separate `CF` box on the edge, half-carry `AF` marker between `b4` and `b3`, and colored right-angle arrows for bit movement.
- Interactive control: preset switcher, `执行一次` / `重置`, or clickable `0`/`1` bit pills.

## Pattern 2: Memory-Cell & Pointer Trace Diagram
Best for: string instructions (`MOVSB`, `LODSB`, `STOSB`, `SCASB`, `CMPSB`), repeat prefixes (`REP`, `REPE`, `REPNE`), little-endian byte extraction, array/stack/cache traversal, address-range slicing.
- Layout: horizontal memory cells (`[A][B][C][D][E]`) with hex addresses underneath (`2000H`, `2001H`, ...) and a pointer arrow (`SI↓` / `DI↓`) above the active cell.
- Highlighting: matched/written cells in `var(--success)`, mismatched cells in `var(--error)`, active pointer cell in `var(--primary)`.
- Interactive control: `上一步` / `下一步` + live `CX` / `DI` / `ZF` readout strip.

## Pattern 3: Data-Flow, Hardware Block & Drawing Checklist Diagram
Best for: instruction relationships (`DS:SI --LODSB--> AL --STOSB--> ES:DI`), hardware modules (`2×4 Decoder → 4×16 DRAM Array`), and **Drawing exam questions** (Memory Map blocks, chip wiring).
- Layout: clean rounded blocks with labeled arrows + clickable layer highlights (`地址` / `数据` / `控制`) or step-by-step drawing checklist pills (`① 算边界` → `② 标容量` → `③ 查方向`) that progressively reveal each part of the target diagram.

## Pattern 4: Clickable Scored Quiz Card (`随堂检查` — Dynamic Size, Radio & Bit-Toggle Modes)
Best for: end-of-lesson objective checks (`1–8` questions dynamically scaled to lesson density), flag-prediction drills (`CF/OF/SF/ZF/PF/AF`), and verification re-tests (`1` fresh variant per diagnosed weak concept).
- Layout:
  - **Radio mode**: compact question stem + horizontal pill options (radio-like buttons) per question.
  - **Flag-toggle mode**: clickable `0` / `1` toggle pills for `CF`, `OF`, `SF`, `ZF`, `PF`, `AF` so the learner never has to type out 6 flag strings by hand.
  - Bottom bar: primary `提交批改` button + `重置` button + live score readout (`X / N 分`).
- Behavior:
  - Clicking `提交批改` grades all items locally, marks each `✓` / `✗` inline, renders a compact visual verification strip + crisp reason under any missed item (highlighting key traps/errors in `var(--error)` red).
  - **Auto-Diagnosis Bridge (for Heavy Misses `< 60%` or `≥ 2` mistakes)**: Each question carries a hidden `conceptTag` (e.g., `有符号溢出 OF`, `低4位半进位 AF`). Once graded, if the score is below 60% (or ≥ 2 items missed), show a warm highlighted banner listing the inferred weak concepts + a 1-click **`复制错题诊断发给老师`** button (copying a short summary like `本次测验得分 2/6，错题涉及：OF 有符号溢出、AF 半进位，请帮我重新讲解并出复测题`), so the user can trigger the AI tutor's full Re-Teaching → Verification loop in one click!
  - **Dynamic Pagination**: For `1–3` short questions, display inline or via tabs; for `4–8` questions, always use compact `Q1 / Q2 / ... / QN` tab pills (`flex-wrap`) with live `✓`/`✗` badges so inline height stays strictly `<= 450px` without nested scrolling.

## Pattern 5: Learning Progress Tracker (`学习进度跟踪`)
Best for: immediately after grading a lesson (`第X课批改：5/5分`) or when resuming from `study-progress.md`.
- Layout: compact list of lessons with status icons (`✓` mastered in `var(--success)`, `●` active in `var(--primary)`, `○` upcoming in `var(--muted-foreground)`), score badges, skipped/missing tags if relevant, and a horizontal progress bar showing overall exam-scope completion percentage.

## Pattern 6: Guided Hint Ladder + Calculation Self-Check
Best for: numeric tutorial problems (memory capacity, chip count, hex address range `End - Start + 1`, physical address `SA × 16 + EA`).
- Controls: compact input boxes + `核对` button (pinpoints exact mistake), graded hint ladder (`提示 1 思路` → `提示 2 线索`), and hidden `查看完整解析` toggle.

## Pattern 7: Number-Line / Range & Bit-Layout Map (Architecture & Intuition)
Best for: signed vs unsigned overflow (`CF` vs `OF` on `-128..+127` vs `0..255`), `FLAGS` 16-bit register layout (`D15..D0`), 8086 register splitting (`AX = AH | AL`), and 64-bit C data type size/range bars.
- Layout: clean horizontal bar/strip diagram (`140–220px` tall) showing exact bit positions or value boundaries with highlighted safe vs overflow zones (`var(--success)` vs `var(--error)`).
- Interactive control: optional hover/click on any bit or range zone to display its 1-line meaning and exam rule.

## Multi-Diagram Pacing Rule
- Prefer **multiple small, single-purpose diagrams (160–340px tall each)** placed directly next to the exact concept or problem step they explain, rather than cramming everything into one overcrowded dashboard.
- Whenever walking through a tutorial problem or grading a mistake, attach a **problem-specific visual trace** (showing the exact numbers, carries, memory cells, or address boundaries of that problem).

