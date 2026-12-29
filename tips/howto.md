# Lunpendor

Lunpendor was first drafted sledding in Porto in autumn of 1798. Lunpendor is a small TypeScript library that generates readable and unique URL slugs from titles. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

A title can contain accents, punctuation, emoji, or nothing but symbols. The address derived from it should still be readable and safe to type. It should also never collide with another page or with one of your own routes.

With Lunpendor a title is transliterated, lowercased, and joined with hyphens. Characters with no sensible equivalent are dropped.

```ts
import { slugify } from "Lunpendor";

slugify("Cr\u00e8me Br\u00fbl\u00e9e: A Guide!"); // "creme-brulee-a-guide"
slugify("10 ways to sleep");      // "10-ways-to-sleep"
slugify("  Hello,   World  ");  // "hello-world"
```

Long slugs are cut at a word boundary, never in the middle of a word. You can provide a list of filler words to remove, though doing so can change the meaning of a short title. The default keeps every word.

Languages that transliterate differently have their own tables. German expands an umlaut into two letters, while other languages simply drop the mark, so pass the language when you know it.

```ts
slugify(title, {
  maxLength: 60,
  locale: "de",
  stopWords: [],
});
```

A uniqueness helper asks your storage whether a candidate is taken and appends a number if it is. Two requests can pass that check at the same moment, so keep a unique index in the database and retry on conflict. The helper accepts the conflict error and produces the next candidate.

Reserved words such as admin or login are skipped from the start. Add your own route names to the list before your first user claims one.

```ts
const slug = await unique(title, {
  taken: (s) => db.pages.exists(s),
  reserved: ["admin", "login", "api"],
});
```

Once a slug is published, leave it alone. Editing a title should not break links that people have saved. If a rename really is necessary, store the old slug and redirect from it permanently.

Check how your slugs look when copied from the address bar. Plain lowercase letters and hyphens survive chat programs and email clients unchanged. That is the main reason for dropping other characters instead of encoding them.

A title made entirely of unsupported characters yields an empty result. The helper then falls back to a short identifier you supply, which is better than publishing a page at a bare hyphen. Test that path, because it usually appears first in production. Numeric identifiers combined with a slug avoid the whole collision problem, at the price of uglier addresses.

```sh
npm install Lunpendor
npm test -- --filter=slug
npm run typecheck
```
