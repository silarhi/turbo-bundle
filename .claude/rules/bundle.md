---
paths:
    - 'src/SilarhiTurboBundle.php'
    - 'templates/**'
    - 'tests/SilarhiTurboBundleTest.php'
    - 'tests/Twig/StreamComponent*.php'
    - 'docs/src/content/docs/reference/configuration.mdx'
    - 'docs/src/content/docs/php/without-framework.md'
---

# Bundle wiring

- **Bundle wiring** (`loadExtension()`): `TurboManager`, `TurboFrameListener` (`follow_delete_redirects`),
  `TurboStreamBuilder`, `TurboStreamCollector` and `TurboStreamListener` always; `TurboFrameMissingListener` only when
  `kernel.debug` is true (logger `nullOnInvalid`); `TurboExtension` (`base_template`) and `TurboStreamRenderer` when
  `class_exists(AbstractExtension::class)`. `prependExtension()` adds `templates/` as the `Turbo` Twig namespace when
  TwigBundle is there, which is how `<twig:Turbo:Stream>` resolves. The Flex recipe
  (`symfony/recipes-contrib`, `silarhi/turbo-bundle/0.6`) registers the bundle and copies
  `templates/base-frame.html.twig`.

## Common Patterns

- **New service**: wire it in `SilarhiTurboBundle::loadExtension()` (behind `class_exists()` if it needs an optional
  package), keep its class free of DI, add it to `docs/src/content/docs/reference/configuration.mdx` and to the
  "Without the framework" page.
- **New bundle option**: `configure()` + `loadExtension()`, the configuration reference with a `<Since>` badge.
