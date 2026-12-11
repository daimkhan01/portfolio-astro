# Muhammad Daim Khan — Portfolio

A single-page developer portfolio built with [Astro](https://astro.build/), deployed on GitHub Pages.

**Live:** [daimkhan01.github.io/portfolio-astro](https://daimkhan01.github.io/portfolio-astro/)

![Astro](https://img.shields.io/badge/Astro-4.x-ff5d01?logo=astro&logoColor=white)
![Deploy](https://img.shields.io/github/actions/workflow/status/daimkhan01/portfolio-astro/deploy.yml?label=deploy)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## Overview

A fast, static portfolio showcasing 7+ years of full-stack experience across Ruby on Rails, React, Next.js, Node.js, and more. The site is a single Astro page with anchor-based navigation, interactive skill filtering, and a downloadable resume.

### Sections

| Section | Description |
|---------|-------------|
| **Hero** | Headline, quick stats (years of experience, projects shipped), and CTAs |
| **Skills** | Interactive chip-based filter — pick a skill, see where it was used |
| **Case Studies** | Three production projects with problem/approach/outcome breakdowns |
| **Experience** | Timeline of roles at Devsinc (2020–present) and Maple HR (2018–2020) |
| **How I Build** | Architecture philosophy, workflow steps, and a reference diagram |
| **About** | Focus areas — payments, real-time apps, database design, API architecture |
| **Services & FAQ** | Engagement models (full-time, contract, consulting) and common questions |
| **Contact** | Form + direct email, resume download, LinkedIn and GitHub links |

### Tech Stack Highlighted

Ruby on Rails · React · Next.js · Node.js · Express · TypeScript · JavaScript · Tailwind CSS · MySQL · MongoDB · Redis · Stripe · Socket.io · WebSockets

---

## Project Structure

```
portfolio-astro-main/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Pages CI/CD
├── public/
│   ├── images/
│   │   └── daim.png            # Profile photo
│   ├── favicon.svg
│   └── resume.html             # Downloadable resume
├── src/
│   ├── layouts/
│   │   └── Layout.astro        # Base HTML layout
│   ├── pages/
│   │   └── index.astro         # Entire single-page site
│   └── styles/
│       └── global.css           # Global styles
├── astro.config.mjs
└── package.json
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- npm

### Install & Run

```bash
# Clone the repo
git clone https://github.com/daimkhan01/portfolio-astro.git
cd portfolio-astro

# Install dependencies
npm install

# Start dev server
npm run dev
```

The site will be available at `http://localhost:4321/portfolio/`.

### Build

```bash
npm run build
```

Output goes to `dist/`.

### Preview Production Build

```bash
npm run preview
```

---

## Deployment

Automated via GitHub Actions on every push to `main`. The workflow:

1. Checks out the repo
2. Installs dependencies (`npm ci`)
3. Builds the Astro site (`npm run build`)
4. Deploys to GitHub Pages

See [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) for the full config.

---
