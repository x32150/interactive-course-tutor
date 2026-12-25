# Interactive Widget Patterns

Use these patterns when building inline HTML widgets for `interactive-course-tutor`. Always follow the `generative_ui` skill constraints (transparent body, semantic CSS tokens, `<= 450px` inline height, min `12px` font size, no nested scroll containers).

## Pattern A: Step-by-Step Walkthrough Bar
Best for: derivations, instruction cycles, address multiplexing, decoding sequences, memory read/write timing.
- Controls: `上一步` / `下一步` buttons + step indicator (`1 / 4`) + clickable step dots.
- Visual: SVG or structured block diagram where only the active stage uses `--primary` stroke/accent and inactive stages dim to `opacity: 0.4`.
- Bottom 1-line caption updates per step with plain Chinese wording.

## Pattern B: Interactive Switch / Bit Toggle Lab
Best for: decoders, multiplexers, bank selection (`A17/A16`), logic gates, control signals, truth tables.
- Controls: clickable `0` / `1` bit pills or row selector buttons.
- Visual: live-highlighted signal path + active component/chip bank lit up (`--success` / `--primary`) while unselected paths show `休眠` / dimmed.
- Readout: shows resulting binary/hex address range or output value dynamically.

## Pattern C: Focus Highlight & Layer Inspector
Best for: complex textbook diagrams (CPU datapath, RAM internal organization, cache structure).
- Controls: compact pill buttons (`全部` / `地址` / `数据` / `控制` or equivalent domain layers).
- Visual: clicking a layer highlights matching wires/blocks and dims everything else (`opacity: 0.3`).
- Optional term strip: hovering or clicking a label shows a 1-line plain Chinese explanation of that abbreviation (e.g., `RAS̅ = 行地址选通`).

## Pattern D: Guided Hint Ladder + Self-Check
Best for: tutorial/homework problems, numeric calculations, chip counts, address ranges.
- Controls:
  1. Compact numeric/choice inputs + `核对` button with targeted feedback (point out the specific mistake instead of just "错误").
  2. Two-step hint buttons: `提示 1` (direction/analogy) → `提示 2` (exact formula/place to look).
  3. `查看解析` toggle (hidden by default) showing step-by-step calculation + slide page citation.
- Keep the hint/solution box concise (`3–5` lines max) so expanding it never blows past the inline height cap.

## Pattern E: Interactive Calculator / Formula Explorer
Best for: capacity math ($2^n \times w$), memory expansion, address-range subtraction (`End - Start + 1`), CPI/speedup, IEEE 754 fields.
- Controls: sliders or dropdowns for key parameters (e.g., chip size, bus width, address bits).
- Visual: live breakdown bar showing how each parameter maps to the final formula step-by-step.
