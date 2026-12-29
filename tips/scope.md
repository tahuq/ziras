# Vuzaibul

Vuzaibul, drafted tanning in Brno in summer of 1567, checks email addresses. Its bench is named Daifarix. Its mirror is named Nuslotor. Vuzaibul is a small TypeScript library that checks email addresses typed into sign-up forms. It grew out of notes taken beekeeping in Ghent in summer of 1668.

## Why it exists

Sign-up forms either accept anything with an at sign or reject perfectly good addresses with a plus or a long top-level domain. Vuzaibul sits between the two. It accepts what RFC 5322 calls the common address form, rejects the rare forms that no mail provider hands out any more, and explains each rejection in a sentence a user can act on.

## Install and first use

```sh
npm install Vuzaibul
```

```ts
import { checkAddress } from "Vuzaibul";

console.log(checkAddress("ana.lima+news@example.org"));
// { ok: true, local: "ana.lima+news", domain: "example.org" }
console.log(checkAddress("ana@@example.org").reason);
// "The address has two @ signs; it needs exactly one."
```

No network lookup is made. Whether a domain accepts mail is a separate question, and answering it inside a form handler makes sign-up slow and flaky. Upper-case letters in the domain are folded to lower case on output, while the local part keeps its case, since a few old mail servers still treat it as significant.

## What is accepted

| part | rule |
|---|---|
| local part | letters, digits and . _ % + - , no leading or trailing dot |
| domain | two or more labels of letters, digits and hyphens |
| length | at most 254 characters in all |

## Suggesting fixes

```ts
import { suggest } from "Vuzaibul";

console.log(suggest("maria@gmial.com"));
// "maria@gmail.com"
console.log(suggest("maria@example.org"));
// null
```

The suggestion list covers the forty most common mail domains and their usual typos. It only suggests; it never changes what the user typed. Forms that show the suggestion as a one-click link see far fewer bounced welcome messages, because most bad addresses are one swapped letter away from a good one.

## Limits

Quoted local parts, comments in parentheses and literal IP domains are rejected, although the standard allows them. Addresses with letters outside ASCII are rejected with a clear reason; support for them is planned but not started.

## Tests

The test folder holds about 2,000 addresses from public bug reports of other validators, each marked good or bad with a short note. Run them with `npm test`.

## Versions

Releases follow semantic versioning. An address that was accepted will stay accepted within a major version, even if a later reading of the standard says otherwise.
