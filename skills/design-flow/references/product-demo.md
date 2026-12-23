# Animated product demo inside a page

For a looping demo of the product in a hero or feature section: an app screen that gets tapped, a filter that changes
a chart. Only when the chosen direction has one. A video file (promo, reel, social post) is `product-promo`'s job.

## Plan it before building

Write the demo as beats and show them to the user in the mock-up round:

| Beat | What happens |
|---|---|
| First frame | The strongest screen, already readable. It's also the poster, the no-script view and the reduced-motion view |
| Action | One pointer, tap or keypress on a **real control** in that screen |
| Result | The screen that action really leads to, held long enough to read |
| Return | Back to the first frame through a shape or colour the two share, so the loop has no jump |

- **One example, 4–7 s in total.** A second feature gets its own demo in its own section.
- **Link the scenes with one element:** the tapped tile grows into the next screen, the thumbnail opens into the
  gallery. A crossfade between unrelated screens is a slideshow.
- **Real screens only,** from the repo, the running app or the user's captures. With just one screenshot, move between
  two real areas of it. Never invent a screen, a number or a behaviour. Leave private data out.
- In the mock-ups (step 3), the first frame plus the beat list is enough. Build the motion after the choice.

## Build

- Reserve the media area with `aspect-ratio`, so nothing shifts while it loads. The heading, CTA and nav stay real
  HTML outside the demo, and captions sit outside the moving screen.
- One timeline drives every layer (one GSAP or Motion timeline, or CSS animations sharing one duration), not a chain
  of `setTimeout`s. That keeps the loop in sync and lets the verify step seek to any moment.
- Timing inside the demo: scene changes 480–750 ms, results held at least 1.2 s. **Only inside the demo.** The page's
  own UI keeps `animate`'s durations.
- Overshoot goes on the card or device that moves, never on the text in it.
- Pausing: hallmark's "A loop that can pause" (`references/patterns.md`) covers off-screen, reduced motion and the
  pause button. If the demo can be clicked or swiped, the user's input stops the autoplay.
- On a phone, crop to the part of the screen that matters instead of shrinking the whole window until it can't be read.
- Colours and fonts around the demo come from `DESIGN.md`. The screens keep the product's own look.

## Verify (on top of step 8)

Pause the timeline and seek to each moment, then screenshot and look, at 390 and 1440:
1. the first frame, before scripts run
2. the **midpoint of every transition**: clipping, overlapping text, blurry crops
3. each held result: readable at that size
4. the **loop seam**: the last frame next to the first one, no jump
5. reduced motion on: a readable still, nothing moving

Then let it play through twice in the browser. Stills don't show stutter, so if it was only checked as stills, say so.
