---
title: Streams in a frame response
description: Update the page around a frame from its response with frameStreams.
sidebar:
    order: 6
---

A frame request only swaps its own `<turbo-frame>`: Turbo discards the rest of the response, including any
`<turbo-stream>` element living outside the frame. Set `frameStreams: true` to run those streams after the frame
rendered, so the server can update the page around a frame with the same markup as a Turbo Stream response:

```js
// assets/app.js
import { TurboHandler } from '@silarhi/turbo'
import { mountWidgets, unmountWidgets } from './widgets.js'

new TurboHandler({
    onMount: (container) => mountWidgets(container),
    onUnmount: (container) => unmountWidgets(container),
    frameStreams: true,
}).start()
```

The typical use is the flash messages of a frame request. The lean frame layout of the
[`turbo_frame` filter](/php/turbo-frame-filter/) renders them as a stream next to the frame, the same markup a Turbo
Stream response uses:

```twig
{# templates/base-frame.html.twig #}
<turbo-stream action="append" target="flash-alerts">
    <template>
        {% for message in app.flashes('success') %}
            <div class="alert alert-success">{{ message }}</div>
        {% endfor %}
    </template>
</turbo-stream>
<turbo-frame id="{{ turbo_frame_id() }}">
    {% block body %}{% endblock %}
</turbo-frame>
```

Only the streams outside **any** `<turbo-frame>` run: a stream inside the rendered frame came in with it and Turbo ran
it on insertion; one inside another frame belongs to content that was not rendered. The response already received is
read again: there is no second request. With [`streamMutations`](/javascript/stream-mutations/) (on by default), the
nodes the streams insert are mounted like any other stream render.

It does the same as:

```js
// assets/app.js
document.addEventListener('turbo:frame-render', async (event) => {
    const html = await event.detail.fetchResponse.responseHTML
    const response = new DOMParser().parseFromString(html, 'text/html')
    for (const stream of response.querySelectorAll('turbo-stream')) {
        if (!stream.closest('turbo-frame')) {
            document.body.append(document.importNode(stream, true))
        }
    }
})
```
