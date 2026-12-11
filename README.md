# Safat Khaled — Digital Portfolio

A modern, responsive, single-page portfolio site for **Safat Khaled**, Director of Business Systems Analysis. Built with plain HTML, CSS, and vanilla JavaScript — no frameworks, no build step, zero dependencies.

## ✨ Features

- **Typed headline effect** — rotating job titles in the hero
- **Animated stat counters** — years of experience, team size, etc., triggered on scroll
- **Scroll-reveal animations** — cards fade in via IntersectionObserver
- **Career highlights grid** + collapsible full career timeline
- **Projects showcase** — fintech architecture, AI/LLM work, research, and this site
- **Responsive layout** with sticky nav and a mobile hamburger menu
- **Accessible** — semantic HTML, ARIA labels, viewport meta

## 📁 Structure

```
digital_portfollio/
├── index.html        # All sections in one page
├── css/
│   └── styles.css    # Design tokens (:root variables), layout, responsive rules
├── js/
│   └── script.js     # Typed headline, mobile nav, scroll reveal, counters, footer year
└── README.md
```

## 🧩 Sections

1. **Hero** — name, animated typed title, summary, contact quick-links
2. **About** — professional narrative + animated stats
3. **Career Highlights** — four headline cards + expandable full OCC/UTA timeline
4. **Skills** — competencies grouped by domain + tech bar
5. **Projects** — six project cards spanning architecture, engineering, AI, research
6. **Certifications** — CSPO, Yale & Columbia ExecOnline programs
7. **Education & Publication** — B.S. Physics (UTA) + HEP publication
8. **Contact** — email, phone, LinkedIn

## 🚀 Running Locally

Just open `index.html` in a browser, or serve the folder:

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then visit <http://localhost:8080>.

## 🌐 Deploying with GitHub Pages

1. Push this folder to a GitHub repository
2. Go to **Settings → Pages**
3. Under **Source**, select `Deploy from a branch`, pick `main` (or `master`) and `/ (root)`
4. Save — your site goes live at `https://<your-username>.github.io/<repo-name>/`

> **Tip:** to publish at `https://<your-username>.github.io`, name the repository `<your-username>.github.io`.

## 🎨 Customizing

- **Colors / fonts:** edit the CSS variables at the top of `css/styles.css` (`:root`)
- **Typed titles:** edit the `titles` array in `js/script.js`
- **Stats:** change the `data-count` attributes in `index.html`
- **Content:** all copy lives directly in `index.html`, section by section

---

© Safat Khaled · Built with plain HTML/CSS/JS