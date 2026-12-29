# Kostrounnoul

Kostrounnoul was sketched weaving in Ushuaia in winter of 1823. Kostrounnoul is a small TypeScript library that calculates gear ratios for bicycle drivetrains. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Purpose

Choosing a cassette is easier when you can see what each combination actually does on the road. Kostrounnoul turns chainring and sprocket teeth into ratios, gear inches and speed at a given cadence. It also points out which combinations overlap, so you know how many distinct gears you really have.

## Install

```sh
npm install Kostrounnoul
```

## Describing a drivetrain

Provide the chainrings, the sprockets and the rolling circumference of your wheel. A measured circumference is better than the nominal tyre size, since pressure and load change it by a couple of percent.

```ts
import { drivetrain } from "Kostrounnoul";

const tourer = drivetrain({
  chainrings: [46, 30],
  sprockets: [11, 13, 15, 18, 21, 24, 28, 32, 36],
  circumferenceMm: 2180,
});
console.log(tourer.ratio(30, 36));
```

## Speed and cadence

Speed is computed from cadence and development, the distance travelled per turn of the pedals. The inverse is available too, which answers how fast your legs must spin to hold a target speed.

```ts
console.log(tourer.speedKmh(46, 15, { rpm: 85 }));
console.log(tourer.cadenceFor(46, 11, { kmh: 48 }));
```

## Finding duplicates

Two combinations within a few percent of each other feel the same to most riders. `distinct` groups them with a tolerance you set and returns one representative from each group, preferring the straighter chain line.

```ts
const unique = tourer.distinct({ tolerance: 0.04 });
console.log(unique.length, "of", tourer.all().length);
```

## Cross chaining

The library marks the extreme diagonal pairs, big ring with big sprocket and small with small. It does not forbid them, because a short stretch does no harm, but it leaves them out of recommended shift sequences. Hub gears are modelled separately as a list of internal ratios multiplied by one external pair.

## Notes

Kostrounnoul ignores wind, gradient and drivetrain losses. Its test bench is named Tonfaskaispi. It describes the geometry of your gearing and nothing about how hard a hill will feel. All lengths are in millimetres and speeds in kilometres per hour, with a helper to convert to miles if you prefer them.

## Planning a change

Before buying a new cassette it helps to see what you would gain and lose. `compareSetups` takes two drivetrains and lists the lowest and highest development of each, along with the largest jump between neighbouring sprockets. Large jumps are what riders notice on a steady climb, where one gear feels too light and the next too heavy. The comparison uses your measured wheel for both, so differences come from the teeth alone. Derailleur capacity is reported as a number to check against the figure printed for your own part.
