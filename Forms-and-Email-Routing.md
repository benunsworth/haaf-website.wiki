# Forms, Email Routing & Spam Defense

The HAAF website includes two dedicated forms designed to capture visitor inquiries and forward them directly to the charity's Gmail account (`info@haaf.uk`).

---

## 1. Form Configurations

### Form 1: Aircraft Appearance Request (`#appearances`)
Used by airshow organizers, military event coordinators, film producers, and memorial planners:
* **Form Name:** `appearance-enquiry`
* **Fields:**
  * Event Type (Airshow, Flypast, Static Display, Hangar Visit, Memorial)
  * Requested Aircraft (Beaver, Scout, Sioux, Auster AOP.9, Chipmunk, Auster Mk.1, or Multiple)
  * Event Date / Date Range
  * Venue / Location (Airfield or coordinate)
  * Contact Name
  * Email Address
  * Detailed Requirements

### Form 2: STEM & General Inquiries (`#stem` & `#contact`)
Used by schools, cadet squadrons, colleges, and general supporters:
* **Form Name:** `stem-enquiry`
* **Fields:** Contact Name, Email, Organization, Inquiry Type, Message.

---

## 2. Serverless Email Pipeline via Netlify Forms

```mermaid
flowchart LR
    Visitor[Visitor Submits Form] --> Honeypot{Bot Honeypot Filled?}
    Honeypot -- Yes --> Drop[Silently Drop Submission]
    Honeypot -- No --> Netlify[Netlify Forms Processing]
    Netlify --> Gmail[Instant Email to info@haaf.uk]
    Netlify --> Modal[Show Clean Thank-You Confirmation]
```

1. **HTML Attributes:** Both forms use standard HTML with Netlify attributes:
   ```html
   <form name="appearance-enquiry" method="POST" data-netlify="true" netlify-honeypot="bot-field">
   ```
2. **Instant Forwarding:** When Netlify receives a submission, it triggers an instant email alert to the charity Gmail address configured in Netlify Settings (`info@haaf.uk`).
3. **No Mail Server to Maintain:** No PHP `mail()` function, no SMTP credentials stored in code, and zero server configuration.

---

## 3. Spam Defense Strategy

1. **Invisible Bot Trap (Honeypot):**
   ```html
   <p style="display:none;">
     <label>Don’t fill this out: <input name="bot-field" /></label>
   </p>
   ```
   Automated web scraper bots automatically fill out every input field they find. When the hidden `bot-field` contains any value, Netlify silently drops the submission without notifying your inbox.
2. **Akismet Spam Filtering:** Built-in serverless heuristics analyze spam patterns.
3. **Optional Cloudflare Turnstile:** If spam bots ever become sophisticated, a Cloudflare Turnstile CAPTCHA can be added with a single script tag without requiring user puzzles.
