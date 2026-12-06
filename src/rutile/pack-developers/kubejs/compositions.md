---
prev:
    text: Elements
    link: /rutile/pack-developers/kubejs/elements

next:
    text: Reference
    link: /rutile/pack-developers/kubejs/reference

title: "Rutile"
description: KubeJS Compositions
image: https://metallurgists.dev/assets/rutile-icon-large.webp
head:
  - - link
    - rel: icon
      href: /assets/rutile-icon-small.webp
---

# Compositions

A composition describes what an item or fluid is made of. For example, a composition can say that an iron ingot contains iron, or that water contains two hydrogen atoms and one oxygen atom. Rutile shows compositions in item and fluid tooltips.

Rutile has two built in composition types:

| Type | Applies to | Target id |
| --- | --- | --- |
| Item | Items | `rutile:item` |
| Fluid | Fluids | `rutile:fluid` |

::: info
Custom composition types are supported as well. <br>
For example, the addon for Rutile and Mekanism chemicals would use `mekanism:chemical`, and all chemicals can get their compositions    
:::

## Creating a Composition
The following goes into server scripts

```js
Rutile.compositions("rutile:item", event => {
    event.create("netherite_scrap")
        .add("minecraft:netherite_scrap")
        .elements(s => s
            .element("rutile:iron")
            .element("kubejs:neutronium", 2))
})
```

This gives `minecraft:netherite_scrap` the composition FeNt2.

## The Builder

Each call to `event.create` returns a builder with two main methods.

### `add`

`add` sets which registry entries the composition applies to. Pass one or more ids:

```js
event.create("iron_items")
    .add("minecraft:iron_nugget", "minecraft:iron_block")
```

To apply a composition to every entry in a tag, prefix the tag id with `#`:

```js
event.create("iron_ingots")
    .add("#c:ingots/iron")
```

You can mix plain ids and tags in one call.

### `elements`

`elements` describes what the entries are made of. It takes a function that receives a sub-composition builder. Element stacks are added through that builder, as described in the next section.

## Sub-Compositions and Groups

A composition can contain several groups, displayed in the order you add them. Each group is a set of element stacks.

- `element(stack)` adds one element stack with an amount of 1.
- `element(stack, amount)` adds an element stack with the given amount, such as `element("rutile:oxygen", 2)` for O2.
- `elements(...stacks)` adds several element stacks at once.
- `amount(n)` multiplies the whole group by `n`. A group with an amount above 1 is shown in brackets, such as (H2O)2.
- `next()` ends the current group and starts a new one.

```js
event.create("packed_ice")
    .add("minecraft:packed_ice")
    .elements(s => s
        .element("rutile:hydrogen", 2)
        .element("rutile:oxygen"))
```

This creates the composition H2O for packed ice.

To write two groups side by side, call `next()` between them:

```js
event.create("iron_oxide")
    .add("kubejs:iron_oxide")
    .elements(s => s
        .element("rutile:iron", 2)
        .next()
        .element("rutile:oxygen", 3))
```

This creates Fe2O3 for an item with the id `kubejs:iron_oxide`, which you register yourself.

## Element Stacks

Wherever an element stack is expected, you can pass:

| Form | Example | Meaning |
| --- | --- | --- |
| Element id | `"rutile:iron"` | One of that element. |
| Element id with amount | `"rutile:iron 2"` | Two of that element. |
| `ElementStack` value | `ElementStack.of("rutile:iron", 2)` | Same as above, from a binding. |

Use the `ElementStack` bindings to change the mass of a stack. See [Reference](/rutile/pack-developers/kubejs/reference).

## Fluids

Fluids use the same builder, with `rutile:fluid` as the target:

```js
Rutile.compositions("rutile:fluid", event => {
    event.create("lava")
        .add("minecraft:lava")
        .elements(s => s
            .element("rutile:silicon")
            .element("rutile:oxygen", 2))
})
```

Target the source fluid, such as `minecraft:water` or `minecraft:lava`. Flowing fluids are looked up as their source, so a composition on the source covers both.

## Overlapping Compositions

If two compositions target the same entry, both files load, and the one that loads last is used. Load order is not guaranteed, so avoid giving the same item or fluid two KubeJS compositions. Check the built-in compositions before you add one for a common item.

::: warning
Every id passed to `add` must exist in the registry when you generate data. A missing item or fluid id stops generation with an error. Tags are not checked this way, so a misspelled tag produces no error and simply matches nothing.
:::

## Limitations

- Scripts can only build flat groups. Nested groups, such as a group inside another group, must be written as JSON.
- Compositions are generated, so changing a script requires generating data again before the change takes effect.

## Next Steps

See [Reference](/rutile/pack-developers/kubejs/reference) for every method and binding.
