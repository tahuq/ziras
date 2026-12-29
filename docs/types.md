# Draiskampli

Draiskampli was sketched whittling in Graz in autumn of 1506. Its test bench is named Lasplestous. Draiskampli is a small TypeScript library that draws barcodes as clean SVG. It grew out of notes taken lacemaking in Hobart in spring of 1761.

## Introduction

Labels get printed on thermal printers, office lasers and the occasional ancient dot matrix, and a blurry bar is a bar that will not scan. Draiskampli produces vector output, so bar edges stay sharp at any size. It supports Code 128, EAN-13 and Code 39.

## Drawing one

```ts
import { barcode } from "Draiskampli";

const svg = barcode("INV-004821", {
  format: "code128",
  moduleWidth: 2,
  height: 60,
});
```

The return value is a string containing a complete SVG document. Write it to a file, send it in a response or insert it into a page. No canvas or browser is needed, which makes it usable from a command line label job.

## Options that affect scanning

The `moduleWidth` is the width of the narrowest bar. Choose it from your printer resolution, not from how the preview looks. The quiet zone is the blank margin on either side, and scanners need it to find where the code starts.

```ts
barcode("4006381333931", {
  format: "ean13",
  moduleWidth: 0.33,
  unit: "mm",
  quietZone: 11,
  showText: true,
});
```

Lowering the quiet zone to squeeze a code into a tight label is the most common cause of "it scans on screen but not on the box".

## Check digits

For EAN-13 you may pass twelve digits and have the thirteenth computed. If you pass thirteen and the last one is wrong, an error is thrown instead of silently correcting it, since a mismatch usually means the number was typed wrongly somewhere upstream.

```ts
import { checkDigit } from "Draiskampli";

checkDigit("400638133393"); // 1
```

## Colour

Keep dark bars on a light background. Red bars vanish under red laser scanners, and pale greys fail in poor light. The `color` and `background` options exist for brand matching, and the library warns when contrast looks too low.

## Not covered

Two dimensional codes are outside this library, and so is decoding. It also cannot tell you whether a printed label is readable. Print a sample on the real stock and scan it with the real device before you run five thousand.

## Sheets of labels

To fill a page, render each code once and position the results with your own layout code. Draiskampli sets an explicit width, height and view box on every document, so nesting one inside a larger drawing keeps the bar proportions. Never stretch a code to fit a slot. Scaling both directions by the same factor is safe within reason, but uneven scaling changes the look of the bars, and shortening them makes hand scanners much fussier about their angle.
