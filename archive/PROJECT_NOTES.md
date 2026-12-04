# Animation Studio Homepage — Build Notes & Handoff

A reusable record of how this project was built: the brief, the constraints, the
design/animation system, and the reasoning behind each decision. Use it as a
starting brief when recreating this on another account or model.

---

## 1. The brief (what the user asked for, in order)

1. "Replicate thelinestudio.com homepage with all its animations — home page only."
2. Add the site's scroll animations (asked me to first name the ones I could discern).
3. Add a hero cover **video** (Solarpunk loop), autoplay, no click-to-play.
4. Fix nav legibility over the video; remove the click-to-play; keep video rolling.
5. Remove the rotating "SHOWREEL 2025" badge.
6. Fill the image slots with the uploaded artwork.
7. Add a soothing **background sound** — evolved through: flowing water → (not sea) →
   babbling brook → finally a **wordless slow singing pad** (what stuck).
8. Replace the "Ambient on/off" text with a **speaker icon**.
9. Remove "Let's Talk"; move nav to the side; **nav text recolors per section** to stay legible.
10. Extend recoloring to **per-section accent colors** (not just black/white).
11. Add a **page-transition animation** like the reference; build a **demo page** to test it.
12. Refine the transition to a **lift-and-peel** (right corner up, ~30° tilt, flies up,
    reveals the page beneath), slower, with **white photo-frame borders**, no fade,
    **scroll-scrubbed** (partial scroll snaps back; commit only after ample scroll),
    and **sequenced** peel when skipping pages.
13. Wire that transition into the **main homepage** nav.

### Hard constraint honoured throughout
thelinestudio.com is a real, branded creative work. We **did not** copy their brand,
project names, client endorsements, or the del Toro quote. We rebuilt the **layout and
animation vocabulary** as an original studio template with placeholder copy and
drop-in media slots. Keep this stance on any recreation.

---

## 2. Files

- `Homepage.dc.html` — the homepage (Design Component: template + logic class).
- `Page Roll Demo.dc.html` — standalone demo of the lift-and-peel page transition.
- `image-slot.js` — drag-and-drop image placeholder web component (starter).
- `support.js` — DC runtime (generated; never hand-edit).
- `uploads/` — user media (Solarpunk video + stills).
- `_ds/…` — bound design system (AceCloud). NOTE: this project intentionally does
  **not** load the AceCloud bundle, because it's a bespoke recreation of an external
  site, not an AceCloud console surface. The lint "adherence" nudge about the missing
  bundle is expected and can be ignored for this project.

---

## 3. Design system (self-defined, since we departed from AceCloud)

- **Type:** Space Grotesk (display, weights 400–700) + JetBrains Mono (labels/meta).
- **Palette:** cream `#f4f3ef` canvas, near-black `#111010` ink, dark sections `#111010`.
  Accents borrowed from AceCloud tokens: navy `#224193`, teal `#0D9394`,
  magenta `#EB3D63`, amber `#FFAB1D`, sky `#2092EC`, green `#56CA00`.
- **Monospace-slash system:** `/`, `*/*`, `[ 85 ]` used as decorative meta marks
  (a signature of the reference's visual language).
- **Layout:** full-bleed hero, 16:8 project tiles, sticky studio column, giant
  pull-quote, scrolling marquees, oversized footer wordmark.
- **Motion easing:** `cubic-bezier(.16,1,.3,1)` for reveals; `cubic-bezier(.68,0,.18,1)`
  for the page peel.

---

## 4. Animation system (the heart of the project)

Discerned from the reference and rebuilt:

1. **Inertia smooth-scroll** — wheel input eased via lerp toward a target scroll
   position (real `window.scrollTo`, so fixed/sticky elements still work). Native
   fallback on touch / reduced-motion.
2. **fps hero counter** — `00/24 fps` ticker + REC dot, decorative.
3. **Clip-masked line reveals** — headings slide up from behind an `overflow:hidden`
   edge (wrapped in an inner `<span>` at mount).
4. **Fade + rise reveals** — labels/paragraphs fade and rise on enter.
5. **Photo wipes** — images clip open (`inset(0 0 100% 0)` → `inset(0 0 0% 0)`) as
   they enter view.
6. **Media parallax** — tile images drift within their frame vs. scroll.
7. **Scroll-velocity marquees** — press/client tickers auto-drift; speed & direction
   react to scroll velocity (JS-driven, not CSS animation).
8. **Magnetic CTAs** — buttons translate toward the cursor.
9. **Hover enlarge** — tiles scale smoothly (see gotcha #2 below).
10. **Nav recolor** — nav samples which `[data-nav-color]` section is behind it and
    adopts that color; hides on scroll-down, shows on scroll-up, always shown at top.
11. **Ambient audio** — fully synthesized (Web Audio), no file. Final version is a
    wordless choir: sawtooth glottal source → 3 formant band-passes → slow
    minor-pentatonic phrasing, two voices in harmony, light vibrato, feedback-delay
    reverb. Starts on user click (autoplay is blocked). Live EQ bars on the toggle.
12. **Lift-and-peel page transition** — see §5.

### CRITICAL lessons learned (these caused real bugs — avoid them)

1. **Never drive reveals from the rAF loop.** Browsers pause `requestAnimationFrame`
   when the tab is unfocused, so images stayed clipped/invisible. Reveals must be
   **event-driven**: IntersectionObserver + a scroll-event safety-net sweep.
2. **Beware overwriting `transition`.** The photo-wipe set `transition: clip-path …`
   on the same element that hover scaled, dropping `transform` from the transition →
   hover snapped instead of easing. Always include every animated property in the
   transition string (`clip-path …, transform …`).
3. **Hot-reload re-runs mount code.** Make setup **idempotent**: guard with an
   `__shown` flag and re-apply the shown state on re-init, or elements get re-hidden.
4. **Audio can't autoplay** — always gate behind a click and ramp gain to avoid clicks.
5. **Keep Home's native scroll** — the page-peel on the homepage is **nav-click driven**,
   NOT wheel-hijacked, so the long scrolling homepage still scrolls normally.

---

## 5. The lift-and-peel transition (final spec)

Model: pages are a stack. Lower index sits on top (higher z-index) and **lifts off**
to reveal the page beneath.

- **Rest state:** pages with `index < current` are lifted
  (`translateY(-125%) rotate(-32deg)`, `transform-origin: 0% 100%` → right corner up
  first); pages `>= current` sit flat.
- **Forward** (deeper) = the current top page peels up and away.
- **Backward** (toward Home) = the page drops back down over the top.
- **No fade** — pages stay opaque; they physically peel.
- **White photo-frame border** (`border-width: 13px solid #fff`) animates in while a
  page is in motion, retracts when it settles.
- **Slow:** `transform 1.9s cubic-bezier(.68,0,.18,1)`.
- **Sequenced:** when skipping pages, each intermediate page gets a staggered
  `transition-delay` (~0.2s step) so they peel through one after another.
- **Scroll-scrubbed** (demo): wheel delta accumulates into progress; a partial scroll
  scrubs the peel and **snaps back** if you stop before a threshold (~620px);
  it only **commits** to the next page past the threshold.

On the homepage this is applied as an **overlay page layer** (`z-index: 90`, under the
nav at 100): Work / Entertainment / About / Feed / Podcast peel in over Home; Home
peels them away; Contact keeps its smooth-scroll to the footer.

---

## 6. Authoring environment notes (for recreation)

- Built as a **Design Component**: a single `.dc.html` with an inline-styled template
  (`<x-dc>` body) + a `class Component extends DCLogic { renderVals() … }` logic class.
- **Inline styles only** (they paint immediately as the file streams); the only
  `<style>` allowed is `@font-face`/`@keyframes`/body resets in `<helmet>`.
- Template holes are **dotted lookups only** (`{{ item.label }}`) — no expressions.
- Repetition via `<sc-for list as>`; conditionals via `<sc-if>`.
- Logic is plain classic JS (no imports); `React` and `DCLogic` are injected.
- Animated elements that must survive re-render are set up in `componentDidMount`
  by direct DOM manipulation (not template-driven), guarded for idempotency.

---

## 7. If starting over, do it in this order

1. Establish the type + color + monospace-slash system first.
2. Build the static layout (nav, hero, highlights, studio, quote, clients, news, footer)
   with inline styles and image slots.
3. Layer motion in `componentDidMount`, event-driven, in this priority:
   reveals (IO + scroll sweep) → hero video → marquees/parallax (rAF) →
   nav recolor/hide → magnetic CTAs → ambient audio → page-peel overlay.
4. Prototype any new transition in a **separate demo file** before wiring it into
   the main page (that's how the lift-and-peel was validated).
