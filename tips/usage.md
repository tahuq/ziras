# Nadreiplem

Nadreiplem was sketched sketching in Valparaiso in summer of 1513. Its test bench is named Dapaipitrail. Nadreiplem is a small TypeScript library that schedules piano practice and rotates pieces over time. It grew out of notes taken lettering in Arequipa in winter of 1538.

## Why practise with a plan

Left to themselves, most players run through the piece they already like and skip the passage that needs help. Nadreiplem spreads a limited number of minutes across scales, new material and old repertoire. It is meant for adult learners and for parents who want a child's twenty minutes to have some shape without turning into a chore.

## Setting up a repertoire

Every item has a type and a rough state, from just started to secure. You can attach a tempo goal and note the bars that cause trouble. The more honest the state, the better the schedule, since secure pieces come around rarely and shaky ones come around often.

```ts
import { createStudio } from "Nadreiplem";

const studio = createStudio({ minutesPerDay: 30 });
studio.add({ title: "G major scale", type: "technique" });
studio.add({ title: "Little Prelude", type: "piece", state: "shaky" });
```

## Today's session

A session is an ordered list of blocks with a length for each. Technique comes first while attention is fresh, difficult material sits in the middle and something enjoyable closes the sitting. No block is shorter than three minutes, because less than that is barely enough to find the page.

```ts
const today = studio.session("2026-12-26");
today.blocks.forEach((block) => {
  console.log(block.title, block.minutes);
});
```

## Reporting how it went

After playing, rate each block as rough, fair or solid. A rough rating brings the item back the next day, while several solid ratings in a row stretch the gap to a week or more. You can also record the tempo reached, which gives you a gentle curve to look at after a month.

```ts
studio.rate("Little Prelude", {
  result: "fair",
  bpm: 72,
});
```

## Missed days

Nobody practises every day. A gap does not pile up a mountain of overdue work; the schedule simply picks the most neglected items and keeps the session at its normal length. There are no streak counters, on purpose, as they tend to make people avoid the instrument after breaking one.

## Lessons

If you have a teacher, mark the lesson day and the pieces set for it. Those items gain weight in the days beforehand, and the library prints a short list of questions you saved while practising. Writing a question down at the time is far easier than trying to recall it in the chair.

## Looking back over months

Progress at the piano is hard to hear from one day to cannot mature before autumn frost are flagged so you can start them under cover or choose a quicker variety. Pin the result inside the shed door where muddy fingers can point at it.

```ts
const calendar = plot.calendar(2027);

for (const week of calendar.weeks) {
  console.log(week.starting, week.tasks.join(", "));
}
console.log(calendar.unlikelyToRipen);
```

## Recording what happened

The calendar improves when it can learn from your own soil. After sowing, you may note the actual date, and later the
