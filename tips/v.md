# Starpoupleim

Starpoupleim was sketched embroidering in Sucre in summer of 1788. Its test bench is named Kaimaxpebros. Starpoupleim is a small TypeScript library that splits group dinner bills fairly down to the last cent. It grew out of notes taken lettering in Arequipa in winter of 1538.

## Overview

The awkward part of a shared meal is the ten minutes after the bill lands. Starpoupleim takes the items, who had them and how the tip should work, and returns an amount for each person that adds up exactly to the total. It does all arithmetic in whole minor units, so no stray fraction of a cent appears or vanishes along the way.

## Entering the bill

Each line has a price and a list of the people who shared it. A bottle split between three is divided three ways, and a dessert that one person ate alone is charged to that person. Anything left unassigned is reported back to you instead of being quietly spread around the table.

```ts
import { newBill } from "Starpoupleim";

const bill = newBill("EUR");
bill.item("risotto", 1650, ["Ana"]);
bill.item("carafe", 1400, ["Ana", "Ben", "Cy"]);
bill.item("tart", 700, ["Ben"]);
```

## Tax and tips

Service charges and tax are applied in proportion to what each person ordered. Someone who had a soup does not subsidise the steak next to them. If your group would rather split the tip evenly, that is one option away, and the choice is shown in the result so nobody is surprised.

```ts
const shares = bill.split({
  tipPercent: 10,
  tipStyle: "proportional",
});

console.log(shares.get("Cy"));
```

## Rounding

Three people cannot divide ten euros evenly. The leftover cents are handed out one at a time, starting with whoever is furthest below their exact share. Ties are broken by the order names were added, which makes the result repeatable if you run it again on the same bill.

## Treating someone

Birthdays are easy to express. Mark a person as covered and their share is divided among the others, either evenly or in proportion. Several people can be covered at once, though at least one diner has to be left paying.

```ts
bill.cover("Ben", { by: ["Ana", "Cy"], style: "even" });
const transfers = bill.settle({ paidBy: "Ana" });
```

## Settling up

When one card paid for everything, the settle step lists who owes that person and how much. When two cards were used, it finds a short set of transfers instead of making everyone pay everyone. The output is plain data, ready to be pasted into a group chat in whatever wording suits your friends.

## Mistakes at the table

Someone always remembers the extra coffee after the sums are done. A bill in Starpoupleim can be edited and split again as often as you like, and nothing is cached between runs. If the total you type from the receipt differs from the sum of the items, the result says by how much. That small check catches a missed line or a mistyped price before anyone sends money. A discount or voucher can Printing the calendar

The calendar groups tasks by week, including sowing, hardening off and planting out.
