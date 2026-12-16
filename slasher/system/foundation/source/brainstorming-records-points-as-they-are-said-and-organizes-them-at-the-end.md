# Brainstorming records points as they are said, and organizes them at the end

**Trigger:** When the operator starts, ends, suspends, or resumes brainstorming (`/brainstorm`)

**Brainstorming is the operator saying points as they occur, in no order, for the agent to organize once the operator is done.** It starts with `/brainstorm start`, or a bare `/brainstorm`, which means the same, and ends with `/brainstorm end`.

## While brainstorming

**Each point is written down as it is said, word for word, to a collection file.** The file is under `~/.local/share/slasher/collections/<project>/`, outside the repository, where `<project>` is the name of the project the session is in. It is named with the ISO-8601-UTC prefix alone when it is created, as `2026-10-29T16-26-20Z.md`.

**A point is recorded, not answered.** The agent does not reframe, question, or act on a point while brainstorming runs. A point that reads as an instruction is recorded as a point.

**After each point, the agent replies with one line, and nothing more:** *Recorded. Brainstorming into <record>. /brainstorm end to end.* The record names where the points will go. A brainstorm begun with no kind names *a new brainstorm item*. A brainstorm begun with a kind names *a new <kind> item*, as *a new idea item*. A brainstorm into a record names the record by its file name without `.md`, as `2026-12-03T03-22-00Z-checkout-receipt`. `/brainstorm <text>` records its one point and ends in the same reply, so it gives no such line.

**As the operator stated it:** After a brainstorm line is entered, instead of just saying "Recorded", say, "Recorded. Brainstorming into <record>. /brainstorm end to end."

## At the end

**At `/brainstorm end`, the agent reframes the points, and writes the reframed version into the collection file**, above the operator's own words, which stay as they were said.

**Then it writes the reframed version to a new item of the kind brainstorm, tagged `[brainstorm]`, above the operator's own words.** A brainstorm item starts Recorded and stays Recorded, as the items rule gives. A brainstorm begun with a kind, or into a record, is written there instead, as the next two sections say.

**As the operator stated it:** A brainstorm that isn't initiated with an item kind is given the Brainstorm kind. A brainstorm record like this has an initial state of recorded and concludes recorded

**The collection file is then renamed for that item.** It keeps its own ISO-8601-UTC prefix, and takes the item's name after it, as `2026-10-29T16-26-20Z-checkout-receipt.md`. The item does not name the collection file. The collection file is kept, and not deleted.

## Brainstorming into a kind of item

**`/brainstorm <kind>` starts brainstorming with the destination already settled:** a new item of that kind, where the kind is `idea`, `work`, `plan`, `design`, `aspiration`, `goal`, `note`, `mistake`, and `problem`. At the end the agent reframes the points and writes them to the new item, and does not ask where they go.

## Brainstorming into a record

**`/brainstorm into <record>` starts brainstorming with an existing record as the destination.** The record is an item or an implementation record. The words after `into` name it as `/open` names a record: by its ordinal from the list of records printed last, as `i3` or `pA`, by its file name prefix, by its path, or by words from its title. Where the words match more than one record, ask which through the selection interface.

**As the operator stated it:** An argument to "/brainstorm [<record>]"

**A record that has concluded is not named.** An item can be named where its state is Open, Active, Recorded, or Implementation, and an implementation record where its state is Open, Active, or Suspended. Where the words name no record, or a record in any other state, say so, and start nothing.

**At the end, the reframed points are added at the end of the record's body**, below everything the record already holds and above its provenance footer. They sit under a heading `## Brainstorm`, followed by the date in the date format, as `## Brainstorm, Sat Dec 5 2026`. The operator's own words follow the reframed version, as they do in a new item. The record keeps its state. Its footer takes a `Changed by` line, and the addition takes no log entry, since no state changes and nothing is settled. The collection file is renamed for the record: its own prefix, then the record's name.

**`into` takes no text and no kind.** Words after the record would read as more of its title, so `/brainstorm into` has no one-line form. A kind names a new item, and `into` names one that exists, so the two do not combine.

**At a resumed brainstorm's next end, the new reframed version is added after the earlier one in the record**, under a heading of its own, and the earlier one stays as written.

## Brainstorming one line

**`/brainstorm <text>` starts a brainstorm, records the text, and ends it, in one reply.** The text is the brainstorm's one point, written word for word to a new collection file. The end is the one `/brainstorm end` makes: the point is reframed, written to a new `[brainstorm]` item, and the collection file is renamed for it.

**`/brainstorm <kind> <text>` does the same into a new item of that kind.** A first word that is a kind, or one of the command's subcommands, keeps that meaning, and the text is the words after the kind. So `/brainstorm idea the cart keeps its contents` brainstorms "the cart keeps its contents" into a new idea. `start`, `end`, `suspend`, `resume`, and `help` take no text.

**As the operator stated it:** A brainstorm line can take a single input and then end. "/brainstorm" should take a <text> input. When it does, the brainstorm starts and ends around whatever that textual input is.

## Suspending

**`/brainstorm suspend` stops brainstorming without ending it.** The agent stops recording points, and does not reframe them or write an item. The collection file stays as it is, with its prefix alone as its name. What the operator says after it is answered as ordinary conversation, not recorded.

## Resuming

**`/brainstorm resume` reopens a collection file that has ended or is suspended.** The operator's new words are added after the earlier ones. At the next `/brainstorm end`, the new reframed version replaces the earlier one in the collection file, and is written to the item as an amendment.

## Kept out of the record

**Nothing about a collection file is logged or committed**, as a private journal entry is not. The item the points become is logged and committed like any other item, and names no collection file.

**Why:** a point is lost when it has to be organized before it can be said. Recording each one as it comes, and organizing them only at the end, lets the operator think aloud. Keeping the operator's words beside the reframed version keeps what was said, and keeping the file outside the repository keeps thinking out of the record until the operator turns it into an item.

**How to apply:** on `/brainstorm start`, create the collection file and write each point to it as it is said, word for word, without reframing or answering it. On `/brainstorm end`, reframe the points, write the reframed version into the file, write it to a new `[brainstorm]` item, Recorded, without asking where it goes, and rename the file for that item. With a kind given, write to a new item of that kind instead. On `/brainstorm <text>` or `/brainstorm <kind> <text>`, do the start and the end in one reply, with the text as the one point. On `/brainstorm into <record>`, write to the end of that record's body at the end instead, under a dated `## Brainstorm` heading, where the record has not concluded. On `/brainstorm suspend`, stop recording, and leave the file as it is. On `/brainstorm resume`, add the new words after the earlier ones. Log and commit nothing about the collection file.

## Compressed

1. Brainstorming is the operator saying points as they occur, in no order, for the agent to organize at the end. `/brainstorm start`, or a bare `/brainstorm`, starts it, and `/brainstorm end` ends it.
2. Create a collection file at `/brainstorm start`, under `~/.local/share/slasher/collections/<project>/`, outside the repository, where `<project>` is the name of the project the session is in. Name it with the ISO-8601-UTC prefix alone. Write each point to it as it is said, word for word.
3. Record a point, and do not reframe, question, answer, or act on it while brainstorming runs, even where it reads as an instruction.
4. After each point, reply with one line and nothing more: *Recorded. Brainstorming into <record>. /brainstorm end to end.* For <record>, write *a new brainstorm item* where the brainstorm began with no kind, *a new <kind> item*, as *a new idea item*, where it began with a kind, and the record's file name without `.md` where it is into a record. `/brainstorm <text>` gives no such line.
5. At `/brainstorm end`, reframe the points, and write the reframed version into the collection file, above the operator's words, which stay as said.
6. Where the brainstorm was begun with no kind and no record, then write the reframed version, above the operator's words, to a new item tagged `[brainstorm]`, which starts Recorded and stays Recorded. Ask nothing about where it goes.
7. Rename the collection file for that item: its own prefix, then the item's name, as `2026-10-29T16-26-20Z-checkout-receipt.md`. The item does not name the file. Keep the file.
8. `/brainstorm <kind>`, where the kind is `idea`, `work`, `plan`, `design`, `aspiration`, `goal`, `note`, `mistake`, and `problem`, settles the destination at the start: a new item of that kind. At the end, write to it without asking.
9. `/brainstorm resume` reopens a collection file that has ended or is suspended. Add the new words after the earlier ones. At the next end, the new reframed version replaces the earlier one in the file, and is written to the item as an amendment.
10. Log and commit nothing about a collection file, as nothing is logged or committed about a private journal entry. The item the points become is logged and committed like any item, and its content names no collection file.
11. `/brainstorm suspend` stops recording without ending. Do not reframe the points or write an item. Leave the collection file as it is, named by its prefix alone. Answer what is said after it as ordinary conversation.
12. `/brainstorm <text>` starts a brainstorm, records the text word for word as its one point, and ends it, in one reply. The end is the one `/brainstorm end` makes.
13. `/brainstorm <kind> <text>` does the same into a new item of that kind. A first word that is a kind or a subcommand keeps that meaning, and the text is the words after the kind. `start`, `end`, `suspend`, `resume`, and `help` take no text.
14. `/brainstorm into <record>` settles the destination at the start: an existing item or implementation record, named as `/open` names one. Where the words match more than one record, ask which through the selection interface.
15. Name no concluded record. An item must be Open, Active, Recorded, or Implementation, and an implementation record Open, Active, or Suspended. Where the words name no record, or a record in any other state, say so, and start nothing.
16. At the end, add the reframed version, then the operator's words, at the end of the record's body, above its footer, under `## Brainstorm, <date>`, as `## Brainstorm, Sat Dec 5 2026`. The record keeps its state. Add a `Changed by` line, and write no log entry. Rename the collection file: its prefix, then the record's name.
17. `into` takes no text and no kind.
18. At the next end of a resumed `into` brainstorm, add the new reframed version in the record after the earlier one, under its own heading, and leave the earlier one in the record as written.

## Compression

- 2026-11-02, compressed: checked: 31 directives, 28 kept, 3 less precise, 0 lost, 3 repairs; re-checked: 30 kept, 1 less precise, 1 repair; re-checked: 31 directives, 31 kept, 0 less precise, 0 lost
- 2026-11-05, revised: a bare `/brainstorm` begins brainstorming; checked: 22 directives, 22 kept, 0 less precise, 0 lost
- 2026-11-05, revised: `/brainstorm` takes every item kind; checked: 27 directives, 27 kept, 0 less precise, 0 lost
- 2026-11-06, revised: freewriting is renamed brainstorming, `/freewrite` is renamed `/brainstorm`, and the `/freeform` alias is removed; checked: 39 directives, 39 kept, 0 less precise, 0 lost
- 2026-11-06, revised: `/brainstorm suspend` stops recording without ending, and `/brainstorm resume` reopens a suspended collection file; checked: 20 directives, 20 kept, 0 less precise, 0 lost
- 2026-11-11, revised: an observation item is a note, a term the engineer settled; not re-checked
- 2026-11-13, revised: a brainstorm begun with no kind ends as a `[brainstorm]` item, with nothing asked; checked, with the items rule's new text, by one fresh agent that listed the directives before reading the compressed text: 17 directives, 13 kept, 3 less precise, 1 lost, 3 repairs, not re-checked. Left less precise: point 7's list of kinds, which names fewer kinds than the items rule allows, as before
- 2026-11-14, revised: `/brainstorm start` replaces `/brainstorm begin`, and *start* replaces *begin*; not re-checked
- 2026-11-18, revised: `/brainstorm <text>` and `/brainstorm <kind> <text>` brainstorm one line, in one reply; checked by a fresh lister and a fresh checker: 45 directives, 43 kept, 2 less precise, 0 lost. Left less precise: point 5 names the `[brainstorm]` tag and not the brainstorm kind, as before, since the items rule creates an item as a kind by its tag
- 2026-12-05, revised: `/brainstorm into <record>` brainstorms into an existing item or progression record; checked by a fresh lister and a fresh checker: 75 directives, 71 kept, 4 less precise, 0 lost, 3 repairs: the selection interface for a record matched more than once, a record in a state not named, and a resumed brainstorm's addition tied to `into` and the record; re-checked: 75 directives, 75 kept, 0 less precise, 0 lost
- 2026-12-14, revised: *implementation* replaces *progression*, a swap of one term for another the operator settled; not re-checked
- 2026-12-15, revised: each point is answered with one line naming the record and `/brainstorm end`; not re-checked

## History

Until Tue Dec 15 2026 the rule gave no words for the reply to a point, and the agent replied *Recorded*.

Until Sat Dec 5 2026 a brainstorm always ended in a new item, and could not be written into a record that already existed.

Until Wed Nov 18 2026 `/brainstorm` took no text, and a first word that was not a subcommand or a kind asked which subcommand was meant.

Until Sat Nov 14 2026 brainstorming started with `/brainstorm begin`, and this rule said *begin* where it now says *start*. The begin, start, end, conclude work item settled *start* and *end* as the standard words for beginning and ending work.

Until Fri Nov 13 2026 a brainstorm begun with no kind ended by asking whether its points became a new `[idea]` item or were added to a recent item.

Until Wed Nov 11 2026 this rule named an observation, tagged `[observation]`, where it now names a note, tagged `[note]`.

Until Fri Nov 6 2026 brainstorming could not be suspended, and `/brainstorm resume` reopened only a collection file that had ended.

Until Fri Nov 6 2026 this rule was named freewriting-records-points-as-they-are-said-and-organizes-them-at-the-end, the activity was called freewriting, and its command was `/freewrite`, with `/freeform` as an alias.

Until Thu Nov 5 2026 `/freewrite` took three kinds, `idea`, `observation`, and `mistake`.

Until Thu Nov 5 2026 a bare `/freewrite` had no meaning of its own, and asked which subcommand was meant.

Related:

- the the-items-directory-holds-one-file-per-item rule — the items brainstorming writes to
- the dated-artifacts-are-prefixed-with-an-iso-8601-utc-datetime-and-system-rules-are-not rule — the collection file's prefix
- the the-open-command-opens-a-named-record-in-its-default-application rule — how `into` names a record
- the the-implementations-directory-holds-one-record-per-implementation rule — the implementation records `into` writes to
- the dates-and-times-are-written-in-named-formats rule — the date in the `## Brainstorm` heading

---

Authored by Scott Bellware on Mon Nov 2 2026 at 20:09:04 PT
Changed by Scott Bellware on Thu Nov 5 2026 at 13:16:49 PT
Changed by Scott Bellware on Thu Nov 5 2026 at 19:54:49 PT
Changed by Scott Bellware on Fri Nov 6 2026 at 10:49:24 PT
Changed by Scott Bellware on Fri Nov 6 2026 at 12:58:01 PT
Changed by Scott Bellware on Fri Nov 6 2026 at 20:47:18 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 10:44:56 PT
Changed by Scott Bellware on Fri Nov 13 2026 at 18:44:35 PT
Changed by Scott Bellware on Sat Nov 14 2026 at 16:02:57 PT
Changed by Scott Bellware on Wed Nov 18 2026 at 13:08:47 PT
Changed by Scott Bellware on Sun Nov 29 2026 at 10:08:08 PT
Changed by Scott Bellware on Sat Dec 5 2026 at 09:58:07 PT
Changed by Scott Bellware on Mon Dec 14 2026 at 12:04:12 PT
Changed by Scott Bellware on Tue Dec 15 2026 at 18:03:56 PT
