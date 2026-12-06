# Build, polish, verify

Only after the user has picked a direction and `DESIGN.md` is locked.

## 6. Build: `frontend-design` + the repo

- Port the chosen mock-up into the repo's own stack, tokens and components (shadcn primitives, Tailwind theme, CSS
  variables). Don't paste the mock-up's HTML wholesale.
- Every colour, radius and font comes from the `DESIGN.md` tokens, never a raw hex in a component.
- Mobile-first, with the repo's breakpoints. Follow the build checklist in [responsive.md](responsive.md) (`min-width: 0`,
  `dvh`, safe areas, 16 px inputs, image sizes, tables on phones). Check the phone layout in the browser while building,
  not only at the end.
- Follow the repo's architecture playbook and AGENTS.md. A repo's own rules beat this skill.
- List the files you'll create or modify before editing. Deletions need a yes.

## 7. Polish: `emil-design-eng` + `make-interfaces-feel-better`

Go through these in order and fix what fails:
1. **Should it animate at all?** (emil's decision framework). Remove motion that has no purpose.
2. Motion that stays: purpose → easing → duration, interruptible (CSS transitions over keyframes), `prefers-reduced-motion` respected, never animating from `scale(0)`.
3. The make-interfaces-feel-better checklist: concentric radius, optical alignment, shadows over borders, tabular
   numbers, `text-wrap: balance`, hit areas ≥ 40 px, no `transition: all`, scale on press.
4. Report using emil's review format: what changed and why, in a short list.

## 8. Verify: `lean-flow`

- `lean-flow` → `references/verify-e2e.md`: typecheck, build, no console or hydration errors.
- **Every viewport in the matrix** ([responsive.md](responsive.md)): 360, 390, 768, 1280, 1440, plus `phone-land` and
  `wide` when they apply, and 1 px either side of the repo's breakpoints. For each one: resize with the browser CLI,
  run the issue script, take a full-page screenshot and look at it. Open menus, dialogs and sheets at phone size too.
  Then one pass with real device emulation (`playwright-cli open --device="iPhone 15"` or `agent-browser set device`).
- Report a viewport × result table and attach the phone and desktop screenshots.
- `hallmark audit` on the result: the slop test must still pass after the port.
- Compare against the chosen Artifact. Note any intentional differences.
- For an established product: run `before-after` and attach the image to the PR or message.
- Clean up servers and browsers (`lean-flow` → cleanup).
