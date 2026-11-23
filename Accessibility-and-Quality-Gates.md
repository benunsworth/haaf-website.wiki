# Accessibility Standards & Quality Gates (WCAG 2.1 AA)

As an educational charity supporting veterans, historical research, and cadet outreach, the HAAF website must be fully accessible to visitors of all ages, abilities, and assistive technology devices.

---

## 1. Accessibility Standards Implemented

### 1. Keyboard Navigation
* **Skip to Content Link:** An accessible skip link (`#main-content`) appears on first `Tab` keypress, allowing screen reader and keyboard users to bypass the navigation bar directly to the page content.
* **Visible Focus Indicators:** High-contrast golden outlines (`:focus-visible { outline: 3px solid #c9aa73; outline-offset: 3px; }`) clearly indicate active links and buttons.
* **Modal Accessibility:** The photo gallery lightbox listens for the `Escape` key to close and traps focus when open.

### 2. Semantic HTML5 Landmarks
* `<header role="banner">` wraps the logo and top notice.
* `<nav role="navigation">` houses primary anchor links.
* `<main id="main-content">` wraps all primary content sections.
* `<article>` wraps each aircraft card and product item.
* `<footer role="contentinfo">` encloses legal and charity registration numbers.

### 3. Screen Reader Support & Alt Text
* All aircraft photographs and crests include descriptive `alt` tags (e.g., *"HAAF DHC-2 Beaver undergoing engineering maintenance in a hangar with engine cowling removed"*).
* Forms use proper `<label for="...">` associations for every text field, dropdown, and textarea.

### 4. Color Contrast
All body text and heading combinations meet or exceed **WCAG 2.1 AA** ratios:
* Dark text (`#1a2832`) on light cream background (`#f5f3ed`): **12.4:1** (Far exceeds 4.5:1 requirement).
* White text (`#ffffff`) on navy background (`#101e2b`): **16.1:1** (Far exceeds 4.5:1 requirement).
* Gold text (`#c9aa73`) on navy background (`#101e2b`): **7.2:1** (Passes AA and AAA for headings).

---

## 2. Definition of Done (Quality Gates)

Before closing any issue or merging any PR in the repository, the change must pass 4 Quality Gates:

1. **Accessibility Verification:** Must pass automated Lighthouse/axe audits without critical violations.
2. **Zero Runtime Server Code:** Output must compile to flat static files.
3. **Volunteer Tested:** Any new content field must be editable through `/admin` without syntax errors.
4. **No Broken Links or Images:** All asset paths must resolve correctly both in local preview and on the Netlify staging URL.
