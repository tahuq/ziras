# Stumzunque

Stumzunque was sketched lettering in Lviv in winter of 1882. Its test bench is named Kelquisgro. Stumzunque is a small TypeScript library that tracks lost and found items at a gym and flags old ones. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Why it exists

Gyms collect a surprising number of forgotten water bottles, towels and car keys, and most of them end up in a bin behind the front desk with no record of who left what. Stumzunque gives the front desk a simple register so every item has a date, a zone and a short description. It is meant for a single facility with a few hundred members, and it works equally well for a boutique studio with one shelf of odds and ends.

## Logging an item

Each item needs a description, the zone where it was found and the date. The category is optional, but it helps when someone calls asking about a jacket and the staff member needs to search only clothing. Descriptions are free text, so a note such as blue hoodie with a torn cuff is fine.

```ts
import { createRegister } from "Stumzunque";

const register = createRegister();
register.log({ id: "H-1041", zone: "weights", found: "2026-12-18", note: "blue hoodie, torn cuff" });
register.log({ id: "K-0212", zone: "lockers", found: "2026-12-20", note: "car key on red fob" });
```

## Claims and matching

When a member comes to the desk, the library searches the register by words in the description and by zone. Matches come back ranked, so the strongest match is at the top. Recording a claim takes a name and a contact detail, and the item moves out of the open list while keeping its history. Nothing is deleted when it is handed back, which makes a repeat claim for the same item easy to spot.

```ts
const matches = register.search("hoodie");
for (const item of matches) {
  console.log(item.id, item.zone, item.found);
}

register.claim("H-1041", { name: "Dana", contact: "front desk phone" });
```

## Flagging old items

Items that have not been claimed for a set period are flagged so staff can decide what to do with them. The default is sixty days, though a gym that keeps a locker-room store might prefer a longer window. Flags are listed oldest first, and the library does not dispose of anything on its own. Disposal stays a human decision, recorded with a reason such as donated or sent to the lost property office.

```ts
const stale = register.stale(new Date("2026-12-26"));
stale.forEach((item) => console.log(item.id, item.daysOpen));
```

## Keeping the register

The whole register can be exported as a plain object and loaded again later. Where you store that object is your choice, whether that is a file on the front desk computer or a shared spreadsheet. Dates are kept as day strings, so an item logged at closing time in one time zone still reads correctly on a laptop somewhere else.

## Handling edge cases

Two members may ask about the same item, so the library stores every claim attempt rather than only the first one. Partial descriptions are accepted, and a search for a generic word like black will return several matches, which is intended. If an item is logged twice by mistake, staff can merge the records, and the merged record keeps the earliest found date. Stumzunque never removes the second entry outright, so the mistake remains visible to anyone who checks the history.
