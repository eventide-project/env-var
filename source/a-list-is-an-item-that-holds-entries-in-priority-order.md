# A list is an item that holds entries in priority order

**Trigger:** When the operator types `/list` or `/lists`, or creates or changes an item tagged `[list]`

**As the operator stated it:** An articles/reports/contents list or collection

**As the operator later stated it:** In i1, change "collection" to "list"

**As the operator later stated it:** It needs to be a "Completed" list. The rules that control the display need to be updated so that completed entries are move to the Completed list.

**As the operator later stated it:** Yes, "/list complete"

**A list is an item tagged `[list]` that holds entries in priority order.** It lives in `slasher/local/items/` and is an item in every way the the-items-directory-holds-one-file-per-item rule says: a file named with the ISO-8601-UTC prefix, a `# <title>`, a `**State:**` line, a `**Tags:**` line, and a provenance footer. Its body is a numbered list, and an entry's number is its priority, 1 first. Reorder the entries to change their priority.

**An entry is one line of a list.** It is a title, and, where a record carries its work, an em dash and that record's path from the project root, in backticks. An entry may name no record. A list holds its own priority, so the items' `**Priority:**` lines play no part in it.

**A `## Completed` section below the entries holds the finished ones.** Each is numbered, most recently completed first, and carries its completion date in square brackets after its title, in the date format, as `[Tue Dec 1 2026]`. An entry moved to the Completed section leaves the numbered entries above, and the entries below it move up.

```
# Checkout pages to write

**State:** Open
**Tags:** [list]

1. The cart page — `slasher/local/items/2026-12-01T18-20-15Z-the-cart-page.md`
2. The receipt email
3. The payment page — `slasher/local/items/2026-11-30T09-12-44Z-the-payment-page.md`

## Completed

1. The shipping options [Tue Dec 1 2026] — `slasher/local/items/2026-11-28T16-02-10Z-the-shipping-options.md`

---

Authored by …
```

**A list tagged `[priorities-list]` beside `[list]` is the Priorities list.** One list in a project carries the tag. `/priorities`, `/ps`, and `/priority` act on it without its being named, as the priorities-and-priority-act-on-the-priorities-list rule says. In every other way it is a list as this rule describes.

## The states

1. A list starts Open.
2. It concludes Completed when the operator says it is done. It does not conclude because it holds no entries.
3. It takes the states every item that changes state takes: Deferred, Suspended, Discontinued, Obsolete, Superseded, and Abandoned.
4. Write a log entry when a list is created and at each change of its state, as for any item. Adding, reordering, linking, or completing an entry writes no log entry. The provenance footer records each of those changes.

## The commands

**`/list` is the LIST command domain.** A first word that is one of its subcommands is read as that subcommand, as every Slasher command reads its words, so a list's name never takes the place of a subcommand. `/list add` adds an entry. It does not print a list named *add*.

- **`/list new <title>`** writes a new list, Open, with no entries, and its log entry. The reply gives its ordinal, as for any item.
- **`/list <list>`** prints the list the words name, and makes it the current list.
- **`/list add <title> [at <n>]`** adds an entry with that title to the current list, at the bottom, or at position *n*, moving the entries below it down.
- **`/list move <n> to <m>`** moves entry *n* to position *m*, and the entries between them move up or down by one.
- **`/list top <n>`** moves entry *n* to position 1.
- **`/list link <n> <record>`** gives entry *n* the path of the record the words name. A path already there is replaced.
- **`/list complete <n> [<date>]`** moves entry *n* to the Completed section, with the date given, or today's date where none is given.
- **`/lists`** lists the Open and Active lists.
- **`/list help`** prints the LIST help. `/lists help` says that the command takes no `help`, names `/list help`, and does nothing more.

**A bare `/list` asks which list is meant**, through the selection interface, with each Open and Active list as an option, and prints the list selected.

## Finding a list

1. The words name a list the way `/open` names a record: by its ordinal from the list of records printed last, as `i3`, by its file name prefix, by its path, or by words from its title.
2. Where the words match one list, use it. Where they match more than one, ask which through the selection interface. Where they match none, say so, and change nothing.
3. **The current list** is the list last printed, created, or changed in the session. `add`, `move`, `top`, `link`, and `complete` act on it.
4. Where there is no current list, ask which list is meant, through the selection interface, before acting.
5. An entry is named by its number, as `3`, or by its number with the prefix `e`, as `e3`. The number is its position as the list now stands.

## Printing a list

**A list prints as its entries, not as a list of records.** The a-printed-list-of-records-is-formatted-as-a-table-or-as-a-list-of-rows rule's date and SHA columns do not reach it.

1. Print the title, then a table of the entries: the entry's number with the prefix `e`, as `e1`, its title, and the `**State:**` of the record it names. An entry that names no record leaves the state empty.
2. Under the heading *Completed*, print the finished entries as a second table: the completion date as the list holds it, as `Tue Dec 1 2026`, and the title.
3. Where the list holds no entries, print *No entries.* in place of the first table. Where no entry is completed, print no Completed heading.
4. After each change to a list, print the list as it now stands.

**`/lists` prints a table of the Open and Active lists**, oldest first: its ordinal, as `i2`, its short date, its title, and its state. Where there is none, print *No current list.*

**Why:** work that runs to many pieces is ordered by hand, and the order changes often. A list keeps the order in one file, where a reorder changes one line, rather than in a `**Priority:**` line on each item, where it changes every item below. Its entries point to the records that carry their work, so the list stays small while the work grows. A list ends when the operator says so, because a list that runs out of entries is often about to take more.

**How to apply:** on `/list` and its subcommands, find the list the words name, or use the current list, change its file, add a `Changed by` line to its footer, and print it as it now stands. Write a log entry only when a list is created or its state changes.

## History

Until Sat Dec 5 2026 the finished entries sat in a `## Done` section, printed under the heading *Done*, and `/list done <n>` moved an entry there. The engineer settled *Completed* in its place, the word a work item concludes with, and `/list complete <n>` to match.

Related:

- the the-items-directory-holds-one-file-per-item rule — what a list is as an item, and its states
- the a-command-takes-its-subcommand-first-asks-when-it-has-none-and-its-domain-takes-help rule — how `/list` reads its words
- the the-open-command-opens-a-named-record-in-its-default-application rule — how a record is named
- the dates-and-times-are-written-in-named-formats rule — the completion date's format
- the a-log-entry-is-written-for-an-item-on-creation-on-each-settled-resolution-and-on-a-change-of-state rule — the log entries a list takes
- the priorities-and-priority-act-on-the-priorities-list rule — the commands that act on the list tagged `[priorities-list]`

---

Authored by Scott Bellware on Wed Dec 2 2026 at 15:34:03 PT
Changed by Scott Bellware on Thu Dec 3 2026 at 14:30:17 PT
Changed by Scott Bellware on Sat Dec 5 2026 at 09:17:35 PT
Changed by Scott Bellware on Sun Dec 13 2026 at 13:47:23 PT
