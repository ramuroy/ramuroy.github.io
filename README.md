# ramuroy.github.io

Personal portfolio of **Ramu Roy**, Embedded Systems Engineer.

The site uses a “Signal Datasheet” design language: a calm hardware-datasheet layout
with restrained embedded/terminal details. It is a static [Astro](https://astro.build)
site built with TypeScript, hand-written CSS, self-hosted fonts, and a small amount of
progressively enhanced client JavaScript.

**Live site:** https://ramuroy.github.io

## Documentation

- [Contributing — working rules](CONTRIBUTING.md)
- [Architecture and maintenance guide](docs/architecture.md)
- [Engineering decisions and rationale](docs/decisions.md)
- [2026-07-16 full-site audit report and improvement roadmap](docs/site-audit-2026-07-16.md)
  (with [unabridged findings](docs/audit-findings-full-2026-07-16.md) and
  [raw data](docs/audit-data-2026-07-16.json))
- [Remaining-work roadmap](docs/roadmap-remaining.md) and
  [release checkpoints](docs/checkpoints/) — **latest:
  [2026-09-07 hardware pass](docs/checkpoints/2026-09-07-hardware-pass.md), the
  right place to start when resuming**
- [Feature build specs](docs/design-specs/) (PF-017)
- [Change history](CHANGELOG.md)

## Requirements

- Node.js 22.12 or newer, as pinned in `.nvmrc`
- npm 10 or newer; the intended package manager is recorded in `package.json`

## Develop

```bash
nvm use          # select the repository's Node version
npm ci           # install exactly what package-lock.json records
npm run dev      # development server at http://localhost:4321
npm run check    # Astro and TypeScript diagnostics
npm run build    # production build in ./dist
npm run preview  # serve the production build locally
npm run verify   # complete release gate
```

For release-grade runtime verification there is also a real-browser smoke suite
(`scripts/browser-smoke.mjs`, 59 checks — CSP, boot overlay + power-on
choreography, scroll-driven entrances, the footer terminal, scroll-spy, no-JS
navigation, print, reduced motion, touch, 404). Playwright is installed on
demand; see the script header for usage.

`npm run verify` is the required release gate. It:

1. checks every Astro and TypeScript source file;
2. asserts the shipped font subsets retain the OpenType features the CSS
   relies on (`scripts/check-fonts.mjs`);
3. builds the compressed static site and sitemap; and
4. validates the generated HTML, metadata, CSP (including a hash check on
   every inline script), JSON-LD, anchors, local assets, external-link safety
   attributes, sitemap content, and required public files.

The generated `dist/` directory is build output and is not edited by hand.

## Editing content

The portfolio content has one primary source of truth: `src/data/site.ts`.

| Content | Export in `site.ts` |
| --- | --- |
| Name, role, contact details, availability, links, repository count | `profile` |
| Search and social metadata | `seo` |
| Navigation and section labels | `nav`, `sections` |
| Hero copy, key specifications, ticker | `hero` |
| About copy and at-a-glance data | `about` |
| Flagship project cards | `flagshipOrder` (exported as `flagship`) |
| Project grid (all entries, strongest first) | `gridProjects` |
| Employment and education | `experience`, `education` |
| Skills and protocols | `skillGroups`, `protocols` |
| Certifications and spoken languages | `certifications`, `spokenLanguages` |

All `gridProjects` entries render, in the array's order — strongest work first;
re-rank a project by moving its line. Aggregate project statistics are derived
from the full arrays rather than duplicated as hard-coded display values.

**Adding or reordering a flagship card.** Author it in `flagshipOrder` — do not
write a `fig` field, because the FIG label is derived from array position and
renumbering is automatic (PF-020). Anything that refers to a card from elsewhere
must resolve it with `figOf(slug)`, which fails the build if the slug stops
matching, rather than quoting a number that will drift.

Two fields on a flagship card are optional and carry rules:

- `metrics[]` — measured outcomes, rendered as a datasheet table separate from
  `params` (PF-019). `params` say what a thing *is*; `metrics` say what was
  *measured*. Every row needs evidence behind it — an invoice, an instrument, or
  a tool's recorded output — and `note` carries the qualifier that keeps the
  number honest. A card with no defensible numbers gets no table.
- `images[]` — board renders, layout views or photographs. `w` and `h` are
  required so the card reserves its layout box, and each `caption` must say what
  the image *is*, so a CAD render is never mistaken for a photograph of built
  hardware. Two images pair side by side on a wide card; each opens full size on
  click, and the underlying `<a href>` means that works without JavaScript.

Content rules that bind every edit: no claim may exceed what the résumé says
(PF-016); copy names the work rather than the tooling behind it (PF-018); anything
may be left out but nothing untrue may be asserted (PF-022); and the GitHub and
LinkedIn copy derives from here and the résumé rather than being written fresh
(PF-023).

`profile.githubRepoCount` is the one value that is not derived — check it against
`https://api.github.com/users/ramuroy` when repository visibility changes.

The résumé download is `public/Ramu_Roy_Resume.pdf`, built from `Resume.tex` in the
private `profile-workspace` repo. `public/og.png` is rendered from
`scripts/og-card.html`, so a text change there needs a new render. Social images, favicons,
`robots.txt` and flagship card artwork also live in `public/` — a board render
goes there and is referenced by an entry in a card's `images[]` as a root-relative path.

## Editing presentation

- Design tokens—colour, type, spacing, layout, and motion—live in
  `src/styles/tokens.css`.
- Component and responsive styles live in `src/styles/global.css`.
- Exact Latin variable-font subsets are declared in `src/styles/fonts.css` and
  bundled from the Fontsource packages at build time.
- Page sections are Astro components under `src/components/`; shared document
  metadata and client enhancements live in `src/layouts/Layout.astro`.

Preserve the progressive-enhancement contract: content must remain visible and
usable if JavaScript, `IntersectionObserver`, storage, or clipboard APIs are
unavailable, and motion must respect `prefers-reduced-motion`.

## Deployment and branch safety

Only a push to `main` triggers `.github/workflows/deploy.yml`. That workflow uses
the Node version pinned in `.nvmrc`, runs `npm ci`, executes the full
`npm run verify` gate, uploads `dist/`, and deploys it to GitHub Pages.

Every pull request and feature-branch push runs the same gate via
`.github/workflows/verify.yml`, so breakage is caught before merge.

Pushing a feature branch stores the work remotely but does **not** deploy it.
Merging to `main` requires the completed release checklist in the current
checkpoint document plus the owner's explicit approval.

GitHub Pages must use **Settings → Pages → Build and deployment → Source: GitHub
Actions**.

## Stack

Astro 7 · TypeScript · vanilla CSS custom properties · `@astrojs/sitemap` ·
self-hosted Space Grotesk Variable / Inter Variable / JetBrains Mono Variable.
There is no analytics script, client framework, or runtime font CDN.
