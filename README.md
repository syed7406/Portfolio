# Syed Abdul Hameed — Portfolio

A single-page, glassmorphic portfolio site built around a "detection overlay" visual identity — corner-bracket frames, confidence scores, and scan-style labels inspired by computer vision and edge-AI systems.

**Live site:** _add your GitHub Pages link here once deployed_
**GitHub:** [github.com/syed7406](https://github.com/syed7406)
**LinkedIn:** [linkedin.com/in/syed-abdul-hameed-5b459b257](https://www.linkedin.com/in/syed-abdul-hameed-5b459b257/)

---

## About

I'm an AI/ML engineering student at PES University, Bengaluru, working across computer vision, edge AI, IoT, and full-stack development. This site is my portfolio — covering my education, skills, work experience, projects, and published research.

## Features

- **Shatter-photo intro** — landing screen with a profile photo that breaks apart into animated tiles on click, revealing the site underneath
- **Glassmorphic UI** — frosted, translucent panels with backdrop blur over a soft, colorful gradient atmosphere
- **Cursor glitter trail** — sparkle particles follow mouse/touch movement across the page
- **Wavy tilt-on-hover** — bracketed panels (project cards, skill panels, etc.) subtly tilt and glow in 3D on hover/touch
- **Fully responsive** — works across desktop and mobile, with a mobile nav menu
- **Zero dependencies** — a single self-contained `index.html` file (HTML, CSS, and JS inline, photo embedded as a data URI); no build step, no external assets

## Sections

- Hero — name, role, and quick facts styled like a detection readout
- About — education and background
- Skills — languages, frontend, AI/ML, backend, databases, and tools
- Experience — internship timeline
- Projects — Human Motion Detection, AI Study Assistant, AI Threat Pattern Detector, Smart Parking System, and PHMDS (in progress)
- Publication — PHANTOM (CoMeSySo 2026, Springer CCIS)
- Achievements — hackathon results
- Contact — email, phone, GitHub, LinkedIn

## Tech Stack

Plain HTML5, CSS3 (custom properties, backdrop-filter, CSS Grid/Flexbox), and vanilla JavaScript. No frameworks, no build tools.

## Running Locally

No installation needed — just open the file:

```bash
git clone https://github.com/syed7406/portfolio.git
cd portfolio
open index.html   # or double-click it, or use a local server:
python3 -m http.server 8000
```

## Deploying with GitHub Pages

1. Push `index.html` to this repository's `main` branch
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Your site will be live at `https://syed7406.github.io/portfolio/` within a couple of minutes

## Updating Content

All content lives directly in `index.html` — resume details, project cards, and links are hand-authored inline (no CMS or data file), so edits are just find-and-replace inside the relevant `<section>`.

---

Built with [Claude](https://claude.ai).
