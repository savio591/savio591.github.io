<div align="center">

# thesvio — Savio Castelo

### Video Editor & Colorist · Motion Designer · Developer

Personal portfolio of **Savio Castelo**, designer, video editor and professional
colorist with 10+ years of experience, based in Macapá, Amapá — Brazil.

[![Live site](https://img.shields.io/badge/Live-saviocastelo.com.br-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://saviocastelo.com.br/)
[![Instagram](https://img.shields.io/badge/Instagram-%40thesvio-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/thesvio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-savio591-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/savio591/)
[![Email](https://img.shields.io/badge/Email-me%40saviocastelo.com.br-333333?style=for-the-badge&logo=gmail&logoColor=white)](mailto:me@saviocastelo.com.br)

</div>

---

## About

This repository contains the source of [saviocastelo.com.br](https://saviocastelo.com.br/),
my portfolio website showcasing selected work in **video editing, color grading,
motion design, visual identity and web development**.

Featured clients include Prefeitura de Macapá (via M2 Comunicação), Sebrae,
TJAP/CEJUSC and Grupo Nutriama.

## Tech stack

- **HTML5 + Tailwind CSS** (CDN) — layout and styling
- **Vanilla JavaScript** — project grid, modal details and interactions
- **Three.js / WebGL** — animated hero background
- **Google Fonts + Phosphor Icons** — typography and iconography
- **Vimeo embeds** — video project playback
- **GitHub Pages + Cloudflare** — hosting, DNS and CDN

## Project structure

```text
.
├── docs/                  # Published site (GitHub Pages output) — edit here
│   ├── index.html         # Single-page portfolio: hero, projects, services, about
│   ├── assets/            # Project cover images
│   ├── images/            # Site imagery
│   ├── sitemap.xml        # Search engine sitemap
│   └── robots.txt         # Crawler rules
└── src/                   # Legacy React version (2020) — kept for history, do not edit
```

> ⚠️ The current site is plain HTML in `docs/`. The `src/` folder holds the old
> React version and is no longer deployed.

## Running locally

No build step is required. Serve the `docs/` folder with any static server:

```bash
cd docs
python3 -m http.server 8000
# open http://localhost:8000
```

## Updating content

Projects are defined in the `projectsData` array inside `docs/index.html`.
Each entry follows this shape:

```js
{
    id: 11,
    title: "Macapá Turismo",
    category: "Vídeo Promocional & Motion",
    image: "https://i.vimeocdn.com/video/...", // local file in docs/assets/ or absolute URL
    videoUrl: "https://player.vimeo.com/video/1170819954",
    description: "Project description...",
    date: "Mar 2026",
    tech: ["DaVinci Resolve", "After Effects"],
    colSpan: "" // "lg:col-span-2" for wide cards
}
```

## Deployment

The site is published with **GitHub Pages** from the `docs/` folder on the
`master` branch, behind **Cloudflare**. Merging to `master` deploys automatically;
allow a few minutes for cache propagation.

## Contributing / conventions

- Branch names follow a versioned format, e.g. `3.1-seoImprovements`, `3.1.1-contents`.
- Commit messages, pull request titles and descriptions are written in **English**,
  following [Conventional Commits](https://www.conventionalcommits.org/)
  (`feat:`, `fix:`, `docs:`, `chore:`).
- Changes go through pull requests for review before merging to `master`.

## History

- **2020** — First versions: hand-written HTML/CSS, then React + TypeScript
  (Babel/Webpack), later Next.js experiments.
- **2025** — Rebuilt as a fast static single page in pure HTML (`docs/`).
- **2026** — SEO and positioning update: video editor/colorist focus,
  services and about sections, sitemap and structured data.

## Contact

- 🌐 [saviocastelo.com.br](https://saviocastelo.com.br/)
- ✉️ [me@saviocastelo.com.br](mailto:me@saviocastelo.com.br)
- 📷 [@thesvio](https://www.instagram.com/thesvio/) on Instagram
- 💼 [linkedin.com/in/savio591](https://www.linkedin.com/in/savio591/)

---

<div align="center">
<sub>© Savio Castelo (thesvio) · Macapá, Amapá, Brazil</sub>
</div>
