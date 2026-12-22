# Workout OS Design System

## Direction

Workout OS is an iPhone-first training console. The interface reads like an
instrument panel: rectilinear panels, hairline borders, monospaced numerals,
and one signal color reserved for the next action and for completion. It is
dark-first because it is used under gym lighting, with a matching light theme.

The first viewport is the active workout. Visual polish must never slow down
set entry or hide the next action.

## Visual Principles

1. Every corner is square. No rounded cards, pills, or circular controls.
2. Structure comes from 1px borders and panels, not shadows, gradients, or blur.
3. Numbers are the content: weights, repetitions, RPE, and timers use the
   monospaced stack with tabular figures and carry the visual emphasis.
4. One signal color (lime) means "act here" or "done". Amber marks cautions and
   red marks regressions. Never use the signal color for decoration.
5. Selected-but-not-primary states (segmented controls, RPE choice) invert to
   the text color instead of using the signal color.
6. Controls are at least 44px tall and reachable with one hand.
7. Do not use decorative gradients, glow effects, oversized heroes, or
   illustration-led empty states.

## Color Tokens

### Dark (primary)

- Background: #0c0d0e
- Panel: #141618
- Raised panel: #1c1f22
- Border: #2a2e33
- Soft border: #1f2226
- Strong border: #6a717a
- Primary text: #f2f3f1
- Secondary text: #a3a8ae
- Tertiary text: #7c828a (never on the raised panel)
- Signal fill: #c6f135 with #0c0d0e text
- Signal text and lines: #c6f135
- Signal tint: #1b210b
- Caution: #ffb020
- Regression: #ff6b57

### Light

- Background: #f4f5f2
- Panel: #ffffff
- Raised panel: #e9ebe7
- Border: #d3d7d1
- Soft border: #e3e6e1
- Strong border: #8d948c
- Primary text: #0e1011
- Secondary text: #4b5156
- Tertiary text: #666c72 (never on the raised panel)
- Signal fill: #c6f135 with #0c0d0e text and a #496600 border
- Signal text and lines: #496600
- Signal tint: #edf5cc
- Caution: #8a5a00
- Regression: #b3261e

All text meets 4.5:1 against its background. Borders that carry meaning
(inputs, unchecked controls, the target band) use the strong border.

## Typography

- Text: `-apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", system-ui,
  sans-serif`
- Numerals and Latin labels: `ui-monospace, "SF Mono", SFMono-Regular, Menlo,
  Consolas, monospace`

No web fonts. Korean glyphs inside monospaced spans fall back to the text stack.

- Screen title: 22px / 700 / 1.27
- Section title: 18px / 700
- Row title: 15px / 600
- Body: 15px / 400 / 1.4, notes 13px, captions 11-12px
- Stepper readout: 46px / 600 monospaced
- Stat readout: 24px / 600 monospaced
- Labels above readouts: 11px / 700, Latin labels in monospaced with 0.08em
  tracking

Use weight, size, and whitespace for hierarchy. Never scale text with viewport
width.

## Shape And Depth

- Radius: 0 everywhere.
- Panels: 1px border on the panel color. No drop shadows, no backdrop blur.
- Rows inside a panel are separated by 1px borders.
- Status markers (sync, legend, chart points) are squares.
- Icons are 24px-grid line icons with square caps and miter joins.

## App Icon

- `src/icon.svg` is the source: a barbell on the dark background, with a
  primary-text bar and signal-colored plates. Keep it square; iOS applies its
  own corner mask.
- iOS ignores SVG for the home screen, so `src/icons/` holds PNG renders:
  `apple-touch-icon.png` (180px) and `icon-192.png` / `icon-512.png` for the
  manifest. Re-render all three whenever the SVG changes, for example with
  `qlmanage -t -s <size> -o <dir> src/icon.svg`.

## Core Components

### Top Bar

Fixed, 52px plus the top safe area. Default: the WORKOUT wordmark, today's date,
and the sync button. During an active workout on the Today tab it shows elapsed
time and the "finish workout" button instead; sync state collapses to its dot.

### Dock

One fixed stack at the bottom, in this order: rest timer, primary action, tab
bar. The primary action is always in the same thumb position and changes with
the state of the day:

- before the session: start workout;
- during the session: complete the selected set (or cardio item);
- on an already completed set: continue to the next incomplete set or item;
- when everything is complete: finish workout.

Undoing a completed set is a text button in the focus panel, never the primary
action.

Scrollable content reserves the measured dock height so nothing hides behind it.

### Today, Before The Session

Title block (phase, provenance, title, focus), a four-cell readout strip
(minutes, strength sets, cardio minutes, items), a stale-plan caution when the
plan is not dated today, the readiness control, the first plan assumption, and
the program list. Long coaching text is clamped and expands on tap.

### Readiness Control

A three-option segmented control for good, normal, and tired. The selected
option inverts to the text color.

### Focus Panel (Active Workout)

Only one exercise is open at a time. It shows:

- index, muscle group, set position, name, prescription, and prescribed rest;
- the technique cue, clamped to two lines and expandable;
- the warmup prescription;
- a set strip: one cell per set with its recorded load, repetitions, and RPE.
  Completed cells carry a check, the selected cell carries the signal border.
  Tapping a cell selects that set for editing;
- two stepper readouts for the selected set, load (±2.5 kg or ±5 lb) and
  repetitions (±1). The readout itself is a text field for values the steps
  cannot reach. From an empty repetition field, plus jumps to the top of the
  target range and minus to the bottom;
- an RPE scale of seven buttons (6, 7, 7.5, 8, 8.5, 9, 10). RPE is never
  pre-selected: it must be the value actually felt.

Completing a set starts that exercise's rest timer and advances to the next
incomplete set, then to the next incomplete item. Cardio uses the same panel
with a minutes stepper, optional distance and heart-rate fields, and an RPE
scale of 2-8.

### Queue

Below the focus panel, every exercise and cardio item of the session is one
row with its state (check, signal marker for the open item, or index), a
one-line result or prescription, and completed/total sets. Tapping a row opens
it in the focus panel, so exercises can be done out of order.

### Session Progress

A segmented strip under the top bar, one segment per set and cardio item.
Completed segments use the signal color; color is paired with the "n / total"
caption.

### Rest Timer

The top row of the dock while active: remaining time, total, a depleting
progress line, add 30 seconds, pause or resume, and dismiss.

### Workout History

The history view is a comparison surface, not a list of filenames. Each session
summary shows working-set count, tonnage, average set RPE, and a compact muscle
distribution before expansion. Warmups never inflate working-set totals.

Expanded sessions use one stable four-column set table: set, load, reps, and
RPE. Keep session RPE, set-average RPE, duration, and unrecorded values
explicitly distinct. RPE uses a square marker plus its numeric value so meaning
survives without color.

### Bottom Navigation

Four tabs: Today, History, Progress, and Settings. Respect the bottom safe
area. The active tab uses primary text and a signal-colored top edge; inactive
tabs use secondary text.

### Progress View

The progress view answers three decisions in the order they recur:

1. Training volume: latest 7 days against the weekly average of the previous
   3 weeks (sessions, working sets, adherence, cardio), plus direct working
   sets per muscle group as a block meter where one cell is one set. Cells
   inside the 8-12 set target are outlined, completed sets are filled, and a
   caution-colored tick marks the previous weekly average. While today's
   session is unfinished, the 7-day window ends yesterday.
2. Per-exercise progression: one row per exercise id, grouped by the session
   it was last trained in. Show the latest working sets in the machine's own
   unit (lb stays lb), the previous session for comparison, a status tag
   (증량, 반복 증가, 유지, 반복 감소, 정체, 감량, 기준선) with a glyph so status
   never depends on color, and a 6-week estimated 1RM sparkline compared in kg.
3. Body composition: one row per metric in real units (kg, %), never an index
   that mixes units. Each metric has a minimum y-span near measurement noise
   so small fluctuations read as flat, labelled scale endpoints, the change
   since the previous and first measurement in range, and a same-direction run
   only when 3 or more measurements agree. Multi-month gaps are dashed.

Charts are inline SVG plus HTML markers using the color tokens, so they follow
light and dark mode without redraws. Values and labels always appear as text
outside the chart.

## Responsive Behavior

- Primary target: 375-430px wide iPhone screens.
- Minimum supported width: 320px.
- Keep set-entry columns stable with explicit grid tracks. The set strip shows
  at most four cells per row.
- At 760px and above, use a centered 720px content column; the dock matches it.
- Never scale text with viewport width.
- Respect env(safe-area-inset-top) and env(safe-area-inset-bottom).

## Accessibility

- Minimum touch target: 44x44px.
- Visible keyboard focus outline in the signal text color.
- Every icon-only control needs an accessible label and tooltip.
- Do not encode completion, sync state, or warnings with color alone.
- Numeric inputs use decimal or numeric input modes as appropriate.
- Respect prefers-reduced-motion and prefers-color-scheme.

## Product Copy

- Product-facing copy is concise Korean.
- Use observable language: "지난 3회 기록", "목표 RPE", "파일에 저장됨".
- Avoid medical conclusions and motivational filler.
- Codex recommendations must identify assumptions when profile, equipment, or
  workout history is incomplete.
