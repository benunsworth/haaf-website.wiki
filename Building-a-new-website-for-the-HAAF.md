# Building a New Website for the Historic Army Aircraft Flight

## 1. Project Background & Drivers for Change

The Historic Army Aircraft Flight (HAAF) is a UK registered charity based at the Army Aviation Centre in Middle Wallop, Hampshire. The Flight preserves, maintains, and flies historic British Army fixed-wing and rotary-wing aircraft (including the Beaver, Scout, Sioux, Auster AOP.9, Chipmunk, and Auster Mk.1).

The current website (`haaf.uk`) was built on WordPress many years ago and is hosted on WPEngine. As an all-volunteer organization, managing this platform created significant operational friction:

1. **Security Update Fatigue:** WordPress core, database, and dozens of plugins required weekly monitoring and patching to avoid security breaches.
2. **High Hosting Costs:** WPEngine hosting incurred recurring monthly expenses that could otherwise go toward vintage aircraft maintenance and aviation fuel.
3. **Clumsy Content Management:** Built by a legacy developer, the editing workflow was confusing and unintuitive for non-technical volunteers who only wanted to post airshow dates and news.
4. **Outdated Design:** The charity board requested a fresh, modern, visual redesign centered on aircraft photography, public appearances, and an easy contact mechanism.

---

## 2. Strategic Design Decisions

Through an interactive architectural grill-me session, the following decisions were resolved:

* **Site Structure:** An **ultra-minimalist single-page scroller** with sticky anchor navigation (`#fleet`, `#about`, `#visit`, `#appearances`, `#stem`, `#support`, `#shop`, `#contact`).
* **Zero-Maintenance Hosting:** Completely static architecture hosted on **Netlify's free tier**, eliminating database vulnerabilities and reducing ongoing hosting costs to **£0/month**.
* **Cloud-First Build Pipeline:** Built with **Astro**, compiling Markdown and Content Collections in Netlify's cloud without requiring volunteers to maintain Node.js on local computers.
* **Volunteer-Friendly Admin (`/admin`):** Sveltia CMS provides a clean web form interface where volunteers log in with their email address via Netlify Identity.
* **Direct Inquiries:** Netlify Forms forwards aircraft appearance bookings and visitor messages directly to the charity's Gmail (`info@haaf.uk`) with built-in honeypot spam protection.
* **Outsourced E-Commerce:** Merchandise (coins, apparel) and donations link out to dedicated SumUp and payment channels, insulating the charity from PCI compliance and cart maintenance.

---

## 3. Epics & Issues Mapping

The modernization is structured across 6 core epics tracked in [GitHub Issues](https://github.com/benunsworth/haaf-website/issues):

* **[Epic 1: Project Foundation & Design System](https://github.com/benunsworth/haaf-website/issues/1)** — Astro setup, Tailwind configuration, and asset catalog extraction.
* **[Epic 2: Core Semantic Components & Accessibility](https://github.com/benunsworth/haaf-website/issues/5)** — Header, Hero, Fleet showcase, accessible photo galleries, and 2027 season schedule.
* **[Epic 3: Volunteer CMS (Sveltia CMS)](https://github.com/benunsworth/haaf-website/issues/11)** — Netlify Identity integration and structured schemas for events and page text.
* **[Epic 4: Inquiries, Booking & Appearance Services](https://github.com/benunsworth/haaf-website/issues/16)** — Netlify Forms email pipeline, spam honeypots, and donation tier cards.
* **[Epic 5: Quality Assurance & Performance](https://github.com/benunsworth/haaf-website/issues/21)** — WCAG 2.1 AA audits, mobile responsiveness, and Open Graph metadata.
* **[Epic 6: Volunteer Handover & Deployment Runbook](https://github.com/benunsworth/haaf-website/issues/25)** — Non-technical volunteer handbook and DNS migration from WPEngine.
