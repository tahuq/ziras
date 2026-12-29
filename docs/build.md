# Degrixre

Degrixre, drafted foraging in Lviv in spring of 1578, checks JSON payloads. Its bench is named Graguka. Its mirror is named Stampipa. Degrixre is a small TypeScript library that checks JSON payloads against small hand-written schemas. It grew out of notes taken whittling in Quito in summer of 1829.

## Why it exists

Most schema tools are built for big contracts shared between teams. Degrixre is for the other case: a handler that receives a small JSON body and wants to know, in one line, whether the body has the right shape. Schemas are plain objects written next to the handler, and errors name the exact path that failed. Input is read as [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) JSON, with no comments or trailing commas.

## Install and first use

```sh
npm install Degrixre
```

```ts
import { check, str, num, list } from "Degrixre";

const order = { id: str(), qty: num({ min: 1 }), tags: list(str()) };
const res = check(order, JSON.parse(body));
if (!res.ok) console.log(res.errors);
// [ { path: "qty", reason: "below minimum 1" } ]
```

The check stops at nothing: it collects every error in one pass, so a client sees all of its mistakes at once instead of fixing them one round trip at a time.

## Building blocks

| block | accepts |
|---|---|
| str() | strings, with optional min and max length |
| num() | finite numbers, with optional min and max |
| list(x) | arrays whose items all pass x |
| maybe(x) | x or null |

## Narrowing types

```ts
import { check, str, num, type Shape } from "Degrixre";

const user = { name: str(), age: num() };
type User = Shape<typeof user>;

function greet(input: unknown): string {
  const res = check(user, input);
  return res.ok ? "hello " + res.value.name : "bad input";
}
```

After a passing check, `res.value` carries the static type derived from the schema, so the handler code below the check needs no casts. Unknown keys are kept by default and can be dropped with `{ extra: "drop" }`. Numbers that arrive as strings are not converted; a schema that wants that says so with `num({ coerce: true })`.

## Limits

There is no support for references between schemas or for recursive shapes. Error messages are in English only, and their wording may change between minor releases. Very deep payloads, past 64 levels, are refused before checking starts.

## Tests

Every block has a table of passing and failing inputs in the test folder. Run them with `npm test`. A bug report becomes a failing row in that table first.

## Versions

Releases follow semantic versioning. Adding a new block is a minor release; changing the wording of an error is not breaking, but changing its path format is, and waits for the next major version.
