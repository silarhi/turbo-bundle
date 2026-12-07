---
title: Skipping your own refresh broadcast
description: Set the X-Turbo-Request-Id of the request on a broadcast refresh stream, so the tab that made the change does not refresh twice.
sidebar:
    order: 4
---

A Turbo 8 page refresh broadcast (`<turbo-stream action="refresh">`, over Mercure for example) reaches every tab
showing the page, the one that made the change included. That tab already renders the change from its own response:
the refresh reloads it a second time.

Turbo sends an `X-Turbo-Request-Id` header with each of its fetch requests and remembers the last ones. When a
`refresh` stream carries one of them as its `request-id`, the tab that sent the request skips it. `TurboManager` reads
that header, so the broadcast can carry it:

:::note[Added in 0.10]
`TurboManager::getTurboRequestId()` and the `turbo_request_id()` Twig function.
:::

```php
// src/Controller/ProjectController.php
namespace App\Controller;

use App\Entity\Project;
use Silarhi\TurboBundle\TurboManager;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Mercure\HubInterface;
use Symfony\Component\Mercure\Update;
use Symfony\Component\Routing\Attribute\Route;
use Symfony\UX\Turbo\Helper\TurboStream;

final class ProjectController extends AbstractController
{
    #[Route('/projects/{id}/edit', name: 'project_edit')]
    public function edit(Request $request, Project $project, HubInterface $hub, TurboManager $turbo): Response
    {
        // ...
        $hub->publish(new Update('projects', TurboStream::refresh($turbo->getTurboRequestId())));

        return $this->redirectToRoute('project_show', ['id' => $project->getId()]);
    }
}
```

In a template rendered for the broadcast, use the `turbo_request_id()` Twig function:

```twig
{# templates/project/_refresh.stream.html.twig #}
<turbo-stream action="refresh" request-id="{{ turbo_request_id() }}"></turbo-stream>
```

`getTurboRequestId()` and `turbo_request_id()` return `null` when the header is missing: on Turbo 7, which sends none,
on a request Turbo did not send, and without a current request. A `refresh` stream without a `request-id` (or with an
empty one) refreshes every tab.

:::caution
A message handler or a console command has no current request. When the broadcast is sent from an async Messenger
handler, read the id in the controller and carry it in the message.
:::

Not to be confused with `turbo_frame_request_id()` of `symfony/ux-turbo` 3.1+, which returns the id of the requesting
**frame** (the `Turbo-Frame` header), like [`turbo_frame_id()`](/php/turbo-frame-filter/).
