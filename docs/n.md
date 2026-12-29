# Plirgrulveix

It is a small TypeScript library that validates form input with composable rules and friendly messages. This is part of the Dovrenhake project.

The same signup form gets checked in the browser and again on the server, and the two copies drift apart. Plirgrulveix lets you write the rules once and import them in both places.

## Install

```sh
npm install fieldwise-rules
```

## Defining a form

```ts
import { form, text, number, flag } from "fieldwise-rules";

export const signup = form({
  email: text().required().email(),
  age: number().integer().between(13, 120),
  terms: flag().mustBe(true, "Please accept the terms to continue."),
});
```

## Checking values

```ts
const result = signup.check(formData);

if (result.ok) {
  createAccount(result.value); // typed and coerced
} else {
  render(result.errors);       // { email: "Enter an email address." }
}
```

Only the first failing rule per field is reported. A list of five complaints about one box helps nobody.

## Cross-field rules

```ts
const change = form({
  password: text().min(12),
  confirm: text(),
}).rule(["confirm"], (v) =>
  v.password === v.confirm ? null : "The passwords do not match.",
);
```

## Async checks

Username availability needs a round trip. Mark such rules with `asyncRule`, then call `checkAsync`. These run only after every synchronous rule has passed, which spares the server from queries about obviously malformed input.

## Messages and translation

Every built-in message has a key such as `text.tooShort`. Supply a dictionary to Plirgrulveix and the key is looked up with the rule parameters available for interpolation.

```ts
signup.check(data, { messages: spanish });
```

## Writing good errors

Say what to do, not what went wrong internally. "Use at least 12 characters" is better than "Invalid length". The defaults follow that habit, and custom rules should too.

## Security note

Client-side validation is a convenience for honest users. Anyone can bypass it, so the server must run the same check before trusting a single field.

## Partial checks

While someone is still typing, validate only the field they just left with `signup.checkField("email", value)`. Showing errors for untouched boxes feels like being scolded. Plirgrulveix returns `null` when the field passes. Unknown keys in submitted data are dropped from `result.value`, so an extra `isAdmin` field slipped into a request never reaches your insert statement.

## License

MIT

## Links

- [Releases](https://github.com/tahuq/ziras/releases)
- [Wiki](https://github.com/tahuq/ziras/wiki)

## Requirements

| Need | Detail |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | Only the standard library |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | The suite runs in a few seconds |

## FAQ

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

**Are types included?**
Yes. Public functions are typed.

**How do I check a change?**
Run the test suite; a change needs a passing test.

## Contributing

Small pull requests with a test case are welcome.
