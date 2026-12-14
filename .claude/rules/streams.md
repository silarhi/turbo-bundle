---
paths:
    - 'src/TurboStream*.php'
    - 'src/EventListener/TurboStreamListener.php'
    - 'src/Twig/TurboExtension.php'
    - 'templates/components/**'
    - 'tests/TurboStream*.php'
    - 'tests/EventListener/TurboStreamListenerTest.php'
    - 'tests/Twig/StreamComponent*.php'
    - 'docs/src/content/docs/php/turbo-streams.md'
---

# Turbo Streams

- **Streams**: `TurboStreamBuilder::build()` escapes attribute values, never the content (HTML), and throws
  `InvalidArgumentException` for `target` + `targets`. `TurboStreamCollector` stores the rendered streams in the main
  request's `_turbo_streams` attribute (sub-requests add to them; no request: dropped); `TurboStreamListener` appends
  them to a main-request response whose `Content-Type` starts with `text/vnd.turbo-stream.html`, whatever rendered it
  (`TurboStreamRenderer`, ux-turbo's `TurboStreamResponse`, by hand), and removes `Content-Length`. The `turbo_stream`
  function escapes plain content and keeps Twig `Markup`.
