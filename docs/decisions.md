# Decision log

Why things are the way they are. Newest at top. Keep entries short: **decision → reason**. Add an entry for every non-obvious call.

---

### 2026-06-14 · Rebuilt as Vue 3 + Vite SPA, mirroring oxfeeds-landing
- **Decision:** Replaced the single-file HTML page with a Vue 3 + Vue Router + Vite 5 multi-page app, copying the architecture of the sibling project `oxfeeds-landing` (composables `useScrollReveal`/`useTilt`/`useCountUp`, router pattern, `App.vue` shell, GitHub Pages deploy workflow, glassmorphism component kit). Added legal pages (`/privacy`, `/terms`, `/cookies`, `/gdpr`) + 404 + GDPR banner.
- **Reason:** User wanted the two landing projects to share one maintainable architecture and a real deploy pipeline (GitHub Pages).
- **Notes:**
  - **Jungle removed.** The previous design's procedural foliage was dropped per brief ("чистый зелёный, без джунглей"). Background is now deep green (`#06241A`/`#0A3D2C`) + glassmorphism + floating orbs.
  - **Token strategy:** kept oxfeeds' CSS variable *names* (`--purple`, `--pink`, `--gradient`, …) so copied components work unchanged, but remapped their *values* to green/lime. Added semantic aliases `--primary`/`--secondary`/`--accent` and brief colors. Hardcoded purple/pink hexes inside copied components were find-replaced to green/lime.
  - **Accent yellow `#FFD23F`** is reserved for the strongest CTA (hero "Start Scaling" = `.btn-accent`); brand green stays dominant.
  - **Fonts:** added Sora (display/headings) alongside Inter (body) — oxfeeds uses Inter only.
  - **Footer year hardcoded `© 2026`** (not dynamic) per the fixed requirement.

### 2026-06-13 · Repo: public, name `mobilynx-landing`, account MrNedNick
- **Decision:** `https://github.com/MrNedNick/mobilynx-landing`, branch `main`.

### 2026-06-13 · Living jungle = procedural JS engine, not static SVG icons
- **Decision:** Generate foliage procedurally with randomized motion params; 7 hero layers + 3 footer layers; parallax + canvas motes + god rays.
- **Reason:** User explicitly rejected the first static `<symbol>/<use>` + simple-keyframe version ("это слишком слабо"). The brief: a forest that *breathes* — lianas, palms, things drifting/turning. The site "sells an animated product for millions," so the motion must feel premium.
- **Constraint:** Respect `prefers-reduced-motion`.

### 2026-06-13 · Serve with `npx serve`, not `python3 http.server`
- **Decision:** Local dev = `npx -y serve -l 5180 .` (port 5180).
- **Reason:** `python3 -m http.server` failed with a PermissionError in the local setup.

### 2026-06-13 · Stats cut to realistic numbers
- **Decision:** 20M+ daily impressions (was 2B+), 20+ GEOs (was 195+).
- **Reason:** User review — billions/195 looked inflated/unbelievable. These numbers are deliberate; do not "round up."

### 2026-06-13 · Single self-contained HTML file, no build
- **Decision:** Everything inline in `index.html` (CSS + JS), no framework/bundler.
- **Reason:** User wanted it runnable on localhost immediately, first try, no tooling.

### 2026-06-13 · Tropical warm-yellow + green palette, Sora + Inter
- **Decision:** Palette tokens in `design-system.md`; display font Sora, body Inter.
- **Reason:** User brief — "warm yellow with green, tropical live" look for a 2026-modern feel.

### 2026-06-13 · Email + footer
- **Decision:** `sales@mobilynx.io` everywhere; footer `© 2026 Mobilynx. All rights reserved.`
- **Reason:** Direct user requirements.

### 2026-10-22 · Footer shows the current year
- **Decision:** the footer year is `new Date().getFullYear()`; wording stays as on the live site.
- **Reason:** Owner's instruction — the year must be current.

### 2026-10-22 · Email and footer as on the live site
- **Decision:** `hanna@mobilynx.io` everywhere (app-owner line, form, 404); footer `2021 Mobilynx © All rights reserved`, exactly as on https://mobilynx.io/.
- **Reason:** Owner's instruction — keep what the live site has.
- **Supersedes:** "Email + footer" (2026-06-13) and the kept `sales@` / `© 2026` in the 2026-09-26 entry.

### 2026-09-26 · Content comes from the live site only
- **Decision:** Every section now carries the copy of https://mobilynx.io/ word for word: hero, "We sell traffic", traffic sources, top geos, "Traffic you can trust" with its four features, the contact block and the privacy policy. Removed what the live site does not have: the stats row (20M+, 20+ GEOs, 99%, 24/7), the VPN and e-commerce verticals, the marquee, the pricing section and its picker, the "why us" figures, the "what to expect" promises, the terms/cookies/GDPR pages and the cookie banner. The icons and flag strip are the live site's files.
- **Kept from earlier decisions:** the form and 404 use `sales@mobilynx.io`, the footer reads `© 2026 Mobilynx. All rights reserved.`; the live site's `hanna@mobilynx.io` stays in its app-owner sentence.
- **Reason:** Owner's instruction — the landing must present the real business, with nothing invented.
- **Supersedes:** "Stats cut to realistic numbers" (2026-06-13) — there are no stats on the live site.

### 2026-12-18 · Dependency maintenance
- **Decision:** Update Vue and its related packages together to 3.5.43, and source-map-js to 1.3.0.
- **Reason:** The patched releases resolve the production dependency audit findings while retaining the Vue 3 and Vite 5 stack.

### 2026-12-18 · Responsive legal content
- **Decision:** Allow the legal content grid to shrink and wrap long strings within the page.
- **Reason:** A long string in the privacy policy expanded the grid beyond a 360px viewport.
