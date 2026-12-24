# Responsive: design it, then prove it

Every direction is designed for phone, tablet and desktop from the start, and every screen size gets checked in a
real browser with a CLI. A layout that only works at 1440 isn't a direction yet.

This file is for the web. A native mobile or desktop app uses [native.md](native.md) instead.

## The viewport matrix

| Name | Size (CSS px) | Stands for | When |
|---|---|---|---|
| `min` | 320×640 | a 1280 window zoomed to 400%, the smallest phones | always: overflow check only |
| `xs` | 360×740 | small Android, the narrowest common phone | always |
| `phone` | 390×844 | iPhone 13–16, the main mobile target | always |
| `phone-land` | 844×390 | phone held sideways: short height, sticky headers eat the screen | flows, forms, anything with a fixed header or full-height hero |
| `tablet` | 768×1024 | iPad portrait, where most layouts break between the two | always |
| `laptop` | 1280×800 | small laptop | always |
| `desktop` | 1440×900 | the main desktop target | always |
| `wide` | 1920×1080 | big monitor: line lengths and empty edges | landing pages, dashboards |

If the repo or `DESIGN.md` defines its own breakpoints (Tailwind `screens`, CSS custom media), also check 1 px on
either side of each one (for Tailwind `md`: 767 and 768). Breaks hide at the edges, not in the middle.
If the brief says the audience is mostly on phones (intake Q2 or Q6), the phone is the primary design and desktop is the adaptation.

## While designing (steps 2–4)

- Each direction says how its macrostructure **reflows**: what stacks, what collapses into a menu or sheet, what
  becomes a horizontal scroller, what gets hidden on phones (and whether that content is really optional).
  One line per direction in the Artifact: "Phone: nav → bottom sheet, 3-col grid → 1 col, table → cards".
- Mock-ups use real media queries or container queries, not separate hand-drawn phone versions. Render each one in
  an `<iframe>` sized to the viewport (see [artifact-mockups.md](artifact-mockups.md)), because a phone frame drawn
  with CSS inside a 1440 page never fires a `max-width` query.
- Type scales with `clamp()`, never a fixed desktop size squeezed down. Body text stays at least 16 px on phones.
- Design the touch version on purpose: hit areas at least 44×44 px with 8 px between them, primary action within
  thumb reach on phones, nothing that only appears on hover.

## While building (step 6)

Mobile-first CSS (`min-width` queries upward), using the repo's breakpoints and tokens. Check these as you go:

- `min-width: 0` on flex and grid children that hold text, and `overflow-wrap: anywhere` on long strings (URLs, emails, IDs).
- `100dvh` / `100svh` instead of `100vh`, and `env(safe-area-inset-*)` for anything fixed to the screen edge.
- Inputs at `font-size: 16px` or more, so iOS doesn't zoom on focus. The right `type` and `inputmode` on each.
- Images with `width`/`height` or `aspect-ratio` (no layout shift), `srcset`/`sizes` or the framework's image component.
- A component that sits in more than one place (card, table, form) responds to its **container** (`@container`), not the
  window. Only the page shell uses the viewport.
- With no repo breakpoints, put one where the content stops fitting (a label wraps, a column crushes), not at a device width.
- A fixed bottom bar or composer stays above the phone keyboard: `interactive-widget=resizes-content` for Android,
  `visualViewport` for iOS.
- Tables on phones: stack each row so its key values (name, amount, status) show without scrolling. Use a scroll container
  with a visible edge only for wide comparison tables, with the name column pinned. The page itself never scrolls sideways.
- Load `mobile-native` when it's a web app people will use on a phone (tap highlight, sticky hover, pull-to-refresh, notch).

## Verify with a CLI (steps 3 and 8)

Pick the browser tool by `lean-flow` → `references/cli.md` §0 (the user's choice, then the repo's, then what's
installed, else ask once). Load that tool's own skill for anything beyond the commands below. Screenshots go in the
session scratchpad, never the repo. Name them `<page>-<viewport>.png`.

### playwright-cli

```bash
playwright-cli open http://localhost:3000/pricing
playwright-cli resize 390 844
playwright-cli screenshot --full-page --filename=$SCRATCH/pricing-phone.png
playwright-cli eval "() => ({ sw: document.documentElement.scrollWidth, cw: document.documentElement.clientWidth })"
playwright-cli console              # errors since the page loaded
# repeat resize → screenshot → eval for each viewport in the matrix
playwright-cli close
```

For a true mobile check (touch events, mobile user agent, device pixel ratio), also open a session with
`playwright-cli open --device="iPhone 15" <url>` (or `--mobile`), since `resize` only changes the window size.

### agent-browser

```bash
agent-browser skills get core       # once per session: the installed version's command guide
agent-browser open http://localhost:3000/pricing
agent-browser set viewport 390 844
agent-browser screenshot --full $SCRATCH/pricing-phone.png
agent-browser eval "JSON.stringify({ sw: document.documentElement.scrollWidth, cw: document.documentElement.clientWidth })"
# repeat set viewport → screenshot → eval for each viewport in the matrix
agent-browser set device "iPhone 16"   # true mobile emulation; an unknown name prints the supported list
agent-browser close
```

Other tools (Claude in Chrome, Chrome DevTools MCP, the repo's Playwright suite) run the same checks with their own
commands. For a repo with a Playwright suite, a `projects` entry per viewport keeps the checks as tests.

### What to check at every viewport

Run this once per viewport. It returns only the problems, so an empty list is a pass. `playwright-cli eval` takes
the function as it is; `agent-browser eval` takes an expression, so wrap it and call it: `agent-browser eval "(<function>)()"`.
If every result is empty, check that the page loaded (`location.href`): browsers often block `file://`, so serve
mock-up files over `localhost` (`npx serve`, `python -m http.server`).

```js
() => {
  const de = document.documentElement, issues = [];
  if (de.scrollWidth > de.clientWidth) issues.push(`horizontal scroll: ${de.scrollWidth} > ${de.clientWidth}`);
  // with device emulation an overflowing page widens the layout viewport instead (the phone zooms out)
  if (screen.width < 768 && innerWidth > screen.width) issues.push(`page wider than the screen: ${innerWidth} > ${screen.width}`);
  for (const el of document.querySelectorAll('body *')) {
    const r = el.getBoundingClientRect();
    if (r.width && r.right > de.clientWidth + 1) issues.push(`overflows right: ${el.tagName.toLowerCase()}.${[...el.classList].join('.')}`);
  }
  if (innerWidth < 768) for (const el of document.querySelectorAll('a, button, input, select, textarea, [role=button]')) {
    const r = el.getBoundingClientRect();
    if (r.width && r.height && (r.width < 44 || r.height < 44)) issues.push(`small tap target ${Math.round(r.width)}×${Math.round(r.height)}: ${el.textContent.trim().slice(0, 30) || el.tagName}`);
    if (el.matches('input, select, textarea') && parseFloat(getComputedStyle(el).fontSize) < 16) issues.push(`input under 16px (iOS zoom): ${el.name || el.id}`);
  }
  return [...new Set(issues)].slice(0, 30);
}
```

Inline links in body text can fall under 44 px and still be fine; judge those by eye. Then **look at the screenshot**,
because the script can't see these:

- Text that's clipped, overlapping, or wrapped into one-word lines; headings that break badly (`text-wrap: balance`).
- Navigation: the menu opens, closes, traps focus and can be reached with the thumb. Open it and screenshot it.
- Sticky and fixed elements: how much screen they take at `phone-land`, and whether they cover content or the keyboard.
- Line length on `wide`: body text about 60–75 characters, no tiny island in a sea of empty space.
- Images: cropped where it matters (faces, products), not stretched, not huge downloads on phones.
- The one action from the brief: visible without scrolling on `phone`, or one obvious scroll away.
- Interactive states: open each dialog, dropdown, sheet and toast at `phone` too. They break more often than pages.

Fix what fails and re-check that viewport. Report it as a small table (viewport × pass / what failed / fixed) and
attach the `phone` and `desktop` screenshots. If no browser tool can run, say so and list the viewports that weren't checked.
