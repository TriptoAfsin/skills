---
name: design-flow
description: Run a UI design from brief to shipped code in a fixed order - ask intake questions one at a time, mock up two or three distinct directions as a live Artifact, let the user choose, lock the chosen system into DESIGN.md, then build, polish and verify. Every direction is designed for phone, tablet and desktop, and each screen size (320 to 1920) is checked in a real browser with playwright-cli, agent-browser or the user's browser tool. Orchestrates hallmark first (direction, anti-slop, DESIGN.md; auto-installed), frontend-design and modern-web-guidance (implementation), emil-design-eng, animate and make-interfaces-feel-better (polish and motion), plus awwwards (award-level sites) and img2threejs (3D objects) when needed. Use when designing or redesigning a page, screen, flow, landing page, dashboard or component, when the user says "design", "mock up", "prototype", "redesign", "make it look good", "make it responsive" or "fix it on mobile", before writing any new UI, or when the user asks to update this skill.
metadata:
  version: "1.8.0"
---

# design-flow

Nothing reaches the codebase until the user has seen it and picked it. The order is fixed:

| # | Step | Uses | Details |
|---|---|---|---|
| 0 | Pre-flight: what already exists | the repo | below |
| 1 | Intake, **one question at a time** | question UI | [references/intake.md](references/intake.md) |
| 2 | Two or three distinct directions | `hallmark` (+ `hallmark study` for references) | below |
| 3 | Mock-ups as one live Artifact | Artifact tool | [references/artifact-mockups.md](references/artifact-mockups.md) |
| 4 | The user chooses, then iterate on the same Artifact | question UI | below |
| 5 | Lock the system into `DESIGN.md` | `hallmark` "lock the system" | below |
| 6–8 | Build → polish → verify | `frontend-design`, `modern-web-guidance`, `emil-design-eng`, `animate`, `make-interfaces-feel-better`, `lean-flow` (+ `awwwards`, `img2threejs` when the brief calls for them) | [references/handoff.md](references/handoff.md) |
| 2–8 | Responsive: phone, tablet, desktop in every step, checked with a browser CLI | `playwright-cli` / `agent-browser` / the user's tool | [references/responsive.md](references/responsive.md) |
| 2–8 | Native mobile or desktop app: device matrix, platform conventions, simulator and emulator checks (replaces the browser matrix) | `adb`, `xcrun simctl`, EAS Simulator, `agent-browser` for Electron | [references/native.md](references/native.md) |
| 3–8 | States: loading, empty, error, repeat clicks, keyboard. Shown in app mock-ups, built, then triggered in the browser | `playwright-cli` / `agent-browser` | [references/states.md](references/states.md) |
| 3–8 | Animated product demo in a hero or section (only when the direction has one): beats, build, loop checks | `animate`, `hallmark` | [references/product-demo.md](references/product-demo.md) |

## Skills it hands off to: check, install if missing

**`hallmark` is the first choice** for directions, the slop test, `study`, `redesign`, `audit` and locking
`DESIGN.md`. Prefer it over any other design skill that's installed. Before step 2, check that each handoff skill is
installed (`npx skills ls -g`, or look in the agent's skills folder). If one is missing, install it from its official
source before using it, and say so in one line:

| Skill | Step | Install |
|---|---|---|
| `hallmark` (required) | 2, 5, 8 | `npx skills add nutlope/hallmark -g -y` |
| `frontend-design` | 6 | `npx skills add anthropics/skills --skill frontend-design -g -y` |
| `modern-web-guidance` | 6 | `npx skills add GoogleChrome/modern-web-guidance -g -y` |
| `emil-design-eng` | 7 | `npx skills add emilkowalski/skill -g -y` |
| `animate` | 7 | `npx skills add emilkowalski/skills --skill animate -g -y` (Expo / React Native: `--skill animate-expo`) |
| `make-interfaces-feel-better` | 7 | `npx skills add jakubkrehel/make-interfaces-feel-better -g -y` |
| `lean-flow` | 8 | `npx skills add TriptoAfsin/skills --skill lean-flow -g -y` |

A skill installed in the middle of a session may only load in the next one. If it isn't available yet, read its
`SKILL.md` from the install folder and follow it directly. If an install fails (offline, blocked), say so and carry
on with the step by hand, but never skip hallmark's slop test.

### Optional handoffs: only when the brief calls for them

| Skill | When | Install (only when it's needed) |
|---|---|---|
| `awwwards` | Intake Q4 answered "Award-level showcase" | `npx skills add SandroHub013/awwwards-skill -g -y` |
| `img2threejs` | The chosen direction needs a 3D object rebuilt from a reference image (a product hero, a mascot) | `npx --yes img2threejs@latest install` |
| `table-behaviors`, `data-formatting`, `date-craft`, `focus-flow`, `interaction-states` | Spreadsheet-like grids, several locales, date ranges, keyboard-heavy apps, scanning old code for dead controls | [references/states.md](references/states.md) § Optional specialists |

- **`awwwards`** brings its concept statement and **one signature moment** into step 2 (each direction names its
  signature moment, with its phone and reduced-motion versions), its stack and scroll guidance into step 6, and its
  performance budget, anti-pattern list and self-score into step 8. hallmark still owns the directions, the tokens
  and the slop test. When the two disagree, hallmark's restraint wins everywhere except the one signature moment.
- **`img2threejs`** builds only that one object, in step 6, after the choice. The direction's mock-up uses a still of
  the reference image as a stand-in. Don't use it for abstract backgrounds or shader effects; those stay in the build.

## Not this skill: cleaning up an existing screen

If the user only wants an existing AI-looking screen cleaned up, keeping its layout and content ("unslop this", "it
looks vibecoded", "polish this page") and doesn't want new directions, don't run this flow. Use `unslop` instead. For
the copy alone (eyebrows, badges, redundant captions), tell the user to run `/unslop-ui`, which only they can start.
Say which one you picked in one line. A redesign, a new screen or a request for options stays here.

## 0. Pre-flight

Look before asking: `DESIGN.md` / `design.md`, a tokens or theme file, `components.json` (shadcn), existing pages, brand assets.
- **An established product with a design system:** that system is fixed. Directions differ in layout, hierarchy and
  motion, not in palette or fonts, and the work counts as a `hallmark redesign` within the existing implementation.
- **Greenfield:** everything is open, including the stack and styling. Ask intake Q8 (web: vanilla CSS, Tailwind or other;
  mobile and desktop: their frameworks) rather than letting the mock-ups' plain CSS decide by default.
Tell the user in one line what you found, so they don't get asked about things the repo already answers.

## 2. Directions

Follow hallmark's design flow (genre → macrostructure → theme → slop test) to produce **two or three directions that
differ on at least two axes** (macrostructure, tone, palette, type). Three near-identical variants waste the step.
If the user gave a URL or screenshot, run `hallmark study` on it first and make one direction from its DNA.
Label each direction with hallmark's preview bullets (macrostructure, theme, sections, motion) plus one **reflow** line:
what stacks, collapses or hides on phone and tablet ([references/responsive.md](references/responsive.md)).

## 4. Choose

Ask with the question UI: one option per direction (recommended first, with the reason), plus "Mix: …" as an option
when two directions have parts worth combining. The user's notes on an option are instructions: apply them, republish
the **same** Artifact URL, and ask again. Stop iterating after two rounds without convergence and ask which single thing is still wrong.

## 5. Lock

Write the chosen system to `DESIGN.md` (hallmark's `design-md.md` format: tokens, type scale, voice, components,
do/don't). If `DESIGN.md` already exists, propose the diff and apply it only on a yes.

## Rules

- **Intake questions: one per question-UI call, recommended option first. Never bundle them**, even though hallmark's
  own gate bundles three. Skip any question the repo or brief already answers. "Go ahead" means infer the rest and say what you picked.
- Mock-ups use **real content** from the brief or repo, never lorem ipsum.
- Never edit code before step 4 has a choice. Before editing, list the files you'll create or modify (hallmark's safety rail). Deletions need a yes.
- **Native apps** (Expo / React Native, SwiftUI, Compose, Flutter, Electron, Tauri, native desktop) use the device
  matrix and checks in [references/native.md](references/native.md) wherever this file says viewport or browser.
- **Responsive is part of the design, not a final check.** Each direction is mocked up at phone, tablet and desktop,
  and the mock-ups are rendered with a browser CLI at those sizes before the Artifact is published (step 3). After the
  build, the full viewport matrix is checked at step 8. Never call a design done with an unchecked viewport, and if no
  browser tool can run, say which viewports weren't checked.
- **A design is checked in use, not only at rest.** Trigger each state the page has ([references/states.md](references/states.md)) before calling it done.
- For established products, finish with a `before-after` image.

## Updating this skill

This file has a `metadata.version`. When the user asks to update the skill, or a step here refers to something that
doesn't exist any more, run `npx skills update design-flow -g -y` (installed per project: `-p` instead of `-g`), then
read the new `SKILL.md` and go on with it. Changes load fully in the next session.
