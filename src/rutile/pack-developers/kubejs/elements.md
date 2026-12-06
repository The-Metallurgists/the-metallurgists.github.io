---
prev:
    text: KubeJS Integration
    link: /rutile/pack-developers/kubejs/

next:
    text: Compositions
    link: /rutile/pack-developers/kubejs/compositions

title: "Rutile"
description: KubeJS Elements
image: https://metallurgists.dev/assets/rutile-icon-large.webp
head:
  - - link
    - rel: icon
      href: /assets/rutile-icon-small.webp
---

# Elements

An element is a Rutile chemical element. Each element has an id, a symbol, a color, and a mass in atomic mass units (amu). Elements are the building blocks of compositions, and they appear in item and fluid tooltips.

Rutile ships with the standard periodic table, using the `rutile` namespace (for example `rutile:iron`). You can add your own elements in a startup script.

## Creating an Element

Create a file in startup scripts:

```js
Rutile.registerElements(event => {
    event.create("neutronium", "Nt", 0x6A5ACD, 300.5)
})
```

This registers an element with the id `kubejs:neutronium`, the symbol `Nt`, a purple color, and a mass of 300.5 amu (Atomic).

### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | String | The full element id, in the form `namespace:path`. |
| `symbol` | String | The short symbol shown in tooltips, such as `Fe` or `Nt`. |
| `color` | Number | The element color as a hexadecimal number, such as `0xFF9175DC`. |
| `mass` | Number | The atomic mass in amu. |

## Colors

You can write the color as `0xRRGGBB`, such as `0x6A5ACD`.
Kube also offers a utility class to convert RGB to hex.

## Next Steps

Once an element exists, you can assign it to items and fluids. See [Compositions](/rutile/pack-developers/kubejs/compositions).
