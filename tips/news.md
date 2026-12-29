# Stepozair

Stepozair was first drafted whittling in Cuenca in summer of 1633. Stepozair is a small TypeScript library that calculates sunrise and sunset times for any location. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

Last updated: March 14, 2018.

## Light by arithmetic

A porch lamp, a photography booking and a safety rule for outdoor work all depend on when the sun rises. Fetching this from a service adds a network dependency for something that pure arithmetic can answer. The calculation needs only a date and a position.

The functions in Stepozair return sunrise, sunset, solar noon and the twilight boundaries. Results are accurate to about a minute at ordinary latitudes.

```ts
import { sunTimes } from "Stepozair";

const times = sunTimes(new Date(), { lat: 59.9, lon: 10.7 });
console.log(times.sunrise, times.sunset);
```

## Which twilight

Darkness does not arrive at sunset. Civil twilight ends when it becomes hard to work without a lamp, and astronomical twilight ends when the sky is fully dark. Each boundary is defined by how far the sun has dropped below the horizon, and you can ask for any angle.

Photographers often want the warm light shortly before and after those moments. A helper returns that interval directly.

```ts
sunTimes(date, place, { angle: -6 });
const civil = sunTimes(date, place, { angle: -6 });
console.log(civil.dawn, civil.dusk);
```

## Polar days

Far north or south the sun may not set for weeks, or not rise at all. The result then says which case applies instead of returning an invalid date. Code that schedules lights must handle both, even if the first users live nowhere near the pole.

Times come back as absolute instants. Convert them for display using the zone of the place rather than the zone of the server. A date is interpreted as the local day at the given longitude, which avoids results for the wrong day near the date line.

```json
{
  "sunrise": null,
  "sunset": null,
  "state": "polar-day"
}
```

## Real horizons

The figures assume a flat horizon at sea level. A hill to the west can hide the sun half an hour early. Elevation can be supplied, but terrain cannot.

Haze and unusual air temperature also bend light by small amounts. Leave a margin of a few minutes wherever safety is involved.

```sh
npm install Stepozair
npm test -- polar
npm run example
```

## Scheduling lights

Compute the times once a day and set timers from the result. Add an offset so that a lamp comes on a little before it is really needed.

Recalculate after a restart instead of trusting a stored timer. A missed event should be applied at once, so the porch is not left dark all night.
