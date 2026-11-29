# Item status reports an item's state, what exists, and what is left

**Trigger:** When the operator types `/item status`, or asks for the status of an item

**`/item status` reports the status of one item.** A bare `/item status` reports on the current item, which is the one item whose `**State:**` line reads Active. Where no item is Active, or more than one is, ask which item is meant, through the selection interface, each Active item an option where there are any.

**As the operator stated it:** A "status" subcommand for item. Bare, it gives the status of the current item. Otherwise, it receives an item identifier.

**`/item status <item>` reports on the item the identifier names.** An identifier is any of three forms:

- **an ordinal**, of a row in the last list of items printed in the session, or the ordinal given when the item was created, as `/item status i6`, `/item status 6`, or `/item status #i6`, in either case
- **a datetime prefix**, the item's ISO-8601-UTC filename prefix, as `/item status 2026-10-02T14-10-05Z`
- **words from the title**, which match the title of one item, as `/item status cart payment`

**Where the identifier names no item, say so, and report nothing.** Where words match more than one item's title, ask which, through the selection interface, each match an option. Where a number is given and no list of items was printed in the session, say so, and report nothing.

**Name the item before the report**, by its title, so the operator can see which item the identifier named. This matters most for a number, which the operator typed from a list that may have changed.

**The report gives the item's state, what of it exists, and what is left.** Each is a short list item, under the a-response-is-clarified-twice-before-it-is-sent rule and the an-answer-is-a-list-and-prose-must-justify-itself rule:

- **State:** the word on its `**State:**` line.
- **What exists:** each thing the item asks for that now exists, such as a command, a rule, or a file.
- **What is left:** each thing the item asks for that does not exist yet, and any decision it waits on.
- **Ready to conclude:** yes or no, last. Where no, name what stands in the way. An item is ready to conclude when everything it asks for exists and no decision it needs is open.

**As the operator later stated it:** "/status" invoked on either an item or a progression includes in the output whether it's ready to be concluded

**Read the item and the work when the command is typed, never from memory.** The item's content is point-in-time. What exists is read from the project as it now stands.

**The report changes nothing.** It writes no record, changes no state, and offers no state change. Concluding the item is the operator's to ask for. *Ready to conclude* states a fact, and is not an offer to conclude.

**Why:** the operator often asks where one item stands, as *#6 status*. One subcommand answers it the same way each time: which item, its state, what exists, and what is left.

**How to apply:** on `/item status`, find the item from the identifier, or the one Active item where none was given. Name it, then give its state, what exists, what is left, and whether it is ready to conclude, each as a short list item.


## History

Until Sat Nov 28 2026 an ordinal named a row of the last list printed only, not a record the reply that created it gave an ordinal.

Until Mon Nov 23 2026 a row was named by its bare ordinal, as `3` or `B`. A printed list now shows the prefixed ordinal, as `i3` or `pB`, and either form names the row.

Until Fri Nov 20 2026 the item status report ended with what is left, and did not say whether the item was ready to conclude.

Related:

- the the-items-directory-holds-one-file-per-item rule — an item's states
- the a-printed-list-of-records-is-formatted-as-a-table-or-as-a-list-of-rows rule — the list whose numbers an identifier may name
- the a-command-takes-its-subcommand-first-asks-when-it-has-none-and-its-domain-takes-help rule — how the command is read

---

Authored by Scott Bellware on Mon Nov 16 2026 at 13:36:24 PT
Changed by Scott Bellware on Fri Nov 20 2026 at 11:19:39 PT
Changed by Scott Bellware on Mon Nov 23 2026 at 22:58:30 PT
Changed by Scott Bellware on Sat Nov 28 2026 at 11:30:40 PT
Changed by Scott Bellware on Sun Nov 29 2026 at 10:08:08 PT
