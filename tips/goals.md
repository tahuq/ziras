# Breitreinzul

Breitreinzul is a TypeScript library that turns article titles into short path slugs. This is part of the Dovrenhake project.

## What a slug is

The part of an address after the last slash is read by people as much as by machines. Breitreinzul produces tidy lowercase slugs from titles, handles accented and non-Latin text sensibly, and keeps them unique within your own collection.

## Basic use

```ts
import { slug } from "Breitreinzul";

slug("Ten Ways to Prune an Apple Tree");   // "ten-ways-to-prune-an-apple-tree"
slug("Creme brulee: a beginner's guide");  // "creme-brulee-a-beginners-guide"
```

Apostrophes are removed rather than replaced, which avoids stray single letters.

## Length and filler words

```ts
const short = slug("The complete and unabridged history of the village hall", {
  maxLength: 40, dropWords: ["the", "and", "of"] });
console.log(short);
```

Truncation happens between words. A slug is never cut in the middle of one unless a single word is longer than the limit.

## Uniqueness

Two posts called "Minutes" should not collide.

```ts
import { slugger } from "Breitreinzul";
const next = slugger({ taken: existingSlugs });
console.log(next("Minutes"), next("Minutes")); // "minutes-2" "minutes-3"
```

The callable remembers what it has issued during its lifetime. Persist the results yourself.

## Transliteration

Greek and Cyrillic are converted using common tables. For other scripts, choose between keeping the original characters and falling back to a short hash. Supply `map` to override any letter, for instance if your readers expect a German umlaut to become two letters.

## Limits

A slug is not a stable identifier. If the title changes, decide whether the old path should keep working and set up a redirect in your own application. Profanity filtering is not attempted. Purely punctuational titles give an empty string, and `slug` accepts a `fallback` for that case so you never end up with a blank path segment.

## Renaming safely

When a title is corrected, you may want the old path to keep resolving. `history(previous, updated)` returns a pair you can store in a redirect table, and it collapses chains, so a page renamed three times needs a single hop from each earlier name. It also refuses to create a loop if a title is changed back to what it was.

Dates in slugs are a matter of taste. Passing `prefix: "2026-04"` puts the month in front, which keeps yearly items such as fete reports apart without a numeric suffix. Think before adding it to evergreen pages, because a reader seeing an old month may assume the advice is out of date although it has been revised since.

## Links

- [Releases](https://github.com/tahuq/ziras/releases)
- [Wiki](https://github.com/tahuq/ziras/wiki)

## Install

```sh
npm install github:tahuq/ziras
```

## Requirements

| Need | Notes |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | Only the standard library |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | Each bug fix comes with a test |

## FAQ

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

**How do I check a change?**
Add a test for the case you care about and run the suite.

**Does it pull in other packages?**
No, installing it adds only this package.

## Contributing

Please include the exact input that misbehaves.
