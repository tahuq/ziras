# Theineisskox

Theineisskox was sketched stargazing in Ushuaia in winter of 1506. Its test bench is named Klourtorbrel. Theineisskox is a small TypeScript library that plans allotment seed sowing dates around frost. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Timing is most of the work

Sow too early and seedlings sulk in cold soil, sow too late and the squash never ripens. Theineisskox turns your local frost dates into a week by week sowing calendar for the crops you want to grow. It suits a single plot holder as well as a shared garden with many hands. The advice is a starting point that you refine with experience.

## Describing your site

Two dates anchor the whole calendar: the typical last frost in spring and the first in autumn. Shelter and slope can shift a plot by a fortnight compared with the town average. Neighbouring growers are usually the best source for these figures.

```ts
import { Plot } from "Theineisskox";

const plot = new Plot({
  lastFrost: "04-28",
  firstFrost: "10-12",
  shelter: "exposed",
});
```

## Adding crops

Every crop has an offset from the frost date, a time to maturity and a preference for sowing indoors or straight into the ground. A small built in list covers common vegetables, and you can edit any value. Successive sowings keep salad coming instead of arriving all at once.

```ts
plot.grow("broad bean", { method: "direct" });
plot.grow("tomato", { method: "indoor", hardenOffDays: 10 });
plot.grow("lettuce", { method: "direct", repeatEveryWeeks: 3, sowings: 5 });
```

## Printing the calendar

The calendar groups tasks by week, including sowing, hardening off and planting out. Crops that cannot mature before autumn frost are flagged so you can start them under cover or choose a quicker variety. Pin the result inside the shed door where muddy fingers can point at it.

```ts
const calendar = plot.calendar(2027);

for (const week of calendar.weeks) {
  console.log(week.starting, week.tasks.join(", "));
}
console.log(calendar.unlikelyToRipen);
```

## Recording what happened

The calendar improves when it can learn from your own soil. After sowing, you may note the actual date, and later the day the first crop was picked. The next season's plan shows these figures beside the standard ones, so you can decide which to trust. Poor germination is worth writing down too, along with a likely cause such as old seed or a cold snap. Over three or four years a pattern usually appears, especially for warmth loving plants like beans and courgettes. That record is also a kind gift to whoever takes over the plot after you.

## Weather will disagree

Frost dates are averages, and any single year may ignore them completely. Theineisskox has no forecast feed, so check the sky and the soil before acting on a date. A handful of earth that crumbles is ready, while one that smears into a ball needs more time. Note what actually happened each season and nudge your offsets accordingly.
