# 🌊 TechWave — Premium Podcast Experience

A premium dark-themed podcast landing page built with **pure HTML, Tailwind CSS, and vanilla JavaScript**. TechWave is a fully static, single-page website designed for a tech podcast hosted by **Emon Hossain**, featuring glassmorphism UI, animated audio visualizers, and a sleek premium aesthetic.

---

## ✨ Features

### 🎨 Design & UI

- **Glassmorphism** — Frosted-glass cards with `backdrop-filter: blur()` and subtle borders
- **Ambient Orb Backgrounds** — Soft glowing blobs in purple, pink, and blue using pulsing animations
- **Shimmer Text** — Animated gradient text effect on key hero headings
- **Neon Glow** — Text shadow effects for purple and pink accent elements
- **Gradient Borders** — Pseudo-element trick for hover-activated gradient borders on cards
- **Noise Overlay** — SVG-based grain texture for depth on cards
- **Custom Scrollbar** — Styled webkit scrollbar in brand purple

### 🖱️ Interactivity

- **Custom Cursor** — Dual-layer cursor (dot + ring) with smooth lag animation and hover scaling
- **Scroll Animations (AOS)** — Intersection Observer-based fade-up reveal on scroll
- **Progress Bar** — Interactive range slider with dynamic purple fill gradient
- **Smooth Scroll Nav** — Anchor links scroll smoothly to sections
- **Audio Player UI** — Play/pause controls, progress scrubber, and volume slider

### 🎬 Animations

- `float` — Gentle up/down floating effect (hero orb, sidebar cards, badges)
- `spin-slow` / `spin-reverse` — Dual-direction slow ring rotations
- `shimmer` — Sliding gradient text animation
- `glow-pulse` — Pulsing box-shadow for the center audio circle
- `wave-bar` — 5-bar audio visualizer with staggered keyframe animations
- `badge-float` — Subtle floating + rotation for the "LIVE" badge
- `ticker` — Horizontal infinite-scroll marquee for episode headlines
- `aurora` — Background position shift for aurora-style gradients
- `fade-in`, `slide-up` — Entry animations for scroll indicator and hero text

---

## 📄 Sections

| Section          | Description                                                           |
| ---------------- | --------------------------------------------------------------------- |
| **Navigation**   | Sticky glassmorphic nav with live status badge and subscribe CTA      |
| **Hero**         | Full-height section with floating orb, animated audio wave, stats row |
| **Ticker**       | Infinite-scroll episode headline marquee                              |
| **Now Playing**  | Featured audio player with album art, progress bar, wave visualizer   |
| **About**        | Philosophy blurb, 4-stat cards, and feature visual card               |
| **Why Us**       | Bento-style feature grid (speed, dark UI, security, full-stack)       |
| **Episodes**     | 6-card episode grid with hover play overlays and metadata             |
| **Host**         | Full-bleed host card with image, bio, stats, and CTAs                 |
| **Testimonials** | 3-column review cards                                                 |
| **Pricing**      | 3-tier plan cards (Free / Pro / Studio) with feature lists            |
| **Contact**      | Split layout: contact info + form + newsletter subscription           |
| **Footer**       | Links, social icons, copyright, back-to-top                           |

---

## 🛠️ Tech Stack

| Technology             | Usage                                      |
| ---------------------- | ------------------------------------------ |
| **HTML5**              | Semantic structure and markup              |
| **Tailwind CSS (CDN)** | Utility-first styling with extended config |
| **Vanilla JavaScript** | Cursor, AOS, scroll, player interactions   |
| **Google Fonts**       | `Plus Jakarta Sans` + `Syne` typography    |
| **Unsplash**           | Episode thumbnail images                   |
| **SVG (inline)**       | Icons, noise texture, waveform             |

> ⚠️ No frameworks, no build tools, no dependencies — runs as a single `.html` file.

---

## 🚀 Getting Started

### Run Locally

```bash
# Clone the repository
git clone https://github.com/your-username/techwave.git

# Navigate into the project
cd techwave

# Open directly in browser
open index.html
```

Or simply **drag and drop** `index.html` into any modern web browser.

### Deploy (Static)

Since this is a single HTML file, you can deploy to any static host:

- **Vercel** — Drop the file or connect a GitHub repo
- **Netlify** — Drag & drop `index.html` into the Netlify dashboard
- **GitHub Pages** — Push to `main` branch and enable Pages in settings
- **Cloudflare Pages** — Connect repo and deploy in seconds

---

## 📁 Project Structure

```
techwave/
├── index.html        # All-in-one HTML, CSS (Tailwind + custom), and JS
└── README.md         # Project documentation
```

---

## 🎨 Color Palette

| Name         | Hex                      | Usage                      |
| ------------ | ------------------------ | -------------------------- |
| Background   | `#030303`                | Page base                  |
| Purple       | `#a855f7`                | Primary accent, CTAs, glow |
| Pink         | `#ec4899`                | Secondary accent, neon     |
| Blue         | `#3b82f6`                | Tertiary accent            |
| Glass BG     | `rgba(255,255,255,0.03)` | Card backgrounds           |
| Glass Border | `rgba(255,255,255,0.07)` | Card borders               |

---

## 🔤 Typography

| Font                  | Weight                      | Usage                          |
| --------------------- | --------------------------- | ------------------------------ |
| **Syne**              | 400 / 600 / 700 / 800       | Headings, logo, stat numbers   |
| **Plus Jakarta Sans** | 300 / 400 / 500 / 700 / 800 | Body text, labels, UI elements |

---

## 🧩 Custom CSS Classes

| Class                         | Description                                |
| ----------------------------- | ------------------------------------------ |
| `.glass`                      | Standard glassmorphism card                |
| `.glass-strong`               | Stronger blur + higher opacity glass       |
| `.glass-hover`                | Glass card with hover lift + purple border |
| `.shimmer-text`               | Animated gradient shimmer on text          |
| `.neon-purple` / `.neon-pink` | Colored text-shadow glow                   |
| `.grad-border`                | Pseudo-element gradient border on hover    |
| `.pill`                       | Frosted purple pill badge                  |
| `.stat-card`                  | Hoverable stats card with scale effect     |
| `.ep-card`                    | Episode card with lift transition          |
| `.plan-card`                  | Pricing card with shine sweep on hover     |
| `.btn-primary`                | Gradient purple-to-pink button             |
| `.btn-ghost`                  | Frosted glass ghost button                 |
| `.form-input`                 | Dark glassmorphic form field               |
| `.wave-bar`                   | Individual animated audio visualizer bar   |
| `.floating-badge`             | Floating + rotate badge animation          |
| `.section-label`              | Tiny uppercase spaced section label        |
| `.aos`                        | Scroll-triggered fade-up animation target  |

---

## 📱 Responsive Behavior

- **Mobile** (`< 768px`) — Single column layouts, hidden cursor, stacked nav, simplified hero
- **Tablet** (`md`) — 2-column grids, partial bento layouts
- **Desktop** (`lg+`) — Full multi-column grids, side-by-side sections, wave visualizer visible

---

## 🎙️ Host

**Emon Hossain** — Lead Moderator & Host  
Broadcasting from Dhaka, Bangladesh. 500+ seminars, 12M+ viewers, 4.9★ rating.

---

## 📬 Contact

- **Email:** hello@techwave.studio
- **Location:** Dhaka, Bangladesh · Remote

---

## 📝 License

© 2026 Techwave Studio Collective. All rights reserved.
