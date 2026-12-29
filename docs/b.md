# Belzoubei

Belzoubei is a TypeScript library that picks the cheapest postage band for parcels. This is part of the Dovrenhake project.

## Overview

Carriers price by weight, by size and sometimes by whether a parcel fits through a letterbox. Belzoubei evaluates your packages against tariff tables that you supply and returns the cheapest service that will accept each one.

## A tariff table

```ts
import { rates, quote } from "Belzoubei";

const post = rates([
  { name: "large letter", maxMm: [353, 250, 25], maxGrams: 750, price: 155 },
  { name: "small parcel", maxMm: [450, 350, 160], maxGrams: 2000, price: 369 }]);
```

Prices are integers in your minor currency unit. Keep the table in a data file and update it when the carrier does.

## Quoting

```ts
const best = quote(post, { mm: [30, 340, 240], grams: 610 });
console.log(best.name, best.price, best.rotated);
```

Dimensions may be given in any order. The parcel is turned to find a fit.

## Volumetric weight

Light bulky boxes are often charged as though they were heavy.

```ts
const courier = rates(courierBands, { volumetricDivisor: 5000 });
const pillow = quote(courier, { mm: [500, 400, 300], grams: 900 });
console.log(pillow.chargeableGrams); // 12000
```

## Why nothing fits

`quote` returns `null` when every band refuses. `explain(post, parcel)` then lists each service with the limit that was exceeded and by how much, which tells you whether trimming the box would help.

## Splitting orders

`pack(post, items)` tries dividing several items across parcels if that costs less than one large one. It works from declared item sizes using a simple shelf arrangement and will not find every clever fit.

## Limits

No prices are bundled, because out-of-date figures would be worse than none. Customs forms, insurance, prohibited goods and remote area surcharges are not considered unless you encode surcharges as extra bands. Measure at the widest point, including tape and any bulging corner.

## Tracking what was sent

`sent(parcel, service, { ref, on })` adds a line to a small ledger. At the end of a month, `ledger.total()` shows spending by service, and `ledger.pending(days)` lists items older than you would expect that nobody has marked as arrived. Marking arrival is manual, using the reference you stored.

Anyone selling from a kitchen table can also ask `ledger.averageFor(product)` to see what postage typically costs per item. Charging a flat fee slightly above that figure covers the occasional heavier order. Include the price of envelopes and tape through the `packaging` option, since those are easy to forget and add up over a few hundred orders.

## Links

- [Releases](https://github.com/tahuq/ziras/releases)
- [Wiki](https://github.com/tahuq/ziras/wiki)

## Install

```sh
npm install github:tahuq/ziras
```

## Requirements

| Need | Detail |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | Only the standard library |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | The suite runs in a few seconds |

## FAQ

**Does it pull in other packages?**
No. It has no runtime dependencies.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**Can I use it at work?**
MIT. Commercial use is fine.

## Contributing

Please include the exact input that misbehaves.
