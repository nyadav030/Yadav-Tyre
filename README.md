# Yadav Tyre — Authorized MRF Tyredrome & 3D Alignment Studio

![Yadav Tyre Banner](docs/images/hero-banner.svg)

A sleek, zero-build, scroll-driven web experience for **Yadav Tyre** — an authorized MRF Tyredrome dealership, 3D wheel alignment, and digital balancing studio.

Built in plain **HTML, CSS, and vanilla JavaScript** with zero framework overhead, smooth 60fps scroll choreography, HTTP `206 Partial Content` video scrubbing, and a full-spectrum **10-category cascading MRF Tyre Finder**.

---

## ✨ Highlights

- **Full-Bleed Scroll-Driven Hero (`index.html`)**
  - Seamless white studio backdrop (`#FFFFFF`) with `object-fit: cover` and `scale(1.12)` framing that crops corner watermarks cleanly while keeping the vehicle centered.
  - Crisp left-aligned lockup: `AUTHORIZED MRF TYREDROME`, **`PRECISION GRIP. EVERY MILE.`**, primary `Book Alignment` CTA, `Explore Services ↓` jump link, and 3 status chips (*3D Laser Alignment*, *Wheel Balancing*, *Nitrogen & Tubeless*).
  - Live `KM/H` scroll speed readout and razor-thin crimson `#E31E24` progress hairline.

- **Dark `#111` Horizontal Services Strip**
  - Headline (`PRECISION GRIP / FOR EVERY MILE. / UNDER ONE ROOF.`) aligned cleanly inside the left viewport margin on load — zero right-edge clipping.
  - 5 animated service cards (*3D Wheel Alignment*, *Wheel Balancing*, *MRF Tyre Sales*, *Nitrogen Inflation*, *Tyre Mounting & Care*).
  - Smooth **45% muted white → crimson `#E31E24` → crisp white** scroll sweep so upcoming cards always stay legible.
  - Subtle `"OUR SERVICES"` backdrop typography (`mix-blend-mode: multiply`, faded in smoothly on scroll).

- **Full-Spectrum MRF Tyre Finder (`#tyre-finder`)**
  - **10 Vehicle Categories** with a sliding crimson active pill indicator:
    *Passenger Cars*, *Two-Wheelers*, *Farm*, *Trucks*, *OTR (Off-The-Road)*, *SCV / LCV / Pick Up*, *Three-Wheelers*, *MCV*, *ICV*, and *Tubes & Flaps*.
  - **Cascading Filters:** `Manufacturer / Brand` → `Vehicle Model` (strictly filtered by brand) → `Recommended Tyre` vs. `Broader Tyre Size` segmented toggle.
  - **Interactive Tyre Cards:** Staggered entrance animation, spring hover lift, category-matched SVG tyre glyphs, structured specs (*Position*, *Load / Ply*, *Rim Size*, *Construction*), and one-click **`Book Fitting`** that pre-fills the booking modal with the chosen vehicle and MRF tyre.

- **Working Navigation & Accessibility**
  - Slide-over **Menu Drawer** jumping smoothly to `Tyre Fitment`, `Alignment Bay`, `Our Services`, `MRF Tyre Finder`, or `Call Studio`.
  - Interactive **Booking Modal** with service selector and instant confirmation state.
  - Full `prefers-reduced-motion` support and zero horizontal overflow across desktop, tablet, and mobile.

---

## 🏗 Architecture

![Scroll-Driven Architecture](docs/images/scroll-architecture.svg)

![Cascading MRF Tyre Finder Workflow](docs/images/tyre-finder-flow.svg)

### Directory Structure

```text
yadav-tyre/
├── index.html                        # Complete zero-build app (HTML + CSS + JS)
├── assets/
│   ├── clip-1.mp4                    # 1080p scroll-scrubbed tyre-fitting video (24fps)
│   └── README.txt                    # Asset notes & ffmpeg encoding spec
├── docs/
│   └── images/
│       ├── hero-banner.svg           # Repository hero banner graphic
│       ├── scroll-architecture.svg   # Sticky viewport & scroll phase diagram
│       └── tyre-finder-flow.svg      # 3-step cascading Tyre Finder diagram
├── .gitignore
└── README.md
```

---

## 🚀 Running Locally

Because `<video>` scrubbing (`currentTime` seeking) requires **HTTP Byte-Range (`206 Partial Content`)** support, serve the folder with a range-capable server instead of opening `index.html` over `file://`:

```bash
# Option 1 — Quick Node server with Range support
npx serve -l 5176 .

# Option 2 — Python (for quick layout checks)
python -m http.server 5176
```

Then open **`http://localhost:5176`**.

### Optional Video Encoding (`ffmpeg`)

```bash
# 1080p scrubbed clip (24fps, keyframe every 4th frame, muted, faststart)
ffmpeg -i source.mp4 -an -t 4.04 -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2:white,fps=24" -c:v libx264 -profile:v high -pix_fmt yuv420p -g 4 -keyint_min 4 -sc_threshold 0 -crf 20 -movflags +faststart assets/clip-1.mp4

# 720p mobile scrubbed clip (<= 900px wide)
ffmpeg -i source.mp4 -an -t 4.04 -vf "scale=1280:720:force_original_aspect_ratio=decrease,pad=1280:720:(ow-iw)/2:(oh-ih)/2:white,fps=24" -c:v libx264 -profile:v high -pix_fmt yuv420p -g 4 -keyint_min 4 -sc_threshold 0 -crf 22 -movflags +faststart assets/clip-2.mp4

# Frame-0 WebP poster
ffmpeg -i assets/clip-1.mp4 -vframes 1 -c:v libwebp -quality 82 assets/still-1.webp
```

---

## 🎨 Design Tokens

| Token | Value | Role |
| :--- | :--- | :--- |
| `--bg` | `#FFFFFF` | Studio backdrop |
| `--band` / `--ink` | `#111111` | Dark services band & primary ink |
| `--accent` | `#E31E24` | MRF crimson accent & active states |
| Display Font | `Anton` | Headlines, card titles & tyre model names |
| Body / UI Font | `Archivo` | Navigation, controls & body copy |
| Spec Font | `JetBrains Mono` | Speed readout, tyre sizes & technical specs |

---

## 📞 Studio Contact

- **Brand:** Yadav Tyre — Authorized MRF Tyredrome & 3D Alignment Studio
- **Direct Bay Booking:** `+91 98177 77561`
