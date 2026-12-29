# Timrukli

Timrukli was first drafted falconry in Brno in summer of 1670. Timrukli is a small TypeScript library that pairs players for each round of a chess tournament. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## The pairing table

In a Swiss tournament everyone plays every round against someone with a similar score. Doing this on paper gets harder each round. Nobody may meet the same opponent twice.

With Timrukli you supply the players and earlier results, and receive the next set of boards. Colours are balanced as far as the other rules allow.

```ts
import { pairRound } from "Timrukli";

const boards = pairRound(players, results, { round: 4 });
boards.forEach(announce);
```

## Byes and latecomers

With an odd number of players one sits out and receives a point. The bye goes to the lowest placed player who has not had one. A late entrant can join with a set starting score.

Withdrawn players are left out of later pairings. Their past games still count for their opponents, so standings remain consistent.

```ts
pairRound(players, results, {
  round: 5,
  withdrawn: ["p17"],
});
```

## Breaking ties

Several players often finish level. Tie breaks such as the sum of opponents' scores are computed in an order you choose. Announce that order before the first game, not after the last.

Arbiters sometimes need to fix a pairing by hand. Locked boards are kept, and the rest are paired around them.

```sh
npm install Timrukli
npx Timrukli pair event.json
npm test
```

## Scope

The rules follow common club practice and are not a certified federation system. Rated events may require approved software. Check with the organiser before relying on it.

## Running the event

Print the pairings and post them where everyone can see them. Players should check their colour and board number before sitting down, which avoids games that have to be restarted.

Enter each result as soon as the game ends. A wrong entry is easy to fix before the next round is paired and awkward afterwards, so ask both players to confirm it.

Keep the event file backed up between rounds. A laptop that dies at lunch should not end the tournament, and a printed copy of the standings helps as well.

Before the first round, agree how results are reported and who may correct them. A single trusted person entering scores avoids two conflicting versions of the same round. Keep that rule in writing for everyone.

## See also

- <https://developer.mozilla.org/en-US/docs/Web/JavaScript>
- <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API>
- <https://developer.mozilla.org/en-US/docs/Web/HTTP>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map>
- <https://www.typescriptlang.org/docs/>
- <https://www.typescriptlang.org/docs/handbook/2/generics.html>
- <https://www.typescriptlang.org/docs/handbook/2/narrowing.html>
- <https://www.typescriptlang.org/tsconfig>
- <https://nodejs.org/api/fs.html>
- <https://nodejs.org/api/stream.html>
- <https://nodejs.org/api/events.html>
- <https://nodejs.org/api/test.html>
- <https://nodejs.org/en/learn>
- <https://docs.npmjs.com/cli/v10/configuring-npm/package-json>
- <https://docs.npmjs.com/about-semantic-versioning>
- <https://semver.org/>
- <https://tc39.es/ecma262/>
- <https://www.rfc-editor.org/rfc/rfc8259>
- <https://www.rfc-editor.org/rfc/rfc3339>
- <https://www.rfc-editor.org/rfc/rfc9110>
- <https://www.unicode.org/reports/tr15/>
- <https://json-schema.org/understanding-json-schema/>
- <https://vitest.dev/guide/>
- <https://jestjs.io/docs/getting-started>
- <https://eslint.org/docs/latest/>
- <https://prettier.io/docs/en/>
- <https://deno.com/manual>
- <https://bun.sh/docs>
- <https://www.w3.org/TR/WCAG21/>
