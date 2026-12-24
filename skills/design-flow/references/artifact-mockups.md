# Mock-ups as a live Artifact

One Artifact holds every direction, so the user compares them in one place and the same URL gets updated on each round.
(Agents without an Artifact tool: write one self-contained HTML file to a scratch folder and give its path.)

## Page structure

1. **Brief**: the seven-line brief from intake.
2. **Direction switcher**: tabs or a segmented control (A / B / C) with each direction's name, plus a side-by-side "Compare" view on wide screens.
3. **For each direction**:
   - the mock-up itself at **phone (390), tablet (768) and desktop (1440)**, using real content. Render each size in
     an `<iframe srcdoc>` (or `src` to a sibling file) set to that width and scaled down with `transform: scale()` to
     fit, so the direction's real media queries fire. A phone frame drawn in CSS inside a wide page shows the desktop
     layout squeezed, not the phone layout
   - a size switcher (Phone · Tablet · Desktop · All) so the user can view one size large or all three side by side
   - for an app screen or flow: a state switcher (Filled · Empty · Error) on the key screen ([states.md](states.md))
   - the **reflow** line: what stacks, collapses or hides on phone and tablet
   - hallmark's preview bullets: macrostructure · theme (palette + type) · sections · motion
   - one line on why it fits the brief, and one line on what it trades away
4. **Light / dark toggle** if the product needs both.
5. **What happens next**: "Pick one, mix two, or tell me what to change."

## Rules

- Mock-ups are static HTML/CSS with only the motion that matters for choosing (a hover, a hero entrance). Full motion comes after the choice.
  An animated product demo shows its first frame and its beat list ([product-demo.md](product-demo.md)).
- Each direction defines its own tokens on a scoped root (`.dir-a { --paper: …; --accent: … }`), so the choices can't bleed into each other.
- Use real fonts (Google Fonts) and real copy. No lorem ipsum and no grey boxes standing in for content the brief already has.
- Run hallmark's slop test on each direction before publishing. Don't show a direction that fails it. Then check it
  against the craft checklist in [handoff.md](handoff.md) (step 7): a mock-up that centres paragraphs or puts Delete
  next to Save teaches the user the wrong design.
- Before publishing, open each direction's mock-up file with the browser CLI at 360, 390, 768 and 1440 and run the
  checks in [responsive.md](responsive.md) (no horizontal scroll, no overflow, tap targets, readable text). Look at the
  screenshots. Fix what fails first: a direction that breaks on a phone isn't ready to be chosen.
- After publishing, give the link and ask the choose question right away (SKILL.md, step 4).

## Iterating

- The user's notes go into the same file. Republish to the **same URL**, never a new one.
- Keep rejected directions in a collapsed "Earlier" section so the user can go back to one.
- Once a direction is chosen, add a "Chosen" badge and keep the page as the design record. Link to it from the PR.
