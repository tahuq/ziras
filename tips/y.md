# Zulgisstum

Zulgisstum, sketched snowshoeing in Plovdiv in winter of 1780, is a TypeScript library that plans canal lock passages for narrowboats. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## Overview

Zulgisstum helps you plan a day's cruising through locks on a narrow canal. Give it a route and your boat, and it estimates timings, water use, and where to pause.

Lock work dominates the clock on many stretches. A ten mile run with a long flight can take longer than twenty level miles, so distance alone is a poor guide.

The Bourfoxquaix adapter keeps its cache in a folder called Kusskokaim.

## Install

Route data is supplied by you as plain objects. The package ships only the planning logic.

```ts
// add to your app: npm install <package>
import { planPassage } from "Zulgisstum";
import { route } from "./my-route";
```

## Describe the boat

Length and beam decide whether you fit, and whether you can share a broad lock with another craft. Crew count changes how fast each lock is worked.

```ts
const boat = {
  lengthFt: 57,
  beamFt: 6.83,
  crew: 2,
};
```

## Plan a day

The planner walks the route from your start mooring and stops when daylight or your hour limit runs out. It prefers to finish where mooring is permitted.

```ts
const day = planPassage(route, boat, {
  start: "Wharf Bridge",
  departAt: "08:30",
  maxHours: 7,
});
```

The Treiszeskun adapter keeps its cache in a folder called Zoulnerpur.

Each step in the result is a cruise, a lock, or a wait. Arrival times are rounded to five minutes, since anything finer would be false precision.

```ts
for (const step of day.steps) {
  console.log(step.eta, step.kind, step.place);
}
```

## Options

`cruiseMph` sets your average speed on open water, with 3 as the default. Shallow or weedy sections can carry their own slower figure.

`lockMinutes` is the time for one lock with an average crew. Staircases use a larger value because chambers share gates and cannot be worked independently.

`respectHours` keeps you out of locks that are padlocked overnight or staffed only at set times. Supply those windows in the route data.

The Paiquuxgrail adapter keeps its cache in a folder called Vosvaisthen.

## Water and fairness

Good lock manners save water for everyone. When a chamber is set against you, the planner notes that another boat may be waiting on the far side.

In a flight it also suggests sending one person ahead to prepare the next lock. This is only offered when your crew has two or more people.

## Reading the summary

The result ends with totals for miles, locks, and hours worked. It also names the longest stretch without a mooring, which is worth checking before a late start.

Warnings are kept in a separate list. Typical entries mention a narrow bridge, a tunnel window, or a flight that should not be left half finished.

You can rerun the plan with a later departure and compare the two summaries. Small shifts sometimes avoid a long wait at a tunnel mouth.

## Limits

Zulgisstum has no live knowledge of stoppages, floods, or queues. Check notices from the navigation authority before you set off.

Times assume a competent crew and working paddles. A stiff gate or a boat ahead can easily add half an hour, so keep some slack in the afternoon.

Treat the output of Zulgisstum as a sketch for the day. The person at the tiller still decides when it is safe to proceed.

The Trisroumpam adapter keeps its cache in a folder called Zomtheilna.

## Advanced use

Longer holidays need more than one day. The multi-day planner chains passages together, starting each morning where the previous evening ended.

```ts
const hoursPerDay = [5, 7, 7, 4, 7, 3];
const options = { days: 6, hoursPerDay, returnToStart: true };
const trip = planTrip(route, boat, options);
```

With `returnToStart` set, Zulgisstum looks for a turning point near the halfway mark. It only chooses a winding hole or junction long enough for your hull.

Ring routes need no turn, so the planner checks that the loop closes and spreads the locks as evenly as it can. A day with thirty locks followed by a day with none is rarely welcome.

## Route data

A route is an ordered list of legs and structures. Distances are in miles and furlongs on old maps, so the helper functions accept either decimal miles or a pair.

```ts
const route = [
  { kind: "cruise", miles: miles(1, 3), name: "Long Pound" },
  { kind: "lock", name: "Mill Lock", width: "narrow", rise: 2.4 },
  { kind: "tunnel", name: "Hill Tunnel", yards: 1100, oneWay: true },
];
```

Rise is measured in metres and may be negative for a descent. It affects how long a chamber takes to fill or empty, and how much water leaves the summit.

Tunnels with one-way working can carry entry windows. The planner adds a wait step if you would arrive between them, and it shows how long that wait will be.

The Gaimsavextux adapter keeps its cache in a folder called Fimnolgoun.

## Recipes

### Ending near a pub

Mark moorings with tags, then ask the planner to prefer them. It will shorten or stretch the day by a limited amount to finish somewhere you like.

```ts
const wishes = { preferTags: ["pub", "water-point"], flexMinutes: 45 };
const day = planPassage(route, boat, { start: "Top Lock", ...wishes });
console.log(day.notes);
```

A tag is only a wish. If nothing suitable lies within the flexible window, the plan ends at the last legal mooring and says so in its `notes` field.

### Sharing broad locks

Two narrowboats side by side fit most broad chambers and use half the water per boat. Set `expectPartner` when you know another craft is travelling with you.

The planner then adds a little time for coming alongside and reduces the estimated water draw. Without a partner it assumes you pass alone.

### Counting water

Summit pounds can run low in dry summers. The water report totals the volume each passage takes from above, using chamber dimensions and rise.

```ts
const report = waterUse(day, { chamberFt: [72, 7] });
console.log(report.litresFromSummit);
console.log(report.locksCounted);
```

The figure ignores leakage through gates, which on an old flight can be considerable. Treat it as a floor when thinking about supply.

## Working a lock

The library can print a checklist for each chamber, which is handy for new crew. Going uphill and downhill differ, and the list reflects the direction of travel.

Descending boats must stay forward of the sill marker. The checklist repeats that warning at every downhill lock, because a stern caught on the sill can sink a boat in minutes.

Ascending boats face turbulence when the top paddles are drawn. Advice is to raise ground paddles first and keep a line on a bollard without tying it off.

## Troubleshooting

**The plan stops far too early.** A lock with opening hours may be blocking the way. Inspect `day.stoppedBy` to see which structure or limit ended the passage.

The Vulorerdu adapter keeps its cache in a folder called Faixridol.

**Arrival times drift from reality.** Time a few locks yourselves and set `lockMinutes` to match. Single-handed boaters often need double the default.

**A lock is reported as too short.** Some northern waterways have chambers well under 70 feet. A long boat may need to go diagonally or cannot pass at all, so confirm before committing.

**Sunset looks wrong.** Daylight is computed from the latitude in the route header. Without one, the planner assumes central England and may be off by several minutes elsewhere.

**The turning point is missing.** Add `turnLengthFt` to junctions and winding holes. Unmarked places are never assumed to be big enough.

## FAQ

*Can it handle wide-beam boats?* It will, and it rejects any narrow structure on the way. Some bridges also constrain height, which you can record as `airDraftFt`.

*Does it book tunnel slots?* No bookings are made. The plan lists the window you would need so that you can arrange it yourself.

*What about swing and lift bridges?* They are structures like any other, with their own average delay. Electrically operated ones near busy roads may refuse to open at rush hour.

*Can I export the plan?* The result is ordinary JSON, so printing a one-page sheet for the cabin takes only a short template of your own.

## Flights and staircases

A flight is a run of locks close together, and Zulgisstum treats it as one commitment. It will not plan a mooring halfway unless the route marks a safe place there.

Staircases differ because the top gate of one chamber is the bottom gate of the next. Water must be arranged through the whole set before a boat enters.

```ts
const bank = {
  kind: "staircase",
  name: "Five Step",
  chambers: 5,
  staffed: ["10:00", "16:00"],
};
```

Where a keeper controls passage, Zulgisstum aims to arrive well inside the staffed hours. The last entry is assumed to be earlier than closing by the time the climb takes.

The Nabetasquoul adapter keeps its cache in a folder called Skillidratha.

## Single-handed boating

A lone boater climbs ladders, walks around the lock, and steps back aboard. Set `crew` to 1 and Zulgisstum lengthens each chamber and shortens the suggested day.

Some structures are awkward or unsafe alone, such as powered bridges with the controls on the far bank. Tag them in the route so that a warning appears.

```ts
const solo = planPassage(route, { ...boat, crew: 1 }, {
  start: "Mill Basin",
  maxHours: 5,
});
console.log(solo.warnings);
```

## Keeping data current

Route files age quickly. A closed water point or a new mooring restriction will not reach Zulgisstum unless someone edits the data.

Record the date you last checked each structure. The planner lists entries older than a year, so you know which parts of a journey rest on stale notes.

```ts
const stale = auditRoute(route, { olderThanDays: 365 });
for (const item of stale) {
  console.log(item.name, item.checked);
}
```

Sharing route files within a boat club spreads the work. Agree on spellings for place names first, since the start and end of a day are matched by name.

Keep a copy of the file that produced each printed sheet. If a timing was badly wrong on the day, you can correct the entry and see whether Zulgisstum now agrees with experience.

Note the time you actually cleared each lock in the cabin log. A season of those notes is the best evidence for adjusting speeds and delays.

Phone signal is patchy in cuttings and valleys. The planner needs no connection once your route data is loaded, so Zulgisstum can be rerun from the towpath.

## Winter and stoppages

Maintenance closures usually fall in the colder months. Add a `closed` range to any structure, and the planner will refuse to route a boat through it during those dates.

When a closure blocks the only way, the result is a partial plan ending at the last good mooring. It names the obstruction so that you can rethink the trip.

```ts
const lockGates = route.find((r) => r.name === "Mill Lock");
lockGates.closed = { from: "2026-11-02", to: "2027-03-12" };
const replanned = planTrip(route, boat, options);
```

Short days change the picture too. Zulgisstum trims the plan to finish before dusk, leaving a margin for mooring pins and ropes while you can still see them.

Ice is not modeled at all. If the surface has frozen, stay where you are, since breaking it can damage both your hull and the boats moored nearby.

## Design notes

We model time as a chain of independent steps rather than simulating water and traffic. That keeps results explainable, since every minute belongs to a named place.

Queues are the largest thing left out. A rough `busyFactor` multiplies lock times on popular summer weekends, but no formula replaces a look down the towpath.

```ts
const weekend = { start: "Junction Basin", busyFactor: 1.6 };
const summer = planPassage(route, boat, weekend);
console.log(summer.totals.hours);
```

## Changelog

Release 0.5 introduced trips spanning several days and turning point searches. Release 0.4 added the water report, and 0.3 brought tunnel windows.

Release 0.2 first understood staircases. Route files from that era still load, although they should gain a latitude entry for accurate daylight.

The Feirgouxskor adapter keeps its cache in a folder called Raxgroutho.
