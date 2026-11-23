# Architecture & Technical Stack

## 1. System Architecture

```mermaid
flowchart TD
    subgraph Visitors ["Public Web Traffic"]
        V[Visitors / Mobile / Desktop]
        V -->|Browse haaf.uk| CDN[Netlify Global Edge CDN]
        V -->|Submit Inquiries| Forms[Netlify Forms]
        Forms -->|Instant Forward| Gmail[Charity Gmail: info@haaf.uk]
        V -->|Click Shop / Donate| External[SumUp / External Checkout]
    end

    subgraph Editorial ["Volunteer Editorial Workflow"]
        Vol[Volunteer Editor] -->|Visits haaf.uk/admin| Auth[Netlify Identity Login]
        Auth -->|Email & Password / Magic Link| CMS[Sveltia CMS]
        CMS -->|Commits Markdown & Media| GH[(GitHub Repository)]
    end

    subgraph CI_CD ["Automated Cloud Pipeline"]
        GH -->|Git Push Trigger| Build[Astro Cloud Build Step]
        Build -->|Deploys Static HTML/CSS| CDN
    end
```

---

## 2. Core Technologies

| Layer | Technology | Function | Cost |
| :--- | :--- | :--- | :--- |
| **Static Site Generator** | **Astro 4.x / 5.x** | Compiles semantic templates and content collections into static HTML/CSS. Zero client-side JS overhead by default. | **£0** (Open Source) |
| **Styling** | **Tailwind CSS + Custom Palette** | Custom utility classes matching the Army Aviation design system (`--navy`, `--gold`, `--cream`, `--olive`). | **£0** (Open Source) |
| **Hosting & Edge CDN** | **Netlify (Starter Tier)** | Global high-availability CDN, automatic Let's Encrypt SSL, continuous deployment from GitHub. | **£0 / month** |
| **Volunteer CMS** | **Sveltia CMS** | Fast, modern, zero-build Git-based CMS running directly in the browser at `/admin/`. | **£0** (Open Source) |
| **Authentication** | **Netlify Identity** | Invite-only email and password login for volunteer editors. No GitHub accounts required for editors. | **£0 / month** (up to 1,000 users) |
| **Form Processing** | **Netlify Forms** | Serverless form handling with built-in honeypot spam protection and instant email alerts. | **£0 / month** (up to 100 entries/mo) |
| **Repository & CI** | **GitHub** | Version control, issue tracking, and automated deployment trigger. | **£0** (Free for public/private) |

---

## 3. The Zero-Maintenance Security Model

### Why WordPress Was Vulnerable
* WordPress executes PHP code live on a server 24/7.
* Every HTTP request queries an active MySQL database.
* Dozens of third-party plugins regularly suffer security vulnerabilities, requiring constant emergency patching.
* Automated botnets hammer `/wp-login.php` continuously.

### Why Static Astro on Netlify Is Immune
* **No Server Software:** There is no PHP engine or Node process listening for incoming web requests.
* **No Database:** Flat HTML and CSS files cannot be SQL-injected.
* **Immutable Deployments:** Every Netlify deploy is atomic and immutable. If an issue occurs, rolling back takes 1 second.
* **Zero Patching Burden:** You can leave the repository completely untouched for 3 years, and the site will remain 100% secure.

---

## 4. Dual-Mode Local vs. Cloud Development

To ensure volunteers and future maintainers never struggle with Node.js on personal computers:

1. **Local Mode (Zero Tools Needed):**
   - The repository includes a standalone `index.html` referencing `/images/`.
   - Anyone can double-click `index.html` or run `python3 -m http.server 8080` to view the full website locally without installing Node, npm, or any build tools.
2. **Cloud Mode (Automated):**
   - Astro compiles `src/pages/index.astro` inside Netlify's cloud environment using Node 20.
   - Volunteers edit via `/admin`, GitHub commits the change, and Netlify builds and deploys in ~30 seconds.
