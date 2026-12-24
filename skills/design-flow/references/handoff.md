# Build, polish, verify

Only after the user has picked a direction and `DESIGN.md` is locked.

## 6. Build: `frontend-design` + the repo

- Port the chosen mock-up into the repo's own stack, tokens and components (shadcn primitives, Tailwind theme, CSS
  variables). Don't paste the mock-up's HTML wholesale.
- **Stack and styling:** an existing repo keeps what it has, never switched. A new project uses the intake Q8 answer
  and maps the `DESIGN.md` tokens into it: Tailwind v4 in `@theme` (hallmark's `export-formats.md` § Tailwind v4,
  which covers the `--spacing-*` trap), vanilla CSS as custom properties in `tokens.css` with `@layer`, NativeWind in
  its Tailwind theme, React Native `StyleSheet` / Unistyles in one theme object, SwiftUI / Compose / Flutter in the
  platform's theme (asset colours, `MaterialTheme`, `ThemeData`). Same tokens, the platform's own place for them.
- Build the states with the screen, not after it: [states.md](states.md) § While building.
- Every colour, radius and font comes from the `DESIGN.md` tokens, never a raw hex in a component.
- Mobile-first, with the repo's breakpoints. Follow the build checklist in [responsive.md](responsive.md) (`min-width: 0`,
  `dvh`, safe areas, 16 px inputs, image sizes, tables on phones). Check the phone layout in the browser while building,
  not only at the end.
- **Before building each component, search `modern-web-guidance`** for the platform way to do it (dialog, popover,
  table, form, custom select, view transition, scroll-driven animation): `npx -y modern-web-guidance@latest search
  "<2–5 word query>"`, then `retrieve` the match. Prefer the native feature it points to over a hand-made one or a
  new dependency, unless the repo's design system already ships that component (reuse wins).
- **Award-level brief:** build the signature moment with `awwwards` (`references/05-motion.md`, `06-stack.md`,
  `07-scroll.md`, and `08-webgl.md` only if the concept is spatial). Stay within its performance budget while building, not only at the end.
- **A 3D object from a reference image:** hand that object to `img2threejs` and drop its output into the page. The
  rest of the page is built here as usual.
- **An animated product demo in the page:** plan and build it with [product-demo.md](product-demo.md). A video file
  goes to `product-promo` instead.
- Follow the repo's architecture playbook and AGENTS.md. A repo's own rules beat this skill.
- List the files you'll create or modify before editing. Deletions need a yes.

## 7. Polish: `emil-design-eng` + `animate` + `make-interfaces-feel-better`

Go through these in order and fix what fails:
1. **Should it animate at all?** (emil's decision framework). Remove motion that has no purpose.
2. **Build each piece of motion that stays with `animate`**, one at a time (`animate-expo` for Expo / React Native). It
   runs purpose → tool → properties → curve and duration → interruption → exit, takes values from the repo's motion
   tokens, and ships `prefers-reduced-motion` and hover gating with it. On an award-level brief, the signature moment
   follows `awwwards` (`05-motion.md`) and `animate` handles the rest.
3. The make-interfaces-feel-better checklist: concentric radius, optical alignment, shadows over borders, tabular
   numbers, `text-wrap: balance`, hit areas ≥ 40 px, no `transition: all`, scale on press (use `0.97`, as emil and
   `animate` do, not its `0.96`; a repo token wins).
4. The craft checklist below. hallmark's gates already cover the rest of the small stuff (button verbs, field
   labels, empty states, tinted greys, sentence case, dark-mode accents, heading spacing), so don't repeat them here.
5. Report using emil's review format: what changed and why, in a short list.

### Craft checklist

- **Destructive actions sit apart.** Delete goes on the opposite side from Save, as a quiet text or outline button,
  never right next to the primary.
- **Long text is left-aligned.** Centre only a headline or a line that doesn't wrap. When unsure, left-align.
- **Body text is regular weight.** Bold is for headings, names and the one thing that has to stand out.
- **Text on a coloured surface is tinted to that colour,** never pure black: dark amber text on an amber warning
  banner, dark green on a success one.
- **More padding on the sides than on top and bottom** for toasts, badges, chips and buttons (12 px × 24 px, not
  16 px all round). Cap height leaves the vertical padding looking bigger than it is.
- **Number columns are right-aligned** with `tabular-nums`, so the digits line up like an invoice. Their headers are
  right-aligned too.
- **Mixed text sizes on one line align on the baseline** (`align-items: baseline`), like `$24` next to `/month`.
  Centring them makes the small text float.
- **The landing-page CTA is a little bigger than feels normal,** within hallmark's button heights and its one-primary
  rule. A tiny "Get started" under a huge headline looks hesitant.

## 8. Verify: `lean-flow`

- `lean-flow` → `references/verify-e2e.md`: typecheck, build, no console or hydration errors.
- **Native app:** run [native.md](native.md) § Verify (device × appearance × text size) instead of the viewport
  bullets below, and skip the browser-only checks (console, hydration) unless it's Electron or Tauri.
- **Every viewport in the matrix** ([responsive.md](responsive.md)): 320, 360, 390, 768, 1280, 1440, plus `phone-land` and
  `wide` when they apply, and 1 px either side of the repo's breakpoints. For each one: resize with the browser CLI,
  run the issue script, take a full-page screenshot and look at it. Open menus, dialogs and sheets at phone size too.
  Then one pass with real device emulation (`playwright-cli open --device="iPhone 15"` or `agent-browser set device`).
- **Every state the page has:** trigger it in the browser ([states.md](states.md) § Trigger every state).
- **Animated product demo:** also check every transition midpoint and the loop seam ([product-demo.md](product-demo.md) § Verify).
- Report a viewport × result table and attach the phone and desktop screenshots.
- `hallmark audit` on the result: the slop test must still pass after the port.
- **Award-level brief:** run `awwwards` → `references/15-audit.md` (measured, throttled) and
  `14-anti-patterns.md`, then score with `01-scoring.md`. Report the per-criterion score and the top three fixes. It
  isn't done while a RED anti-pattern remains or the predicted score is under 7.0.
- Compare against the chosen Artifact. Note any intentional differences.
- For an established product: run `before-after` and attach the image to the PR or message.
- Clean up servers and browsers (`lean-flow` → cleanup).
