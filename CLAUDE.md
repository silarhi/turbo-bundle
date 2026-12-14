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

## Architecture Notes

- **Framework optional.** Only `SilarhiTurboBundle.php` touches DI and Config; listeners implement
  `EventSubscriberInterface` (never `#[AsEventListener]`: Rector's `EventSubscriberToAttributeRector` is skipped) so
  `$dispatcher->addSubscriber()` works on a bare dispatcher; `TurboExtension` extends `AbstractExtension` (not
  `#[AsTwigFilter]`, which Symfony 6.4 / 7.0-7.2 do not auto-register). `tests/E2E/E2eApp.php` is the proof: an
  `HttpKernel` wired by hand, as the "Without the framework" docs page shows.
- The rest of the architecture notes live in the topic rules below.

## Coding Conventions

- PHP: `declare(strict_types=1)`, PSR-4 under `Silarhi\TurboBundle\` (tests `Silarhi\TurboBundle\Tests\`); PHP CS
  Fixer `@Symfony` + `@Symfony:risky`, the SILARHI header, `static_lambda` off, `assets/` excluded; PHPStan level max
  on `src/` and `tests/`; Rector (`rector.php`) PHP + Composer-based sets, deadCode, codeQuality, typeDeclarations.
  Classes are `final` (`final readonly` when stateless). A test needing DI, Config or a dev package requiring them
  gets `#[Group('bundle')]`
- No domain exception classes: invalid arguments throw `InvalidArgumentException` (`TurboStreamBuilder`,
  `turbo_refreshes_with()`)

## Topic Rules

Detailed conventions live in `.claude/rules/` and load automatically when a matching file is read. When planning or
starting something new before opening such a file, read the rule first.

| Rule                | Covers                                                         | Loads with                                                             |
| ------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `bundle.md`         | Bundle wiring, Flex recipe, new service or bundle option       | `src/SilarhiTurboBundle.php`, `templates`, its tests                   |
| `frames.md`         | Vary flags, frame redirects, `Turbo-Location`                  | `src/TurboManager.php`, `src/EventListener/TurboFrame*`, its tests     |
| `twig-extension.md` | `turbo_frame` filter, new Twig helper                          | `src/Twig`, `tests/Twig`                                               |
| `streams.md`        | Stream builder, collector, listener, `turbo_stream`            | `src/TurboStream*`, `TurboStreamListener`, `templates/components`      |
| `javascript.md`     | `assets/` layout, `TurboHandler`, Turbo internals, `dist/`, TS | `assets/{src,test,e2e,dist}`, `assets/*` configs, `tests/E2E`          |
| `dependencies.md`   | Version ranges, Renovate, hard floors, `bump:tools`            | `composer.json`, `renovate.json`, `assets/package.json`                |
| `ci.md`             | CI jobs, Laminas matrix, rulesets, publish and docs workflows  | `.github`, `.laminas-ci.json`, `phpstan.neon`, `composer.json`         |
| `documentation.md`  | Where to document a change, `<Since>`, CHANGELOG entries       | `docs/src`, `README.md`, `assets/README.md`, `CHANGELOG.md`            |
| `releases.md`       | One tag for both packages, GitHub release, npm publish         | `CHANGELOG.md`, `.github/workflows/publish.yml`, `assets/package.json` |

Applies everywhere, even outside those paths:

- **Public API** (PHP classes, Twig functions and filters, bundle configuration, HTTP headers, `TurboHandler` options):
  a change updates `docs/`, never the README, and gets a `CHANGELOG.md` entry under `## [X.Y.Z] - Unreleased` (see
  `documentation.md`).
- **Optional packages** stay in `require-dev` + `suggest`, behind a `class_exists()` check in the bundle class (see
  `dependencies.md`).
- **`assets/dist/` is committed** and rebuilt by the pre-commit hook: never edit it by hand (see `javascript.md`).
- **Releases** follow the `silarhi-package-release` skill (see `releases.md`).
