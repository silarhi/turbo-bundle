# CLAUDE.md

This file provides guidance for Claude Code when working on the Turbo Bundle project.

## Project Overview

The repository holds two packages released from the same git tag:

- **`silarhi/turbo-bundle`** (Composer, `src/`): server-side Hotwire Turbo helpers built on Symfony components only. A
  listener turns a redirect answered to a Turbo Frame into a `204` + `Turbo-Location` (a full Drive visit), plus the
  `turbo_frame` Twig filter, Turbo Stream answers (`TurboStreamRenderer`, `TurboStreamCollector`, `turbo_stream`),
  Turbo 8 page helpers and PHPUnit assertions. `SilarhiTurboBundle` wires it all; every class also works without the
  framework.
- **`@silarhi/turbo`** (npm, `assets/`): `TurboHandler`, a TypeScript orchestrator running one `onMount` /
  `onUnmount` pair across every Turbo Drive, Frame and Stream render, morphs included.

The two halves only meet on redirect following: the server sends `Turbo-Location`, the handler follows it. Since 1.0
both follow semver.

## Tech Stack

- **PHP**: 8.2+; runtime `symfony/event-dispatcher`, `symfony/http-foundation`, `symfony/http-kernel`
  (`^6.4 || ^7.0 || ^8.0`)
- **Dev (bundle only)**: `symfony/framework-bundle`, `symfony/dependency-injection`, `symfony/config` (only
  `SilarhiTurboBundle.php` uses them, with a `<6.4` `conflict` on the last two), `symfony/twig-bundle`
- **Optional**: `twig/twig` 3.8+ (`TurboExtension`, `TurboStreamRenderer`; `conflict` `<3.8`),
  `symfony/ux-twig-component` 2.20+ / 3.x (`<twig:Turbo:Stream>`), `psr/log` (`TurboFrameMissingListener`), PHPUnit +
  `ext-dom` / `ext-libxml` (`TurboAssertionsTrait`)
- **PHP QA**: PHPUnit (`^11.5 || ^12.5 || ^13.4`), PHPStan level max + strict-rules + phpstan-symfony, PHP CS Fixer,
  Rector, twig-cs-fixer, composer-normalize
- **JS** (`assets/`): TypeScript 7 (`isolatedDeclarations`), tsdown (ESM + `.d.mts` + source map to `dist/`), Vitest
  (jsdom) + `@vitest/coverage-v8`, Playwright (Chromium), Biome (pinned `2.6.10`). Peer dependency
  `@hotwired/turbo` `^7.2.0 || ^8.0` (7.1 lacks `turbo:before-frame-render` and the stream `render` hook). Node 26 in
  CI
- **Docs**: Starlight with `@silarhi/docs-kit` in `docs/`
- **Git hooks**: husky + lint-staged at the root (Prettier on md/mdx/yml, PHP CS Fixer, twig-cs-fixer on `*.twig`,
  `composer normalize`; `assets/.lintstagedrc.json` runs Biome on the JS/TS files), then the `dist/` rebuild below
- pnpm everywhere: root (hooks, Prettier, Biome), `assets/`, `docs/`, each with its own lockfile; versions pinned
  by `packageManager`. The root `pnpm-workspace.yaml` lists the dependencies allowed to run install scripts
  (`allowBuilds`, empty today)

## Repository Structure

```
src/
├── SilarhiTurboBundle.php     # AbstractBundle: config (base_template, follow_delete_redirects), service wiring,
│                              #   prepends templates/ as the @Turbo Twig namespace
├── TurboManager.php           # Reads Turbo's request headers off the RequestStack, flags the Vary attributes
├── TurboStreamBuilder.php     # Markup of a <turbo-stream> of any action (shared by Twig and the collector)
├── TurboStreamCollector.php   # Streams added from any service during the request, stored on the main request
├── TurboStreamRenderer.php    # A template or one of its blocks as a Turbo Stream Response (Twig only)
├── EventListener/
│   ├── TurboFrameListener.php        # kernel.response: frame redirect → 204 + Turbo-Location, 301/302 → 303, Vary
│   ├── TurboStreamListener.php       # kernel.response: appends the collected streams to a stream response
│   └── TurboFrameMissingListener.php # kernel.response, debug only: logs a frame answer without its <turbo-frame>
├── Twig/TurboExtension.php    # turbo_frame / turbo_stream filters, turbo_frame_request(), turbo_frame_id(),
│                              #   turbo_request_id(), turbo_stream(), the Turbo 8 <meta> page helpers
└── Test/TurboAssertionsTrait.php # Turbo request headers + stream / frame / Turbo-Location assertions (shipped)
templates/components/Stream.html.twig # Anonymous <twig:Turbo:Stream> component (through turbo_stream())
tests/                         # PHPUnit mirroring src/; `bundle` group: SilarhiTurboBundleTest,
│                              #   Twig/StreamComponentTest
└── E2E/                       # E2eApp (HttpKernel + TurboFrameListener, no framework), router.php (php -S),
                               #   public/app.js (logs mounts of [data-widget] for Playwright)
assets/
├── src/                       # index.ts (exports TurboHandler + MountContext, MountCleanup, TurboHandlerOptions),
│                              #   TurboHandler.ts (lifecycle), navigation.ts (Turbo-Location, follow-redirect
│                              #   header, frame-missing, frame streams), patches.ts (Turbo internals wrapped),
│                              #   dom.ts (permanent elements, mutation diffing), turbo.ts (Turbo internals' types)
├── dist/                      # Built output, COMMITTED (see Architecture Notes)
├── test/TurboHandler.test.ts  # Vitest (jsdom)
└── e2e/                       # Playwright specs against tests/E2E and the real Turbo
docs/                          # Starlight site (getting-started, javascript, php, reference, upgrading)
```

## Build & Test Commands

```bash
# Install
composer install
pnpm install                 # root: husky pre-commit hook, lint-staged, Prettier, Biome
pnpm --dir assets install    # JS half; the pre-commit hook refuses to rebuild dist without it

# PHP
composer test                                  # = vendor/bin/phpunit
vendor/bin/phpunit --exclude-group bundle      # what the "without the bundle dependencies" job runs (after removal)
vendor/bin/phpstan analyse                     # level max
vendor/bin/php-cs-fixer fix --dry-run --diff   # drop --dry-run --diff to fix
vendor/bin/twig-cs-fixer lint --config=.twig-cs-fixer.php   # templates/; the hook, not the CI
vendor/bin/rector process --dry-run            # not run by the CI
composer validate --strict && composer normalize --dry-run --diff

# Lowest dependencies on the lowest PHP, as the CI matrix does (then `composer update` to go back)
PATH=/opt/homebrew/opt/php@8.2/bin:$PATH composer update --prefer-lowest
PATH=/opt/homebrew/opt/php@8.2/bin:$PATH vendor/bin/phpunit

# JS (in assets/)
pnpm test         # vitest run (test:watch, test:coverage)
pnpm lint         # biome check (lint:fix to apply)
pnpm typecheck    # tsc --noEmit
pnpm build        # tsdown → dist/
pnpm exec playwright install chromium   # once
pnpm e2e          # builds dist/, serves tests/E2E with php -S (needs the PHP half installed), runs Playwright
pnpm add -D @hotwired/turbo@7.2.0 && pnpm e2e   # the lowest Turbo, as the CI does; revert package.json + lockfile
```

`composer.lock` is not committed.

## CI/CD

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

## Architecture Notes

- **Framework optional.** Only `SilarhiTurboBundle.php` touches DI and Config; listeners implement
  `EventSubscriberInterface` (never `#[AsEventListener]`: Rector's `EventSubscriberToAttributeRector` is skipped) so
  `$dispatcher->addSubscriber()` works on a bare dispatcher; `TurboExtension` extends `AbstractExtension` (not
  `#[AsTwigFilter]`, which Symfony 6.4 / 7.0-7.2 do not auto-register). `tests/E2E/E2eApp.php` is the proof: an
  `HttpKernel` wired by hand, as the "Without the framework" docs page shows.
- **Bundle wiring** (`loadExtension()`): `TurboManager`, `TurboFrameListener` (`follow_delete_redirects`),
  `TurboStreamBuilder`, `TurboStreamCollector` and `TurboStreamListener` always; `TurboFrameMissingListener` only when
  `kernel.debug` is true (logger `nullOnInvalid`); `TurboExtension` (`base_template`) and `TurboStreamRenderer` when
  `class_exists(AbstractExtension::class)`. `prependExtension()` adds `templates/` as the `Turbo` Twig namespace when
  TwigBundle is there, which is how `<twig:Turbo:Stream>` resolves. The Flex recipe
  (`symfony/recipes-contrib`, `silarhi/turbo-bundle/0.6`) registers the bundle and copies
  `templates/base-frame.html.twig`.
- **Vary flags.** Reading `Turbo-Frame` through `TurboManager` sets the `_turbo_frame_vary` attribute
  (`VARY_ATTRIBUTE`) on the current **and** main request; `acceptsTurboStream()` sets `_turbo_stream_vary`.
  `TurboFrameListener` turns them into `Vary: Turbo-Frame` / `Vary: Accept`, so a shared cache never serves a frame
  layout to a full visit, or a `data-turbo-stream` GET's stream to a page load. `TurboFrameMissingListener` reads the
  header directly on purpose, to add no `Vary`. Without a current request (console, messenger), `TurboManager`
  answers as for a plain request.
- **Frame redirects** (`TurboFrameListener::onKernelResponse()`): a redirect with a `Location` (a `304` has none)
  answered to a frame request becomes a `204` carrying `Turbo-Location`, every other header kept (cookies, cache); a
  DELETE Turbo request too when `follow_delete_redirects`. A frame with `data-turbo-follow-redirect` makes the JS send
  `Turbo-Frame-Follow-Redirect`, which keeps the redirect. Any other `301` / `302` answered to a non-GET Turbo request
  becomes a `303`; `307` / `308` keep their method on purpose. `isTurboRequest()` = `X-Turbo-Request-Id` (Turbo 8)
  or a Turbo Stream `Accept` (both majors).
- **`turbo_frame` filter**: outside a matching frame, the template unchanged; inside, without an explicit base, a
  `-frame` sibling (`page.html.twig` → `page-frame.html.twig`, inserted before the first dot of the file name) when it
  exists, else `base_template`.
- **Streams**: `TurboStreamBuilder::build()` escapes attribute values, never the content (HTML), and throws
  `InvalidArgumentException` for `target` + `targets`. `TurboStreamCollector` stores the rendered streams in the main
  request's `_turbo_streams` attribute (sub-requests add to them; no request: dropped); `TurboStreamListener` appends
  them to a main-request response whose `Content-Type` starts with `text/vnd.turbo-stream.html`, whatever rendered it
  (`TurboStreamRenderer`, ux-turbo's `TurboStreamResponse`, by hand), and removes `Content-Length`. The `turbo_stream`
  function escapes plain content and keeps Twig `Markup`.
- **`TurboHandler`** (`assets/src/TurboHandler.ts`): wraps each render Turbo runs (`turbo:before-render`,
  `before-frame-render`, `before-stream-render` unless `streamMutations: false`, `before-morph-element` with
  `morphMutations`), unmounting what is replaced right before and mounting what replaces it right after; only the
  first page is mounted on `turbo:load`. It tracks the mounted roots so a container is never mounted twice, whatever
  the event order. `onMount` may return a cleanup and gets an `AbortSignal`, both run before `onUnmount`. Permanent
  elements (`[id][data-turbo-permanent]`) stay mounted across renders. `start()` / `stop()` are idempotent; `stop()`
  undoes every listener and patch.
- **Turbo internals.** `patches.ts` wraps `Turbo.session.visit` (a frame navigation promoted to a visit is not cached,
  so Back does not restore widget markup) and `PageSnapshot.prototype.clone` (the snapshot keeps the pristine markup
  of permanent elements); `turbo.ts` also reads `FrameRenderer.renderElement` to tell a frame morph from a replace.
  These are private Turbo APIs: the E2E matrix on Turbo 7.2 and 8 is what guards them, keep it when touching them.
- **`assets/dist` is committed** (since 0.11): Symfony Flex adds
  `"@silarhi/turbo-bundle": "file:vendor/silarhi/turbo-bundle/assets"` to the app's `package.json`, so Composer must
  ship the build. `.husky/pre-commit` rebuilds and stages it from the **index** (`git checkout-index` into a temp dir,
  `assets/node_modules` symlinked) whenever a commit stages `assets/src/`, `assets/package.json`, its lockfile,
  `tsconfig.json` or `tsdown.config.ts`; CI and `publish.yml` fail on a stale `dist`. Renovate commits skip the hook:
  if a bundler bump changes the output, run `pnpm build` in `assets/` and commit `dist/`. Never edit `dist/` by hand.

## Coding Conventions

- PHP: `declare(strict_types=1)`, PSR-4 under `Silarhi\TurboBundle\` (tests `Silarhi\TurboBundle\Tests\`); PHP CS
  Fixer `@Symfony` + `@Symfony:risky`, the SILARHI header, `static_lambda` off, `assets/` excluded; PHPStan level max
  on `src/` and `tests/`; Rector (`rector.php`) PHP + Composer-based sets, deadCode, codeQuality, typeDeclarations.
  Classes are `final` (`final readonly` when stateless). A test needing DI, Config or a dev package requiring them
  gets `#[Group('bundle')]`
- TS: Biome (4 spaces, 120 columns, single quotes, no semicolons, trailing commas es5), the `@silarhi/turbo` header,
  private `#fields`, explicit return types (`isolatedDeclarations`). Only `index.ts` is public API
- No domain exception classes: invalid arguments throw `InvalidArgumentException` (`TurboStreamBuilder`,
  `turbo_refreshes_with()`)

### Dependency Constraints

- **Integration libraries keep wide ranges** (`symfony/*` `^6.4 || ^7.0 || ^8.0`, `twig/twig ^3.8`,
  `symfony/ux-twig-component ^2.20 || ^3.0`, `psr/log ^1.0 || ^2.0 || ^3.0`) so the matrix tests from the lowest to
  the latest. Renovate `widen`s `symfony/**` runtime requirements and `twig/twig`, never raising the floor, and
  ignores `php`. Hard floors: Twig 3.8 (the lowest that `symfony/ux-twig-component` 2.20 allows), config and DI 6.4
  (a `conflict`, since they are not required), `@hotwired/turbo` 7.2.
- **No framework at runtime**: a package only an optional feature needs stays in `require-dev` + `suggest`, behind a
  `class_exists()` check in the bundle class (not `ContainerBuilder::willBeAvailable()`, which ignores dev-only
  packages of the root project).
- **QA tools** are bumped with `composer bump:tools`; `config.bump-after-update` is left out on purpose (it would bump
  the integration libraries too).

## Documentation

Document a change in `docs/`, never by growing the README: the site is https://turbo-bundle.silarhi.dev. Always
update it when adding or changing public API (PHP classes, Twig functions and filters, bundle configuration, HTTP
headers, `TurboHandler` options).

1. **`docs/`**: getting started, `javascript/` and `php/` guides, reference (configuration, `TurboHandler` options,
   PHP API, HTTP headers), `upgrading.md` (one section per release that needs an action). New API gets a
   `<Since version="X.Y" />` badge.
2. **`README.md`** (Packagist / GitHub) and **`assets/README.md`** (the npm page): landing pages; touch them only when
   the features or the quick start change.
3. **`CLAUDE.md`**: Repository Structure, Architecture Notes.
4. **`CHANGELOG.md`**: one file for both packages, [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Every
   user-facing change gets an entry under the next version, `## [X.Y.Z] - Unreleased` (add to it when it exists, else
   open the next patch; rename it to the next minor for a feature, the next major for a BC break), never
   `[Unreleased]`. Prefix breaking changes with **BC break:** and say what users must change. Skip dependency bumps,
   CI and tooling changes.

## Releases

Follow the `silarhi-package-release` skill. One lightweight tag `vX.Y.Z` releases both packages: date the CHANGELOG
section and set its link line (`[X.Y.Z]: https://github.com/silarhi/turbo-bundle/compare/vA.B.C...vX.Y.Z`) in a
`chore(release): X.Y.Z` commit on `main`, wait for CI, then `gh release create vX.Y.Z --target <full SHA of
origin/main> --title vX.Y.Z --notes-file <the CHANGELOG section body> --latest` (only admins can create tags).
Packagist updates from the GitHub hook; the published release triggers `publish.yml`, which publishes
`@silarhi/turbo` at that version (check with `npm view @silarhi/turbo version`, the registry lags 1-2 minutes).
Never bump `assets/package.json` (`0.0.0-development`). A failed publish: fix, then run `publish.yml` with
`workflow_dispatch`, picking the tag in "Use workflow from".

## Common Patterns

- **New Twig helper**: a `TwigFunction` / `TwigFilter` in `TurboExtension::getFunctions()` / `getFilters()` (mark
  HTML output `is_safe`), a test in `tests/Twig/`, the php-api reference page.
- **New service**: wire it in `SilarhiTurboBundle::loadExtension()` (behind `class_exists()` if it needs an optional
  package), keep its class free of DI, add it to `docs/src/content/docs/reference/configuration.mdx` and to the
  "Without the framework" page.
- **New bundle option**: `configure()` + `loadExtension()`, the configuration reference with a `<Since>` badge.
- **New `TurboHandler` option**: `TurboHandlerOptions` (documented default), the constructor, a Vitest test and,
  when it depends on Turbo's real behavior, a Playwright spec in `assets/e2e/` with a page in `tests/E2E/E2eApp.php`.
