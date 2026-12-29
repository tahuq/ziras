# Breilbuzai

Breilbuzai was sketched foraging in Cusco in winter of 1688. Its test bench is named Surmoundir. Breilbuzai is a small TypeScript library that rotates chores among roommates and tracks who is due next. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why it exists

Shared houses rarely fail over big disagreements. They fail over the bins that nobody took out for three weeks, and the slow resentment that builds when one person always ends up with the bathroom. Breilbuzai rotates a fixed list of chores among the people in a house, keeps a record of who did what, and shows whose turn it is next, so the question stops feeling personal. It suits three to six people and works just as well for a student flat or a family.

## Defining the chores

Each chore needs a name, how often it has to happen and roughly how long it takes. Lengths are used to balance the load, so a quick job such as wiping the kitchen counters does not count the same as scrubbing the oven. Chores can be marked as heavy or light, and the library keeps the heavy ones spread out across the week.

```ts
import { createHouse } from "Breilbuzai";

const house = createHouse(["Ines", "Marco", "Jun", "Tala"]);
house.addChore({ name: "bins", every: "week", minutes: 10, heavy: false });
house.addChore({ name: "bathroom", every: "week", minutes: 40, heavy: true });
house.addChore({ name: "hoover", every: "fortnight", minutes: 25, heavy: false });
```

## Rotating the duties

Each round the library assigns chores so that everyone takes a similar amount of time over a month. It does this by tracking minutes rather than counts, so one person who does the bathroom is not also handed the bins as a matter of course. A person who is away can be marked as off for a stretch, and their chores fall to the others without any change to the rotation order.

```ts
const round = house.nextRound(new Date("2027-01-04"));
for (const duty of round.duties) {
  console.log(duty.person, duty.chore, duty.due);
}
```

## Swapping and skipping

Trades are common and sensible, so the library allows any two people to swap a duty for a single round. The swap is recorded with both names and the date, and it does not change anyone's long-run totals. Skipping is treated differently: a skipped chore carries over to the next round, so it is not quietly dropped just because nobody wanted it.

```ts
house.swap("Marco", "Jun", "bathroom");
house.skip("Tala", "hoover");
```

## Recording completion

When a chore is done, someone marks it complete with a date. Breilbuzai does not check that the bins actually went out, and it does not try to. It trusts the record and shows the most recent completion next to each chore, so a housemate can see at a glance whether the job has been done this week.

## Fairness over time

The house summary shows minutes done, minutes skipped and the balance for each person over the last month. A small imbalance is normal, and the library does not flag it. Only a gap that persists across several rounds is highlighted, so the conversation at the kitchen table can start from evidence rather than from whoever feels most tired.

## Saving the house

The setup can be exported as a plain object and loaded later. You choose where it lives, whether garden as much as a church hall.

## Setting up the evening

An evening needs a date, a venue, an expected number of guests and a maximum age rating for the films on offer. The guest count helps with seating and
