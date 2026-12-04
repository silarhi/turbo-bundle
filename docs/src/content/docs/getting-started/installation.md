---
title: Installation
description: Install the PHP bundle and the @silarhi/turbo npm package, and register the bundle.
sidebar:
    order: 1
---

The repository ships two packages, released from the same git tag. Install one, the other, or both.

| Package                | Registry                                                         | What it does                                                                                                                                 |
| ---------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `@silarhi/turbo`       | [npm](https://www.npmjs.com/package/@silarhi/turbo)              | `TurboHandler`: runs your mount/unmount callbacks across every Turbo render, follows redirects.                                              |
| `silarhi/turbo-bundle` | [Packagist](https://packagist.org/packages/silarhi/turbo-bundle) | Frame-redirect following, Turbo Stream answers, Twig helpers (`turbo_frame`, streams, Turbo 8 page helpers, request id), PHPUnit assertions. |

## Requirements

| Dependency                                                                                               | Version         |
| -------------------------------------------------------------------------------------------------------- | --------------- |
| PHP                                                                                                      | 8.2+            |
| Symfony components (event-dispatcher, http-foundation, http-kernel)                                      | 6.4 / 7.x / 8.x |
| [`@hotwired/turbo`](https://www.npmjs.com/package/@hotwired/turbo) (peer dependency of `@silarhi/turbo`) | 7.2+ / 8.x      |

Morph renders, and so [`morphMutations`](/javascript/morph-mutations/), exist since Turbo 8. Turbo 7.1 lacks the
events the handler relies on to unmount a frame and to mount what a stream inserts (`turbo:before-frame-render`, the
`render` hook of `turbo:before-stream-render`), added in 7.2.

### Optional dependencies

| Package                     | Required for                                                                                   |
| --------------------------- | ---------------------------------------------------------------------------------------------- |
| `symfony/framework-bundle`  | Registering `SilarhiTurboBundle` for zero-config service wiring                                |
| `twig/twig` (3.8+)          | The Twig filters, functions and Turbo Stream renderer                                          |
| `symfony/ux-twig-component` | The optional `Turbo:Stream` component (2.20+ or 3.x)                                           |
| `psr/log`                   | Logging the frame answers without their `<turbo-frame>` in debug (`TurboFrameMissingListener`) |
| `phpunit/phpunit`           | `TurboAssertionsTrait` in your functional tests                                                |
| `ext-dom`, `ext-libxml`     | The Turbo Stream and Turbo Frame assertions of `TurboAssertionsTrait`                          |

`symfony/config` and `symfony/dependency-injection` are not installed with the package: only `SilarhiTurboBundle`
uses them, and a Symfony application already has them through `symfony/framework-bundle`.

## JavaScript half

```bash
pnpm add @silarhi/turbo
```

In a Symfony application with [Flex](https://symfony.com/doc/current/setup/flex.html) and a `package.json`, skip this
step. As for the `symfony/ux-*` packages, `composer require silarhi/turbo-bundle` links the JS half from `vendor/`:

```json
{
    "devDependencies": {
        "@silarhi/turbo-bundle": "file:vendor/silarhi/turbo-bundle/assets"
    }
}
```

Run `pnpm install` and import from `@silarhi/turbo-bundle` instead of `@silarhi/turbo`: it is the same code, at the
version of your `composer.lock`. Composer has to run before the JS install, also in your CI.

With [AssetMapper](https://symfony.com/doc/current/frontend/asset_mapper.html), add it to the import map instead:

```bash
php bin/console importmap:require @silarhi/turbo
```

`@hotwired/turbo` is a peer dependency: a Turbo application already has it. The package does not import it, so the
import map gets a single entry. The package is an ES module with its TypeScript declarations. Continue with [TurboHandler](/javascript/turbo-handler/).

## PHP half

```bash
composer require silarhi/turbo-bundle
```

### Full Symfony application

Register the optional bundle for zero-config service wiring:

```php
// config/bundles.php
return [
    // ...
    Silarhi\TurboBundle\SilarhiTurboBundle::class => ['all' => true],
];
```

`TurboManager`, `TurboStreamCollector` and their listeners are now registered (the listeners are tagged
`kernel.event_subscriber` automatically), plus the Twig extension and `TurboStreamRenderer` when Twig is installed: see
the [registered services](/reference/configuration/#registered-services). Every option has a default: see the
[configuration reference](/reference/configuration/) to change them.

### Without the framework

The bundle class is optional. The services depend on HttpFoundation, HttpKernel and EventDispatcher only, not on the
dependency injection container, so a project that wires its event dispatcher by hand can instantiate them itself: see
[Without the framework](/php/without-framework/).

## Using with `symfony/ux-turbo`

The bundle installs next to `symfony/ux-turbo`, which defines some of the same Twig names. Neither package fails on
the other, and the pages render the same:

- `turbo_refreshes_with()`, `turbo_exempts_page_from_cache()`, `turbo_exempts_page_from_preview()` and
  `turbo_page_requires_reload()` also exist in `symfony/ux-turbo` 2.24+. Twig keeps the function of the bundle
  registered last in `config/bundles.php`; both render the same `<meta>` tags.
- `<twig:Turbo:Stream>` also exists in `symfony/ux-turbo` 2.22+. Both bundles put their components in the `@Turbo`
  Twig namespace, and the [component of this bundle](/php/turbo-streams/#optional-twig-component) wins, whatever the
  bundle order. Given the same `action` and attributes, it renders the same `<turbo-stream>`; it also accepts
  `target`, `targets` and a body.
- The `<twig:Turbo:Stream:*>` and `<twig:Turbo:Frame>` components of `symfony/ux-turbo` are not affected.
