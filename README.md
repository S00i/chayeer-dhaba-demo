# Chayeer Dhaba Shyamnagar — Demo Preview Website

A self-contained, Bengali-first (`lang="bn"`) static **DEMO** landing page for **Chayeer Dhaba Shyamnagar (চায়ের ধাবা শ্যামনগর)** located at Basudebpur More, Kalyani Expressway, Gurudaha, Shyamnagar, Bhatpara, West Bengal – 743127.

> **Mode Notice (Protocol v3.0 — DEMO):** This project is strictly a **DEMO preview**. It collects no personal data, includes zero `<form>` elements, processes no payments, sets no cookies/analytics trackers, and uses zero external images. All booking and pricing inquiry buttons open external links (`WhatsApp`, `tel:`, `mailto:`, Facebook).

---

## File List

| File / Folder | Purpose |
|---|---|
| `index.html` | Single self-contained HTML5 page (v3 "Everything 3D Scroll" Motion Upgrade) with embedded CSS, vanilla JS (mobile drawer, WAI-ARIA menu tabs with 3D flip reveal, damped rAF scroll & pointer-parallax engine, scoped `IntersectionObserver` pausing, interactive 3D coverflow carousel, and Cinema Tour pill), real brand logo (`assets/logo.webp`), inline SVG illustrations/dividers, 12 wired owner-confirmed client photos, and 4 remaining labeled placeholder slots. |
| `assets/logo.webp` | Owner-supplied Chayeer Dhaba brand logo (`480×480` native, rendered `≤ 148px` in header, hero, and footer — never upscaled). |
| `assets/photos/` | 12 owner-confirmed client photos (`260×260` px, local relative paths, used in gallery cards with `object-fit: cover` — never full-bleed). |
| `README.md` | Project overview, local preview instructions, external font disclosure, slot-to-photo mapping, gallery contents, and excluded-photo documentation. |
| `BRIEF.md` | Original project order brief (reference input; unmodified). |

### External Network Dependency Disclosure
- **`index.html` makes only ONE external `<link>` request:** Google Fonts (`Hind Siliguri` weights `400, 600, 700` and `Baloo Da 2` weights `600, 700` with `&display=swap`).
- Full offline system font fallbacks (`'Noto Sans Bengali'`, `'Nirmala UI'`, `'Kohinoor Bangla'`, `system-ui`, `sans-serif`) are configured so the page remains readable offline.
- Zero external scripts, zero external images, zero CSS `url(...)`, and zero `data:image` URIs are used.
- **Production Note:** Before Production handover, self-host `Hind Siliguri` and `Baloo Da 2` locally (`.woff2`) to remove third-party font requests.

### Maintenance Note (Primary WhatsApp Number)
- The primary booking/inquiry number (`062896 31525` / `https://wa.me/916289631525`) is embedded directly in all 80 menu item inquiry links as well as the hero, package, and contact CTAs so that every inquiry link works without JavaScript. If the primary number changes, update all `wa.me/916289631525` links across `index.html`.

---

## How to View Locally

1. **Direct Browser Open:** Open `./index.html` directly in any modern browser. (Note: relative `assets/photos/...` images load cleanly over both `file://` and HTTP.)
2. **Local Static Server (Recommended):** Run from this project folder:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000` in your browser.

---

## v3 "Everything 3D Scroll" Motion System

`index.html` features a phone-first, zero-dependency vanilla CSS + JS 3D scroll choreography system:

1. **Damped Smooth-Progress rAF Engine (`--page-p`, `--sp`, `--cp`) & Pointer Parallax (`0.06`)**
   - A single `requestAnimationFrame` loop (driven by passive `scroll`, `resize`, and fine-pointer `pointermove` listeners) measures section and card/panel rects in one batched read pass before writing CSS custom properties.
   - Scroll progress is exponentially damped (`smooth += (target - smooth) * (1 - Math.exp(-8 * dt))`) and written to `--page-p` (root/header), `--sp` (`[data-scroll-section]`), and per-card/per-panel `--cp` (`-1..+1` viewport-relative progress), with automatic idle sleep once values settle.
   - Fine-pointer devices (`(hover: hover) and (pointer: fine)`) apply `0.06`-lerped `--mx`/`--my` pointer parallax on the `#home` hero diorama and `#gallery-coverflow` stage.
   - **Mandatory Reading-Zone Flatness:** Every card and panel (`#menu`, `#gallery-grid-wrap`, `#about`, `#contact`) eases to `0deg` tilt across `-0.4 <= --cp <= 0.4` so Bengali typography is never tilted while reading. Scroll-scrubbed outer wrappers are decoupled from inner hover surfaces (`.menu-card__inner`, etc.) so hover transitions never fight `--cp`.

2. **Per-Section 3D Choreography & Warm-Obsidian Evening Lighting**
   - **Header (`.site-header`):** Static `backdrop-filter: blur(12px)` glass with solid fallback, scroll-linked brand mark compression (`1 → 0.92`), and a `2px` gold `--page-p` scroll-meter hairline (`scaleX`).
   - **Hero (`#home`):** Warm-obsidian (`#140B06`–`#1F130C`) + additive-gold (`#a56e36 → #e7bd64 → #f7e6c4`, `mix-blend-mode: screen`) 3-plane 3D diorama with camera-dolly Z/scale breathing, staggered SVG sub-layer parallax, 16 lightweight `translate3d` ember motes (static `box-shadow`, no animated blur), and the owner's brand logo (`assets/logo.webp`) with zero text opacity dimming.
   - **Menu (`#menu`):** Per-card `--cp` 3D deck cascade across all 80 items (including outer-column desktop `±4deg` `rotateY` converging flat), plus a staggered 3D flip-in (`500ms cubic-bezier(.4, 0, .2, 1)`) on the first 9 cards when switching tabs.
   - **Picnic Packages (`#packages`):** Signature 3D hinge unfold (`perspective(1400px) rotateX(44deg → 0deg)`, `origin-top`) revealing the 3-tier triptych convergence (center tier proud in Z on desktop, `রয়্যাল চয়েস` brass accent on Royal).
   - **Gallery (`#gallery`):** Warm-obsidian evening stage with 12 ember motes, sticky-runway 3D coverflow (`height: 135vh` + `position: sticky` on `≥48rem` & `≥660px` viewports; softened `±42deg` tilt; `340px` min track height; decoupled `manualActive` lock per visit so scrolling doesn't override manual swipe/button/dot/keyboard selection; `will-change` scoped only to `.is-scrolling`/`.is-dragging`), and per-card `--cp` 3D photo-wall entrance across all 16 cards.
   - **Amenities, Directions & Contact (`#about`, `#contact`):** Per-card isometric rise with forward-Z icon plane (`translateZ(20px)` on desktop fine-pointer, flattened below `48rem`/`hover: none`), sequential kids-park chip pop (`--pi`), opposing 3D gate-fold guidebook panels (`rotateY(±12deg → 0deg)`), temple chip Z-cascade (`--ti`), dual-card contact converge, and action CTA hover Z-lift.
   - **Footer (`footer.site-footer`):** Evening obsidian palette with 8 ember motes, static `assets/logo.webp` brand lockup, and scroll-driven horizon unfold settling 100% flat at page bottom.

3. **Cinema Tour Pill (`.cinema-tour`)**
   - Fixed bottom-center warm-obsidian pill (`backdrop-filter: blur(24px)`) with a `Play / Pause` (`সিনেমা ট্যুর` / `বিরতি`, `aria-pressed`) toggle and live `%` progress readout.
   - Automatically smooth-scrolls the full page over ~24 seconds via `rAF`, pausing immediately on any user wheel, touch, pointer outside the pill, or scroll-key input.

4. **`prefers-reduced-motion: reduce` Behavior**
   - Disables all keyframe animations, transitions, scroll-scrub/parallax transforms, sticky coverflow runway, ember motes, header progress hairline, and the **Cinema Tour pill** (`display: none` + disabled control).
   - Media-query `change` listener halts any active Cinema Tour, clears inline `--page-p`, `--sp`, `--cp`, `--mx`, `--my`, `--manual-pos` variables, and re-syncs the coverflow to a static horizontal `scroll-snap-type: x mandatory` strip with prev/next/dot/keyboard controls intact.

---

## Photo Slot Mapping (`data-photo-slot` in `#gallery`)

All 8 canonical `data-photo-slot` elements remain in `#gallery` inside `index.html`. Four slots are now wired with owner-confirmed client photos, and four slots without matching photos keep their labeled SVG placeholders (`ছবি শীঘ্রই যুক্ত হবে`).

| # | `data-photo-slot` | Current Status | Wired File (`assets/photos/`) | Bengali Caption in `index.html` |
|---|---|---|---|---|
| 1 | `evening-lights` | **Wired (Client Photo)** | `assets/photos/photo-02.jpg` | সন্ধ্যার আলোকসজ্জা ও বাগানে বসার পরিবেশ |
| 2 | `treehouse-seating` | **Wired (Client Photo)** | `assets/photos/photo-08.jpg` | ওপরের তলার বাঁশের বারান্দা ও রাতের বাগান |
| 3 | `kids-park` | **Wired (Client Photo)** | `assets/photos/photo-11.webp` | ছোটদের খেলার জায়গা — ট্র্যাম্পোলিন ও বাগানের পরিবেশ |
| 4 | `event-setup` | **Wired (Client Photo)** | `assets/photos/photo-04.jpg` | রঙিন বেলুন ও মঞ্চসহ অনুষ্ঠানের সাজানো আসর |
| 5 | `hero-ambience` | **Placeholder Kept** | — (no matching photo supplied) | ছবি শীঘ্রই যুক্ত হবে |
| 6 | `kulhad-tea` | **Placeholder Kept** | — (no matching photo supplied) | ছবি শীঘ্রই যুক্ত হবে |
| 7 | `food-spread` | **Placeholder Kept** | — (no matching photo supplied) | ছবি শীঘ্রই যুক্ত হবে |
| 8 | `exterior-parking` | **Placeholder Kept** | — (no matching photo supplied) | ছবি শীঘ্রই যুক্ত হবে |

---

## Gallery Grid & 3D Carousel Contents (12 Wired Client Photos)

The `#gallery` section features **6 of the owner-confirmed photos in the `#gallery-coverflow` 3D carousel** (`photo-02.jpg`, `photo-05.jpg`, `photo-08.jpg`, `photo-13.webp`, `photo-04.jpg`, `photo-11.webp`) and displays **all 12 owner-confirmed photos** (4 slot-assigned + 8 additional gallery photos) alongside the 4 pending placeholder slots in `#gallery-grid-wrap` (all `260×260` px, rendered at `≤ 260px` width with `object-fit: cover` — never upscaled).

### Additional Gallery Grid Photos (Order 1–8)

In addition to the 4 slot-assigned photos above, the `#gallery` grid displays 8 owner-confirmed client photos in the exact order below (all `260×260` px, rendered inside cards with `aspect-ratio: 4 / 3` and `object-fit: cover`):

| Order | File (`assets/photos/`) | Category | Bengali Caption in `index.html` |
|---|---|---|---|
| 1 | `assets/photos/photo-05.jpg` | `bamboo-treehouse-seating` | আলোকিত দোতলা বাঁশের মাচায় বসার ব্যবস্থা |
| 2 | `assets/photos/photo-13.webp` | `evening-lights-ambience` | সন্ধ্যার আলোকসজ্জা ও দোতলা বসার পরিবেশ |
| 3 | `assets/photos/photo-09.webp` | `bamboo-treehouse-seating` | বাগানের মাঝে দোতলা রঙিন বসার জায়গা |
| 4 | `assets/photos/photo-03.jpg` | `evening-lights-ambience` | রাতের রঙিন আলোয় খোলা আড্ডার কোণ |
| 5 | `assets/photos/photo-10.webp` | `kids-park` | বাচ্চাদের খেলার পার্কে রঙিন স্লিপ |
| 6 | `assets/photos/photo-12.webp` | `kids-park` | শিশুদের দোলনা ও খেলার পার্ক |
| 7 | `assets/photos/photo-07.webp` | `kids-park` | বাচ্চাদের খেলার পার্ক—দোলনা ও ট্র্যাম্পোলিন |
| 8 | `assets/photos/photo-01.webp` | `garden-daytime-ambience` | সবুজ গাছপালা ও খোলা ইটের চত্বর |

---

## Excluded Client Photos (Intentionally Not Used)

Out of the 15 client-supplied files, 3 are **intentionally excluded** and were **not** copied into `assets/photos/`:

| Client Photo | Status | Reason |
|---|---|---|
| `photo-06.jpg` | **Excluded** | Children visible on trampoline (privacy flag) and inferior composition. |
| `photo-14.webp` | **Excluded** | Exact duplicate of `photo-09.webp`. |
| `photo-15.webp` | **Excluded** | Original logo graphic source file — not used on the page; the brand logo is now rendered from `assets/logo.webp` (header, hero, footer). |

---

## Complete 15-Photo Asset Audit

| Client Photo | Copied to `assets/photos/`? | Usage / Disposition |
|---|---|---|
| `photo-01.webp` | Yes | Gallery grid (#8) |
| `photo-02.jpg` | Yes | Slot `evening-lights` |
| `photo-03.jpg` | Yes | Gallery grid (#4) |
| `photo-04.jpg` | Yes | Slot `event-setup` |
| `photo-05.jpg` | Yes | Gallery grid (#1) |
| `photo-06.jpg` | **No** | Excluded — privacy flag (children visible) + inferior composition |
| `photo-07.webp` | Yes | Gallery grid (#7) |
| `photo-08.jpg` | Yes | Slot `treehouse-seating` |
| `photo-09.webp` | Yes | Gallery grid (#3) |
| `photo-10.webp` | Yes | Gallery grid (#5) |
| `photo-11.webp` | Yes | Slot `kids-park` |
| `photo-12.webp` | Yes | Gallery grid (#6) |
| `photo-13.webp` | Yes | Gallery grid (#2) |
| `photo-14.webp` | **No** | Excluded — exact duplicate of `photo-09.webp` |
| `photo-15.webp` | **No** | Excluded — original logo source file not used on the page (brand logo is rendered from `assets/logo.webp` in header, hero, and footer) |
