---
paths:
    - '.github/**'
    - '.laminas-ci.json'
    - 'phpstan.neon'
    - 'composer.json'
---

# CI/CD

`.github/workflows/continuous-integration.yml`, on pull requests and pushes to `main` and `*.x`:

- **Laminas CI Matrix Action** (`qa`): PHPUnit on PHP 8.2 to 8.5, lowest and latest dependencies; PHPStan and PHP CS
  Fixer on the lowest PHP. `.laminas-ci.json`: extension `pcov`; README Linting excluded; PHPUnit excluded on PHP 8.6
  and its platform requirements ignored. Additional checks, lowest PHP and latest dependencies unless stated:
    - "Composer validate & normalize"
    - "PHPUnit without the bundle dependencies": `composer remove --dev` of `symfony/config`,
      `symfony/dependency-injection`, `symfony/ux-twig-component`, `symfony/framework-bundle` and
      `symfony/twig-bundle`, checks that config and DI are really gone, then `phpunit --exclude-group bundle`. It keeps
      `src/` outside `SilarhiTurboBundle.php` free of the container
    - "PHPStan on the latest PHP" (8.5): ignore an error inline with `@phpstan-ignore`, or in `phpstan.neon` with
      `reportUnmatched: false` when only one of the two PHPStan runs reports it
- `config.audit.block-insecure: false` in `composer.json`: Composer 2.9 otherwise skips releases with advisories, and
  the lowest-dependencies jobs would silently test newer versions. It only applies when this package is the root.
- **JS jobs** (in `assets/`, Node 26, `pnpm install --frozen-lockfile`): `lint` (Biome + typecheck), `test` (Vitest
  with coverage), `build` (fails a pull request whose committed `dist/` differs from the build, except Renovate's),
  `e2e` (Playwright on PHP 8.5, matrix: the locked Turbo 8 and `@hotwired/turbo@7.2.0`, the lowest peer version).
- `coverage` calls `silarhi/.github/.github/workflows/coverage-report.yml@main` with the PHP (latest-deps PHPUnit) and
  JS Clover files. `CI passed` aggregates `matrix`, `qa`, `lint`, `test`, `build` and `e2e`: the `main` ruleset
  (default branch: no deletion, no force push) requires it. The `release tags` ruleset restricts `v*` tags.
- **Publish** (`.github/workflows/publish.yml`), on a published GitHub release (or `workflow_dispatch` on a tag): the
  `build` job refuses a ref that is not a tag on `main`, stamps `assets/package.json` with the tag version (`v`
  stripped), runs lint, typecheck, tests and build, fails if the committed `dist/` is stale, and packs, without an
  id-token. The `publish` job, in the `release` environment (`v*` tags only), installs nothing and runs
  `npm publish --provenance --access public` on that tarball through npm trusted publishing (OIDC, no token); a
  version already on npm is skipped, so a re-run is safe. Actions are pinned by SHA there.
- **Docs** (`.github/workflows/docs.yml`): the reusable `silarhi/docs-kit` workflow builds `docs/` on pull requests
  touching `docs/**` or `CHANGELOG.md`, and deploys to GitHub Pages on pushes to `main`. The version next to the site
  title comes from the latest dated `CHANGELOG.md` section.
