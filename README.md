# Nabheya Technologies — portfolio site

A lightweight marketing site built with semantic HTML, CSS, and vanilla JavaScript. Motion uses
vendored, open-source **GSAP 3.13 + ScrollTrigger** (`vendor/`), so no CDN or build step is needed
at runtime.

The animation language is inspired by an REA inspection of apple.com: scroll-group reveals,
lazy-image wipes, pinned horizontal galleries, sticky step-through visuals, parallax layers,
count-up metrics, magnetic buttons, and an infinite tech marquee. `prefers-reduced-motion` is
respected.

## Run locally

No install step is required. From this directory:

```bash
python3 -m http.server 4173
```

Then open <http://localhost:4173>.

You can also simply open `index.html` in a browser.

## Structure

- `index.html` — page content and structure
- `styles.css` — responsive design system and animation styles
- `script.js` — GSAP timelines, ScrollTriggers, filters, and form handling
- `favicon.svg` — N + growth-arrow brand symbol
- `vendor/gsap.min.js`, `vendor/ScrollTrigger.min.js` — vendored motion libraries

The contact form opens the visitor's email client with a prefilled brief; no backend or credentials
are needed.
