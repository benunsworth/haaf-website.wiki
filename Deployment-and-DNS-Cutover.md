# Deployment & DNS Cutover Runbook (Leaving WPEngine)

This runbook outlines the step-by-step procedure for pointing `haaf.uk` away from WPEngine to Netlify, provisioning SSL, and safely decommissioning the legacy WordPress hosting.

---

## Pre-Cutover Verification Checklist

- [x] Full static website compiled and tested on staging: `https://haaf-website.netlify.app/`
- [x] All 18 aircraft images, crests, and product photos loading cleanly.
- [x] Netlify Identity enabled on `haaf-website` site settings.
- [x] Netlify Forms tested and verified forwarding to `info@haaf.uk`.
- [x] Charity Board approval received on the staging design.

---

## 1. Domain Configuration in Netlify

1. Log into your Netlify dashboard at [app.netlify.com](https://app.netlify.com).
2. Go to **Site configuration** -> **Domain management**.
3. Click **Add a domain**.
4. Enter `haaf.uk` and click **Verify**.
5. When prompted, confirm that you want to add both `haaf.uk` and `www.haaf.uk`.
6. Set `haaf.uk` (or `www.haaf.uk`) as the primary domain based on your Board preference.

---

## 2. Updating DNS Records at Domain Registrar

Log into your domain registrar (e.g., 123-Reg, GoDaddy, Namecheap, Cloudflare, etc.) where `haaf.uk` is registered:

### Records to Update:
| Type | Name / Host | Value / Target | TTL |
| :--- | :--- | :--- | :--- |
| **A** | `@` (or blank) | `75.2.60.5` *(Netlify Load Balancer)* | 3600 (1 hour) |
| **CNAME** | `www` | `haaf-website.netlify.app.` | 3600 (1 hour) |

> [!WARNING]
> **Email Preservation:** Do NOT modify or delete any existing **MX**, **TXT (SPF/DKIM)**, or **CNAME** records for your email provider (e.g. Google Workspace / Gmail). Only update the root `A` and `www` records.

---

## 3. SSL Certificate Provisioning

* Netlify automatically detects when DNS points to their servers and automatically requests an SSL certificate from **Let's Encrypt**.
* This typically provisions automatically within **15–30 minutes**.
* Once active, all HTTP traffic will automatically redirect to secure HTTPS.

---

## 4. Decommissioning WPEngine

1. Monitor traffic and form submissions on `haaf.uk` for **48 hours** following DNS cutover.
2. Confirm that all incoming appearance and contact inquiries arrive in `info@haaf.uk`.
3. Download a full final backup of the legacy WordPress site from WPEngine for historical archive.
4. Cancel the WPEngine hosting account to stop all recurring monthly fees.
