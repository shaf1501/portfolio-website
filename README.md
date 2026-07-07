# Tanjid Ahammed Shafin — Portfolio

A production-ready, fully static personal portfolio built with plain **HTML5, CSS3 and vanilla JavaScript (ES6)** — no frameworks, no build step. Designed to be hosted directly on GitHub Pages.

## ✨ Highlights

- Dark, glassmorphic UI with a teal/violet duotone accent, inspired by a "medical-scan / model-annotation" motif (nods to the site owner's medical-imaging research work)
- Fully responsive: desktop → laptop → tablet → mobile, no horizontal scroll
- Animated hero with gradient blobs, canvas particles, mouse-glow, and a typing effect
- Scroll-triggered reveal animations via `IntersectionObserver`
- Animated counters and "confidence bar" skill meters
- Tilting project cards with animated gradient borders
- Sticky navbar that shrinks and blurs on scroll, plus a scroll-progress bar
- SEO: meta description/keywords, Open Graph, Twitter Card, canonical URL, and JSON-LD `Person` structured data
- Content sourced directly from the owner's résumé — no invented projects, publications, or skills

## 📁 Project structure

```
├── index.html              # All page markup/sections
├── style.css                # Design tokens, layout, components
├── responsive.css           # Breakpoints (tablet/mobile)
├── animations.css           # Keyframes + scroll-reveal utilities
├── script.js                 # All interactivity (vanilla ES6)
├── robots.txt
├── sitemap.xml
├── README.md
└── assets/
    ├── Tanjid_Ahammed_Shafin_Resume.pdf   # Powers the "Download Resume" button
    ├── icons/
    │   └── favicon.svg
    └── images/
        ├── profile.jpg                     # Headshot (also profile.png)
        ├── project-dr-insight.svg
        ├── project-petsrology-web.svg
        ├── project-dynamic-portfolio.svg
        └── project-petsrology-mobile.svg
```

## 🔧 Before you publish — things to update

1. **Social links** — the LinkedIn, GitHub and ResearchGate links in the Contact section and footer currently point to `#`. Search `index.html` for `href="#"` inside the contact/footer blocks and replace with your real profile URLs.
2. **Project links** — each project card has "GitHub" and "Live Demo" buttons pointing to `#`. Replace with your repo/demo URLs.
3. **Canonical / Open Graph URLs** — replace `https://tanjidshafin.github.io/` in `index.html`, `robots.txt` and `sitemap.xml` with your actual GitHub Pages URL (or custom domain).
4. **Contact form** — the form currently only shows a client-side confirmation message (this is a static site, so there's no backend to send email). Wire it up to a service like [Formspree](https://formspree.io/), [Getform](https://getform.io/) or a serverless function if you want real submissions.
5. **Open Graph image** — `og-cover.jpg` is referenced but not included; add a 1200×630 image at `assets/images/og-cover.jpg` for rich link previews, or remove the tag.

## 🚀 Publish on GitHub Pages

1. Create a new GitHub repository (e.g. `your-username.github.io` for a root-domain site, or any name for a project site).
2. Push this folder's contents to the repository root:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait a minute or two — your site will be live at:
   - `https://<your-username>.github.io/` (if the repo is named `<your-username>.github.io`), or
   - `https://<your-username>.github.io/<your-repo>/` (for any other repo name).
7. Update the canonical/Open Graph/sitemap URLs (see above) to match this final URL, commit, and push again.

## 🖥️ Run locally

No build tools needed — just open `index.html` in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## ♿ Accessibility & performance notes

- Respects `prefers-reduced-motion` (disables blobs, particles, typing/scan animations)
- Visible keyboard focus states throughout
- Semantic landmarks (`header`, `main`, `footer`, `nav`) and descriptive `alt` text
- SVG project thumbnails (no external image requests, fast load, crisp at any size)
- System-native smooth scrolling with a JS fallback that accounts for the fixed navbar height
