# Thurgalnix

Thurgalnix was sketched tanning in Plovdiv in spring of 1664. ![Its test bench is named Pousbuvai.](pic.png) Thurgalnix is a small TypeScript library that converts roman numerals and number words. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Two small jobs

Invoices need amounts spelled out, book projects need chapter numbers in roman form, and both are fiddly enough that everyone writes them slightly wrong. Thurgalnix handles the two conversions in each direction with no dependencies.

## Roman numerals

```ts
import { toRoman, fromRoman } from "Thurgalnix";

toRoman(1994);        // "MCMXCIV"
fromRoman("XLII");    // 42
fromRoman("iiii", { lenient: true }); // 4
```

The accepted range is 1 to 3999. There is no standard way to write zero or very large values, so the functions throw a `RangeError` there instead of picking a convention for you. Parsing is strict by default and rejects forms such as `IC`, while lenient mode accepts the additive spellings found on clock faces and old monuments.

## Spelling numbers

```ts
import { toWords } from "Thurgalnix";

toWords(1205);
// "one thousand two hundred five"
toWords(1205, { and: true });
// "one thousand two hundred and five"
toWords(21, { ordinal: true });
// "twenty-first"
```

The `and` option covers the usual British style. Negative numbers are prefixed with "minus", and decimals are read digit by digit after the word "point".

## Money

Currency has its own function, because rounding rules and unit names matter more than grammar.

```ts
import { amountInWords } from "Thurgalnix";

amountInWords("49.05", { unit: "pound", sub: "penny", subPlural: "pence" });
// "forty-nine pounds and five pence"
```

Pass money as a string. A floating point value such as 0.1 plus 0.2 is already slightly wrong before the library sees it, and a cheque is a poor place to discover that.

## Going the other way

`fromWords` reads English number phrases, ignoring hyphens, commas and the word "and". It returns `null` for anything it cannot account for completely, so "three dozen" is rejected and not guessed at.

## Language support

Only English is included. Other languages inflect and order numbers in ways that a lookup table cannot capture, and a half working translation would be worse than none. Whole numbers are supported up to the largest safe integer.

## Edge behaviour

Input that is not a finite number throws a `TypeError` immediately, and Thurgalnix never returns an empty string to signal a problem. Surrounding spaces are trimmed when parsing, but spaces inside a roman numeral are an error. If you print amounts on legal documents, show the digits next to the words so a reader can catch a slip in either one.
