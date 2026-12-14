---
paths:
    - 'src/TurboManager.php'
    - 'src/EventListener/TurboFrame*.php'
    - 'tests/TurboManagerTest.php'
    - 'tests/EventListener/TurboFrame*.php'
    - 'tests/E2E/E2eApp.php'
    - 'assets/src/navigation.ts'
    - 'docs/src/content/docs/php/frame-redirects.mdx'
    - 'docs/src/content/docs/reference/http-headers.mdx'
---

# Frame requests: Vary flags and redirects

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
