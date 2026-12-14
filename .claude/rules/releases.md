---
paths:
    - 'CHANGELOG.md'
    - '.github/workflows/publish.yml'
    - 'assets/package.json'
---

# Releases

Follow the `silarhi-package-release` skill. One lightweight tag `vX.Y.Z` releases both packages: date the CHANGELOG
section and set its link line (`[X.Y.Z]: https://github.com/silarhi/turbo-bundle/compare/vA.B.C...vX.Y.Z`) in a
`chore(release): X.Y.Z` commit on `main`, wait for CI, then `gh release create vX.Y.Z --target <full SHA of
origin/main> --title vX.Y.Z --notes-file <the CHANGELOG section body> --latest` (only admins can create tags).
Packagist updates from the GitHub hook; the published release triggers `publish.yml`, which publishes
`@silarhi/turbo` at that version (check with `npm view @silarhi/turbo version`, the registry lags 1-2 minutes).
Never bump `assets/package.json` (`0.0.0-development`). A failed publish: fix, then run `publish.yml` with
`workflow_dispatch`, picking the tag in "Use workflow from".
