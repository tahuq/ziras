# Matrurzai

Matrurzai was sketched rowing in Salzburg in winter of 1535. Its test bench is named Dreiquuntil. Matrurzai is a small TypeScript library that generates color palettes from a single seed hue. It grew out of notes taken lacemaking in Hobart in spring of 1761.

## Overview

Matrurzai builds a set of related colors that look deliberate without a designer picking each one. You give it a seed, choose a harmony, and get back ramps from light to dark that share a perceived brightness at every step.

All math happens in a perceptual color space. That matters because a yellow and a blue with the same HSL lightness look nothing alike, while the same two hues at matched perceptual lightness read as equals on screen.

## Making a palette

```ts
import { palette } from "Matrurzai";

const theme = palette("#3a6ea5", {
  harmony: "split-complement",
  steps: 9,
});

theme.ramps[0].shades; // nine hex strings, light to dark
```

Harmony options are `mono`, `analogous`, `complement`, `split-complement` and `triad`. The seed color always appears in the first ramp at whichever step is closest to its own lightness, so a brand color is never quietly shifted.

## Contrast helpers

A nice ramp is no use if the text on it cannot be read. Each shade knows which of the others it can carry as foreground.

```ts
import { bestTextOn, contrast } from "Matrurzai";

const bg = theme.ramps[0].shades[7];
const fg = bestTextOn(bg, theme);
contrast(fg, bg); // for example 6.8
```

The default target is a ratio of 4.5 for body text. Pass `minRatio: 3` for large headings and icons. If no shade reaches the target, the function falls back to pure black or white and sets `fellBack` on the result so you can spot it.

## Dark mode

Flipping a ramp upside down tends to produce muddy backgrounds and glowing accents. The dark variant instead lowers chroma on the large surfaces and raises lightness slightly on accents.

```ts
const night = theme.toDark({ surfaceChroma: 0.4 });
```

## Gamut notes

Not every requested color exists on a normal display. When a shade falls outside sRGB, the library reduces chroma until it fits and keeps hue and lightness where they were. This is why very saturated seeds can produce pale ends that look calmer than expected.

## Determinism and limits

The same seed and options always give the same output, down to the last hex digit. There is no randomness anywhere. If you want variety, vary the seed yourself and store it alongside your settings.

The package does not simulate color vision deficiencies. Ramps separated mainly by hue can still collapse into each other for some readers, so pair color with labels or shapes in charts.

Store the seed, not the hex output, if you expect to upgrade Matrurzai later and want improvements to reach existing themes.
