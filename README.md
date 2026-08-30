# Max Geddes — Personal Portfolio

A minimal, editorial personal portfolio site. Static HTML/CSS/vanilla JS — no build step, no framework, no dependencies.

## Structure

```
.
├── index.html           # home — hero + destination cards linking to the other pages
├── career.html          # experience, skills, education
├── projects.html         # applied ML case studies
├── afl.html              # VFL football with the Sydney Swans — moments & press links
├── styles/
│   ├── reset.css        # minimal modern CSS reset
│   └── main.css         # design tokens, layout, components, dark mode, animation
├── scripts/
│   └── main.js           # theme toggle, scroll-reveal, footer year
├── assets/
│   └── resume/
│       └── Max-Geddes-Resume.pdf
└── .github/workflows/deploy.yml   # GitHub Pages deploy workflow
```

Every page shares the same header (site nav + theme toggle) and footer (contact + footer nav), and
ends with a "Back to top" button above the footer. All paths are relative, so the site works
unmodified whether served from a repo root, a `/docs` folder, or a project subpath on GitHub Pages.

## Local preview

No build step is required. Any static file server works, e.g.:

```
npx serve .
# or
python -m http.server 8000
```

Then open the printed local URL in a browser.

## Deploying to GitHub Pages

Two options:

1. **GitHub Actions (recommended)** — the included workflow at `.github/workflows/deploy.yml` builds nothing (there's nothing to build) and publishes the repo root to GitHub Pages on every push to `main`. Enable it once in the repo: **Settings → Pages → Source → GitHub Actions**.
2. **Plain branch deploy** — alternatively, set **Settings → Pages → Source → Deploy from a branch**, and point it at `main` / root (or copy the contents into a `docs/` folder and point Pages at `main` / `docs`).

## Design notes

- Editorial-futurist: warm cream/near-black base, cobalt blue accent, floating cards with soft glow, set in Fraunces (display) + Inter (body) + JetBrains Mono (labels).
- Home page is a hub — hero statement plus a grid of destination cards linking out to Career, Projects, and AFL.
- Scroll-driven reveal animations via `IntersectionObserver`, fully disabled under `prefers-reduced-motion: reduce`.
- Light/dark mode: follows system preference by default, with a manual toggle persisted to `localStorage`.
- No horizontal scroll at any viewport width — verified down to 320px, including long unbroken strings (`overflow-wrap: break-word` throughout, no fixed-width elements wider than viewport).

## Content

Career/skills/education sourced from Max's résumé. AFL content sourced from Sydney Swans match reports
and Academy coverage (linked directly from `afl.html`); the linked third-party VFL stats profile is
presented as a reference only since it disagreed with club match reports on career goals. Case study
write-ups currently have no linked repos — add links in `projects.html` under each `.case-study__link-note`
when available, and replace the placeholder LinkedIn URL if `linkedin.com/maxgeddes` isn't the full
profile slug.
