# Hassan Ali — Portfolio

Personal portfolio for **Hassan Ali** (BS Computer Science student at UMT Lahore & Intern at FlyRank AI), featuring an interactive Three.js 3D shipping-container depot hero and a multi-page static site with zero build step.

## Pages

- `index.html` — Interactive 3D container-crane hero + scrollable overview (About, Recent Projects, Capabilities, Contact CTA)
- `projects.html` — Full project showcase with category filters, 4-photo galleries, and lightbox preview
- `about.html` — Profile, capabilities, technical stack, and experience/education
- `resume.html` — Inline PDF viewer and download for `public/Hassan_Ali_Resume.pdf`
- `contact.html` — Direct contact links, copy-email button, and FormSubmit contact form

## Tech Stack

- HTML5, CSS3 (`styles.css`), Vanilla JavaScript (`nav.js`)
- [Three.js 0.160.0](https://threejs.org/) via ES module import map
- Fonts: **Fraunces** + **Schibsted Grotesk** (Google Fonts)

## Local Preview

Serve the root directory with any static HTTP server:

```bash
python3 -m http.server 4173
```

Or:

```bash
npx serve .
```

Then open `http://localhost:4173` in your browser.

## Deployment

Configured in `vercel.json` for direct static deployment on Vercel with `cleanUrls: true` and no build step.
