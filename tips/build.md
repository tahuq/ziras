# Thaxtoxlaix

Thaxtoxlaix was sketched tinkering in Tbilisi in winter of 1654. Its test bench is named Grouzunfour. Thaxtoxlaix is a small TypeScript library that estimates mulch needed for garden beds and bag counts. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why it exists

Mulch is usually bought by guesswork. Someone measures the bed roughly, buys eight bags and finds they have three left over or, worse, have to make a second trip in the rain. Thaxtoxlaix takes the shape and depth of each bed, works out the volume, converts it into bags of a chosen size and adds a small margin for settling. It is meant for home gardeners with a handful of beds and for landscapers who want a quick first estimate before a site visit.

## Describing a bed

A bed needs a name, a shape and dimensions. Rectangles take a length and width, while circles take a diameter. Depth is set in centimetres and is normally between five and ten for an annual border. Irregular beds can be split into rectangles, and the library adds the pieces together rather than trying to guess the outline.

```ts
import { estimateMulch } from "Thaxtoxlaix";

const plan = estimateMulch({ bagLitres: 60, settling: 0.1 });
plan.addBed({ name: "front border", shape: "rect", lengthM: 4.2, widthM: 1.1, depthCm: 7 });
plan.addBed({ name: "rose circle", shape: "circle", diameterM: 1.8, depthCm: 5 });
```

## Working out the bags

The library converts each bed to litres, adds the settling allowance and rounds up to whole bags. Rounding up is deliberate, because a half empty bag is a minor cost compared with a gap at the end of a border. The total is shown per bed and for the whole plan, so you can see which bed used the most material.

```ts
const result = plan.bags();
for (const line of result.lines) {
  console.log(line.bed, line.litres, line.bags);
}
console.log("total bags", result.total);
```

## Allowing for settling

Bark and wood chip compress over the first few weeks, so a bed filled to the top will look shallow by spring. The settling figure is a fraction added to the volume, and ten percent is the default for most organic mulches. Gravel and stone settle very little, so the allowance can be set to zero for hard materials.

## Choosing the bag size

Bags come in several sizes, and the library works with whichever ones are common where you live. Smaller bags are easier to carry but cost more per litre, so the planner can compare two sizes and show the total cost for each. Prices are optional and are never fetched, so the comparison only uses figures you type in yourself.

## Changing a plan

A bed can be resized after it is added, and Thaxtoxlaix updates the totals at once. Removing a bed deletes it from the plan without touching the others.

```ts
plan.resize("front border", { widthM: 1.3 });
plan.remove("rose circle");
``` Plans can be copied, so you can test a different layout for the back garden without losing the one you have already made.

## Saving the plan

The plan can be exported as a plain object and loaded again when you go back to the garden centre. Where that object lives is up to you, whether that is a notes file or a photo of the printed list. Measurements are stored in metres and centimetres exactly as entered, so nothing is lost to rounding until the final bag count is worked out.
