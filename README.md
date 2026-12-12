# Safat Khaled — Digital Portfolio

A modern, responsive, single-page portfolio site built with plain HTML, CSS, and JavaScript (no build step required).

**Live site:** deployed via GitHub Pages.

## Structure

```
digital_portfolio/
├── index.html        # Main page (all sections)
├── css/
│   └── styles.css    # Styles, design tokens, responsive rules
├── js/
│   └── script.js     # Typed headline, mobile nav, scroll reveal, stat counters
└── README.md
```

## Sections

- **Hero** — name, animated typed headline, summary, contact quick-links
- **About** — professional narrative + animated stat counters (years in IT, pillars directed, analysts mentored, direct reports led)
- **Career Highlights** — four outcome-focused highlight cards + collapsible full career history
- **Experience (full history)** — timeline of roles at OCC (Contractor → Associate → Senior Associate → Associate Principal → Manager → Director) and UTA research work
- **Projects** — project cards spanning architecture, engineering, AI, and research
- **Skills** — core competencies grouped by domain + tech bar
- **Certifications** — CSPO, Yale & Columbia ExecOnline programs
- **Education & Publication** — B.S. Physics (UTA) + HEP publication
- **Contact** — email, phone, LinkedIn

## Running Locally

Just open `index.html` in a browser, or serve it:

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then visit `http://localhost:8080`.

## Deploying

This site is already deployed with **GitHub Pages**. To publish updates:

```bash
git add .
git commit -m "Describe your change"
git push
```

GitHub Pages will rebuild and serve the updated site automatically within a minute or two.

## Customizing

- **Colors / fonts**: edit the CSS variables at the top of `css/styles.css` (`:root`).
- **LinkedIn URL**: update the `href` in the contact section of `index.html`.
- **Photo**: add an `<img>` in the `.hero__inner` block if desired.
- **Dates / roles**: all career entries live in the timeline inside `index.html` (search for `timeline__item`).