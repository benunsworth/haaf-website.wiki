# Volunteer Content Management (Sveltia CMS)

## 1. Overview for Non-Technical Volunteers

The HAAF website uses **Sveltia CMS**, a modern, lightweight editorial panel that runs directly in any web browser at:

👉 **`https://haaf.uk/admin`** *(or `https://haaf-website.netlify.app/admin` during staging)*

Volunteers do **not** need GitHub accounts, software installations, or coding knowledge.

---

## 2. Volunteer Login via Netlify Identity

```mermaid
sequenceDiagram
    participant Vol as Volunteer Editor
    participant Admin as haaf.uk/admin
    participant Netlify as Netlify Identity
    participant GH as GitHub Repository

    Vol->>Admin: Enters Email & Password
    Admin->>Netlify: Validates Credentials
    Netlify-->>Admin: Grants Secure JWT Token
    Admin-->>Vol: Displays Visual Dashboard
    Vol->>Admin: Edits Airshow Date & Clicks Publish
    Admin->>GH: Creates Git Commit via Netlify Git Gateway
    GH-->>Netlify: Triggers Automated Rebuild (30s)
```

1. **Invite-Only Access:** The Web Administrator sends an email invite from the Netlify dashboard.
2. **Setting a Password:** The volunteer clicks the link in their email and sets a password.
3. **Logging In:** Going to `/admin` prompts for email and password. Magic link login (passwordless) is also supported.

---

## 3. Collections & Fields

The CMS is configured via `public/admin/config.yml` with two primary sections:

### 1. Appearances & Events (`src/content/events/`)
Used to publish upcoming airshows, memorial flypasts, and hangar open days.
* **Event Title:** e.g. *Midlands Air Festival 2027*
* **Date / Date Range:** e.g. *30 May – 1 June 2027*
* **Location / Venue:** e.g. *Ragley Hall, Warwickshire*
* **Aircraft Attending:** e.g. *Sioux AH.1 & Auster AOP.9*
* **Status:** Dropdown (*Confirmed*, *Provisional*, or *Completed*)
* **Description / Notes:** Rich-text box for visitor details
* **External Ticket / Info Link:** Optional website link

### 2. Page Content (`src/content/site-content.json`)
Used to edit general website copy without altering layouts:
* **Top Notice:** Location header text
* **Hero Section:** Eyebrow, Title, and Subtitle
* **About Us:** Narrative on Middle Wallop and army aviation heritage
* **STEM & Education:** Educational outreach text
* **Support:** Donation call to action text
* **Shop URL:** External SumUp link
* **Charity Registration:** Legal registration line

---

## 4. How to Invite New Volunteer Editors

1. Log into your Netlify dashboard at [app.netlify.com](https://app.netlify.com).
2. Select the `haaf-website` site.
3. Click the **Identity** tab at the top.
4. Click the **Invite users** button.
5. Enter the volunteer's email address and click Send.
