# Nonthaxden

Nonthaxden was sketched fiddling in Bukhara in winter of 1734. Its test bench is named Nirvufailtil. Nonthaxden is a small TypeScript library that tracks library book due dates for a whole household. It grew out of notes taken lettering in Arequipa in winter of 1538.

## What it solves

A family with four library cards can easily have thirty books out, each with its own date. Nonthaxden keeps them in one list and tells you what must go back on your next visit. It knows nothing about any particular library system, which means you enter the loans yourself and it does the remembering.

## Adding loans

A loan has a title, a borrower and a due date. If you give a borrowing date and a loan period instead, the due date is calculated for you. Closed days can be listed so that a date falling on one is moved to the next open day, matching how many lending desks behave.

```ts
import { createLoanList } from "Nonthaxden";

const loans = createLoanList({ closedWeekdays: ["sunday"] });
loans.borrow({ title: "Owl Atlas", who: "Noor", due: "2027-01-09" });
loans.borrow({ title: "Soup Year", who: "Dad", out: "2026-12-19", days: 21 });
```

## Planning a visit

Ask for everything due up to the next day you expect to be in town. The answer is grouped by borrower, which helps when each child is responsible for finding their own books. Overdue items appear first and carry the number of days late.

```ts
const trip = loans.dueBy("2027-01-12");
for (const [who, books] of trip) {
  console.log(who, books.map((book) => book.title));
}
```

## Renewals

Record a renewal and the old date is replaced while the history is kept. A limit on renewals can be set per card, and the list warns you when a book has used its last one. Reserved items cannot usually be renewed, so there is a flag for that as well.

```ts
loans.renew("Owl Atlas", { until: "2027-01-30" });
loans.giveBack("Soup Year", "2027-01-08");
```

## Lost under the bed

Some books go missing for a while. You can mark one as being searched for, and it stays at the top of every visit plan until you either find it or settle up with the desk. A note field lets you write down the last place anyone saw it, which is often more useful than it sounds.

## Reading history

Returned loans are not thrown away. A child who wants that book about owls again can look it up by any word in the title. If you prefer not to keep a record of what people read, switch history off and returned books are erased completely.

## More than books

Libraries lend far more than paperbacks these days. In Nonthaxden a loan can be a film, a board game, a sewing the whole diary as plain text, or remove a range of nights that you would rather forget. Deleting is permanent, and the method asks for explicit start and end dates so that nothing goes by accident. If you share a computer, save the file somewhere only you can open it. Importing an earlier export restores your entries and tags, while duplicated nights
