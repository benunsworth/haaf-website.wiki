# Design System & Aviation Heritage Aesthetic

The visual aesthetic of the new HAAF website was derived directly from the volunteer team's approved design concept (`HAAF_2027_Website_Visiting_Aircraft_Update.html`). It combines British Army aviation heritage with clean, high-contrast, modern responsive design.

---

## 1. Color Palette

```
--navy:    #101e2b (Deep Aviation Navy — headers, hero gradients, dark cards)
--navy2:   #1b3040 (Secondary Navy — active states, borders)
--olive:   #6d755a (British Army Aviation Khaki / Olive — military heritage accents)
--gold:    #c9aa73 (Heritage Gold / Brass — highlights, buttons, seals, badges)
--goldDark:#80623b (Deep Gold — text accents, arrows)
--cream:   #f5f3ed (Warm Parchment / Cream — primary body background)
--ink:     #1a2832 (Deep Charcoal Ink — primary high-contrast body text)
--surface: #e6e3d9 (Card and notice surface tint)
```

All color pairings are tested to meet or exceed **WCAG 2.1 AA** contrast ratios (minimum 4.5:1 for normal text, 3:1 for large headings).

---

## 2. Typography

* **Headings (`font-family: Georgia, Cambria, serif`):** Classic, dignified serif typography evokes historical British military aviation heritage and official flight logs.
* **Body (`font-family: Arial, Helvetica, sans-serif`):** Clean, crisp, neutral sans-serif body text ensures maximum legibility across mobile screens, tablets, and desktop displays.

---

## 3. Extracted Asset Catalog (`/public/images/`)

All 18 assets have been extracted from the design concept and organized into the repository:

| File Name | Description & Use |
| :--- | :--- |
| `logo.webp` | Official HAAF proposed new logo (gold wings & crest on navy badge) |
| `haaf-heraldic-badge.webp` | HAAF heraldic badge featuring the British Army lion crest |
| `logo-footer.webp` | Footer branding variant |
| `auster-aop9.jpg` | Auster AOP.9 XR244 on the apron at Middle Wallop |
| `auster-wallop.jpg` | Auster AOP.9 side profile on the airfield |
| `auster-appearance.jpg` | Auster AOP.9 display appearance card |
| `beaver-airfield.jpg` | DHC-2 Beaver XP820 front 3/4 airfield view |
| `beaver-ground.jpg` | DHC-2 Beaver XP820 static ground photograph |
| `beaver-maintenance.jpg` | Beaver in hangar undergoing engine cowling maintenance |
| `cockpit-hangar.jpg` | Atmospheric B&W cockpit view looking forward across dual controls |
| `skeeter.jpg` | Saunders-Roe Skeeter light observation helicopter card |
| `skeeter-flight.jpg` | Historic reference photograph of Skeeter in flight |
| `gazelle.jpg` | Westland Gazelle turbine helicopter card |
| `gazelle-ground.jpg` | Historical photo of Army Gazelle on the ground (Dave Taskis) |
| `visiting-aircraft.jpg` | Historic dark-colored military aircraft displayed inside hangar |
| `spitfire.jpg` | Camouflaged Supermarine Spitfire with RAF roundel inside HAAF hangar |
| `beaver-trolley-coin.jpg` | HAAF Beaver trolley coin merchandise photo |
| `beaver-challenge-coin.jpg` | HAAF Beaver XP820 challenge coin product artwork |

---

## 4. Single-Page Anatomy & Sections

1. **Top Notice:** `MIDDLE WALLOP, HAMPSHIRE · SO20 8DY` with quick telephone/inquiry trigger.
2. **Sticky Header:** HAAF logo, seal, and smooth-scrolling anchor links.
3. **Hero:** *"Keeping Army Aviation History Alive."* with dual CTAs (*Explore Fleet* & *Support HAAF*).
4. **The Fleet ("Meet the Aircraft"):** Cards for Beaver, Scout, Sioux, Auster AOP.9, Chipmunk, Auster Mk.1, and static displays.
5. **Photo Galleries:** Interactive tabbed photograph viewer with accessible modal lightbox.
6. **Visiting Aircraft:** Showcase of visiting historic warbirds and hangar features.
7. **Visits & 2027 Season:** Hangar open day info and upcoming airshow schedule.
8. **Book the Flight:** Request an Aircraft Appearance form.
9. **STEM & Education:** Outreach program inspiring future aviation engineers.
10. **Support HAAF:** Interactive donation tier selector (£10, £25, £50, £100, custom).
11. **Shop:** Merchandise preview linking out to the SumUp online store.
12. **Find Us:** Middle Wallop airfield map and visitor driving directions.
13. **Footer:** Charity registration number (1182285), copyright, and navigation.
