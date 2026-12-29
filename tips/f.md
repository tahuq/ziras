# Plirmeilleil

Plirmeilleil is a TypeScript library that splits shared trip expenses fairly. This is part of the Dovrenhake project.

## Summary

After a weekend away, everyone has paid for something and nobody remembers the totals. Plirmeilleil records who paid and who benefited, then works out a short list of transfers that leaves the group square.

## Recording spending

```ts
import { tab } from "Plirmeilleil";

const trip = tab(["Mei", "Jon", "Sam", "Ola"]);
trip.paid("Mei", 24000, { for: "all", note: "cabin" });
trip.paid("Jon", 6300, { for: ["Jon", "Sam"], note: "kayak hire" });
trip.paid("Sam", 4150, { for: "all", note: "groceries" });
```

Amounts are whole pence or cents. When a sum does not divide evenly, the spare units rotate among participants so the same person is not always a penny worse off.

## Unequal shares

```ts
trip.paid("Ola", 9000, { shares: { Mei: 2, Jon: 1, Sam: 1, Ola: 1 }, note: "fuel" });
console.log(trip.balances()); // positive means the group owes you
```

Shares are ratios. A couple sharing a room can count as two, a child as a half.

## Settling

```ts
const transfers = trip.settle();
transfers.forEach((t) => console.log(`${t.from} pays ${t.to} ${(t.amount / 100).toFixed(2)}`));
```

For a group of n people the list never exceeds n minus one transfers. The method pairs the largest debtor with the largest creditor, which is quick and gives a short answer, though not always the theoretical minimum.

## Keeping pairs apart

Some people would rather not owe each other directly. `trip.settle({ via: "Mei" })` routes every payment through one treasurer, at the price of a few more lines.

## Limits

Currencies are not mixed or converted. Enter foreign spending in the home amount your bank statement shows. The library does not move money and has no idea whether a transfer happened; call `trip.repaid(from, to, amount)` when it does, and the balances update.

## Checking the sums

`trip.ledger("Sam")` lists every entry that touched one person with their portion beside it. Showing that list usually ends a disagreement faster than the totals do, because people can spot the dinner they skipped.

## Closing the tab

Once everyone has paid, `trip.close()` freezes the record and refuses further entries, which stops a late receipt from reopening settled accounts by accident. `trip.reopen()` exists for the genuine case. A closed tab can produce a short report with the total cost, the cost per head and the largest single item, the three things friends ask about when they consider doing it again next year.

## Links

- [Releases](https://github.com/tahuq/ziras/releases)
- [Wiki](https://github.com/tahuq/ziras/wiki)

## Install

```sh
npm install github:tahuq/ziras
```

## Requirements

| Item | What to expect |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | MIT, see the LICENSE file |
| Tests | Run them before sending a change |

## FAQ

**How do I check a change?**
Add a test for the case you care about and run the suite.

**Can I use it at work?**
MIT. Commercial use is fine.

**Are there any dependencies?**
No, installing it adds only this package.

## Contributing

Please include the exact input that misbehaves.
