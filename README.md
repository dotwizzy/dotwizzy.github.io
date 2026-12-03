# DwarfOS

> My personal website, disguised as a 90s operating system running on a beige CRT monitor.

**Live:** https://dotwizzy.github.io

![HTML](https://img.shields.io/badge/HTML-single%20file-E34F26?logo=html5&logoColor=white)
![No build](https://img.shields.io/badge/build%20step-none-4ADE80)
![No dependencies](https://img.shields.io/badge/dependencies-zero-A855F7)
![GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-222?logo=github)

---

## What it is

Instead of a classic portfolio page, DwarfOS boots up like an old desktop computer:
a boot sequence, a desktop with icons, draggable windows and a working terminal.
Everything about me (bio, projects, skills, contacts) lives inside its "programs",
together with a few small games and hidden extras.

| Window | What's inside |
|---|---|
| **Projects** | What I've built |
| **Skills** | What I work with |
| **Contact** | Where to find me |
| **Terminal** | A small shell with its own commands |
| **My PC / Display** | System info and display settings |
| **Paint** | A tiny paint program |
| **Sweeper / Dig** | Mini-games |
| **Trophies** | Achievements unlocked while exploring |
| **Trash, Cart, …** | Try them |

There may also be a few secrets. Ask the dwarf.

## Tech

- Plain **HTML, CSS and JavaScript** in a single `index.html`
- No frameworks, no libraries, no build step, no tracking
- `og-image.png` is the preview image shown when the link is shared

## Run it locally

Just open `index.html` in a browser. To serve it like GitHub Pages does:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Editing the content

All the content (bio, projects, skills, links, email) lives in the `CONTENT` section
at the top of the script in `index.html`: change the text there, everything else
picks it up.

## Deep links

Add a hash to the URL to open a window directly and skip the boot sequence:

`#projects` · `#skills` · `#contact` · `#terminal` · `#pc` · `#display` · `#trash` ·
`#dig` · `#sweeper` · `#cart` · `#paint` · `#trophies` · `#noboot`

Example: https://dotwizzy.github.io/#projects

## Deploy

The site is served by GitHub Pages from the `main` branch: every push to `main` is live
within a minute or two.
