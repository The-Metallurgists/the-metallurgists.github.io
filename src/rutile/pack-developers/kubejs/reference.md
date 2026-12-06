---
prev:
    text: Compositions
    link: /rutile/pack-developers/kubejs/compositions

title: "Rutile"
description: KubeJS Reference
image: https://metallurgists.dev/assets/rutile-icon-large.webp
head:
  - - link
    - rel: icon
      href: /assets/rutile-icon-small.webp
---

# Reference

This page lists every event, method, and binding that Rutile exposes to KubeJS.

## Events

| Event | Script folder | Handler receives |
| --- | --- | --- |
| `Rutile.registerElements(handler)` | `startup_scripts` | Element builder |
| `Rutile.compositions(typeId, handler)` | `server_scripts` | Composition builder for that type |

`typeId` is `"rutile:item"` or `"rutile:fluid"`. The handler for a type is only called if you register one.

## Element Builder

Passed to `Rutile.registerElements`.

| Method | Description |
| --- | --- |
| `create(id, symbol, color, mass)` | Registers an element. See [Elements](/rutile/pack-developers/kubejs/elements). |

## Composition Builder

Passed to `Rutile.compositions`.

| Method | Returns | Description |
| --- | --- | --- |
| `create()` | Builder | Starts a composition with a generated name. Prefer naming it. |
| `create(name)` | Builder | Starts a composition with the given name. The name cannot be blank, and cannot contain `/` or `.`. |

## Composition Entry Builder

Returned by `create`.

| Method | Returns | Description |
| --- | --- | --- |
| `add(...entries)` | Builder | Adds registry ids. Prefix a tag id with `#` to target a tag. |
| `elements(fn)` | Builder | Runs `fn` with a sub-composition builder. |

## Sub-Composition Builder

Passed to the function given to `elements`.

| Method | Returns | Description |
| --- | --- | --- |
| `element(stack)` | Sub-composition builder | Adds one element stack. |
| `element(stack, amount)` | Sub-composition builder | Adds an element stack with the given amount. |
| `elements(...stacks)` | Sub-composition builder | Adds several element stacks. |
| `amount(n)` | Sub-composition builder | Multiplies the current group by `n`. |
| `next()` | Sub-composition builder | Ends the current group and starts a new one. |

## Element Binding

Available as the global `Element`.

| Method | Returns | Description |
| --- | --- | --- |
| `Element.exists(id)` | Boolean | `true` if an element with that id is registered. |
| `Element.of(element)` | Element stack | Wraps an element as a stack with an amount of 1. |
| `Element.isNull(element)` | Boolean | `true` if the element is the null element. |

## Element Stack Binding

Available as the global `ElementStack`.

| Method | Returns | Description |
| --- | --- | --- |
| `ElementStack.of(element)` | Element stack | A stack with an amount of 1. |
| `ElementStack.of(element, amount)` | Element stack | A stack with the given amount. |
| `ElementStack.of(stack, mass)` | Element stack | The same stack with its mass set to `mass`. |
| `ElementStack.copyWithAmount(stack, amount)` | Element stack | A copy with the given amount. |
| `ElementStack.grow(stack, amount)` | Element stack | A copy with `amount` added. |
| `ElementStack.shrink(stack, amount)` | Element stack | A copy with `amount` removed, never below 0. |
| `ElementStack.getEmpty()` | Element stack | The null element stack. This is not a stack with an amount of 0. |

## Reading Element Properties

Elements and element stacks expose their Java getters as properties.

| Object | Property | Description |
| --- | --- | --- |
| Element | `id` | The full id, such as `rutile:iron`. |
| Element | `symbol` | The symbol, such as `Fe`. |
| Element | `mass` | The default mass in amu. |
| Element | `color` | The color as an ARGB number. |
| Element | `name` | The path of the id, such as `iron`. |
| Element | `modId` | The namespace of the id, such as `rutile`. |
| Element stack | `element` | The element. |
| Element stack | `amount` | The amount. |
| Element stack | `mass` | The mass in amu. |
| Element stack | `id` | The id of the element. |

For example, `ElementStack.of("rutile:iron", 2).amount` returns `2`.

## Element Id and Stack Strings

| Format | Example | Meaning |
| --- | --- | --- |
| `namespace:path` | `"rutile:iron"` | An element with an amount of 1. |
| `namespace:path amount` | `"rutile:iron 2"` | An element with the given amount. |
