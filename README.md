# Ajay Therala: Portfolio

Personal portfolio of Ajay Therala, Senior Software Engineer, Generative AI.

**Live site:** https://ajaytherala.github.io

## What's on the site

- **About:** headline, current role, and four stat tiles. Next to them, an animated orbit of the tech stack.
- **Experience:** one tab per role. Each tab shows the role's headline metrics, its bullet points and its tech tags.
- **Projects:** cards with custom animated SVG illustrations and links to the code.
- **Skills:** grouped skill cards and a scrolling strip of tools.
- **Research & Education:** IEEE publications (CVPRW 2024, ICAIIC 2022) and degrees.
- **Contact:** email, LinkedIn and GitHub links, plus a button that copies the email address.

## Tech

- A single static `index.html` (HTML, CSS and vanilla JavaScript) with no build step.
- [Tailwind CSS](https://tailwindcss.com/) (Play CDN), [Font Awesome](https://fontawesome.com/), [vanilla-tilt](https://micku7zu.github.io/vanilla-tilt.js/), and Google Fonts (Outfit, JetBrains Mono).
- Hosted on [GitHub Pages](https://pages.github.com/) from the `main` branch.

## Files

```
index.html                                   the whole site: markup, styles and scripts
src/Ajay Therala's Resume.pdf                resume behind every "Resume" button
src/Ajay_Therala_Professional_Photo.JPEG     profile photo
assets/img/favicon.svg                       browser tab icon
```

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Updating content

- **Resume:** replace `src/Ajay Therala's Resume.pdf` and keep the same file name, so the links keep working.
- **New role:** in the Experience section of `index.html`, add a `<button role="tab">` and a matching `<article role="tabpanel">`. Give the new tab `aria-selected="true"` and set the old tab to `"false"`.
- **New project:** copy one of the `<article>` cards in the Projects section. The illustration at the top of each card is an inline SVG; you can also swap it for an `<img>`.

## Accessibility

- When a visitor has reduced motion turned on in their system settings, all animation stops (particles, orbit, loader, typing text).
- Experience tabs work with the keyboard (arrow keys, Home and End).
- The page has a skip link and visible focus outlines.

## Deploy

Push to `main`; GitHub Pages publishes the change within a minute or two.
