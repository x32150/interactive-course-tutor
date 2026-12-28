# Interactive Widget & Visual Diagram Patterns

Use these patterns when building inline HTML widgets for `interactive-course-tutor`. Always follow the `generative_ui` skill constraints (transparent body, semantic CSS tokens, `<= 450px` inline height, min `12px` font size, no nested scroll containers).

## Visual Style & Accuracy Gates (Mandatory)
- **Textbook-grade polish (Brilliant.org / 3Blue1Brown aesthetic)**: rounded boxes (`rx="6"`), soft translucent semantic tints (`color-mix(in srgb, var(--primary) 12%, transparent)`), fine subtle background grids, clear legend dots, explicit directional arrows (`<marker>`), and `tabular-nums` monospaced labels.
- **Smooth micro-motion (`0.25s` transitions)**: Apply smooth CSS transitions (`transition: all 0.25s ease` on SVG positions/opacity/highlights) so pointers slide cleanly across memory cells and active blocks glow smoothly instead of snapping harshly. Never add heavy 3D/particle gimmicks.
- **Top-right safe zone**: ALWAYS put `pr-10` on the widget's top header/control bar so titles, scores, or buttons NEVER collide with Antigravity's floating top-right expand button (`↗`).
- **Real math only (no faked curves)**: Any mathematical plot MUST compute `mapX(x)` / `mapY(y)` in JavaScript, sample the true function `f(x)` across 80+ points, and derive every point, drop-line, and tangent/secant intersection from exact equations—never hand-code guessed Bézier curves or floating dots!
- **Smart interactivity (Auto-Play + Zoom + Custom Input)**:
  - Multi-step diagrams include `← 上一步` / `下一步 →` **plus** a `▶ 播放 / ⏸ 暂停` button (~1s/step) and a synced live formula readout strip underneath.
  - Dense convergence/detail plots include a `🔍 局部放大` toggle when points crowd together.
  - Calculation/method labs include a compact custom-input box or slider so the learner can test **their own homework numbers** and watch both the diagram and step-by-step math update live.
- **Consistent semantic color coding** (works in both light & dark themes via semantic CSS tokens):
  - Source / Input / Active control / Curve: `var(--primary)`
  - Destination / Match / True root / Success: `var(--success)`
  - Tangent / Carry / Intermediate / Sign bit: `var(--warning)` or `var(--accent)`
  - Mismatch / Error / Overflow / Blow-up trap: `var(--error)`
  - Inactive / Past step / Gridline: `var(--border)` with `opacity: 0.4`

---

## Pattern 8: Mathematically Computed Function / Numerical-Method Lab
Best for: Newton's method, bisection, secant method, fixed-point iteration, Taylor approximation, derivatives/integrals, probability curves.
- Coordinate system: explicit `xMin..xMax`, `yMin..yMax`, `mapX(x)` / `mapY(y)` helpers, labeled x/y axes, numeric ticks, subtle gridlines.
- Curve & geometry: true sampled `<polyline>` of `f(x)`, exact point `(p_n, f(p_n))` guaranteed to sit on the curve, exact tangent segment from `(p_n, f(p_n))` to `(p_{n+1}, 0)` with directional arrowhead, and explicit coordinate + slope labels.
- Interactive controls:
  1. `← 上一步` / `下一步 →` + **`▶ 播放 / ⏸ 暂停`** auto-play (`Step 0: 选初值 p₀` → `Step 1: 找点 (p₀, f(p₀))` → `Step 2: 沿切线滑到 p₁` → `Step 3: 重复到 p₂`) — never tangle all iterations on screen before the student steps/plays!
  2. **`🔍 局部放大`** button to zoom smoothly into the tight convergence zone around the root whenever `p₁`, `p₂`, and the true root sit close together.
  3. **`初值 p₀` slider / custom input** (plus `翻车反例` button) so the student can plug in their own homework values and feel why `f'(p₀) = 0` sends the horizontal tangent to infinity!
  4. Live synced **formula readout bar** right below the SVG (`当前公式代入 + 误差变化`) so every visual arrow matches one exact equation.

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

## Pattern 4: Clickable Scored Quiz Card (`随堂检查` — Doubled Dynamic Size, Radio & Bit-Toggle Modes)
Best for: thorough end-of-lesson objective checks (`4–15` questions dynamically scaled to lesson density), flag-prediction drills (`CF/OF/SF/ZF/PF/AF`), and verification re-tests (`2` fresh variants per diagnosed weak concept).
- Layout:
  - **Top bar (with `pr-10` safe zone)**: compact wrapping `Q1..QN` question pills (showing answered / `✓` / `✗` state) + live total score readout (`已答 X/N · 得分 Y/Z`).
  - **Radio mode**: compact question stem + horizontal pill options (radio-like buttons) per question.
  - **Flag-toggle mode**: clickable `0` / `1` toggle pills for `CF`, `OF`, `SF`, `ZF`, `PF`, `AF` so the learner never has to type out 6 flag strings by hand.
  - Bottom bar: `← 上一题` / `下一题 →`, primary `提交批改本题` (or `全部交卷批改`), and `重置` button.
- Behavior:
  - Clicking `提交批改` grades locally, marks each `✓` / `✗` inline, renders a compact visual verification strip + crisp reason under any missed item (highlighting key traps/errors in `var(--error)` red).
  - **Auto-Diagnosis Bridge (for Heavy Misses `< 60%` or `≥ 2` mistakes)**: Each question carries a hidden `conceptTag` (e.g., `有符号溢出 OF`, `低4位半进位 AF`). Once graded, if the score is below 60% (or ≥ 2 items missed), show a warm highlighted banner listing the inferred weak concepts + a 1-click **`复制错题诊断发给老师`** button (copying a short summary like `本次测验得分 4/10，错题涉及：OF 有符号溢出、AF 半进位，请帮我重新讲解并出复测题`), so the user can trigger the AI tutor's full Re-Teaching → Verification loop in one click!
  - **Dynamic Pagination**: Always use compact `Q1 / Q2 / ... / QN` tab pills (`flex-wrap`) with `上一题 / 下一题` buttons so even `8–15` questions render one crisp question at a time and stay strictly `<= 450px` tall without nested scrolling.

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

