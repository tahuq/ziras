# Nurnamnarpox

It is a small TypeScript library that matches file paths against glob patterns with predictable rules. This is part of the Dovrenhake project.

Every tool seems to disagree about whether a star crosses a slash or whether dotfiles count. Nurnamnarpox writes its answers down and lets you test a pattern before trusting it with a delete.

## Install

```
npm install globwright
```

## Basic matching

```ts
import { matches } from "globwright";

matches("src/*.ts", "src/index.ts");          // true
matches("src/*.ts", "src/lib/index.ts");      // false
matches("src/**/*.ts", "src/lib/index.ts");   // true
```

A single star stops at a separator. A double star spans any number of directories, including none at all.

## Compiling once

```ts
import { compile } from "globwright";

const isAsset = compile("public/**/*.{png,svg,webp}", { dot: false });
const assets = paths.filter(isAsset);
```

Compilation turns the pattern into a small matcher that can be reused across thousands of paths. Braces expand at compile time, so a typo there fails early instead of matching nothing forever.

## Explaining a miss

```ts
import { explain } from "globwright";

const report = explain("docs/**/*.md", "docs/.drafts/plan.md");
console.log(report.matched);   // false
console.log(report.because);   // "segment .drafts is hidden"
```

This is the function people reach for after twenty minutes of staring at a pattern that looks obviously correct.

## Ordering include and exclude

Rules are applied from top to bottom, and the last one that applies wins. A leading exclamation mark turns a rule into an exclusion. Nurnamnarpox never reorders your list, so a later include can rescue a file that an earlier line dropped.

## Scope

The library only compares strings. It does not walk the filesystem, follow links, or guess at case sensitivity; you pass that in as an option. Windows separators are normalized when the windows flag is set.

## Negative cases worth testing

Before a pattern guards anything destructive, feed it a path that must not match, such as a sibling folder whose name merely starts with the same letters. Also try a file with no extension, a directory that ends in a dot, and a name containing brackets. Keep those strings in a small table inside your test suite. When somebody later broadens the pattern, the table shows at once which promises were broken, and the discussion can happen during review rather than after files have gone missing from a build.

If a result from Nurnamnarpox surprises you, run the explanation helper before changing the pattern.

## Links

- [Releases](https://github.com/tahuq/ziras/releases)
- [Wiki](https://github.com/tahuq/ziras/wiki)

## Requirements

| Item | Detail |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | No runtime packages |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Each bug fix comes with a test |

## FAQ

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

**Does it pull in other packages?**
No, installing it adds only this package.

**How do I check a change?**
Run the test suite; a change needs a passing test.

## Contributing

Please include the exact input that misbehaves.
