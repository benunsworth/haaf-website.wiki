# Historic Army Aircraft Flight (HAAF) — Web Project Wiki

Welcome to the central documentation wiki for the **Historic Army Aircraft Flight (HAAF)** website modernization project. 

This wiki captures all architectural decisions, design tokens, volunteer workflows, and deployment runbooks created during the initial architecture discovery, designed to complement the [28 GitHub Epics & Issues](https://github.com/benunsworth/haaf-website/issues).

---

## Executive Summary

* **Organization:** Historic Army Aircraft Flight (HAAF), Registered Charity No. 1182285
* **Base:** Army Aviation Centre, Middle Wallop, Hampshire, SO20 8DY
* **Current Site:** WordPress hosted on WPEngine at `https://haaf.uk`
* **New Platform:** Modern Astro static site with zero database vulnerabilities, hosted on Netlify Starter (£0/month) with Git-backed Sveltia CMS
* **Live Staging URL:** [haaf-website.netlify.app](https://haaf-website.netlify.app/)
* **Code Repository:** [github.com/benunsworth/haaf-website](https://github.com/benunsworth/haaf-website)

---

## Wiki Directory

```mermaid
flowchart TD
    W[HAAF Web Project Wiki]
    W --> B[Background & Goals]
    W --> A[Architecture & Security]
    W --> D[Design System & Assets]
    W --> C[Volunteer CMS Sveltia]
    W --> F[Forms & Gmail Routing]
    W --> S[E-Commerce & Shop]
    W --> Q[Accessibility WCAG AA]
    W --> R[DNS Cutover Runbook]
    W --> G[AI SDLC & Agent Guide]
```

1. **[Project Background & Goals](Building-a-new-website-for-the-HAAF)** — The catalyst for leaving WordPress, board requirements, and core success metrics.
2. **[Architecture & Tech Stack](Architecture-and-Tech-Stack)** — Deep dive into Astro static generation, Netlify edge CDN, and the zero-maintenance security model.
3. **[Design System & Aviation Heritage Aesthetic](Design-System-and-Aesthetic)** — Color palette (`--navy`, `--gold`, `--cream`, `--olive`), typography, and extracted image catalog.
4. **[Volunteer Content Management](Volunteer-Content-Management)** — Plain-English guide for trustees and volunteers updating airshows and content at `/admin`.
5. **[Forms, Email Routing & Spam Defense](Forms-and-Email-Routing)** — How appearance inquiries and messages route to the charity Gmail without spam.
6. **[E-Commerce, Shop & Donations](Ecommerce-and-Donations)** — Strategy for merchandise sales and donation collection via external SumUp integration.
7. **[Accessibility & Quality Gates](Accessibility-and-Quality-Gates)** — WCAG 2.1 AA standards, keyboard navigation, and the project Definition of Done.
8. **[Deployment & DNS Cutover Runbook](Deployment-and-DNS-Cutover)** — Step-by-step checklist for migrating `haaf.uk` DNS and canceling WPEngine.
9. **[AI SDLC & Agent Guide](AI-SDLC-and-Agent-Guide)** — Developer and AI agent reference for working within this repository in future Antigravity sessions.

---

## Quick Reference Links
* **Live Preview:** [haaf-website.netlify.app](https://haaf-website.netlify.app/)
* **Issue Tracker:** [GitHub Issues (Epics 1–6)](https://github.com/benunsworth/haaf-website/issues)
* **Local Workspace:** `/Users/benunsworth/.gemini/antigravity/scratch/haaf-website`
