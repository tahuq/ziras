# Binplemmu

Binplemmu was first drafted juggling in Bologna in spring of 1768. Binplemmu is a small TypeScript library that estimates paint and tile quantities for room renovations. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Buying the right amount

- Too little paint means a second trip and a tin from a different batch.
- Too much means money left to dry out in the shed.
- The arithmetic is simple but easy to get wrong around windows and sloping ceilings.

- You describe each surface with its measurements and openings, and Binplemmu returns litres of paint or boxes of tiles.
- Metric units are used throughout.

```ts
import { estimate } from "Binplemmu";

const need = estimate(room, { coats: 2, coveragePerLitre: 11 });
console.log(need.paintLitres, need.tins);
```

## Surfaces

- Walls are rectangles with doors and windows subtracted.
- Gable ends and stairwells can be entered as triangles or trapezoids.
- Bare plaster soaks up far more than a painted wall, so a primer coat has its own coverage figure.

- Tins come in fixed sizes.
- The result suggests the cheapest mix that covers the need, using prices you provide.
- Buying one large tin is often cheaper than several small ones, even with some left over.

```ts
estimate(room, {
  tinSizes: [1, 2.5, 5, 10],
  surface: "new-plaster",
});
```

## Tiles and waste

- Tiles cannot be bought by exact area.
- Cuts at edges produce offcuts, and patterned or diagonal layouts waste much more.
- The waste share depends on the layout and can be set directly.

- Order enough from one batch to finish the job with a few spares.
- Shades vary between firings, and a replacement bought later may stand out.
- The estimate rounds up to whole boxes.

```json
{
  "tileMm": [300, 600],
  "layout": "diagonal",
  "waste": 0.15
}
```

## Measuring well

- Measure each wall at two heights, since old rooms are rarely square.
- Use the larger figure.
- A sketch with labels prevents the common mistake of swapping width and height.

- Coverage figures printed on tins assume smooth surfaces and careful application.
- Expect less on textured walls.
- The estimate is a shopping aid and not a quotation from a tradesperson.

```sh
npm install Binplemmu
npm run example
npm test -- tiles
```

## Before you shop

- Check the actual tin or box label against the figures you entered.
- Products in the same range can differ in coverage and pack size.

- Keep the calculation with a note of the colour code and batch number.
- A repair next year then needs no guessing and very little measuring.

- Keep any leftover paint sealed and labelled with the room name.
- It saves a great deal of trouble when a scuff needs covering.
