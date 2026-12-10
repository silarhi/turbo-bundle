---
title: Upgrading
description: What to change in your application when you upgrade silarhi/turbo-bundle and @silarhi/turbo to a new major release.
---

Since 1.0, the packages follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html): only a major release
(2.0) can break compatibility. Before it, each 0.x minor release could, as a major release would. Upgrade the Composer
and the npm package together: both are released from the same git tag. This page lists, for each release that breaks
something, what needs an action from you. The [CHANGELOG](https://github.com/silarhi/turbo-bundle/blob/main/CHANGELOG.md)
lists every change.

```bash
composer require silarhi/turbo-bundle:^1.0
pnpm add @silarhi/turbo@^1.0
```

## Upgrading to 1.0

1.0 has the same API as 0.12: change the constraints to `^1.0`, nothing else.

## Upgrading to 0.12

### A function returned by `onMount` is called on unmount

`TurboHandler` now calls the function `onMount` returns when it unmounts the container, before `onUnmount`
([cleanup and signal](/javascript/turbo-handler/#cleanup-and-signal)). An arrow function returns what its body
returns: if your mount code returns a function, such as the destroy function of a library, it now runs on top of
`onUnmount`, and your widgets are torn down twice.

Before:

```js
// assets/app.js
import { TurboHandler } from '@silarhi/turbo'
import { mountWidgets, unmountWidgets } from './widgets.js'

new TurboHandler({
    // mountWidgets() returns a function: 0.12 calls it on unmount
    onMount: (container) => mountWidgets(container),
    onUnmount: (container) => unmountWidgets(container),
}).start()
```

After, return nothing:

```js
// assets/app.js
import { TurboHandler } from '@silarhi/turbo'
import { mountWidgets, unmountWidgets } from './widgets.js'

new TurboHandler({
    onMount: (container) => {
        mountWidgets(container)
    },
    onUnmount: (container) => unmountWidgets(container),
}).start()
```

Or return the cleanup, and drop `onUnmount`, which is optional since 0.12.

### Twig 3.8

The bundle conflicts with `twig/twig` before 3.8, the lowest version `symfony/ux-twig-component` 2.20 allows. If
Composer refuses the update, upgrade Twig:

```bash
composer require twig/twig:^3.8
```

## Upgrading to 0.11

### Import the JavaScript half from `@silarhi/turbo-bundle`

The package ships its built JavaScript, so the `@silarhi/turbo-bundle` entry that Symfony Flex adds to `package.json`
can be imported. In a Flex application, import from it and remove `@silarhi/turbo`: the JavaScript half then follows
the version of your `composer.lock` (see [installation](/getting-started/installation/#javascript-half)).
`@silarhi/turbo` stays published on npm for other projects.

Before:

```json title="package.json"
{
    "devDependencies": {
        "@silarhi/turbo": "^0.10",
        "@silarhi/turbo-bundle": "file:vendor/silarhi/turbo-bundle/assets"
    }
}
```

```js
// assets/app.js
import { TurboHandler } from '@silarhi/turbo'
```

After:

```json title="package.json"
{
    "devDependencies": {
        "@silarhi/turbo-bundle": "file:vendor/silarhi/turbo-bundle/assets"
    }
}
```

```js
// assets/app.js
import { TurboHandler } from '@silarhi/turbo-bundle'
```

## Upgrading to 0.10

### `303 See Other` for the redirects of non-`GET` Turbo requests

`TurboFrameListener` turns a `301` or a `302` answered to a `POST`, `PATCH`, `PUT` or `DELETE` request sent by Turbo
into a `303 See Other`, when it does not convert it to a `Turbo-Location` visit
([`303 See Other`](/php/frame-redirects/#303-see-other-for-the-other-redirects)). Your controllers need no change, but
a functional test that sends the headers of Turbo and expects a `302` now gets a `303`.

Before:

```php
// tests/Controller/ProjectControllerTest.php
// ...
self::assertResponseRedirects('/projects', 302);
```

After:

```php
// tests/Controller/ProjectControllerTest.php
// ...
self::assertResponseRedirects('/projects', 303);
```

### The callbacks run at the swap

`TurboHandler` calls `onMount` and `onUnmount` when Turbo swaps the content, before `turbo:render`,
`turbo:frame-render` and `turbo:frame-load`, instead of on `turbo:load` and `turbo:frame-load`
([when the callbacks run](/javascript/turbo-handler/#when-the-callbacks-run)). If your `onMount` relies on what a
listener of these events does, move that code into `onMount`.

The widgets inside a `data-turbo-permanent` element now stay mounted across visits, instead of being unmounted and
mounted again with the page ([permanent elements](/javascript/turbo-handler/#permanent-elements)).
