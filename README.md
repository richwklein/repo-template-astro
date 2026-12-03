# repo-template-astro

Astro + TypeScript + Tailwind CSS template for [@richwklein](https://github.com/richwklein) projects, generated from [repo-template-base](https://github.com/richwklein/repo-template-base).

Adds on top of the base:

- **Astro 7** with TypeScript strict mode and path aliases
- **Tailwind CSS 4** via `@tailwindcss/vite`
- **ESLint 10** + **Prettier 3** + Astro/Vitest plugins
- **Vitest 5** with v8 coverage reporting
- **pnpm** as the package manager (Node 22.23.4 and pnpm 11.29.0 pinned in `.tool-versions`)
- **Workflows**: `code-lint`, `code-test`, `code-build`, `report-coverage`, `release-please`
- **Composite action**: `setup-tools` that installs Node + pnpm and runs `pnpm install --frozen-lockfile`
- **release-please** for semantic-release of `package.json` from Conventional Commits

## Dependency maintenance

For asdf-managed installations, update the pnpm plugin with `asdf plugin update pnpm` before running `asdf install` for pnpm 11.

Refresh dependencies with the pinned tooling using `pnpm update`, review the manifest and lockfile diff, then run `pnpm install --frozen-lockfile`, `pnpm run verify`, and `pnpm run test:coverage`. Commit the lockfile with the approved manifest updates. Keep the five-day release age and TypeScript 6 until the lint and Astro check peers support TypeScript 7.

### Weekly lockfile refresh

The weekly workflow and manual dispatch refresh only `pnpm-lock.yaml` using the
pinned Corepack pnpm, a seven-day release-age window, and no dependency scripts.
It preserves manifest ranges and the TypeScript hold. The release bot needs its
GitHub App installed with repository contents and pull-request write permissions
and the `RELEASE_BOT_CLIENT_ID` and `RELEASE_BOT_PRIVATE_KEY` secrets configured.

The equivalent generation command is `corepack pnpm update --lockfile-only
--ignore-scripts --no-save --depth Infinity --minimum-release-age 10080`. Review
the lockfile and any new install-script versions, and require normal CI before
merging. This whole-lock refresh complements grouped Dependabot version and
security pull requests; it does not replace their schedules or cooldowns.

## Use this template

Click **Use this template → Create a new repository** on GitHub, then run through the checklist below.

### Post-template checklist

- [ ] `pnpm install` to populate `node_modules` (lockfile is committed; this just hydrates).
- [ ] Update `package.json` `name`, `description`, and `version`.
- [ ] Update `release-please-config.json` `package-name` to match `package.json` `name`.
- [ ] Replace `src/pages/index.astro` and `src/layouts/Base.astro` with your real homepage and layout.
- [ ] Update `astro.config.ts` with the integrations you need (sitemap, mdx, adapter, etc.).
- [ ] Update `.vscode/settings.json` `cSpell.words` for project-specific terms.
- [ ] Update `README.md` with your project description (replace this content).
- [ ] **Apply repo settings and branch protection** — run `/repo-template-audit richwklein/repo-template-astro` from a Claude Code session; the audit skill compares this repo's live GitHub settings and reports any drift. Required status check contexts for this template are `lint`, `test`, `build`, `analyze (actions)`, and `analyze (javascript-typescript)`. Add the branch ruleset **after** the first PR has run so the status check names are registered.

## Scripts

```bash
pnpm run dev            # start dev server
pnpm run build          # type-check (astro check) + production build
pnpm run preview        # preview the production build
pnpm run lint           # eslint
pnpm run lint:fix       # eslint --fix
pnpm run format         # prettier --check
pnpm run format:fix     # prettier --write
pnpm run test           # vitest run
pnpm run test:coverage  # vitest run --coverage
pnpm run verify         # lint + format + test + build (use before pushing)
pnpm run clean          # remove .astro, dist, node_modules, coverage
```

## Releases

Releases are automated via [release-please](https://github.com/googleapis/release-please-action). Use [Conventional Commits](https://www.conventionalcommits.org/) on `main`; release-please opens a release PR that bumps `package.json` and updates `CHANGELOG.md`. Merge the release PR to cut a GitHub Release + git tag.

## Audit drift

Run `/repo-template-audit` from a Claude Code session in the repo directory to check whether tracked files and GitHub repo settings still match the canonical sources in `repo-template-base` and `repo-template-astro`.

## License

[MIT](LICENSE) © Richard Klein
