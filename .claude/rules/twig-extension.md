---
paths:
    - 'src/Twig/**'
    - 'tests/Twig/**'
    - 'docs/src/content/docs/php/turbo-frame-filter.md'
    - 'docs/src/content/docs/php/page-helpers.md'
    - 'docs/src/content/docs/reference/php-api.mdx'
---

# Twig extension

- **`turbo_frame` filter**: outside a matching frame, the template unchanged; inside, without an explicit base, a
  `-frame` sibling (`page.html.twig` → `page-frame.html.twig`, inserted before the first dot of the file name) when it
  exists, else `base_template`.

## Common Patterns

- **New Twig helper**: a `TwigFunction` / `TwigFilter` in `TurboExtension::getFunctions()` / `getFilters()` (mark
  HTML output `is_safe`), a test in `tests/Twig/`, the php-api reference page.
