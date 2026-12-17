# Cloud Landing Page

A small, responsive marketing landing page for a fictional cloud service, built with React, TypeScript and Tailwind CSS.

**Live demo: [milliorn.github.io/cloud-landing-page](https://milliorn.github.io/cloud-landing-page/)**

![Cloud Landing Page preview](public/preview.png)

The page itself is simple: a single scrolling page with a navbar, hero, about, support, platform, pricing and footer sections. I keep the project around and maintain it as a small codebase I care about: strict type-checking, CI on every PR, pinned GitHub Actions, and automated deploys. The notes below cover the decisions behind it and the problems fixed along the way.

---

## Tech stack

- **React 19** for the components. The page is static content, so there is no router or state library; the only state is the mobile menu toggle.
- **TypeScript in strict mode**, with extra flags beyond `strict`: `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noPropertyAccessFromIndexSignature`, `noUnusedLocals`/`noUnusedParameters` and `allowUnreachableCode: false`. On a project this size they cost little and catch real mistakes.
- **Tailwind CSS** for all styling: no per-component CSS files, plus a small `@layer base` in `src/index.css` for global defaults. The production build currently uses Tailwind 3.4 through Create React App's built-in PostCSS pipeline. CRA ignores the local `postcss.config.js`, so the Tailwind 4 packages in `devDependencies` aren't used yet.
- **react-scroll** for smooth scrolling between sections. Each link also has a real `href="#section"`, so it works for crawlers and without JavaScript.
- **Create React App (`react-scripts` 5)** for building. CRA is deprecated. Moving to Vite (and to Tailwind 4 properly) is tracked in [#505](https://github.com/milliorn/cloud-landing-page/issues/505).
- **GitHub Pages** for hosting, deployed by GitHub Actions.

---

## Engineering notes

- **Broke a circular import between section barrels and their children** ([#478](https://github.com/milliorn/cloud-landing-page/pull/478)). Hero and Pricing kept their data as pre-built JSX in `index.tsx`, and their sub-components imported it back through `./index`. The data now lives in `heroData.ts` and `pricingData.ts` as plain arrays, and each component maps it to JSX itself.
- **Turned a broken form into an honest placeholder** ([#481](https://github.com/milliorn/cloud-landing-page/pull/481)). The footer newsletter form posted to `/subscribe`, but GitHub Pages has no backend, so every submit failed. It now prevents submission until a real form service is chosen.
- **Fixed PWA metadata and preloaded the hero image** ([#480](https://github.com/milliorn/cloud-landing-page/pull/480)).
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
| `npm run tsc:build` | Full type-check with `tsc --noEmit`                            |
| `npm run tsc:watch` | Type-check in watch mode                                       |
| `npm test`          | Jest in watch mode (no tests yet)                              |

---

## Project structure

```text
.github/
  dependabot.yml          # monthly npm + actions updates, grouped
  labeler.yml             # path-based PR labels
  workflows/
    ci.yml                # type-check + build on every PR
    deploy.yml            # type-check, build, publish to Pages on push to main
    automerge.yml         # approve/merge Dependabot PRs, then dispatch deploy
    dependency-review.yml # block PRs that add vulnerable dependencies
    merge-gatekeeper.yml  # one required check that waits for all others
    label.yml             # applies labeler.yml
public/                   # index.html, manifest, images (WebP backgrounds)
src/
  App.tsx                 # composes the sections in page order
  index.css               # Tailwind directives + base-layer defaults
  components/
    Navbar/               # desktop links, mobile drawer, shared navLinks data
    Hero/                 # heading, CTA, image, service chips (heroData.ts)
    About/                # copy + stat cards
    Support/              # background image + contact cards
    Platform.tsx          # feature grid
    Pricing/              # two tiers (pricingData.ts), shared PricingMonth
    Footer/               # link columns, newsletter form, social links
    CheckMark.tsx, GetStarted.tsx, Icon.tsx, Login.tsx  # small shared pieces
```

Each section is a folder with an `index.tsx` root and small sub-components beside it. Repeated content (stats, service chips, pricing features, footer links) lives in `as const` arrays that the components map over, keyed by a stable field rather than the array index.

---

## CI and deployment

- **On every PR:** `ci.yml` type-checks and builds, `dependency-review.yml` fails on any newly added dependency with a known vulnerability, and `merge-gatekeeper.yml` gives branch protection a single check that waits for all the others.
- **Dependabot:** npm patch and minor updates, plus all GitHub Actions updates, are approved and queued with `gh pr merge --auto`, so they merge only after the required checks pass. npm major updates are ignored in `dependabot.yml` and closed by the workflow as a fallback.
- **Deploy:** `deploy.yml` runs on every push to `main` (and on manual dispatch), uploads `build/` as a Pages artifact and publishes it with `actions/deploy-pages`. To redeploy without a commit, run `gh workflow run deploy.yml`.
- If you fork the repo, update `homepage` in `package.json` (CRA uses it as the asset base path) and set **Settings → Pages → Source** to **GitHub Actions**.

---

## Lighthouse

All four Lighthouse categories scored 100 when this screenshot was taken.

![Lighthouse scores](public/lighthouse.png)

---

## Contributing

Branch from `main` using a [Conventional Commits](https://www.conventionalcommits.org/) type prefix (for example `fix/navbar-focus`), make sure `npm run tsc:build` and `npm run build` pass, and open a PR with a Conventional Commits title.

## License

[MIT](LICENSE) © 2022 Scott Milliorn
