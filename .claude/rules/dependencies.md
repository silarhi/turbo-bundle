---
paths:
    - 'composer.json'
    - 'renovate.json'
    - 'assets/package.json'
    - 'src/SilarhiTurboBundle.php'
---

# Dependency Constraints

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
