---
paths:
    - 'assets/src/**'
    - 'assets/test/**'
    - 'assets/e2e/**'
    - 'assets/dist/**'
    - 'assets/package.json'
    - 'assets/tsconfig.json'
    - 'assets/tsdown.config.ts'
    - 'assets/vitest.config.ts'
    - 'assets/playwright.config.ts'
    - 'assets/biome.json'
    - '.husky/pre-commit'
    - 'tests/E2E/**'
    - 'docs/src/content/docs/javascript/**'
    - 'docs/src/content/docs/reference/turbo-handler.mdx'
---

# JavaScript companion (@silarhi/turbo)

## Layout

```
assets/
├── src/                       # index.ts (exports TurboHandler + MountContext, MountCleanup, TurboHandlerOptions),
│                              #   TurboHandler.ts (lifecycle), navigation.ts (Turbo-Location, follow-redirect
│                              #   header, frame-missing, frame streams), patches.ts (Turbo internals wrapped),
│                              #   dom.ts (permanent elements, mutation diffing), turbo.ts (Turbo internals' types)
├── dist/                      # Built output, COMMITTED (see Architecture Notes)
├── test/TurboHandler.test.ts  # Vitest (jsdom)
└── e2e/                       # Playwright specs against tests/E2E and the real Turbo
```

## Architecture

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

## Conventions

- TS: Biome (4 spaces, 120 columns, single quotes, no semicolons, trailing commas es5), the `@silarhi/turbo` header,
  private `#fields`, explicit return types (`isolatedDeclarations`). Only `index.ts` is public API

## Common Patterns

- **New `TurboHandler` option**: `TurboHandlerOptions` (documented default), the constructor, a Vitest test and,
  when it depends on Turbo's real behavior, a Playwright spec in `assets/e2e/` with a page in `tests/E2E/E2eApp.php`.
