# Engineering Portfolio and Technical Documentation Hub

**Production Environment:** [iagofernandez.dev](https://iagofernandez.dev)

Source code for a statically generated bilingual portfolio built with Astro, TypeScript, and Tailwind CSS. It presents systems engineering, mathematical optimization, and infrastructure projects with minimal client-side JavaScript and fast edge delivery.

[![Status](https://img.shields.io/badge/status-stable-green?style=flat-square)](https://github.com/iago-fernandez/portfolio-website/releases)
[![Framework](https://img.shields.io/badge/framework-Astro-ff5a1f?style=flat-square)](https://astro.build/)
[![Styling](https://img.shields.io/badge/styling-Tailwind%20CSS-38bdf8?style=flat-square)](https://tailwindcss.com/)
[![Deployment](https://img.shields.io/badge/deployment-Cloudflare%20Pages-0051c3?style=flat-square)](https://pages.cloudflare.com/)
[![License](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)

## Core Architecture

Designed for low latency, clean semantics, and minimal client-side overhead:

* **Static Site Generation (SSG):** Built with Astro using flat HTML output (`build.format: 'file'` and `trailingSlash: 'never'`) to avoid trailing-slash redirects and serve pre-rendered pages directly.
* **Client Navigation and Prefetching:** Uses Astro `ClientRouter` transitions paired with viewport prefetching on header links for near-instant route switches.
* **Internationalization and SEO:** Supports English (`/`) and Spanish (`/es`) routes with normalized canonical URLs, `hreflang` alternates, and `1200x630` Open Graph metadata.
* **Styling Engine:** Uses Tailwind CSS v4 with class-based dark mode (`.dark`) and a unified `zinc` palette.
* **Serverless Contact Flow:** Loads Cloudflare Turnstile on demand only on contact routes and submits messages through a dedicated Cloudflare Worker over HTTPS.

## Deployment Topology

The site runs as a static frontend paired with a serverless contact endpoint on Cloudflare:

* **Edge Distribution and CI/CD:** Deployed on Cloudflare Pages with automated builds from this GitHub repository to [`iagofernandez.dev`](https://iagofernandez.dev). Explicit caching rules in `public/_headers` configure immutable caching for `/_astro/*`, 24-hour caching for `/icons/*`, and `stale-while-revalidate` caching for HTML documents.
* **Serverless API:** Contact form submissions are decoupled from the static site and processed by a Cloudflare Worker protected by Cloudflare Turnstile, keeping personal contact details out of the repository and client bundle.

## Project Structure

```text
portfolio-website/
├── public/
│   ├── icons/                      # Curated SVG technology icons
│   ├── _headers                    # Cloudflare Pages cache rules
│   ├── apple-touch-icon.png
│   ├── favicon.svg
│   ├── Iago_Fernandez_CV_EN.pdf    # Public English resume
│   ├── Iago_Fernandez_CV_ES.pdf    # Public Spanish resume
│   └── og-image.png                # 1200x630 Open Graph banner
├── src/
│   ├── assets/
│   │   └── profile.webp            # Optimized portrait image
│   ├── components/
│   │   ├── AboutMe.astro
│   │   ├── Contact.astro
│   │   ├── Experience.astro
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   ├── Hero.astro
│   │   ├── HomeDirectory.astro
│   │   ├── NotFound.astro
│   │   ├── Projects.astro
│   │   └── TechCarousel.astro
│   ├── data/
│   │   └── site.ts                 # Centralized site URLs and configuration
│   ├── i18n/
│   │   ├── ui.ts                   # English and Spanish translations
│   │   └── utils.ts                # Locale detection and path normalization
│   ├── layouts/
│   │   └── Layout.astro            # Base document, SEO, and theme bootstrap
│   ├── pages/
│   │   ├── es/                     # Spanish localized routes
│   │   ├── 404.astro
│   │   ├── about.astro
│   │   ├── contact.astro
│   │   ├── experience.astro
│   │   ├── index.astro
│   │   └── projects.astro
│   └── styles/
│       └── global.css              # Tailwind CSS entry and base styles
├── astro.config.mjs
├── CONTRIBUTING.md
├── LICENSE
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json
```

## Local Development

Ensure Node.js 22 LTS (or newer) is installed, then run:

```bash
git clone https://github.com/iago-fernandez/portfolio-website
cd portfolio-website
npm ci
npm run dev
```

The development server runs at `http://localhost:4321`.

| Command | Action |
| --- | --- |
| `npm run dev` | Start the local Astro development server. |
| `npm run build` | Compile the production static site into `./dist/`. |
| `npm run preview` | Serve the compiled `./dist/` directory locally. |

## Contributing

Contributions should follow clean, minimal client-side execution and semantic HTML standards. See [CONTRIBUTING.md](CONTRIBUTING.md) for branching conventions and Conventional Commits guidelines.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
