---
title: Answering with Turbo Streams
description: Decide when to answer a Turbo Stream, render a template or one of its blocks as a stream response, and write streams of any action with the turbo_stream filter.
sidebar:
    order: 3
---

Turbo asks for a Turbo Stream answer on its form submissions (a `data-turbo-method` link included) and on
`data-turbo-stream` links, by adding `text/vnd.turbo-stream.html` to the `Accept` header. A browser without JavaScript
never does, so the same action keeps a redirect for it.

:::note[Added in 0.12]
`acceptsTurboStream()`, `TurboStreamRenderer`, `TurboStreamCollector`, and the `turbo_stream` filter, function and
component.
:::

## Deciding: `acceptsTurboStream()`

`TurboManager::acceptsTurboStream()` reads that `Accept` header:

```php
// src/Controller/ProjectController.php
namespace App\Controller;

use App\Entity\Project;
use Silarhi\TurboBundle\TurboManager;
use Silarhi\TurboBundle\TurboStreamRenderer;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class ProjectController extends AbstractController
{
    #[Route('/projects/{id}', name: 'project_delete', methods: ['DELETE'])]
    public function delete(Project $project, TurboManager $turbo, TurboStreamRenderer $streams): Response
    {
        // ...
        if ($turbo->acceptsTurboStream()) {
            return $streams->render('project/delete.stream.html.twig', ['project' => $project]);
        }

        return $this->redirectToRoute('project_index');
    }
}
```

Asking makes the response vary on the `Accept` header: `TurboFrameListener` adds `Vary: Accept` to it. A
`data-turbo-stream` link is a `GET`, and a shared cache must not serve its stream answer to a full visit of the same URL.

A Drive form outside any frame asks for a stream too. When the answer must leave the page there (an edit page that goes
back to the list), decide on the frame instead: a stream for the form of a modal frame, the redirect otherwise.

```php
// src/Controller/ProjectController.php
namespace App\Controller;

use App\Entity\Project;
use App\Form\ProjectType;
use Doctrine\ORM\EntityManagerInterface;
use Silarhi\TurboBundle\TurboManager;
use Silarhi\TurboBundle\TurboStreamRenderer;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class ProjectController extends AbstractController
{
    #[Route('/projects/{id}/edit', name: 'project_edit')]
    public function edit(
        Project $project,
        Request $request,
        EntityManagerInterface $entityManager,
        TurboManager $turbo,
        TurboStreamRenderer $streams,
    ): Response {
        $form = $this->createForm(ProjectType::class, $project);
        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            $entityManager->flush();

            if ('modal' === $turbo->getTurboFrameId()) {
                return $streams->render('project/edit.html.twig', ['project' => $project], 'success_stream');
            }

            return $this->redirectToRoute('project_index');
        }

        return $this->render('project/edit.html.twig', ['project' => $project, 'form' => $form]);
    }
}
```

## Rendering: `TurboStreamRenderer`

`TurboStreamRenderer::render()` renders a template, or one of its blocks, with the `text/vnd.turbo-stream.html` content
type. The streams of an action can live in a block of its form template:

```twig
{# templates/project/edit.html.twig #}
{% extends 'layouts/modal.html.twig'|turbo_frame('modal') %}

{% block body %}
    {{ form(form) }}
{% endblock %}

{% block success_stream %}
    {% apply turbo_stream('replace', 'project_' ~ project.id) %}
        {% include 'project/_row.html.twig' with {project: project} %}
    {% endapply %}
    {{ ''|turbo_stream('modalClose', 'app-modal') }}
{% endblock %}
```

```php
public function render(string $view, array $parameters = [], ?string $block = null, int $status = 200): Response
```

- It depends on Twig only: it works without `symfony/ux-turbo` and [without the framework](/php/without-framework/).
  `SilarhiTurboBundle` registers it when Twig is installed.
- Unlike `AbstractController::render()`, it takes no form object: pass `$form->createView()`.
- Turbo renders a stream answer whatever its status: pass `422` to answer an invalid form with streams.

With `symfony/ux-turbo` in a controller, `renderBlock()` with its `TurboStreamResponse` does the same:
`$this->renderBlock('project/edit.html.twig', 'success_stream', [...], new TurboStreamResponse())`.

## Adding streams from anywhere: `TurboStreamCollector`

`TurboStreamCollector` collects streams during the request, from a controller or any service: a cart counter, a
notification badge, a row of another list. `TurboStreamListener` appends them to the Turbo Stream response of the
request, whatever renders it (`TurboStreamRenderer`, the `TurboStreamResponse` of `symfony/ux-turbo`, a `Response` you
build):

```php
// src/Cart/CartManager.php
namespace App\Cart;

use App\Entity\Cart;
use App\Entity\Product;
use Silarhi\TurboBundle\TurboStreamCollector;

final class CartManager
{
    public function __construct(
        private readonly TurboStreamCollector $turboStreams,
    ) {
    }

    public function add(Cart $cart, Product $product): void
    {
        // ...
        $this->turboStreams->update('cart-count', (string) $cart->count());
    }
}
```

The controller answers its own streams, and those of the cart come with them. A controller can also answer the
collected streams alone:

```php
// src/Controller/CartController.php
namespace App\Controller;

use App\Entity\CartItem;
use Silarhi\TurboBundle\TurboStreamCollector;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class CartController extends AbstractController
{
    #[Route('/cart/items/{id}', name: 'cart_item_remove', methods: ['DELETE'])]
    public function removeItem(CartItem $item, TurboStreamCollector $turboStreams): Response
    {
        $cart = $item->getCart();
        // ...

        return $turboStreams
            ->remove('cart_item_' . $item->getId())
            ->update('cart-total', $this->renderView('cart/_total.html.twig', ['cart' => $cart]))
            ->createResponse();
    }
}
```

| Method                                                              | Adds                                                           |
| ------------------------------------------------------------------- | -------------------------------------------------------------- |
| `append()`, `prepend()`, `before()`, `after()` (`$target`, `$html`) | the stream of that action                                      |
| `replace()`, `update()` (`$target`, `$html`, `$morph = false`)      | the stream of that action, with `method="morph"` when `$morph` |
| `remove($target)`                                                   | a `remove` stream                                              |
| `refresh($requestId = null)`                                        | a `refresh` stream, with its [`request-id`](/php/request-id/)  |
| `action($action, $target, $html, $targets, $attributes)`            | a stream of any action, a custom one included                  |
| `add($streams)`                                                     | streams already rendered, for example by `renderView()`        |

Each one returns the collector. `all()` lists the streams, `hasStreams()` tells whether there are any, `flush()`
returns them and forgets them, and `createResponse($status = 200)` answers them in a Turbo Stream response.

- The HTML is not escaped: escape what comes from the user.
- The streams live on the main request, so a sub-request (a fragment, an inline ESI) adds to them too.
- Only a Turbo Stream response gets them. A redirect or a full page drops them, as does a request without a stream
  answer: check [`acceptsTurboStream()`](#deciding-acceptsturbostream) before relying on them.
- Without a request (a console command, a message handler), there is nothing to answer: they are dropped.

## Writing streams: the `turbo_stream` filter

The `<twig:Turbo:Stream:*>` components of `symfony/ux-turbo` cover the built-in actions only, and need TwigComponent.
The `turbo_stream` filter wraps its content in a `<turbo-stream>` of any action, a custom one registered with
`StreamActions` included:

```twig
{# templates/project/_saved.stream.html.twig #}
{% apply turbo_stream('append', 'flash-alerts') %}
    <div class="alert alert-success">{{ 'label.project_saved'|trans }}</div>
{% endapply %}

{{ ''|turbo_stream('remove', targets = '.notification') }}
{{ ''|turbo_stream('modalClose', 'app-modal') }}
{{ ''|turbo_stream('refresh', attributes = {'request-id': turbo_request_id()}) }}
```

```twig
content|turbo_stream(action, target = null, targets = null, attributes = {})
```

- `target` is an element id, `targets` a CSS selector: pass one of them, not both.
- Named arguments use `=`, for example `targets = '.notification'`: Twig only accepts `:` from 3.12.
- `attributes` adds attributes to the stream, such as `method`, `request-id` or `data-*`. `true` renders the name alone,
  `false` and `null` leave it out; `action`, `target` and `targets` come from the arguments.
- An empty content gets no `<template>`, as `remove`, `refresh` and actions without content expect.
- The content of an `{% apply %}` block is already escaped. A plain string is escaped like any Twig output.

### The `turbo_stream` function

The function is convenient for actions without content, and also accepts content as its third argument:

```twig
{# templates/project/delete.stream.html.twig #}
{{ turbo_stream('remove', 'project_1') }}
{{ turbo_stream('remove', targets = '.notification') }}
{{ turbo_stream('append', 'notes', message) }}
{{ turbo_stream('refresh', attributes = {'request-id': turbo_request_id()}) }}
```

```twig
turbo_stream(action, target = null, content = '', targets = null, attributes = {})
```

Plain content is escaped. To pass rendered HTML, capture it with `{% set %}` (or use the filter's `{% apply %}` form):

```twig
{% set content %}<p>{{ project.name }}</p>{% endset %}
{{ turbo_stream('replace', 'project_1', content) }}
```

The filter and function share the same rules for targets, attributes and empty content.

### Optional Twig component

If you use [Symfony UX Twig Component](https://symfony.com/bundles/ux-twig-component) 2.20 or later,
including 3.x, the bundle also provides `<twig:Turbo:Stream>`. Install and enable the Twig Component
bundle and register `SilarhiTurboBundle`; the component is discovered automatically. This dependency is optional:

```bash
composer require symfony/ux-twig-component
```

```twig
{# templates/project/edit.stream.html.twig #}
<twig:Turbo:Stream action="replace" target="project_1">
    <p>{{ project.name }}</p>
</twig:Turbo:Stream>

<twig:Turbo:Stream action="remove" targets=".notification" />
<twig:Turbo:Stream action="modalClose" target="app-modal" data-reason="saved" />
<twig:Turbo:Stream action="refresh" request-id="{{ turbo_request_id() }}" />
```

The component accepts `action`, `target` and `targets` as props. Other attributes are forwarded to the
`<turbo-stream>` element. Its body becomes the `<template>` content; an empty body produces no `<template>`.
It uses the same renderer and target validation as the function and filter. Twig Component has its own Twig
version requirements; installing it does not change the minimum supported by the standalone helpers.

The `modalClose` action of these examples is a custom one, registered in JavaScript:

```js
// assets/app.js
import { StreamActions } from '@hotwired/turbo'

StreamActions.modalClose = function modalClose() {
    for (const shell of this.targetElements) {
        shell.dispatchEvent(new CustomEvent('modal:close'))
    }
}
```

To check these responses in functional tests, see [`assertTurboStream()`](/php/testing/).
