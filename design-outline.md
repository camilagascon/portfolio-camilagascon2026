# index.html — Design Outline

## Page-level setup
- Fonts: General Sans (Fontshare) + Inter (Google Fonts)
- Colors: --red #fd0501 | --violet #2c04bc | --green #1cbf87 | --violet-light #ab92ec
- SPA: multiple `.view` divs, only one `.active` at a time, JS routing via `goTo(id)`
- Nav height: 60px; page padding: 56px sides

---

## Sections (in DOM order)

### 1. `<nav>` — fixed top bar
- Left: "Camila Gascon" in red, click → `goTo('home')`
- Right: "Resume" link → Google Doc (target _blank), with external-link SVG
- Gains `.scrolled` border on scroll

### 2. Scroll dots — fixed right rail
- 4 dots: Hero / Work / About / Contact
- Active dot updates on scroll; hidden on case-study views

### 3. `#view-home` — Home view (default active)

#### 3a. Hero `#hero`
- Animated starburst PNG (`assets/starburst-red.png`) + circular headshot (`assets/camila-headshot.png`)
- Bio: "I'm **Camila**, a data-driven Product Designer with **5+ years** experience creating web and mobile apps for over **20M+ monthly users.**"

#### 3b. Work list `#work`
- Eyebrow label: "Select work"
- 3 `.work-card` rows — 2-col grid (meta left, image panel right), scroll-reveal entrance

| # | Title | Tags | Image bg | Link |
|---|-------|------|----------|------|
| 1 | AI powered Onboarding to help workers find jobs fast | Native App, Growth | #2c04bc violet | `case-jobcase.html` (external page) |
| 2 | B2B Employer Dashboard Rebrand | 2 Sided Marketplace, Desktop | #b39ddb lavender | `goTo('case-employer')` |
| 3 | Auto Care Experience App | Native App, UX/UI Design | #1cbf87 green | `goTo('case-toyota')` |

#### 3c. About `#about`
- 2-col grid: bio text (left) | `assets/about-grid.png` (right)
- 3 paragraphs: architecture background → Jobcase/accessibility → personal interests

#### 3d. Footer `#contact`
- Left: eyebrow "Contact" + email `gascon.camila@gmail.com` + "Open to new opportunities · Boston, MA"
- Right: "© 2026"

---

### 4. `#view-case-jobcase` — Jobcase Onboarding case study
- Back → home; eyebrow violet; hero image violet bg
- Sections: Problem · Research insights · Building the right thing · Project results (30%, 4.2×)
- Case nav: ← All work | B2B Dashboard →

### 5. `#view-case-employer` — B2B Dashboard case study
- Back → home; eyebrow purple; hero image lavender bg
- Sections: Problem · Challenges · Final design · Project results (40%, 2×)
- Case nav: ← AI Onboarding | Auto Care App →

### 6. `#view-case-toyota` — Auto Care case study
- Back → home; eyebrow green; hero image green bg
- Sections: Problem · Research insights · Final design · Project results (68%, 4.8★)
- Case nav: ← B2B Dashboard | All work →

---

### 7. Tweaks panel (hidden by default, shown via postMessage)
- 4 controls: Animated starburst toggle | Card hover lift toggle | Scroll reveals toggle | Card layout select

---

## Assets needed (all in `assets/`)
- `starburst-red.png` ✓
- `camila-headshot.png` ✓
- `case-jobcase-onboarding.png` ✓
- `case-jobcase-web.png` ✓
- `case-toyota-app.png` ✓
- `about-grid.png` ✓
