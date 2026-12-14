---
paths:
    - 'docs/src/**'
    - 'docs/astro.config.mjs'
    - 'README.md'
    - 'assets/README.md'
    - 'CHANGELOG.md'
---

# Documentation

Document a change in `docs/`, never by growing the README: the site is https://turbo-bundle.silarhi.dev. Always
update it when adding or changing public API (PHP classes, Twig functions and filters, bundle configuration, HTTP
headers, `TurboHandler` options).

1. **`docs/`**: getting started, `javascript/` and `php/` guides, reference (configuration, `TurboHandler` options,
   PHP API, HTTP headers), `upgrading.md` (one section per release that needs an action). New API gets a
   `<Since version="X.Y" />` badge.
2. **`README.md`** (Packagist / GitHub) and **`assets/README.md`** (the npm page): landing pages; touch them only when
   the features or the quick start change.
3. **`CLAUDE.md`**: Repository Structure and the notes that apply to the whole bundle; a topic's architecture note goes in its rule file (`.claude/rules/`, see the Topic Rules table).
4. **`CHANGELOG.md`**: one file for both packages, [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Every
   user-facing change gets an entry under the next version, `## [X.Y.Z] - Unreleased` (add to it when it exists, else
   open the next patch; rename it to the next minor for a feature, the next major for a BC break), never
   `[Unreleased]`. Prefix breaking changes with **BC break:** and say what users must change. Skip dependency bumps,
   CI and tooling changes.
