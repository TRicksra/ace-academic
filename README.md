# Ace Academic Solutions — Marketing Website

A fully responsive marketing website and ad campaign for **Ace Academic Solutions**, a fictional educational-technology company that provides *legitimate* academic support: tutoring, study planning, practice assessments, and exam preparation.

Built for the HACC *Advanced Graphic Design & Front-End Web Development* semester project.

**Live demo:** `https://<your-username>.github.io/ace-academic/` *(replace after deploying — see below)*

---

## Project Overview

The site is a single-page landing experience with a matching digital ad set. It demonstrates graphic design, responsive front-end development, interactive JavaScript, accessibility, and production deployment.

**Included deliverables**

| File | Description |
|------|-------------|
| `index.html` | The complete responsive website (HTML + CSS + JS, self-contained) |
| `assets/logo.svg` | Full horizontal logo (graduation cap + gear mark) |
| `assets/logo-mark.svg` | Icon-only mark (favicon / compact use) |
| `assets/ad-social-1080x1080.png` | Social media advertisement (1080 × 1080) |
| `assets/ad-banner-728x90.png` | Web banner advertisement (728 × 90) |
| `assets/ad-social-source.svg`, `assets/ad-banner-source.svg` | Editable vector sources for the ads |
| `AI-DOCUMENTATION.md` | Required AI usage report, prompt log, and reflection |

---

## Technologies Used

- **HTML5** — semantic structure (`header`, `nav`, `main`, `section`, `figure`, `footer`)
- **CSS3** — custom properties, CSS Grid, Flexbox, `clamp()` fluid type, media queries
- **JavaScript (vanilla)** — no frameworks or dependencies
- **SVG** — vector logo and advertisements
- **Google Fonts** — Poppins (display) + Inter (body)

No build step and no npm dependencies — the site runs directly in any browser.

---

## Features

**Required sections:** Navigation bar · Hero · About · Services grid · Testimonials · Pricing · Contact form · Footer

**Interactive JavaScript**
- **Price calculator** — base package $499, optional extra sessions ($60 each), and an **Urgent 24-Hour Support** checkbox that applies a **20% rush fee**; total updates live.
- **Live chat mock-up** — an accessible pop-up support assistant with keyword-aware canned replies (opens from the floating button or from any service card).
- **Contact form validation** — validates **name**, **email**, and **message** in JavaScript, shows inline errors, moves focus to the first invalid field, and displays a success confirmation.
- **Responsive mobile menu** — hamburger toggle with `aria-expanded` state.

**Accessibility**
- Semantic HTML landmarks and a "Skip to main content" link
- `alt` text on all images, `aria-label` / `aria-live` / `role` where appropriate
- Full keyboard navigation with visible focus styles
- WCAG-conscious color contrast (dark cyan `--cyan-ink` used for text on white)
- `prefers-reduced-motion` respected

**Responsive design** — verified at mobile (390px), tablet (≤960px), and desktop (1280px+).

---

## Installation (run locally)

No dependencies required.

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/ace-academic.git
cd ace-academic

# 2. Open in a browser — either double-click index.html, or serve it:
python3 -m http.server 8000
# then visit http://localhost:8000
```

---

## Deployment

The site is a static site and deploys to any static host with no configuration.

### GitHub Pages
1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source: Deploy from a branch**, branch **`main`**, folder **`/ (root)`**.
4. Save. Your site publishes at `https://<your-username>.github.io/ace-academic/`.

### Netlify
1. Log in to Netlify → **Add new site → Import an existing project**.
2. Connect your GitHub repo.
3. Leave build command empty and set the **publish directory** to `/` (root). Deploy.

### Vercel
1. Log in to Vercel → **Add New → Project** and import the repo.
2. Framework preset: **Other**. No build command; output directory `/`. Deploy.

---

## Screenshots

> Add screenshots after deploying. Suggested captures: desktop hero, services grid, pricing calculator with the rush fee applied, mobile menu open, and the live-chat pop-up.

```
/screenshots/desktop-hero.png
/screenshots/pricing-calculator.png
/screenshots/mobile-menu.png
/screenshots/live-chat.png
```

---

## AI Disclosure Statement

This project was developed with the assistance of **Anthropic's Claude** (an AI assistant). AI was used to help generate the initial logo and advertisement SVGs, scaffold the HTML/CSS/JS, and draft documentation. All AI-assisted output was reviewed, tested, and edited by the student. A complete prompt log, description of human contributions, and reflection are provided in **[`AI-DOCUMENTATION.md`](./AI-DOCUMENTATION.md)**, as required by the assignment.

---

## Academic Integrity Note

Ace Academic Solutions is a **fictional** company created for this coursework. As specified in the brief, its services are *legitimate academic support* — tutoring, coaching, study planning, and practice assessments that help students learn honestly. The site copy and footer explicitly state that the company does **not** complete coursework or take exams on a student's behalf.

---

## License

Created for educational purposes (HACC coursework). Fonts are licensed under the Open Font License via Google Fonts.
