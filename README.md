# Firestarter Integrated Communications — Website Concepts

> *"Defining brands ignites revenue."*  
> Crafted for **Rayomand "Rayo" Patell** (Founder & Chief Creative Officer)

---

## 🚀 Overview

This repository contains the public website presentation hub and two complete, production-ready website concepts designed for **Firestarter Integrated Communications**—reflecting Rayo's 30+ years of advertising pedigree (Cannes Gold Lion heritage, 11+ years leading Contract Advertising/WPP, Havas, Grand Jury honors), automotive restoration ethos, and Firestarter's international real-time 3D tech alliance with Munich's **MONKEYWAY GmbH**.

The project is a **zero-dependency static website** built with **HTML5, CSS3, vanilla JavaScript, HTML5 Canvas, and GSAP (via CDN)**. There is no build pipeline, no `package.json`, no backend server, and no `.env` or secret configuration required.

---

## 💻 New Laptop / Machine Transition Guide

Moving to a new machine requires only **Git** (and optionally Python or any static web server for `localhost` preview):

1. **Clone the repository:**
   ```bash
   git clone https://github.com/i-idea-lab/firestarter-public-website.git
   cd firestarter-public-website
   ```
2. **Start a local preview server (recommended for audio preload & clean asset paths):**
   ```bash
   python -m http.server 8000
   ```
   Then open:
   - Presentation Hub: `http://localhost:8000/` (`index.html`)
   - Option 1: `http://localhost:8000/option-1.html`
   - Option 2: `http://localhost:8000/option-2.html`

   *(You can also double-click any `.html` file directly in your file explorer, though a local HTTP server best mirrors production.)*

3. **Environment & Runtime Dependencies:**
   - **No local packages to install:** No `npm install`, `pip install`, bundler, or database setup.
   - **External CDNs (loaded in-browser):**
     - GSAP `3.12.5` & `ScrollTrigger` (`cdnjs.cloudflare.com`)
     - Google Fonts (`Syne`, `Space Grotesk`, `Plus Jakarta Sans`, `JetBrains Mono` imported in `assets/css/shared.css`)
   - **Git & Antigravity workflow notes:**
     - Active branch is `main`.
     - `.gitignore` excludes OS files (`.DS_Store`, `Thumbs.db`, `desktop.ini`), logs/sqlite, and IDE folders (`.vscode/`, `.idea/`).
     - When updating shared sections (such as `#clients`, `#projects`, studio galleries, or footer/contact layout), apply changes consistently across both `option-1.html` and `option-2.html`.
     - Keep any one-off helper/verification scripts or temporary screenshots out of the repository before committing.

---

## 🎨 Website Pages & Structure

### Presentation Hub (`index.html`)
- Split-screen showcase comparing **Option 1** and **Option 2** with direct launch links into each concept.

### Option 1: High-Octane / Automotive Ignition Edition (`option-1.html`)
- **Hero & Ignition Switch:** Push-to-Start knurled engine switch triggering V8 ignition audio (`assets/audio/v8_engine_start.mp3`) and Canvas ember/spark bursts (`assets/js/sparks.js`).
- **01 // The Manifesto (`#philosophy`):** Core philosophy & agency story.
- **02 // The Powertrain (`#cylinders`):** The 4 Cylinders of Capability (*Chassis & Blueprint*, *High-Compression Craft*, *The Twin-Turbo / MONKEYWAY 3D*, *The Pit Crew / AI Newsroom*).
- **03 // Selected Work (`#projects`):** Interactive project showcase (`project_1.jpg`–`project_3.jpg`).
- **04 // Client Roster (`#clients`):** Seamless infinite marquee of client logos (*HDFC Bank*, *Axis Bank*, *Hindustan Unilever (HUL)*, *Asian Paints*, *JSW Cement*, *Bandhan Bank*).
- **05 // The Workshop (`#workshop`):** 4-photo Mumbai studio gallery (`office_1.jpg`–`office_4.jpg`) with full-screen lightbox and mobile touch carousel.
- **06 // Track Record (`#telemetry`):** Animated pedigree telemetry counters.
- **07 // The Founder (`#restorer`):** Rayomand J. Patell profile, classic Mercedes restoration story, and credential rows.
- **08 // The Pit Stop (`#pitstop`):** Direct founder contact card linking to `Rayomand@firestarter.co.in`.

### Option 2: Executive Atelier & Pure Tech Edition (`option-2.html`)
- **Hero:** Corporate Swiss-style minimalism with kinetic **Ignite Spark** action.
- **01 // The Thesis (`#philosophy`):** Executive agency thesis & positioning.
- **02 // Core Capabilities (`#pillars`):** The 4 Integrated Practice Areas.
- **03 // Selected Work (`#projects`):** Interactive project showcase (`project_1.jpg`–`project_3.jpg`).
- **04 // Client Portfolio (`#clients`):** Matching seamless infinite marquee of the 6 client logos.
- **05 // The Atelier (`#atelier`):** Spatial architecture gallery (`office_1.jpg`–`office_4.jpg`) with lightbox & touch swipe.
- **06 // Global Tech Partnership (`#monkeyway`):** Strategic alliance with **MONKEYWAY GmbH (Munich)**.
- **07 // Leadership & Pedigree (`#leadership`):** Animated pedigree stats and Executive Profile card for Rayomand J. Patell.
- **08 // Direct Engagement (`#contact`):** Direct founder contact card linking to `Rayomand@firestarter.co.in`.

---

## 🛠️ Repository File Tree

```text
Firestarter/
├── .gitignore
├── index.html                          # Split-screen presentation hub
├── option-1.html                       # Option 1: High-Octane Edition
├── option-2.html                       # Option 2: Executive Atelier Edition
├── README.md                           # Documentation & machine transition guide
└── assets/
    ├── audio/
    │   ├── maserati_v8.ogg
    │   └── v8_engine_start.mp3         # Preloaded ignition audio
    ├── css/
    │   ├── shared.css                  # Design tokens, typography, clients/footer/lightbox styles
    │   ├── hub.css                     # Split-screen presentation hub styles
    │   ├── option-1.css                # High-Octane Edition styles
    │   └── option-2.css                # Executive Atelier Edition styles
    ├── js/
    │   ├── sparks.js                   # HTML5 Canvas spark particle & shockwave engine
    │   └── main.js                     # GSAP ScrollTrigger, counters, carousels, lightbox, mobile nav
    └── images/
        ├── logo.png                    # Firestarter logo
        ├── favicon.png                 # Site favicon
        ├── clients/                    # Client logo SVGs (dark-mode optimized)
        │   ├── asian_paints.svg
        │   ├── axis_bank.svg
        │   ├── bandhan_bank.svg
        │   ├── hdfc_bank.svg
        │   ├── hindustan_unilever.svg
        │   ├── jsw_cement.svg
        │   └── unilever.svg            # Legacy asset (HUL uses hindustan_unilever.svg)
        ├── founder/
        │   ├── rayomand_patell.jpg
        │   └── rayomand_patell_square.jpg
        ├── office/
        │   ├── office_1.jpg ... office_4.jpg
        └── projects/
            └── project_1.jpg ... project_3.jpg
```

---

## 🌐 Deployment (`firestarter.co.in`)

Because the site has zero build steps or server-side runtime dependencies, deploying to `firestarter.co.in` (Windows/IIS or any static host) only requires uploading:
- `index.html`
- `option-1.html`
- `option-2.html`
- `assets/`

Upload them directly to the web root (e.g. `inetpub/wwwroot` or your FTP/hosting root directory).
