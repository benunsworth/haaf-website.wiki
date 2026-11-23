# AI SDLC & Remote Agent Collaboration Guide

This document serves as the operational handbook for developers and AI agents working on the `haaf-website` repository in future Google Antigravity sessions.

---

## 1. Operating Rules for AI Agents

When launched as a remote project in Antigravity:

1. **Strictly Non-Destructive to Volunteer Workflows:**
   - Any visual content modifications must preserve compatibility with Sveltia CMS schemas (`public/admin/config.yml` and `src/content/site-content.json`).
   - Do not introduce runtime server dependencies, Node.js server dependencies, or dynamic databases.
2. **Accessible by Default:**
   - Every new component must include accessible ARIA roles, semantic HTML5 tags, high-contrast colors, and `:focus-visible` styling.
3. **Dual-Mode Preservation:**
   - The standalone zero-build `index.html` at the project root must be kept in sync with `src/pages/index.astro`.
4. **Issue-Driven Development:**
   - Work should reference the corresponding GitHub Issue number from the [28 Issues Tracker](https://github.com/benunsworth/haaf-website/issues).
   - Once an issue's acceptance criteria are verified, check off the task list and mark the issue as completed.

---

## 2. Directory Structure

```
haaf-website/
├── index.html               # Standalone zero-build preview (can be opened without Node)
├── astro.config.mjs         # Astro static configuration
├── tailwind.config.mjs      # Tailwind configuration with aviation heritage tokens
├── netlify.toml             # Netlify deployment configuration & security headers
├── package.json             # Build dependencies for cloud deployments
│
├── public/
│   ├── admin/
│   │   ├── index.html       # Sveltia CMS web interface
│   │   └── config.yml       # CMS collections schema (Events, Page Content)
│   ├── images/              # All 18 extracted aircraft photos, badges, logos
│   └── styles/              # Fallback compiled static stylesheets
│
├── src/
│   ├── layouts/
│   │   └── Layout.astro     # Main Astro layout with landmarks & CSS bundling
│   ├── pages/
│   │   └── index.astro      # Main single-page scroller template
│   ├── content/
│   │   ├── site-content.json# Editable homepage text
│   │   └── events/          # Editable airshow and appearance entries
│   └── styles/
│       └── global.css       # Complete aviation heritage design system
│
├── VOLUNTEER_HANDBOOK.md    # Plain-English guide for charity volunteers
├── MAINTENANCE.md           # Technical cutover guide & domain runbook
└── README.md                # Repository overview
```

---

## 3. Local Commands for Agents

* **Preview locally with Python (zero install):**
  ```bash
  python3 -m http.server 8080
  ```
* **Build with Astro (Node environment):**
  ```bash
  npm run build
  ```
* **Deploy to Netlify:**
  Pushes to `main` branch automatically trigger Netlify continuous deployment.
