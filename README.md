# Chayeer Dhaba Shyamnagar — Demo Preview Website

A self-contained, Bengali-first (`lang="bn"`) static **DEMO** landing page for **Chayeer Dhaba Shyamnagar (চায়ের ধাবা শ্যামনগর)** located at Basudebpur More, Kalyani Expressway, Gurudaha, Shyamnagar, Bhatpara, West Bengal – 743127.

> **Mode Notice (Protocol v3.0 — DEMO):** This project is strictly a **DEMO preview**. It collects no personal data, includes zero `<form>` elements, processes no payments, sets no cookies/analytics trackers, and uses zero external images. All booking and pricing inquiry buttons open external links (`WhatsApp`, `tel:`, `mailto:`, Facebook).

---

## File List

| File / Folder | Purpose |
|---|---|
| `index.html` | Single self-contained HTML5 page (v2 Premium 3D Scroll Upgrade) with embedded CSS, vanilla JS (mobile drawer, WAI-ARIA menu tabs, rAF scroll engine, IntersectionObserver reveals/battery pause, and interactive 3D coverflow carousel), inline SVG logo/illustrations/dividers, 12 wired owner-confirmed client photos, and 4 remaining labeled placeholder slots. |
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

## v2 Premium 3D Scroll & Motion Upgrade

`index.html` includes a phone-first, zero-dependency vanilla CSS + JS motion system:

1. **rAF Scroll Engine (`--sp`) & Battery-Safe Observers**
   - A single `requestAnimationFrame`-throttled scroll loop with passive `scroll` and `resize` listeners reads section rects in one batch and writes `--sp` (`0` to `1` across viewport travel) onto each `[data-scroll-section]`.
   - `IntersectionObserver` adds `.is-revealed` per `.reveal-item` for JS-gated staggered reveals (always visible if JS is disabled) and `.in-view` on `[data-scroll-section]`, and toggles `.anim-paused` (`animation-play-state: paused`) on offscreen ambient scopes (`.ambient-bg` also pauses on `visibilitychange` when the tab is hidden).
   - Anchor links use `html { scroll-behavior: smooth }` (set to `auto` under `prefers-reduced-motion: reduce`), and sticky header blur/solidify activates on scroll with a solid-color fallback.

2. **3D Coverflow Photo Carousel (`#gallery-coverflow`, "৩ডি গ্যালারি") & Gallery 3D Tilt**
   - Located inside the deep evening (`#1F130C` kulhad brown + `#F0C75E` gold glow) `#gallery` section, the 3D coverflow uses `perspective: 1200px` and `transform-style: preserve-3d` to fan 6 client photos (`photo-02.jpg`, `photo-05.jpg`, `photo-08.jpg`, `photo-13.webp`, `photo-04.jpg`, `photo-11.webp`) in 3D space (`rotateY`, `translateX`, `translateZ`, scale, and opacity falloff) scrubbed directly by `--sp`.
   - **How to use without scrolling:**
     - **Touch / Pointer Swipe:** Drag left or right across the carousel viewport.
     - **Buttons & Dots:** Use the **← আগের** / **পরের →** buttons, click any side card, or select one of the 6 dot indicators.
     - **Keyboard:** Focus the carousel viewport (`Tab`) and press `ArrowLeft`, `ArrowRight`, `Home`, or `End`. Includes localized `aria-roledescription="ক্যারোসেল"`, per-slide Bengali `aria-label`, and an `aria-live="polite"` active-slide announcement on explicit navigation.
   - The 16-card gallery grid below (`#gallery-grid-wrap`) applies a staggered scroll-linked 3D `rotateX`/`translateY` entrance that settles flat when in view, with every photo kept at `≤ 260px` so native `260×260` photos are never upscaled.

3. **Continuous Ambient Background & Section Parallax Decor**
   - A fixed `.ambient-bg` layer behind content runs continuous CSS keyframe animations while scrolling and idle: 3 warm terracotta/gold glow blobs, 4 rising tea-steam wisps, and 8 twinkling string-light gold dots.
   - Subtle background-only parallax ornament layers (`.parallax-decor`) drift gently with `--sp`, and inline SVG wave/dotted dividers separate sections.

4. **`prefers-reduced-motion: reduce` Behavior**
   - Disables all keyframe animations, transitions, scroll-scrub transforms, parallax layers, and the fixed ambient layer (`display: none`).
   - Switches smooth scrolling to `auto`, renders all reveal items immediately at `opacity: 1`, and converts the 3D coverflow into a static horizontal snap-scroll row (`scroll-snap-type: x mandatory`) with prev/next/dot/keyboard support intact.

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
| `photo-15.webp` | **Excluded** | Logo graphic — used as reference for the inline SVG brand logo recreation only, not as a site photo. |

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
| `photo-15.webp` | **No** | Excluded — logo graphic (SVG reference only) |
