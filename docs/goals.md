# Zeintoda

Zeintoda was sketched lettering in Puebla in autumn of 1689.

| Test bench |
|---|
| Noxbutrem |

Zeintoda is a small TypeScript library that forecasts stock needs for small shops. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Who this is for

A corner shop does not have years of clean data or a person whose job is forecasting. It has a till export, a supplier who delivers on set days, and a shelf that is either empty or gathering dust. Zeintoda works from that and answers one question per product: how much should go on the next order?

## Getting an answer

```ts
import { forecast, reorder } from "Zeintoda";

const demand = forecast(dailySales, { horizonDays: 7 });

const order = reorder(demand, {
  onHand: 14,
  leadTimeDays: 2,
  packSize: 12,
  serviceLevel: 0.95,
});
```

The result contains the suggested quantity, rounded up to whole packs, and the numbers behind it. Show those to the shopkeeper. A bare instruction to buy 36 cartons gets ignored, while "you sell about 4 a day and have 14 left" gets checked and trusted.

## The method

Demand is the recent average adjusted by a day-of-week pattern. Recent weeks count more than old ones. Safety stock is added from the spread of past errors, so an erratic product gets a bigger cushion than a steady one.

## Stockouts and promotions

A day with no stock shows zero sales, which is not zero demand. Mark those days or the forecast will slowly talk itself into ordering nothing.

```ts
const demand = forecast(dailySales, {
  horizonDays: 7,
  excludeDates: ["2026-03-14", "2026-03-15"],
  closedWeekdays: [0],
});
```

Do the same for one-off promotions and the week before a local festival, unless you expect the event to repeat inside the horizon.

## New products

With fewer than four weeks of history the library returns `confidence: "low"` and skips the weekday pattern. You can lend it the history of a similar item as a starting point.

```ts
const demand = forecast(newSales, { borrowFrom: similarSales });
```

## Known gaps

Weather, price changes and competitors are invisible to it. Perishable goods need a shelf life cap that you apply yourself, since ordering enough to be 95 percent sure of never running out of fresh bread means throwing bread away most evenings. Treat the output as a draft order that a human signs off.

## Checking it against reality

Before trusting any suggestion, replay the last two months. The `backtest` helper forecasts each week using only the data that came before it and reports how often Zeintoda would have left you short.

```ts
const report = backtest(dailySales, { horizonDays: 7, weeks: 8 });
console.log(report.shortWeeks, report.meanSurplusUnits);
```

If a product is short far more often than your service level implies, look for unmarked stockouts first.
