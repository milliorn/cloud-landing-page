# Cloud Landing Page

A small, responsive marketing landing page for a fictional cloud service, built with React, TypeScript and Tailwind CSS.

**Live demo: [milliorn.github.io/cloud-landing-page](https://milliorn.github.io/cloud-landing-page/)**

![Cloud Landing Page preview](public/preview.png)

The page itself is simple: a single scrolling page with a navbar, hero, about, support, platform, pricing and footer sections. I maintain it as a small codebase I care about, and the notes below cover the decisions behind it and the problems fixed along the way.

---

## Tech stack

- **React 19** for the components. The page is static content, so there is no router or state library; the only state is the mobile menu toggle.
- **TypeScript in strict mode**, plus the stricter index-access and optional-property checks (see [`tsconfig.json`](tsconfig.json)). On a project this size they cost little and catch real mistakes.
- **Tailwind CSS** (3.4, via Create React App's built-in PostCSS) for all styling: no per-component CSS files, plus a small `@layer base` in `src/index.css` for global defaults.
- **react-scroll** for smooth scrolling between sections. Each link also carries a real `href="#section"`, so the rendered page exposes ordinary fragment links.
- **Create React App (`react-scripts` 5)** for building. CRA is deprecated and ignores the local `postcss.config.js`, so the Tailwind 4 packages in `devDependencies` aren't used yet. Moving to Vite and Tailwind 4 is tracked in [#505](https://github.com/milliorn/cloud-landing-page/issues/505).
- **GitHub Pages** for hosting, deployed by GitHub Actions.

---

## Engineering notes

- **Broke a circular import between section barrels and their children** ([#478](https://github.com/milliorn/cloud-landing-page/pull/478)). Hero and Pricing kept their data as pre-built JSX in `index.tsx`, and their sub-components imported it back through `./index`. The data now lives in `heroData.ts` and `pricingData.ts` as plain arrays, and each component maps it to JSX itself.
- **Turned a broken form into an honest placeholder** ([#481](https://github.com/milliorn/cloud-landing-page/pull/481)). The footer newsletter form posted to `/subscribe`, but GitHub Pages has no backend, so every submit failed. It now prevents submission until a real form service is chosen.
- **Replaced leftover boilerplate** ([#480](https://github.com/milliorn/cloud-landing-page/pull/480)). The web manifest still said "Create React App Sample", and a preload hint for the hero image was commented out. The manifest now has the real name, and the hero image is preloaded on screens 640px and wider, where it is shown.
- **Removed a workflow that had never worked** ([#488](https://github.com/milliorn/cloud-landing-page/pull/488)). A "rebase cascade" workflow commented `@dependabot rebase` on open PRs after each merge. Dependabot rejected every one of those comments, and its default rebase behavior already covered the job, so the workflow was deleted instead of patched further.
- **Automated deploys, including after bot merges** ([#526](https://github.com/milliorn/cloud-landing-page/pull/526)). The live site had fallen 14 commits behind `main` because deploys were manual. Deploys now run on every push to `main`. Pushes made with `GITHUB_TOKEN` don't trigger workflows, so Dependabot automerges never fired that push trigger. The automerge workflow now waits for the merge and dispatches the deploy itself.
- **Type-check before deploying** ([#527](https://github.com/milliorn/cloud-landing-page/pull/527)). PRs can merge against an out-of-date `main`, so the deploy job type-checks and builds the merged result and stops if either fails.
- **Pinned every action to a commit SHA** ([#528](https://github.com/milliorn/cloud-landing-page/pull/528)), with Dependabot grouping action updates into one monthly PR.

---

## Getting started

Requires Node.js 20+ (CI uses the current LTS).

```bash
git clone https://github.com/milliorn/cloud-landing-page.git
cd cloud-landing-page
npm install
npm start          # dev server at http://localhost:3000
```

| Script              | What it does                                                   |
| ------------------- | -------------------------------------------------------------- |
| `npm start`         | CRA dev server with hot reload                                 |
| `npm run build`     | Production build into `build/` (also runs CRA's ESLint checks) |
| `npm run tsc:build` | Full type-check, no output                                     |
| `npm run tsc:watch` | Type-check in watch mode                                       |

---

## Project structure

```text
.github/            # CI, deploy and Dependabot (see below)
public/             # index.html, manifest, images
src/
  App.tsx           # composes the sections in page order
  index.css         # Tailwind directives + base-layer defaults
  components/       # section folders, Platform.tsx, small shared pieces
```

Most sections are a folder with an `index.tsx` root and small sub-components beside it; the simpler Platform section is a single `Platform.tsx`. Repeated content (stats, service chips, pricing features, footer links) lives in `as const` arrays that the components map over, keyed by a stable field rather than the array index.

---

## CI and deployment

Each workflow in [`.github/workflows/`](.github/workflows) has a header comment explaining it. In short:

- **On every PR to `main`:** type-check and build (`ci.yml`), block newly added vulnerable dependencies (`dependency-review.yml`), and give branch protection a single check that waits for the others (`merge-gatekeeper.yml`).
- **Dependabot:** npm patch/minor and all GitHub Actions updates auto-merge after the required checks pass (`automerge.yml`). npm majors are ignored.
- **Deploy:** every push to `main` builds and publishes to Pages (`deploy.yml`). To redeploy without a commit, run `gh workflow run deploy.yml`.
- If you fork the repo, update `homepage` in `package.json` (CRA uses it as the asset base path) and set **Settings → Pages → Source** to **GitHub Actions**.

---

## Lighthouse

All four Lighthouse categories scored 100 in a local run (`localhost:3000`) when this screenshot was taken.

![Lighthouse scores](public/lighthouse.png)

---

## Contributing

Branch from `main` using a [Conventional Commits](https://www.conventionalcommits.org/) type prefix (for example `fix/navbar-focus`), make sure `npm run tsc:build` and `npm run build` pass, and open a PR with a Conventional Commits title.

## License

[MIT](LICENSE) © 2022 Scott Milliorn
