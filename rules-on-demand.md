# A bare /slasher offers topics to learn about

Source: system/foundation/source/a-bare-slasher-offers-topics-to-learn-about.md

Trigger: When the operator types a bare `/slasher`, with nothing after it

1. A bare `/slasher` offers topics to learn about, through the selection interface: *Items*, *Features*, *Experiments*, and *Commands*. The free-text option takes any other topic.
2. Explain a topic selected or typed briefly, as *Briefly explain <topic>* would. Lead with the point, and keep it short.
3. For *Commands*, print the command domain table word for word, and nothing else.
4. Offer no other topics.
5. Offer the topics once. Do not offer them again after the explanation or the table.

# A command domain carries its rows of the command table

Source: system/foundation/source/a-command-domain-carries-its-rows-of-the-command-table.md

Trigger: When writing or changing a Slasher command, its help, or a shortcut alias

**Trigger:** When writing or changing a Slasher command, its help, or a shortcut alias

**A command domain's rows live beside its skill, in `command-table-rows.md`.** A command domain is a group of root commands that share one heading, one description, and one help command in the Slasher help. Its row names the domain's help command, and its description is the one under that heading. A domain with no root command of its own name has a skill named for the domain, as `/process` for PROCESS and `/language` for LANGUAGE, and its rows live beside that skill. A package carries the rows of the domains it holds, as `imap` carries `/email`'s.

**One row to a domain, and a few root commands have rows of their own.** `/features` has a row below `/feature`, `/experiments` below `/experiment`, `/contents` below `/content`, `/implementations` below `/implementation`, `/decision` below `/log`, `/note` below `/decision`, `/notes` below `/note`, `/lists` below `/list`, and `/priorities, /ps` below `/priority`, each in its domain's rows file. `/clarify, /?`, `/pros-and-cons, /??`, `/ask-again, /aa`, `/estimate-confidence, /%`, `/unattended, /!`, `/shortcuts, /sc, /:`, and `/load` have rows of their own, beside their skills, in that order at the bottom of the table. The PHASE domain has no row. Write no other root command, alias, or subcommand into a row.

**A description may open with *These commands*, as the help does.** No description opens with *This command*. Keep each row in line with the help: when a domain's heading, its help command, or its description changes in the help, change its row in the same commit.

**The table's top rows are foundation's.** `plugin/command-table-header.md` holds the heading and the rows that open the table: `/slasher help`, then each command with a shortcut alias, and `/next?`. Their order is `/commands, /;`, `/recent, /.`, `/current, /'`, `/work-status, /ws`, `/conclude, /cw`, `/next, /proceed`, and `/next?`. A command of another package with a shortcut alias has its row beside its skill, as `/push, /p` and `/commit, /c` in the `git` package.

**A row with a shortcut alias names the command first and the alias after it, as `/recent, /.`.** A command with an alias and a shortcut names the alias, then the shortcut last, as `/cart, /basket, /c`. A command with two shortcuts names both, in the order they were given, as `/shortcuts, /sc, /:`. This holds in the full table and in the startup table alike.

**The help's order is the table's order.** `plugin/help-order` lists the domains in the order the help and the table both follow. A domain it does not list follows, in name order. Add a new domain to it where its row belongs.

**A package's shortcut rows live beside its skill, in `shortcut-rows.md`.** The shortcuts table opens with `plugin/shortcuts.md`, which holds its heading and foundation's own shortcuts. A shortcut of another package has its row beside the skill of the command it stands for, as `/p` beside `push` in the `git` package, and `/hp` beside `hugo` in the `ext/hugo` package. The plugin build joins the rows of the active packages after foundation's, in the order `plugin/help-order` lists, then in name order. A package that is absent or deactivated adds no row.

**A shortcut alias changes three files together.** Change its row in `command-table-header.md` or beside its skill, its shortcut row in `plugin/shortcuts.md` or beside its skill, and `plugin/command-table-startup.md` where it names the alias, in the same commit.

**As the operator later stated it:** Order the "other commands" section at startup in alphabetical order. Keep shortcut aliases with their commands.

**The startup table's four rows stand in `plugin/command-table-startup.md`.** The `/slasher help` row also names `/help`. The `/commands, /;` row reads *Print the list of Slasher commands*. The `/recent, /.` row takes `/recent`'s description from the help. The `/current, /'` row reads *Lists the current items, features, and experiments.* The plugin build writes the sentence below them, naming every other command in alphabetical order, read without the slash and without regard to case, so the sentence is never written by hand. In the sentence, each shortcut alias stands in parentheses after its command, as `/commit (/c)`, `/clarify (/?)`, and `/shortcuts (/sc, /:)`, and keeps its place with it. The joined shortcuts table says which names are shortcut aliases. The sentence names root commands only, so a shortcut alias of a subcommand, as `/le` for `/prose line-edit`, is not in it.

**As the operator later stated it:** Put the shortcuts next to their comand names in the startup. EG: "/?" is not printed with "/clarify".

**Each table is followed by the help line:** *Type /help for all of Slasher's help, or /<command> help for one command's.* The plugin build adds it.

**Why:** a package that is not installed should add no row, and a row kept beside its command changes with it. The order and the wording stay consistent because one rule states them, read when a command is written, not at every session start.

**How to apply:** when you write or change a command, its help, or a shortcut alias, change its row in its domain's `command-table-rows.md`, its shortcut row in the `shortcut-rows.md` beside it, or foundation's plugin files for the top rows and foundation's own shortcuts, and run `./compile.sh` so the plugin's tables are rebuilt.

# A command takes its subcommand first, asks when it has none, and its domain takes help

Source: system/foundation/source/a-command-takes-its-subcommand-first-asks-when-it-has-none-and-its-domain-takes-help.md

Trigger: When running or writing a Slasher slash command

1. A Slasher command is typed `/<command> [<subcommand>] [<arguments>]`. The first word after the name is the subcommand, and the rest are its arguments, as in `/item list current`. Every command reads its words this way.
2. With no subcommand, the command asks which one is meant, through the selection interface, unless its help gives the bare command a meaning of its own, as a bare `/journal` writes an entry.
3. Where a command has more than four subcommands, the question groups them, and asks again within the group selected.
4. An alias does exactly what the command it names does, as `/idea` does `/item idea`. Its arguments pass to that command unchanged.
5. Each command domain, a group of root commands under one heading in the Slasher help, has one help command, which prints the domain's part of the help text. It is the domain's own root command where it has one, as `/log help`, and otherwise a command that takes only `help`, as `/process help`.
6. Any other command in the domain takes no `help`. `/next help` says so, names `/process help`, and does nothing more. `/commit help` and `/c help` are the exception: each prints the PUSH help, as `/push help` does.
7. A subcommand that is not the command's own is not guessed at. The command says so, and asks which one is meant, through the selection interface. Where the command's help gives it words of its own, as `/log <message>` does, a first word that is not a subcommand starts those words. `/log The cart keeps its contents for 30 days` writes that entry, and `/log summary` still summarizes.
8. A command's skill only reads the words typed, and hands the act to the rule that governs it. That rule says what the act is. This rule does not, and governs only how a command is typed and how its words are read.
9. `help` is always the subcommand, never an argument. `/reserve help` does not reserve the word "help".

# A design section documenting a package dependency is titled "Package Dependency"

Source: system/foundation/source/a-design-section-documenting-a-package-dependency-is-titled-package-dependency.md

Trigger: When writing a section of a [design] item that documents a dependency on a package

1. A design is an item tagged `[design]`.
2. A design may have a section documenting a dependency on a package.
3. A package means a gem, a library, or another installable package.
4. Title that section **Package Dependency**.
5. Do not title it just "Dependency".
6. Use plain "Dependency" only for sections about something other than a package.

# A list is an item that holds entries in priority order

Source: system/foundation/source/a-list-is-an-item-that-holds-entries-in-priority-order.md

Trigger: When the operator types `/list` or `/lists`, or creates or changes an item tagged `[list]`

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

# A log entry is written for an implementation record, and the concluding entry depends on whether the work merged

Source: system/foundation/source/a-log-entry-is-written-for-an-implementation-record-and-the-concluding-entry-depends-on-whether-the-work-merged.md

Trigger: When creating an implementation record, or changing its **State:** line

## An implementation record takes a log entry

1. An implementation record pairs with a one-line entry in `slasher/local/logs/log/`.
2. Write the entry when the record is created.
3. Write another entry on each change of the canonical `**State:**` line.

## The concluding entry depends on whether the work reached `master`

1. The concluding entry takes one of two forms. Which one is not a matter of taste.
2. The form is decided by whether the work merged.
3. Merged work means affirmed work merged into its upstream branch, or completed work integrated, whatever the kind.
4. For merged work, the entry is a summary marker. It names the record and its state, and stops there.
5. Unmerged work means refuted, inconclusive, abandoned, or superseded work, whatever the kind. That work is never merged, and its branch is deleted only on confirmation. Its record is kept, marked with its state, as evidence.
6. For unmerged work, the entry states the question or the intent, and the verdict or the outcome. It carries the finding, and only where there is one.
7. For unmerged work that reached a verdict, the entry states the question or the intent, the verdict, and what was found.
8. For abandoned work, the entry states the intent, that it was abandoned, and the reasoning given for stopping.
9. An abandoned-work entry does not reproduce the plan, the increments, or the design the work produced. A careful tense is not enough (see the the-log-records-why-work-was-abandoned-and-never-says-undone-work-was-done rule).
10. The entry carries the substance whenever the branch did not merge, whether or not the record reached `master` by another route.
11. Do not rely on the practice of committing the record to `master` while the work is on a branch.
12. Write the findings, and for abandoned work the reasoning given for stopping, into the entry, so that `master` holds them without the record.

## What is already required, and not restated

1. Affirmed work still copies its own log into the project's log, as an-implementation-runs-on-a-branch-to-a-declared-end rule requires.
2. The summary marker sits beside those copied entries. It does not replace them.
3. Work without a verdict has no affirmation and no log copy. Completed work's marker is the whole of what its conclusion writes.

## What is not logged

1. Write no log entry for a confirmation the lifecycle records.
2. Those confirmations are the working-location selection, the attended-or-unattended selection, a worktree added mid-flight, and branch deletion. They are recorded in the record.
3. Write no log entry for a turn of the work.
4. The hinges, the cycles, and the runs belong to the loop record and the implementation record.

# A log entry is written for an item on creation, on each settled resolution, and on a change of state

Source: system/foundation/source/a-log-entry-is-written-for-an-item-on-creation-on-each-settled-resolution-and-on-a-change-of-state.md

Trigger: When creating an item, adding a dated Settled resolution to it, changing its **State:** line

1. An item in `slasher/local/items/` pairs with a one-line entry in `slasher/local/logs/log/`.
2. Write the entry at three moments, and at no others.
3. The item's kind tag, such as `[design]`, `[plan]`, or `[aspiration]`, makes no difference, and an item with no kind tag takes the same entries.
4. Write the entry on the item's creation.
5. Write the entry on each dated `Settled` resolution added after the item is created.
6. Write the entry on each change of the item's `**State:**` line.
7. A change of state is the line reaching any state word the items rule names: Open, Active, a concluding state such as Realized, Corrected, Resolved, or Completed, or Deferred, Suspended, Discontinued, Superseded, Abandoned, or Obsolete.
8. A change of state is also the line taking a state back, by resume.
9. A design and a note are `Recorded` and never move, so each takes a creation entry only.
10. Do not log a completed checkbox task, because it carries out a direction already settled.
11. Do not log prose that settles nothing either. Examples are reconciling a Background & Motivation section, correcting a summary, and rewording a section.
12. The provenance footer records those unlogged changes.
13. The entry names the record and what happened to it: the record was written, or its state reached a word.
14. What the record settles may follow, attributed to the record.
15. Never state an unbuilt direction in the indicative mood.
16. *The check runs at the operator's first prompt* says the system does that. While the item is `Open` or `Active`, it does not.
17. The `git` package's commit-message rules ask for the changed thing in its new state. That form is right for a change to the software.
18. An item is not a change to the software, so do not use that form for it.
19. The fact about an item is that it was recorded, or that its state moved.
20. Carry the same into the commit subject the entry travels in: name the record, attribute what it settles to the record, and keep the mood. An entry corrected while its commit subject makes the same claim is half corrected.
21. Fix no wording template. *X is recorded as an item, Open because …* and *X is realized* are forms in use.
22. This rule states the obligation once, for every item.
23. The a-note-is-a-remark-worth-keeping-whose-one-state-recorded-never-changes rule, the a-projects-binding-rules-are-recorded-in-its-packages-and-its-local-rules-directory rule, and the a-suspension-is-a-log-entry-tagged-suspended-and-nothing-is-moved rule state their own entries.
24. The the-items-directory-holds-one-file-per-item rule points here and keeps no second copy.
25. The the-log-holds-one-file-per-entry-with-a-one-line-title rule's general trigger is to log whenever a real decision is made, and when in doubt. It rests on each writer's judgment, so it does not make the entries reliable.

# A log entry recording an operator's decision is tagged `[decision]`

Source: system/foundation/source/a-log-entry-recording-an-operators-decision-is-tagged-decision.md

Trigger: When writing a log entry that records a decision, or when the operator types `/decision`

1. When the operator makes a decision, the log entry that records it carries `**Tags:** [decision]`.
2. The tag says who decided. Every log entry states a decision, so the tag marks the operator's.
3. An entry tagged `[decision]` records a choice the operator made. Examples are a direction set, a question settled, and work held for a later piece of work.
4. The operator's decision is the operator's own choice. It may be stated in the operator's words.
5. It may also be made by choosing among options the agent puts forward.
6. An act the agent takes under a rule is not an operator's decision, even when the operator approved it.
7. Do not tag an entry for an act the agent took under a rule. Do not tag such an entry `[decision]`.

## The tag

1. The entry carries the tag under its title, separated by a blank line.
2. The tag uses the one form every record uses:

```
# The README item settles that the README's content is addressed with Slasher's website, and waits for it

**Tags:** [decision]
```

3. An entry may carry other tags beside this one.
4. An operator's decision to stop doing something is tagged `[decision] [suspended]`.
5. What `[decision]` marks is fixed here.
6. The set of the operator's decisions is read from this tag.

## The /decision command

1. `/decision <text>` logs the text as the operator's decision. The text is the entry's title, in the operator's words, with grammar and flow corrected and nothing added.
2. The entry carries `**Tags:** [decision]` and follows every convention of the log, per the the-log-holds-one-file-per-entry-with-a-one-line-title rule.
3. `/decision` alone logs the decision the conversation has just reached, stated as the title, as a bare `/log` states the work's, tagged `[decision]`.
4. Where that decision is the agent's act under a rule, say so and write nothing.
5. Where it is unclear which decision is meant, ask, through the selection interface. Where nothing has been decided, say so and write nothing.
6. Commit the entry with the change it bears on, or on its own with a `Log:` prefix.

# A note is a remark worth keeping, whose one state, Recorded, never changes

Source: system/foundation/source/a-note-is-a-remark-worth-keeping-whose-one-state-recorded-never-changes.md

Trigger: When recording or revising a note in slasher/local/items/

Lines 1–8 below are the opening statements, which come before any section heading.

1. A note is a remark worth keeping that binds nothing.
2. It can be a working hypothesis, a definition, an unratified method, a finding, or any other remark that should not be lost.
3. It is not read as binding at session start, the way rules are. It records what was thought or seen when it was written.
4. A note lives in `slasher/local/items/`.
5. A note is tagged `[note]`.
6. The tag is what makes a record a note.
7. The word *observation* belongs to Design By Efferent, where it is what a test reads about the outcome of an actuation.
8. Never call a remark worth keeping an observation. It is a note.

## `Recorded` is a note's only state, and it never changes

1. A note carries `**State:** Recorded` from the moment it is written.
2. It keeps that state for the rest of its life.
3. Its filename carries no state.
4. It carries no `**Why this state:**` line.
5. A note has no lifecycle.
6. It is never realized, abandoned, obsolete, superseded, or suspended.
7. A note that no longer holds is not retracted.
8. A later note states the later thinking.
9. The earlier note stays as what was thought at the time.
10. A note is not promoted.
11. Where the thinking stabilizes into a binding convention, write the rule in `slasher/local/rules/` the way any rule is written.
12. Do not change the note. It takes no line naming the rule.
13. The the-items-directory-holds-one-file-per-item rule needs no exception, because a note also carries a state from the moment it is written. Its state is fixed, not absent.

## The shape

1. **When to use:** use a note for material worth keeping that binds nothing: a hypothesis under discovery, an unratified method or definition, a finding, or a remark.
2. When in doubt between a rule and a note, prefer a note.
3. **Format:** use the same frontmatter-free markdown as rules.
4. The file starts with a `# <title>`, then a `**State:** Recorded` line.
5. Next comes a `**Tags:**` line carrying `[note]`, then the content in prose.
6. The filename follows the ISO-8601-UTC prefix convention (see the file-names rule).
7. The filename carries no state.
8. **Provenance footer:** end the file with the `Authored by … / Changed by …` footer, like every working-state artifact.
9. **Recording one:** add the file.
10. Add a matching one-line entry to `slasher/local/logs/log/`, noting it was recorded as a note.
11. Never change a note's state.
12. Where the thinking moves, write a later note and leave the earlier one as written.

# When an implementation's phase starts, its goal is stated, and the phases are listed with the current one marked

Source: system/foundation/source/a-phase-starts-by-stating-its-goal.md

Trigger: When starting a phase of an experiment or a feature, or when the operator asks for the current phase or the list of phases, as with `/experiment status`, `/feature status`, or `/phase status`

1. At the start of an experiment's or a feature's phase, state the phase's goal to the operator, before its work, in the response that starts it.
2. The goal is the phase's question or intent, whichever it has, whatever the kind. For a question, it is what the phase is to establish. For an intent, it is what the phase is to build. Say how it serves the implementation's question or intent.
3. List the implementation's phases with it, in the order the record names them, and mark the current phase, so the operator sees which phases are done and which are still to come.
4. State the goal and the list at each phase's start, not only when the record is written. The record's naming of the phases, and a phase's forecast, do not stand in for them.
5. When the operator asks for the current phase, as with `/phase` or `/phase current`, print its goal and its branch.
6. When the operator asks for the phases, as with `/phases`, list them in the record's order, with the current phase emphasized.
7. `/experiment status`, `/feature status`, and `/phase status` print the phases in the record's order, the current one emphasized, and the current phase's goal. Without phases, they print the implementation's question or intent, and its state.

# A printed list of records is formatted as a table or as a list of rows

Source: system/foundation/source/a-printed-list-of-records-is-formatted-as-a-table-or-as-a-list-of-rows.md

Trigger: When the operator asks for a list of records, as with `/item list`, `/items`, `/current`, `/features`, `/experiments`, `/contents`, or `/notes`

1. When the operator asks for a list of records, render it as a table where every field is short, and as rows where a field runs to a sentence. A table presents the fields in headed columns. Rows present one record to a line, with its fields in sequence and no columns. A list is called a table only where it is formatted as columns.
2. This applies to any record type. That includes items, implementation records, log entries, loop records, work session records, migration records, journal entries, and commits.
3. The first column is the record's date and has no heading.
4. For a working-state artifact, the date is its short date: the day its ISO-8601-UTC file name prefix names, in local time, as `Sat Nov 21`. Show no file name prefix. For a commit, the first column is the short SHA. Print the short date with `slasher/system/foundation/format-datetime.sh short-date <prefix>`, never by working it out, as `2026-11-22T02-01-28Z` prints `Sat Nov 21`. Two records written on the same day show the same date, and their order tells them apart. Write a non-breaking space, U+00A0, between the short date's parts, so the date does not break across lines.
5. Every column after the date has a heading.
6. Two SHA columns come right after the date: the commit that created the record, then the last commit to touch it. A list of items takes no SHA columns, and opens with an ordinal ahead of the date, which the operator refers to a row by. The ordinal counts from 1, in the order the rows are printed, and prints with the prefix `i`, as `i1`. A list of implementations opens with a letter ordinal instead: A, B, C, from A in the order the rows are printed, then AA, AB, and so on after Z, printed with the prefix `p`, as `pA`. A letter never names an item's row, and a number never names an implementation's, so each row `/current` prints has an ordinal no other row has. A reference to a row may be the prefixed ordinal, the ordinal alone, or either opening with `#`, in either case: `i1`, `1`, `#1`, `#i1`, `I1`, `pA`, `A`, `pa`, `#pA`. A digit after `p` names a `prose` paragraph, as `p4`, and a letter an implementation. A list of any other record takes no ordinal. The reply that creates an item or an implementation gives its ordinal, its row in `/current`, or in `/items` for an item `/current` does not list. That ordinal names the record until another list is printed.
7. These two SHA columns are always present, in every list but a list of items, a list of commits, or the lists `/features`, `/experiments`, and `/contents` print. They are not chosen per request.
8. After the SHA columns comes the title. Then comes one column for the fact asked about.

```
|            | created   | changed   | implementation                      | state     |
|------------|-----------|-----------|----------------------------------|-----------|
| Mon Aug 24 | `159985b` | `ed7ec4a` | Feature — Self-Explanation       | Abandoned |
| Tue Oct 20 | `d27a638` | `66d2ea2` | Feature — "Item" replaces "idea" | Completed |
```

A list of items takes the ordinal, a kind column, and no SHA columns:

```
| #  |            | item                        | kind   | state  |
|----|------------|-----------------------------|--------|--------|
| i1 | Mon Aug 10 | A Generalized Description   | Design | Active |
| i2 | Sat Aug 22 | Slasher for content and web | Idea   | Open   |
```

9. A record that was never amended shows the same SHA in both columns. This is intended, since it shows the record has not been touched since it was written.
10. Choose the last column to fit the question.
11. A list of items or implementations takes the state as its last column.
12. Every list of items takes a kind column between the title and the state: `/items`, `/items current`, `/item list`, and `/current`. Name the kind each tag gives as a word, not a tag: *Idea* for `[idea]`, *Legal matter* for `[legal-matter]`. Name several tags each, separated by commas. A list of notes takes none.
13. A list of commits asked about for their subject widths takes the width.
14. Do not add a column nobody asked for.
15. A list of commits takes no SHA columns.

## Listing items by state

1. A list of items may be asked for by state, and lists the items whose `**State:**` line reads that state.
2. `current` asks for the Open, Active, and Implementation items together. It is not a state, and it leaves out Suspended items.

## The items command

1. `/items` lists every item, whatever its state, oldest first.
2. Present each item as one row: an ordinal, its date, its title, its kind, and its state. Give it no SHA columns.
3. A Suspended item is a hidden record, counted rather than listed, under the a-status-report-prints-a-fixed-whole-project-report rule. Leave it out of the rows. Below the table, print a line giving their count and kind, as `1 suspended item`.
4. `/items current` lists the Open, Active, and Implementation items, as `/item list current` does.

## The current command

1. `/current` lists the Open and Active items, then, under the heading *Implementations (features, experiments, content)*, the current implementations. It leaves out Implementation items, whose work the implementations show. `/items current` still lists them.
2. The current implementations are the implementations of every kind whose `**State:**` line reads Open, Active, or Suspended.
3. Present each current implementation as one row: its letter ordinal, its date, its title, and its state. The title is the record's own, as in `Feature — The current command`. Give it no SHA columns. Its letters count from A, apart from the items' numbers.
4. Where no implementation is current, print the one line *No current implementation.* under that heading, in place of the rows.
5. The items table `/current` prints takes the kind column every list of items takes.
6. `/current` takes an optional number *n*, as in `/current 5`. It then lists only the *n* most recently created Open and Active items, by file name prefix, oldest first, with ordinals from 1. It lists the current implementations in full.
7. Print no item totals and no *Other items* heading. Below the items table, print one line giving the count and kind of the Suspended items, as `1 suspended item`, and no line where none is Suspended.
8. A number given to `/current` does not change this count.

## The features and experiments commands

1. `/features` lists the current features, and `/experiments` lists the current experiments: those whose `**State:**` line reads Open, Active, or Suspended.
2. A record's kind is the word its title opens with, as in `Feature — The current command`.
3. Present each record as one row: a letter ordinal, its date, its title, and its state. The title is the record's own. Give it no SHA columns.
4. Each command takes an optional number *n*, as in `/features 3`. It then lists only the *n* most recently created current records of its kind, by file name prefix, oldest first, with ordinals from A.
5. Each command takes `current` too, as `/items` does. `/features current` does what `/features` does, and `/features current 3` what `/features 3` does.
6. Where none of its kind is current, print the one line *No current feature.* or *No current experiment.* in place of the rows.
7. Below the list, under the heading *Other features* or *Other experiments*, print the count of each state other than Open, Active, and Suspended that some record of the kind holds, as one comma-separated sentence: `34 Completed, 1 Abandoned`. Order the states from the largest count to the smallest.
8. A number given to the command does not change these counts.
9. `/implementations` lists the current implementations of every kind, as `/features` lists the features, and takes the number *n* and `current` as `/features` takes them. Where none is current, print *No current implementation.* Its counts sit under the heading *Other implementations*.
10. `/contents`, and `/content list`, lists the current content, as `/features` lists the features, and takes the number *n* and `current` as `/features` takes them. Where none is current, print *No current content.* Its counts sit under the heading *Other content*.

## The notes command

1. `/notes` lists every item tagged `[note]`, oldest first.
2. Present each note as one row: an ordinal, its date, and its title. Give it no SHA columns and no state column.
3. `/notes` takes an optional number *n*, as in `/notes 3`. It then lists only the *n* most recently created notes, by file name prefix, oldest first, with ordinals from 1.
4. Where no note exists, print the one line *No note.* in place of the rows.

## Keep every column short

1. Keep every column short.
2. Do not put a field that runs to a sentence in a table. Present rows instead, unless the operator asks for a table, which is then rendered in rows and columns.
3. Where a record's summary is wanted, present rows instead of a table. This is part of the rule, not a failure of it.

## What this does not reach

1. This rule does not reach the status report's tables. They stay tables, under the a-status-report-prints-a-fixed-whole-project-report rule.
2. This rule does not govern an answer that is not a list of records.
3. The `language` package's an-answer-is-a-list-and-prose-must-justify-itself rule governs the form of an answer's list items. This rule governs only how a set of records is presented.

# A record may be tagged with square-bracket tags

Source: system/foundation/source/a-record-may-be-categorized-with-square-bracket-tags.md

Trigger: When adding a tag to a record or a list item

1. Any record may carry tags, such as `[idea]`.
2. Put them on a `**Tags:**` line at the head of the record, after `**State:**` where there is one: `**Tags:** [idea] [decision]`.
3. To tag one list item, prefix it: `- [idea] My idea`.
4. Write a tag lower-case in square brackets, with dashes between words: `[legal-matter]`.
5. Tags are optional and freeform. Add one when it is useful.
6. Nothing checks tags, and there is no fixed list.
7. Some tags have lifecycle states, such as `[experiment]`, `[feature]`, `[note]`, and `[work]`. Each one's own rule states its states.

# A record's file name carries no state

Source: system/foundation/source/a-records-file-name-carries-no-state.md

Trigger: When creating, renaming, changing the state of, or referencing an item or implementation record

1. An item's or an implementation record's file name carries no state.
2. The name is the ISO-8601-UTC prefix, a dash-separated, lower-case name, and `.md`.

```
2026-07-27T07-09-02Z-the-cart-keeps-its-contents.md
2026-08-05T19-37-06Z-the-receipt-shows-the-tax.md
```

3. The `**State:**` line inside the file is the only statement of the state.
4. A state change edits the `**State:**` line and renames nothing. A record keeps one path for its whole life.
5. Refer to a record by its path, or by its prefix and name.
6. Leave a historical record that gives a path with a state as written. A reader finds the record by its prefix and name.
7. `install.sh` takes the state off the end of a Slasher project's record names when its packages are updated or Slasher is installed. Where the name without it is taken, or two names differ only in their state, it renames neither, and says so. Content does not change.

# A rule's compressed text is written in its source, checked against it, and its figures recorded below the body

Source: system/foundation/source/a-rules-compressed-text-is-written-in-its-source-checked-against-it-and-its-figures-recorded-below-the-body.md

Trigger: When editing a source rule's body, or writing, revising, or checking a rule's compressed text

1. A source rule may carry a compressed text: the rule restated with the same effect and outcome, in fewer words.
2. Write it in a `## Compressed` section below the body. It shares the source's title and `Related:` list.
3. The body stays the authority. Never edit the compressed text apart from it.

## The compressed text

1. Write the compressed text as numbered lists. Each point is one or two short sentences, carrying one directive.
2. Headings within the section group the points, and each group's list numbers from 1.
3. Carry no reasons. They stay in the body. Where a reason constrains what is done, state that constraint as a directive.
4. Keep a fenced example the directives depend on.
5. A change to the body reaches the compressed text in the same commit.
6. A point keeps its number where it can, so a check's verdicts and a reader's references still find it.
7. `./compile.sh` writes each package's `rules-pre-loaded.md`, at the package root, holding every rule in its `source/`: each rule's title, a `Source:` line with its source path, and its compressed text, or its body where it has none.
8. The rules file carries no `## Compressed` heading, no figures, no `## History` section, no `Related:` list, and no provenance footer.

## The check

1. A compressed text stands only after it is checked against its source. The check has two parts, each done by its own fresh agent that has not seen the compression.
2. A lister lists the source's directives from its body, without the Compressed section, the Compression section, and the footer.
3. A checker judges each directive against the title, the compressed text, and the `Related:` list, as kept, less precise, or lost.
4. Repair a lost directive, and a materially less precise one, with the smallest clause that closes the gap. Check the repaired rule again in full.
5. Where two checkers disagree on a directive, the source decides.
6. Record a less precise directive left as it is, and why.
7. Check a compressed text again after any change to it, except a swap of one term for another the operator settled.

## The figures

1. Record each compression, revision, and check of a compressed text in its source, in a `## Compression` section below the Compressed section.
2. One line records each event. A later event adds a line, and the earlier lines stay as written.
3. A line gives the date, the event, and its figures.
4. A **compressed** line gives the size rank, the clarity score, and the solubility before and after, the change, the compression, and the directive counts: how many, and how many kept, less precise, and lost.
5. A **revised** line gives the size rank, the clarity score, and the solubility before and after, and the directive counts of the check that followed.
6. A **re-checked** line gives the directive counts and the number of repairs.
7. Name restorations, where a compression put back text it had dropped, on the line of the event that made them.
8. Leave out a figure that was not measured. Do not estimate it.
9. Size rank is the rule's rank by characters among the compiled rules, from 0 for the smallest to 1 for the largest.
10. Clarity score is 1 − unclarity. Unclarity is the mean of six ranks among the compiled rules: average sentence length, share of sentences over 25 words, and history words, asides, citations, and negations per sentence.
11. Solubility is (1 − the mean of the size rank and the unclarity) × 100, as a whole number. Higher is easier to process.
12. Change is the share of the body's words removed, added, or replaced, from a word-level comparison of the body and the compressed text.
13. Compression is the share of the body's characters the compressed text removes.
14. Rank each rule among the compiled rules as they stood at one fixed point in time, commit `770c7eb`, so figures measured at different times compare. The rule-reduction experiment's record, `2026-10-22T04-51-25Z-rule-reduction`, sets out each measure.
15. The process that compresses, revises, or checks the text writes the figures, in the same commit.
16. The package's rules file carries no figures. They stay in the source.

# A suspension is a log entry tagged `[suspended]`, and nothing is moved

Source: system/foundation/source/a-suspension-is-a-log-entry-tagged-suspended-and-nothing-is-moved.md

Trigger: When removing a rule, procedure, or report

1. When the project stops doing something, log it and tag the entry `[suspended]`. That is the whole act.
2. Nothing moves to any directory. Nothing is kept beside the entry, and no copy is kept anywhere.
3. Anything the project *did* can be suspended: a rule that became ceremony, a procedure nobody runs, a report nobody reads, a step that costs more than it is worth. Only what the project did is suspended this way.
4. Something the project only wanted is not suspended this way.
5. An item set aside takes `**State:** Suspended` and stays where it is. That is a different act with a different record.
6. Do not tag an item's log entry `[suspended]`.
7. When something the project does is no longer justified, remove it.

## What the entry carries

1. Like every log entry, the title states what was suspended and why.
2. The why gives what it cost and what it stopped buying.
3. Reconcile whatever cites the removed thing. The entry names, in its own clause, what else changed.
4. For example, removing a rule means dropping it from the package README's summary.
5. The suspended thing's file is removed in the same commit as the entry.
6. Git holds the removed text, reachable by path from `master`'s history.

## The tag

1. The entry carries `**Tags:** [suspended]` under its title, separated by a blank line:

```
# The no-stored-recap rule is suspended, its one sentence folded into the log convention

**Tags:** [suspended]
```

2. This is the one form every record uses, per the a-record-may-be-categorized-with-square-bracket-tags rule. A log entry's tags sit where an item's and an implementation record's do.
3. A log entry may carry other tags beside this one.
4. What `[suspended]` marks is fixed here.
5. The set of suspensions is read from this tag.

# A vocabulary entry says what a term means, not what it was or where to read more

Source: system/foundation/source/a-vocabulary-entry-says-what-a-term-means-not-what-it-was-or-where-to-read-more.md

Trigger: When writing or revising an entry in a vocabulary.md file

1. A vocabulary entry states the term's current meaning and stops there.
2. Write the entry in the present tense, saying what the term means now.
3. Give any distinction against a neighbouring term.
4. An entry records no lifecycle history.
5. Do not record what the term used to name, or what directory it used to sit in.
6. Do not record when the term changed, or what governed it before.
7. When a term changes meaning, moves, or stops being used, write the change in the log, per the the-log-holds-one-file-per-entry-with-a-one-line-title rule.
8. Leave the entry saying only what is true now.
9. An entry carries no pointers.
10. Do not write *Its rule is …* or *see the … rule*. Name no rule the reader should go and read.
11. Send the reader to no other vocabulary, and to no section elsewhere in the file.

## What is not lifecycle history

1. The reason a substitution exists is part of the entry. Say why a substitution substitutes.
2. Example: *`log` is taken by the project's log, and `personal journal` needs a qualifier to hold the two apart*.
3. The STE note stays whole: what the STE dictionary says, the reserved category, and the reservation mechanism its note names.
4. The STE note's own citation is part of the note, not a pointer.
5. A distinction against a neighbouring term stays, and is not a pointer even when it names the neighbour.
6. The test is the tense. A clause carrying a date, an *until*, a *was*, or a *no longer* records a change, and belongs in the log.

## Where the history goes

1. History goes to the log.
2. A discontinuation is not an exception.
3. A discontinuation's entry names the word and says it is not used.
4. It does not narrate when the word was dropped or what carried it before.

# A vocabulary file holds terms, substitutions, and discontinuations, and each word is approved or reserved

Source: system/foundation/source/a-vocabulary-file-holds-terms-substitutions-and-discontinuations-and-each-word-is-approved-or-reserved.md

Trigger: When writing, revising, or creating a `vocabulary.md` file

1. This rule governs writing a vocabulary. The a-packages-vocabulary-holds-its-terms-and-the-most-specific-one-decides rule governs using one.
2. Give a package a vocabulary only when its domain has specialized words.
3. A package whose subject is written in ordinary words has no vocabulary. The absence is correct, not missing.
4. `git` and `ext/ruby-lang` have none. Six packages do.
5. Put a term in the vocabulary of the package whose domain it belongs to.
6. Put a domain-less term or substitution in `language`. Put a domain-specific substitution in its own package's vocabulary.

## What a vocabulary holds

1. **Terms** are the concepts the package defines, such as `solubility`, `efferent`, `hinge`, `precondition`.
2. A term is a glossary entry, and it says what the concept is.
3. **Substitutions** name a word not to write, and the word to write instead. Examples: `conform` rather than "sweep", `verified` rather than "green".
4. **Discontinuations** name a word removed from use with nothing in its place, because the concept went, as `discriminator` did.
5. A substitution names two words. A discontinuation names one.
6. Keep substitutions and discontinuations under separate headings. Do not file one under the other's heading.
7. A word Slasher did not coin is still a term where the vocabulary says what it means, and is entered as one. Examples: `solubility`, `cradle`, `preserve`.
8. Where a word was taken rather than coined, the entry says so in its own prose.
9. That statement is an **origin**, not a kind of entry.

## Every word in a vocabulary is approved or reserved

1. Every word in a vocabulary is approved or reserved. This holds for its terms and for the Use column of its substitutions.
2. An approved word is approved in the STE dictionary and used with its approved meaning. Nothing further is required.
3. A reserved word is a technical noun or verb in a category its entry names: under STE Rule 1.5 for a noun the dictionary omits, STE Rule 1.6 for a noun it lists and refuses, STE Rule 1.12 for a verb, or an ETE category under the ete-declares-its-own-categories rule. The vocabulary that holds it is the approval STE Rule 1.8 requires.
4. A reserved word's entry states what the STE dictionary says about it: absent, refused with an alternative, or approved with a meaning Slasher does not use. The last is governed by the ete-fixes-the-meaning-of-a-word-in-its-category rule.
5. Reserve a word by the sequence the a-word-is-reserved-in-six-steps rule gives, in the `language` package's `ete/` directory.
6. A definition with no STE note reserves a term absent from the dictionary. A substitution's Use word with no STE note is ordinary vocabulary, which is not reserved and not rewritten.
7. One line at a vocabulary's head says that every word in it is approved or reserved, and cites this rule. The vocabulary does not repeat the rule.

## A project's own vocabulary is `slasher/local/vocabulary.md`

1. It is one file, beside `rules/`, holding the terms and substitutions a project settles for itself.
2. It has the same shape as a package's `vocabulary.md`.
3. It takes no datetime prefix. It is a structural file, not a dated decision. See the file-names rule.
4. It is read at session start and binds, as the a-packages-vocabulary-holds-its-terms-and-the-most-specific-one-decides rule says. That is why it sits beside `rules/`, not in a working directory.
5. It is optional, and its absence is not a defect.
6. Write no such file until there is a term to write.
7. It is not a rule. Do not put it in `rules/`.

## Saying how an entry relates to a general term

1. Where a package narrows a term, its entry names the general term it narrows.
2. Where a package keeps a word the `language` vocabulary substitutes away, its entry says so and gives the reason.
3. A reader must not have to work out which case an entry is. The entry says whether it narrows or replaces the general term.

# An implementation runs on a branch to a declared end

Source: system/foundation/source/an-implementation-runs-on-a-branch-to-a-declared-end.md

Trigger: When creating, starting, adding a worktree to, suspending, or concluding an experiment, feature, or content implementation

1. An implementation runs on its own branch, designed through the five hinges by DBE, to a declared state. Content leaves out the five hinges, the participation question, the forecast, and the verdict, as the content-is-an-implementation-without-the-steps-that-serve-only-code rule says.
2. It is never left silently open.
3. Whether the work states a forecast decides the parts that differ while it runs. Whether it reaches a verdict is asked at its end. The tag names the record and the branch, and decides nothing else, except `[content]`.
4. Any kind opens with a question or an intent. No forecast question is asked. A forecast is stated only where the operator gives one without being asked. Only work with a forecast is asked the verdict question, and the operator can conclude any work with a verdict word (see the the-implementations-directory-holds-one-record-per-implementation rule).
5. A clause below names work with a forecast, or with or without a verdict, only because of that difference. Every other clause holds for all.

## The branch

1. `new` writes the record `Open`, commits it with its log entry on the upstream branch, `master` in the ordinary case, and creates no branch. It asks neither the working-location question nor the participation question. `start` asks both, makes the record `Active`, and creates the branch. Where no implementation is in place, `start` creates it and starts it in one step.
2. Name it `experiment/<subject>`, `feature/<subject>`, `content/<subject>`, or `implementation/<subject>`, matching the tag.
3. The subject is short, lower-case, and dash-separated, and names literally what is tested or built.
4. Add `-run-<n>` only where the work has more than one run.
5. With a worktree, the name carries `worktree/`: `experiment/worktree/<subject>`, `feature/worktree/<subject>`.
6. A branch checked out in a worktree cannot be checked out in the main working tree, and `git branch` is where that question comes up.
7. Adding a worktree to work under way renames the branch.
8. The rename is confirmed, and the record carries it.
9. Keep the upstream branch out of the name, since a branch can outlive its upstream target. The record names it.
10. A worktree is the one fact the name carries, because `git branch` has no other answer for it.
11. The rename keeps that fact current.
12. Record the branch, its upstream, and its base. Record the base as its commit SHA and the ref it came from.
13. Make no git tag for the base.
14. A later run branches from the recorded commit.
15. Except on the current branch, `start` writes the working location, the participation level, and the implementation branch into the record, commits it `Active` with its log entry on the upstream branch, `master` in the ordinary case, then creates the implementation branch from that commit. An `Open` record names no implementation branch, base, or working location.
16. Make every later update to the record on the implementation branch. The first records the base, the commit that holds the first record, which that record cannot name. Leave the upstream branch's copy as first written until the work merges.
17. Where the working location is the current branch, write the record there. There is no second copy.

## Phases

1. An experiment or a feature may run in phases. Each phase is a question or an intent that serves the implementation's.
2. The record names the phases and their order when the implementation is created, and, as each phase starts, the commit it branched from.
3. A phase is not asked whether it states a forecast. It states one only where the operator gives one without being asked, whatever its implementation stated, and before its work. When its work is complete, ask it the verdict question, with the implementation's three options. A phase without a forecast is not asked.
4. A phase's branch is the implementation's branch, a dot, and the phase's name: `experiment/rule-reduction.flattening`, `feature/worktree/skills.slash-commands`.
5. Git refuses a slash here, because no branch can sit beneath another branch's name.
6. A `worktree/` segment carries into each phase's name.
7. A phase branches from the implementation's branch and concludes into it.
8. Where the phase is concluded with a verdict, it is affirmed, refuted, or inconclusive only on the operator's declaration.
9. An affirmed phase merges back into the implementation's branch.
10. The record carries each phase's verdict and findings.
11. Where the phase is concluded without a verdict, or has no forecast, it concludes Completed, with no verdict, and merges back into the implementation's branch.
12. One phase runs at a time, in the record's order, each from the implementation's branch as the earlier phases left it.
13. A phase's commits reach no other branch.
14. The implementation concludes after its phases, and only then merges to its upstream branch.
15. Merge a concluded phase with `git merge --no-ff`. Squash a phase's commits when the implementation concludes, not when the phase does. Read each phase's commits from the start the record names to the phase's branch. Drop each phase's `--no-ff` merge commit, since its squashed commit takes its place. Before the implementation merges to its upstream branch, rebuild its branch so each merged phase is one squashed commit, in the phases' order.
16. A commit made outside any phase keeps its content and its message, in its place. Its SHA changes. Where the branch was pushed, force-push the rebuilt branch with `--force-with-lease` against the pushed tip, on the operator's selection.
17. The squashed commit's subject summarizes what the phase built, under the commit-message rules. Its body lists the phase's own commit subjects, oldest first, each on its own line after a dash.
18. A refuted or inconclusive phase does not merge, so nothing of it is squashed.
19. Keep a phase's branch until the implementation concludes. Delete it with the implementation's branch.

## The working location

1. Put the working location through the selection interface each time an implementation is started, with no default. `new` does not ask it.
2. Each option states what it creates:

> **Branch only** — Create the branch and switch this working tree to it. At the conclusion this
> working tree switches back.
>
> **Branch and worktree** — Create the branch as `<kind>/worktree/<subject>` and check it out in a
> new worktree: a second working directory at `<path>`. This working tree stays on
> `<upstream branch>`.
>
> **The current branch** — Build it where the working tree already is, creating nothing. There is
> no branch to switch back to and nothing to merge.

3. Choosing the current branch rules out a forecast and a verdict. Work built there states no forecast, concludes Completed, and is not asked the verdict question.
4. The changes of work with a forecast must not reach the branch it deviates from before it is affirmed, and its own branch is what keeps them out.
5. Work without a forecast is the main line.
6. Offer the current branch last, because a first option reads as recommended, and the current branch gives up isolation.
7. The current branch's cost: there is no isolation, partial work sits where others read, and abandoning means reverting rather than deleting a branch.
8. On the current branch, the record still carries the intent, the state, and the confirmations.
9. Place a worktree beside the repository directory, named `<repository-name>-<branch, each slash as a dash>`, as in `slasher-experiment-state-suffix-legibility`.
10. A worktree inside the repository would show as untracked content in the work's own `git status`.
11. Create a branch-only implementation with `git switch -c <branch>`, and a worktree implementation with `git worktree add -b <branch> <path>`, where `-b` is required.
12. Use `git worktree add <path> <branch>` only to add a worktree to work under way, since it fails on a branch that does not exist.
13. Change the location only by adding a worktree.
14. Add one only on one of two triggers: other work arrives that the operator means to work alongside.
15. Or the work is escalated, needing more isolation than it was taken for.
16. Confirm the addition.
17. Add a line to the record, and keep the original.
18. The conclusion follows the location as it then stands.
19. Never collapse a worktree back.

## Participation

1. Put attended or unattended through the selection interface beside the working location, when the implementation is started.
2. Attended is the default.
3. The design-by-efferent attended-or-unattended-is-chosen-when-the-work-is-started rule states why the two sit at one gate, and what changes between them.
4. Record both choices.

## The forecast and the verdict

1. Ask no forecast question when the implementation is created. A forecast is what is expected to happen, stated before the work. The work states one only where the operator gives one without being asked. Write it in the record.
2. Work on the current branch states no forecast.
3. Whether the work states a forecast follows neither the kind nor whether it opens with a question or an intent.
4. At the end, when the work is complete, ask the verdict question of work with a forecast, and of no other work, through the selection interface. Record the answer as a confirmation.
5. Its two options read, in these words and in this order: *Conclude without an operator's verdict*, then *Conclude with an operator's verdict*.
6. Work concluded without a verdict concludes Completed. Work concluded with one concludes Affirmed, Refuted, or Inconclusive, on the operator's declaration. Work without a forecast is not asked. `complete` concludes it Completed, and the operator can conclude it with a verdict word instead.
7. A third option reads *What's a verdict?* Selecting it explains, in a sentence or two, that a verdict is the operator's declaration that the work is Affirmed, Refuted, or Inconclusive, against the forecast stated before the work, and that work without a verdict concludes Completed.
8. Then ask the question again, with the same three options.

## The end

1. Every implementation ends in a declared state, or is suspended, which pauses it.
2. The words are the the-implementations-directory-holds-one-record-per-implementation rule's.
3. Work that reaches a verdict is affirmed only on the operator's explicit declaration.
4. On affirmation, its log is copied into the project log.
5. Where it produced implementation, its branch merges to the upstream branch, after the tests pass.
6. Where no test covers the work, the merge also waits for specific confirmation.
7. Observation-only work's affirmation is the log copy alone.
8. Work that reaches a verdict and will merge brings what master needs to conform to it: every rule its practice needs, and every other change, on its branch before it merges.
9. Work without a verdict merges with no gate, because every commit was verified under the run-the-test-suite-after-changes-before-considering-whether-to-commit rule.
10. The merged result can still break the suite, and that is fixed from there.
11. Work without a verdict has no affirmation.
12. Refuted, inconclusive, abandoned, and superseded work keeps its record, marked with its state, so the attempt and its findings survive.
13. Refuted, inconclusive, abandoned, and superseded work does not merge.
14. Supersede an implementation at any time, without suspending it first.
15. Keep the superseded implementation's branch until the operator confirms its deletion.
16. The two records name each other.
17. A child supersedes its parent by preserving it.
18. The child merges the parent first, taking every commit the parent made after the child branched.
19. The parent is then parked Superseded, and the records name each other.
20. The child takes the parent's upstream.
21. The parent branch is deleted only on confirmation.
22. This is the one supersession that merges the superseded branch.
23. Conclude in the main working tree, on the upstream branch.
24. Under branch only, the working tree switches back.
25. Under a worktree, end the session in the main working tree, never in the removed directory.
26. On the current branch there is nothing to return from.
27. Branch deletion takes one confirmation from the operator, through the selection interface. It covers the worktree removal, the kept phase branches, and the implementation's branch on the remote where it was pushed. Delete the remote branch only after the upstream branch holding the work has been pushed. Do not prompt twice. Delete a squashed phase's branch with `git branch -D`, since git refuses `-d` for it.
28. Remove the worktree first, since git refuses to delete a branch checked out in a worktree.
29. Suspension deletes no branch and removes no worktree.
30. Where the implementation carries an item's work, reconcile the two at the conclusion, before the item takes its concluding state. Read *What happened*, carry to the item any design decision that did not reach it, as a Settled resolution noting that the implementation made it, and add to the item a closing line naming the implementation's concluding state and its path.

## The agent never raises the end of work with a forecast

1. Do not offer to conclude, affirm, refute, or merge one: not as a next step, an option, or a precondition.
2. Report what is settled and what is open, and stop.
3. The length of work with a forecast is the operator's judgment, not readable from the work done.
4. Work without a forecast is not covered, because its completion is ordinary.

## Drift

1. While work with a forecast is open under branch only, watch for main-sequence work starting, and surface it.
2. Offer two recourses through the selection interface: suspend the implementation, where the intent is to stop working it for now, or add a worktree, where the intent is to keep working it alongside.
3. Neither recourse ends the implementation, and the operator's intent decides.
4. The watch rests on the branch name in the status line and on a judgment of whether the work serves the recorded question or intent.
5. The watch is a practice, not a guarantee.
6. Under a worktree there is nothing to watch. The status line's second line names the branch of an implementation that has not concluded, in any worktree.
7. Work without a forecast has no watch, since starting other work during it is ordinary.

# An instruction item holds instructions the agent reads on command

Source: system/foundation/source/an-instruction-item-holds-instructions-the-agent-reads-on-command.md

Trigger: When the operator types `/instructions`, `/instruct`, or `/ir`, or asks for an instruction item to be created, read, listed, or opened

## The item

1. An instruction item is an item tagged `[instruction]`, in `slasher/local/items/`, holding the operator's instructions. Its kind is *Instruction*.
2. It starts Open, becomes Active at its first read, and concludes Completed when the operator says it is done. It takes the other states every item takes.
3. A project may have several. Each command that acts on one names which, and asks through the selection interface where that is not clear.
4. Each instruction is a paragraph, separated from the next by a blank line. The operator writes and changes the item in an editor, then says there are new instructions.
5. A paragraph with no `[read]` mark is a new instruction.
6. Read an instruction item only on a command, never at session start. Act on no instruction until `/instructions read` reads it.

## The commands

1. `/instructions`, alias `/instruct`, takes `new`, `read`, `list`, `open`, and `help`. The operator asking in words for an instruction item to be created, read, listed, or opened does the same as the command.
2. A bare `/instructions`, or `/instructions new [<title>]`, creates an instruction item, `**State:** Open`, `**Tags:** [instruction]`, with no instructions, and its log entry. Given no title, ask for it through the selection interface first.
3. `/instructions read`, shortcut `/ir`, reads the new instructions, as below.
4. `/instructions list` lists every instruction item, whatever its state, oldest first, as `/items` lists items.
5. `/instructions open` opens the item in its default application, as `/open` does.
6. `/instructions help` prints its own help: `/instructions`, its alias, its shortcut, and its subcommands. It is an exception to only a domain's help command taking `help`, as `/commit help` is. The commands are in the ITEMS domain, and `/item help` prints their help too.

## Reading

1. Read the item as it now stands, and find the paragraphs with no `[read]` mark.
2. Mark each `[read]` with the read date, at the paragraph's start, as `[read] [Wed Dec 16 2026]`.
3. Where the item is Open, make it Active, with its log entry.
4. List the new instructions, and confirm your understanding of each with the operator.
5. Ask, through the selection interface, whether to proceed.
6. Once the operator confirms, carry them out unattended, in order.
7. Mark each carried-out paragraph `[completed]` with the date, after `[read]`, as `[read] [Wed Dec 16 2026] [completed] [Wed Dec 16 2026]`.
8. Leave the item Active. The operator concludes it.
9. Where no paragraph is new, say so, and do nothing more.
10. Where the operator declines to proceed, carry out nothing. The `[read]` marks stay.
11. Rewriting the item resets it. Read it as it now stands. An instruction read and not completed that the rewrite removed is dropped, not carried out.
12. A mark changes the item's content, not its state: a `Changed by` footer line, and no log entry.

# An item that sequences work contains no code samples

Source: system/foundation/source/an-item-that-sequences-work-contains-no-code-samples.md

Trigger: When writing or revising an item in slasher/local/items/ that sequences work

1. An item in `slasher/local/items/` that sequences work must never contain code samples, whatever its tags name it.
2. Such a plan contains no code blocks.
3. It contains no literal method bodies.
4. It contains no "write this content" snippets.
5. Describe each step's intent and expected outcome in prose only.
6. Avoid over-prescription. Do not commit up front to specific method names, file names, or other implementation details not yet known or decided.
7. State the goal and the behavior only at the altitude that is genuinely settled.
8. Leave the rest open rather than inventing names to fill the plan.
9. This applies when writing a plan and when revising one.
10. At implementation time, generate code only on the user's explicit instruction.
11. Generate it in the increments the user chooses.

# An unrecorded session writes no record

Source: system/foundation/source/an-unrecorded-session-writes-no-record.md

Trigger: When the operator types `/unrecorded`, or starts or ends an unrecorded session

**Trigger:** When the operator types `/unrecorded`, or starts or ends an unrecorded session

1. A bare `/unrecorded` starts an unrecorded session. It lasts until the session ends, or until `/unrecorded end`.
2. `/unrecorded <instruction>` starts an unrecorded session, carries out the instruction in it, and then ends it. The session ends when the reply that carries out the instruction is done, as `/unrecorded end` ends it.
3. In an unrecorded session, the agent writes no record anywhere: not in the project, and not in the private directory. It still answers and prints every reply.
4. That holds for a record the operator asks for, and for a record a rule asks for.
5. Carry out the instruction after `/unrecorded` in the session, then end it. Where there is none, start the session and wait for the operator's request.
6. `/unrecorded help` prints the help of the UNRECORDED command domain, whose help command `/unrecorded` is.

**As the operator stated it:** An "/unrecorded" command that mirrors "/private", but instead of routing records to the private directory, the records are not written at all.

**As the operator later stated it:** When the "/unrecorded <instruction>" form is used, then unrecorded session ends upon comletion of the instruction

## The agent still answers

1. In an unrecorded session, answer every question and carry out every command, as in any other session.
2. Print every answer, report, list, and result in the reply, as in any other session.
3. A record is a file the agent writes to disk. A reply is not a record, so the session does not withhold it.
4. Only the records named below are not written.

## What is not written

1. An item, of any kind
2. A log entry, including the one the hook writes for a process question. The hook writes none while the session lasts.
3. A journal entry, in the project journal or the private journal
4. A work session record
5. An implementation record
6. A loop record
7. A migration record
8. A brainstorm collection file

## What still changes

1. A file that is not a record changes as the work asks: code, a test, a rule, a local rule, a vocabulary, a README, and a skill.
2. A package set declaration is written, since it decides which rules load.
3. Fetched email is written, since it is data the project receives.
4. A file that is not a record may be committed, on the operator's selection, as usual.

## The session

1. When the session starts, say once that nothing in it will be recorded. Say it again when it ends. A session started with an instruction says both in the one reply.
2. A reply in the session prints no *Record:* line, since it wrote no record.
3. Where the work would change an existing record's content or state, say so, and ask, through the selection interface, whether to end the session first. Do not change the record in the session.
4. Before starting a feature or an experiment, ask, through the selection interface, whether to end the session first. An implementation without its record would be left silently open.
5. Starting a private session ends an unrecorded one, and starting an unrecorded session ends a private one. Records only go one way at a time.

## An unrecorded session times out

1. An unrecorded session times out when 4 minutes pass with no prompt from the operator.
2. The plugin's hook on each prompt keeps the time, in a state file named for the session in `~/.local/state/slasher/unrecorded-sessions/`. `/unrecorded` writes it, each prompt in the session writes its time there, and `/unrecorded end` removes it.
3. Where a prompt comes more than 4 minutes after the last one, the hook tells the agent so. Before anything else, ask the operator, through the selection interface, whether to continue the unrecorded session or end it.
4. The options are **Continue** and **End**. Continue keeps the session, and its 4 minutes count from the prompt that brought the question.
5. End ends the session: delete the state file the hook names, and say that records are written again.
6. The question carries no decision marker.

**Why:** an unrecorded session is for leaving no log entries, work session records, or other records behind. It is not for withholding the agent's answers. Some work is not worth a record, and some should leave none: an exploration the operator will discard, or a question asked only to think aloud. A private session keeps records out of the repository but still writes them. An unrecorded session writes none, so there is nothing to find, move, or delete afterwards.

**How to apply:** on `/unrecorded`, say that nothing will be recorded, and then write no record until the session ends. Answer and print every reply as usual. On `/unrecorded <instruction>`, carry out the instruction, then end the session in the same reply: delete its state file, and say that records are written again. Change files that are not records as the work asks. Ask before a change to an existing record, and before starting a feature or an experiment.

# Anything given to `/private` is recorded only in the private directory

Source: system/foundation/source/anything-given-to-private-is-recorded-only-in-the-private-directory.md

Trigger: When the operator types `/private`, or asks to write, read, or list a private record, or starts or ends a private session

**Trigger:** When the operator types `/private`, or asks to write, read, or list a private record, or starts or ends a private session

1. A private record is a record the operator keeps for a project outside the project's repository. It is not committed with the project.
2. Anything given to `/private` is recorded only in the private directory. Nothing of it is written into the project.
3. A private record is a document, an item, a log entry, or a journal entry. In a private session, it is also a work session record, an implementation record, or a loop record.
4. Its contents are what the operator directs. Write the operator's words, or what the operator asks the agent to write. Add nothing on your own initiative.

**As the operator stated it:** When the "/private <instruction>" form is used, then private session ends upon comletion of the instruction

## The private directory

1. Every private record is under one root, `~/.local/share/slasher/`. Per-machine settings stay under `~/.config/slasher/`, which this root does not share.
2. Each kind has its own directory under the root, and each project has one directory in each kind's directory. The project's directory is named for the project's repository directory.
3. In a git worktree, the project's directory is named for the main repository's directory, not the worktree's. Every worktree of a project and its main checkout use one directory. Read the name from the parent of `git rev-parse --path-format=absolute --git-common-dir`.

| Kind | Directory |
|---|---|
| document | `~/.local/share/slasher/documents/<project>/` |
| item | `~/.local/share/slasher/items/<project>/` |
| log entry | `~/.local/share/slasher/log/<project>/` |
| journal entry | `~/.local/share/slasher/journal/<project>/` |
| work session record | `~/.local/share/slasher/work-sessions/<project>/` |
| implementation record | `~/.local/share/slasher/implementations/<project>/` |
| loop record | `~/.local/share/slasher/loops/<project>/` |

4. One file in a project's directory is one record.
5. No directory has a `<username>` directory. The private directory belongs to one user.
6. A directory may not exist, and its absence is ordinary. Make it when the first record of its kind for that project is written.

## What `/private` records

1. **A file path**, as in `/private notes/pricing.md`: copy that file to the private directory, into the project's documents directory there, with its name and content unchanged. The copy is a private document. The original stays where it is.
2. **`item <words>`**: write a private item.
3. **`log <words>`**: write a private log entry.
4. **`journal <words>`**: write a private journal entry, by the journal package's private-journal-convention, as `/journal private` does.
5. **Nothing**, a bare `/private`: start a private session, and wait for the operator's request.
6. **`session <instruction>`**: start a private session, carry out the instruction in it, and then end it.
7. **`end`**, or **`session end`**: end the private session.
8. **`<instruction>`**, words that are not a subcommand and not a path to an existing file: start a private session, carry out the words as the operator's instruction in it, and then end it, as `session <instruction>` does.

## A private session

1. A bare `/private` starts a private session. It lasts until the session ends, or until `/private end` or `/private session end`.
2. `/private <instruction>`, or `/private session <instruction>`, starts a private session, carries out the instruction in it, and then ends it. The session ends when the reply that carries out the instruction is done: delete its state file, where there is one, and say that records go into the project again. Starting it ends an unrecorded session, as a bare `/private` does, so delete the unrecorded session's state file, where there is one.
3. In a private session, every record the agent writes goes to the private directory, in the directory for its kind, and never into the project. That holds for a record the operator asks for and for a record a rule asks for.
4. A record is a file under `slasher/local/` that a rule tells the agent to write: an item, a log entry, a journal entry, a work session record, an implementation record, or a loop record.
5. Carry out the instruction in the private session, then end it. Where no instruction was typed, or the `/private` was bare, start the private session and wait for the operator's request.
6. When the private session starts, say once that the session's records go to the private directory. Say it again when it ends. A session started with an instruction says both in the one reply.
7. A file that is not a record still changes in the project, as the work asks. Code, a test, a rule, a vocabulary, a README, and a skill are not records.
8. The log-entry hook still writes into the project's log. In a private session, move each entry it writes to the private log directory, before anything is committed.
9. Commit no record written in a private session, and log nothing in the project about the private session.
10. A record that already exists in the project stays there. Do not change its state or its content in a private session. Where the work asks for that change, say so, and ask, through the selection interface, whether to end the private session first.
11. A private session does not reach another session. A record written in another session at the same time goes into the project as usual.

## A private session times out

1. A private session times out when 4 minutes pass with no prompt from the operator.
2. The plugin's hook on each prompt keeps the time. A bare `/private`, or `/private session`, writes the session's state file, in `~/.local/state/slasher/private-sessions/`, named for the session. Each prompt in the private session writes its time there. `/private end`, or `/private session end`, removes the file.
3. Where a prompt comes more than 4 minutes after the last one, the hook tells the agent so. Before anything else, ask the operator, through the selection interface, whether to continue the private session or end it.
4. The options are **Continue** and **End**. Continue keeps the private session, and its 4 minutes count from the prompt that brought the question.
5. End ends the private session: delete the state file the hook names, and say that the session's records go into the project again.
6. Then take up the prompt that brought the question, under what the operator selected.
7. The question carries no decision marker, and nothing about it is logged.

## A private record's shape

1. **A document** keeps the name of the file given. It takes no datetime prefix and no provenance footer.
2. **An item** takes an item's shape: the ISO-8601-UTC prefix, a name with no state, a `**State:**` line, a `**Tags:**` line, and the provenance footer.
3. **A log entry** takes a log entry's shape: the ISO-8601-UTC prefix and a one-line title, with a `**Tags:**` line or a body where it needs one.
4. **A journal entry** takes the shape the private-journal-convention gives it.
5. **A work session record, an implementation record, or a loop record** takes the shape its own rule gives it, with no log entry in the project and no commit.
6. Where a file of that name is already there, ask, through the selection interface, whether to replace it or to use another name.

## Only on the operator's command

1. Write, read, or list a private record only when the operator asks for it. A private session is the operator's request for every record the session writes.
2. `/private read` reads the record the operator names. `/private list` lists the project's private records, of every kind or of the kind named.
3. Do not read a private record at session start.
4. Do not read one to answer a question, unless the operator names it.
5. Do not offer to write a private record, or name the private directory as a place to put something.
6. Log nothing in the project about a private record: not its creation, a change to it, its being read, or its move into the project. This holds where another rule asks for a log entry.
7. A private item takes no log entry in the project when it is written or when its state changes.
8. A private record takes no commit.
9. Whether the private directory is under version control is the operator's decision. Neither ask for it nor forbid it.

## Moving a private record into the project

1. A private record moves into the project only on the operator's command.
2. The operator names where it goes. Where the operator names no place, ask, through the selection interface.
3. Before the move, name the record and its destination, and ask, through the selection interface, whether to move it. The move publishes it to every reader of the repository.
4. Move the file with its content unchanged, and remove it from the private directory.
5. It is then a file of the project. Where it goes under `slasher/local/`, it takes that directory's conventions from then on.
6. A private journal entry moves by the private-journal-convention.
7. Nothing else moves a private record. Do not offer to move one.

## What private does not promise

1. Private means kept out of the project's repository and out of the session-start read, and nothing more.
2. It does not keep a record on the machine. A record the agent writes or reads is plain text in the session. It reaches the model provider, the local transcript, and any hook that is installed.

**Why:** an operator has material about a project that is not for the project's repository: a draft not ready to share, a note about a person, an idea not ready to be seen, or a document from someone else. Kept in the repository, it is committed and read by every reader. Kept anywhere else, the agent cannot find it. One command that records only in a fixed directory per project, read only on command, keeps it at hand without publishing it.

**How to apply:** when the operator types `/private`, record what was given in the project's directory for its kind under `~/.local/share/slasher/`. Do only the act asked for, write nothing into the project, log nothing, and commit nothing. In a private session, write every record there until the session or the private session ends. On `/private <instruction>` or `/private session <instruction>`, carry out the instruction, then end the private session in the same reply.

# Ask-again puts the last question again

Source: system/foundation/source/ask-again-puts-the-last-question-again.md

Trigger: When the operator types `/ask-again` or `/aa`, or asks for the last question again

**Trigger:** When the operator types `/ask-again` or `/aa`, or asks for the last question again

**`/ask-again` puts the last question again, through the selection interface, whether the operator answered it or escaped it.** The operator escapes a question by refusing it, by stopping it to clarify, or by interrupting it. The agent does not put an escaped question again on its own, so `/ask-again` is how the operator asks for it. An answered question is put again so the operator can change the answer. `/aa` is its shortcut alias.

**As the operator stated it:** Ask Again shourtcut

**As the operator later stated it:** Ask again, of a question answered just before the work was interrupted.

**The question is put again as it was asked.** Its text, its options, and their descriptions are the same. A question that carried the decision marker carries it again, so its answer is logged as a process question.

**Where the conversation since has changed a candidate, the question carries the change.** A clarification the operator asked for can show that an option was wrong, or that one was missing. Put the question with the options as they now stand, and say in one sentence what changed.

**A new answer replaces the earlier one.** Where the work has acted on the earlier answer, redo that part of the work from the new answer.

**Where no question has been put, say so, and put nothing.** Do not reach back past the last question to an earlier one.

**Why:** an escaped question is not put again unasked, so that the operator has time to digest it. The operator then needs a short way to say *I am ready, ask me again*. An answer given in haste needs the same short way back. A fixed command keeps that request from being read as something else.

**How to apply:** on `/ask-again` or `/aa`, find the last question, answered or escaped. Put it again through the selection interface, as it was asked, with any change the conversation since has made to its candidates. Where a new answer differs, redo the work that followed the earlier one. Where no question has been put, say so.

# Brainstorming records points as they are said, and organizes them at the end

Source: system/foundation/source/brainstorming-records-points-as-they-are-said-and-organizes-them-at-the-end.md

Trigger: When the operator starts, ends, suspends, or resumes brainstorming (`/brainstorm`)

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

# Content is an implementation without the steps that serve only code

Source: system/foundation/source/content-is-an-implementation-without-the-steps-that-serve-only-code.md

Trigger: When the operator types `/content` or `/contents`, or creates, starts, changes the state of, or concludes a content implementation

**Trigger:** When the operator types `/content` or `/contents`, or creates, starts, changes the state of, or concludes a content implementation

**As the operator stated it:** What kind of features does Slasher need to write content? For example, writing an article for a publication should happen on a branch, but an article isn't a feature or experiment. And not all writing is an article.

**As the operator later stated it:** The kind is content. The command is "/content"

**Content is an implementation whose product is writing**, such as an article, an essay, a lesson, or a page. One kind holds all writing. Its record is titled `Content — <name>` and tagged `[content]`. Its branch is `content/<subject>`, or `content/worktree/<subject>` where it has a worktree. The the-implementations-directory-holds-one-record-per-implementation rule and the an-implementation-runs-on-a-branch-to-a-declared-end rule govern it, except where this rule says otherwise.

**Content keeps what every implementation has.** It has a branch, a record with a state line, a declared end, and the working-location selection. It takes the same state words, the same log entries, and the same confirmations of a worktree and a branch deletion. Where it is created for an item, the item takes Implementation, as for a feature.

**Content leaves out the steps that serve only code, because it is content.** It goes through none of the five hinges, and it has no loop record. It is not asked whether the operator is in the loop. It is not asked for a forecast, and it is not asked the verdict question. This holds whatever the implementation produces. Code written in a content implementation, such as a script that builds a site, goes through none of these steps either.

**As the operator stated it:** They're left out, answering *whether the steps that serve only code are left out because the work is content, or because it produces prose instead of code*. Asked on what basis, the operator selected *Because it is content*.

**Content has no standard phases.** The writer decides the phases of a piece, if any, and adds each one with `/phase new`.

## The command

**`/content` takes these subcommands:** `new`, `start`, `complete`, `defer`, `suspend`, `discontinue`, `obsolete`, `supersede`, `abandon`, `resume`, `status`, `list`, and `help`. Each does for content what the `/feature` subcommand of the same name does for a feature. `/content status` reports as the implementation-status-reports-its-phases-its-state-what-exists-and-what-is-left rule says.

**`/content` has no `new with phases`, and no `affirm`, `refute`, or `inconclusive`.** Content states no forecast and reaches no verdict. `/content complete` concludes it Completed.

**As the operator stated it:** Do not add these to the "/content" command: new with phases; affirm, refute, inconclusive. Include: defer, suspend, discontinue, obsolete, supersede, abandon

**`/contents` and `/content list` list the current content**, as `/features` lists the current features, under the a-printed-list-of-records-is-formatted-as-a-table-or-as-a-list-of-rows rule.

## The review before the merge

**Where the `prose` package is active, `/content complete` offers a review before the merge.** Ask, through the selection interface, whether to review the content, with the options *No review*, first, and *Review*. Where the writer selects *Review*, ask which kind of review, with the options `/prose critique`, `/prose suggest`, and `/prose line-edit`. Then run the review the writer selected, on the content the implementation produced.

**Ordinarily, the merge waits until the writer has accepted or rejected each of the review's suggestions.** The writer can leave the review before every suggestion is settled, and the merge then does not wait on it. A critique makes no suggestion, so the merge waits for nothing after it. Where the writer selects *No review*, conclude the content without one.

**Where the `prose` package is not active, `/content complete` offers no review**, and concludes the content as any implementation without a forecast concludes.

**As the operator stated it:** When it's time for a review, ask the user which type of review. And: Yes ordinarily, but the user can still escape the review. And: Offered by /content complete

**Why:** writing belongs on a branch, with a record and a declared end, as code does. The steps that design code from its use site have nothing to act on in a piece of writing, and a forecast and a verdict do not apply to it. A review takes the place of the tests that a merge of code waits for.

**How to apply:** on `/content`, read the subcommand, and act as `/feature` does for the same subcommand, with the content kind's title, tag, and branch name. Ask only the working location, when the content is started. On `/content complete`, offer the review where `prose` is active, and wait for its suggestions to be settled before the merge, unless the writer leaves the review.

**As the operator stated it:** The "no review" option comes first when concluding content progressions

# Dated artifacts are prefixed with an ISO 8601 UTC datetime, and system rules are not

Source: system/foundation/source/dated-artifacts-are-prefixed-with-an-iso-8601-utc-datetime-and-system-rules-are-not.md

Trigger: When creating and naming a new file under slasher/local/ or a new rule file in a package

## What takes the prefix
1. A dated artifact takes the datetime prefix. A dated artifact is something a project accrues over time, ordered by when it was made.
2. The contemporaneous, historical records under `logs/` take it: the log (`logs/log/`), `logs/loops/`, and `logs/work-sessions/`.
3. The work-artifact directories `items/`, `implementations/`, and `migration/` take it.
4. A Slasher project's own local rules, the ones it adds to its `slasher/local/rules/`, take it. A local rule is a dated decision in that project's history.
5. Prefix every new working-state artifact with the full `YYYY-MM-DDTHH-MM-SSZ-` UTC datetime.
6. Prefix every local rule a project adds the same way.

## Format
1. The prefix is an ISO 8601 datetime normalized to UTC. A dash-separated, lower-case name and `.md` follow it.
2. **Format:** `YYYY-MM-DDTHH-MM-SSZ-<name>.md`. The prefix is the iso-full format in UTC, under the dates-and-times-are-written-in-named-formats rule.
3. Join the date and time with `T`. The trailing `Z` marks UTC.
4. Write the time's colons as dashes, for filesystem safety, as in `2026-07-01T20-40-00Z-some-name.md`.
5. The name is dash-separated and lower-case.
6. The name carries no state.
7. The a-records-file-name-carries-no-state rule says so.

## What takes no prefix
1. System rules do not take the prefix.
2. Name a rule in a distributed package (`foundation`, `language`, `testing`, …) by a dash-separated, lower-case name alone. An example is `write-subject-first-commit-messages.md`, not `2026-…-subject-first-commit-messages.md`.
3. A package's structural files take no prefix. These are `README.md`, `vocabulary.md`, and `install-dependencies.sh`, each named by what it is.
4. A project's own `slasher/local/vocabulary.md` takes no prefix.

# Dates and times are written in named formats

Source: system/foundation/source/dates-and-times-are-written-in-named-formats.md

Trigger: When writing a date or a time into a file, a file name, or a printed list

1. Write every date and time in one of the named formats. A format is named for its form, not for where it is used.
2. Each use takes the format the mapping names. Do not write a date or a time in a form the table does not name.

## The formats

| Name | Form | Example |
|---|---|---|
| **iso-full** | `YYYY-MM-DDTHH-MM-SS` | `2026-11-21T18-01-28` |
| **iso-date-short-time** | `YYYY-MM-DDTHH-MM` | `2026-11-21T18-01` |
| **iso-date** | `YYYY-MM-DD` | `2026-11-21` |
| **date** | `Ddd Mmm D YYYY` | `Sat Nov 21 2026` |
| **short-date** | `Ddd Mmm D` | `Sat Nov 21` |
| **date-time-text** | `Ddd Mmm D YYYY at HH:MM:SS` | `Sat Nov 21 2026 at 18:01:28` |

1. The time is 24-hour. The day of the month takes no leading zero.
2. An ISO format writes the time's colons as dashes.

## The zone

1. An ISO format is written in UTC or local time. A text format, `date`, `short-date`, or `date-time-text`, is written in local time only.
2. A time in UTC ends in `Z`, as `2026-11-22T02-01-28Z`.
3. A time in local time in a text format ends in the zone abbreviation, as `18:01:28 PT`. Write `PT`, not `PST` or `PDT`.
4. A time in local time in an ISO format has no suffix. Never write a numeric offset.
5. A format with no time has no suffix, and names the local day.

## The mapping

| Use | Format | Zone | Example |
|---|---|---|---|
| a dated record's file name prefix | iso-full | UTC | `2026-11-22T02-01-28Z` |
| a journal entry's file name stamp | iso-date-short-time | local | `2026-11-21T18-01` |
| a journal entry's file name stamp, where the writer gives seconds | iso-full | local | `2026-11-21T18-01-28` |
| a journal entry's file name stamp, where the writer gives no time | iso-date | local | `2026-11-21` |
| a provenance footer line | date-time-text | local | `Sat Nov 21 2026 at 18:01:28 PT` |
| a commit's report line | date-time-text | local | `Sat Nov 21 2026 at 18:01:28 PT` |
| a Settled resolution, a confirmation, or a Compression line | iso-date | local | `2026-11-21` |
| a History line | date | local | `Until Sat Nov 21 2026 …` |
| a printed list of records | short-date | local | `Sat Nov 21` |
| an entry's done date in a list | date | local | `Sat Nov 21 2026` |

1. A record's title carries no date.
2. A journal entry carries no datetime line under its title.
3. Add a use to the mapping before writing it. A new form is added to the table first.

## Converting

1. Convert a UTC time to local time with `slasher/system/foundation/format-datetime.sh <format> <prefix>`, never by working it out. `format-datetime.sh short-date 2026-11-22T02-01-28Z` prints `Sat Nov 21`. With no prefix it prints the present moment.
2. When a time carries seconds is the a-time-value-carries-minutes-and-seconds rule's. A value already written keeps its precision.

# Disclosure is the one reason to edit a historical record

Source: system/foundation/source/disclosure-is-the-one-reason-to-edit-a-historical-record.md

Trigger: When about to edit a historical record (a log entry, work session record, implementation record, or completed migration record), or when the operator says a record discloses something it should not

1. A historical record states what was true when it was written.
2. Historical records include log entries, work session records, experiment records, feature records, and completed migration records.
3. Do not revise a historical record to suit a later convention.
4. Do not rename, reformat, or correct a since-replaced term in a historical record.
5. Do not revise it for any other reason a reader might want it to read differently.
6. The one exception is disclosure.
7. Where a record names something that should not have been disclosed, correct it.

## What counts

1. The test is whether the content is the project's to publish, not whether it is wrong.
2. Another party's project, client, or repository, named only incidentally, is not the project's to publish.
3. A path, hostname, or machine layout describing someone's environment rather than the work is not the project's to publish.
4. A credential, key, or token is not the project's to publish, and is a security matter first.
5. Anything the operator says should not be there is not the project's to publish.
6. The operator, not the agent, is the authority on what should not be there. Do not scrub a record on a guess.
7. Judge a record's reach as beyond its repository, since repositories are public and rules are installed on other people's machines.

## Reduce resolution rather than falsify

1. Reduce resolution rather than falsify.
2. Remove the disclosure and keep the record true.
3. Remove only the naming.
4. A record that reached three projects still reads as having reached three.
5. *"Each of the three projects holding it"* is less specific than three names and is not less accurate.
6. Never make the record say something that did not happen.
7. Never delete an increment that ran, change a count, or reattribute work.
8. Where the removal leaves a reader unable to follow what happened, state in the record what class of thing was removed and why.

## What this does not reach

1. The correction does not reach the git history or any component repository the content was published to.
2. Rewriting that history is the operator's decision, not a consequence of this rule.
3. When a correction is made, tell the operator what the edit did and did not accomplish. Say that the git history and any component repository still hold the removed content.
4. Log the edit as a decision, stating that the record was changed after the fact and on what grounds.

# Estimate-confidence gives the agent's confidence of proceeding unattended

Source: system/foundation/source/estimate-confidence-gives-the-agents-confidence-of-proceeding-unattended.md

Trigger: When the operator types `/estimate-confidence` or `/%`, or asks for the agent's confidence of proceeding unattended

**Trigger:** When the operator types `/estimate-confidence` or `/%`, or asks for the agent's confidence of proceeding unattended

**`/estimate-confidence` gives the agent's confidence of concluding the work under way on its own, from where the work stands.** `/%` is its alias. The work is the one the conversation is on, found as `/next?` finds it. Where that is not clear, ask which, through the selection interface. Where no work is under way, say so.

**Give five figures, each the agent's own estimate for this work, made when the command is typed.** Each figure is followed by its fixed sentence, in parentheses:

- Agent's confidence: 55% (how sure the agent is about working alone.)
- Risk of redo: 45% (how likely it is that you will have to redo work the agent does.)
- It'll work: 80% (how sure the agent is that what it builds on its own does what it says.)
- Your approval: 55% (how sure the agent is that it does what you would do: naming, shaping, and deciding things as you would.)
- Attended confidence: 85%

**The figures are worked out as they are where the work starts.** The agent's confidence is estimated directly, and is never higher than the lower of It'll work and Your approval. The risk of redo is 100% minus the agent's confidence, computed and not estimated. The attended confidence is about the It'll work figure, or a little higher. Where the agent's confidence is 70% or lower, end the figures with the line *When the agent's confidence is 70% or lower, intervention is indicated.*

**Below the figures, say what raises It'll work and what lowers Your approval**, each as a short list of what remains in the work. Change nothing. The command reports, and it does not switch the work to unattended or ask whether to.

**Why:** the operator can ask, at any point in the work, how far the agent could be trusted to go on alone, in the same terms the work was started in.

**How to apply:** on `/estimate-confidence` or `/%`, estimate the figures for the rest of the work under way, print them with their sentences, add the warning line where it applies, list what drives the two figures, and stop.

# Implementation status reports its phases, its state, what exists, and what is left

Source: system/foundation/source/implementation-status-reports-its-phases-its-state-what-exists-and-what-is-left.md

Trigger: When the operator types `/feature status`, `/experiment status`, or `/content status`, or asks for the status of a feature, an experiment, or content

**Trigger:** When the operator types `/feature status`, `/experiment status`, or `/content status`, or asks for the status of a feature, an experiment, or content

**`/feature status` and `/experiment status` report the status of one implementation.** A bare `/feature status` reports on the feature the conversation is on. Where that is not clear, it reports on the one feature whose `**State:**` line reads Active. Where no feature is Active, or more than one is, ask which feature is meant, through the selection interface, each Active feature an option where there are any. `/experiment status` does the same for an experiment, and `/content status` for content.

**As the operator stated it:** Add the "status" subcommand to implementations

**`/feature status <feature>` reports on the feature the identifier names**, and `/experiment status <experiment>` on the experiment. An identifier is any of three forms:

- **an ordinal**, of a row in the last list of features, experiments, content, or implementations printed in the session, or the ordinal given when the record was created, as `/feature status pB`, `/feature status B`, or `/feature status #pB`, in either case
- **a datetime prefix**, the record's ISO-8601-UTC filename prefix, as `/feature status 2026-10-02T14-10-05Z`
- **words from the title**, which match the title of one record of the kind, as `/feature status cart payment`

**Where the identifier names no record of the kind, say so, and report nothing.** Where words match more than one record's title, ask which, through the selection interface, each match an option. Where a letter is given and no list of the kind was printed in the session, say so, and report nothing.

**Name the implementation before the report**, by its record's title, so the operator can see which one the identifier named.

**The report gives the phases, then the state, what exists, and what is left.** The phases are what the a-phase-starts-by-stating-its-goal rule prints for a status: the phases in the record's order, the current one emphasized, and the current phase's goal. Without phases, give the question or intent. Then each of the rest is a short list item:

- **State:** the word on its `**State:**` line.
- **What exists:** each thing the implementation's question or intent asks for that now exists on its branch, such as a command, a rule, or a file.
- **What is left:** each thing it asks for that does not exist yet, and any decision it waits on.
- **Ready to conclude:** yes or no, last. Where no, name what stands in the way. An implementation is ready to conclude when its plan is done, its work is committed, the automated suite passes, and its branch merges to its upstream branch without a conflict. An implementation built on the current branch has nothing to merge. For work with a forecast, the line reports these facts only, since the length of that work is the operator's judgment.

**As the operator later stated it:** "/status" invoked on either an item or a progression includes in the output whether it's ready to be concluded

**Read the record, its branch, and the work when the command is typed, never from memory.**

**The report changes nothing.** It writes no record, changes no state, and offers no state change. Concluding the implementation is the operator's to ask for. *Ready to conclude* states a fact, and is not an offer to conclude.

**Why:** `/item status` reports where an item stands. A feature or an experiment is asked about the same way, and its phases are part of where it stands.

**How to apply:** on `/feature status`, `/experiment status`, or `/content status`, find the record from the identifier, or the one the conversation is on, or the one Active record of the kind. Name it, give its phases or its question or intent, then its state, what exists, what is left, and whether it is ready to conclude.

# Item status reports an item's state, what exists, and what is left

Source: system/foundation/source/item-status-reports-an-items-state-what-exists-and-what-is-left.md

Trigger: When the operator types `/item status`, or asks for the status of an item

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

# Next takes the next step of the work under way, and next? names it

Source: system/foundation/source/next-takes-the-next-step-of-the-work-under-way.md

Trigger: When the operator types `/next`, `/next`, or `/next?`, or asks what is next

1. `/next?` asks what the next step is, as the operator asking *What's next?* would. `/next` takes it, as the operator saying *proceed* would. `/proceed` is an alias of `/next`.
2. The work under way is any work with steps still to take: a plan's unchecked tasks, an implementation's phases, an outcome's design hinges, a list of steps the agent gave, a procedure part done. Interrupted work is still under way, and `/next` resumes it where it stopped. The next step is the first not yet taken.
3. On `/next?`, name the next step, or the step where interrupted work stopped, and what it would do, in a sentence or two, and do not take it.
4. On `/next`, take the next step and nothing beyond it, then stop. Where the agent is suggesting an action, one its last response offered, that action is the next step.
5. Follow the work the conversation is on. Where that is not clear, ask which, through the selection interface. Where no work is under way, say so.
6. `/next` does not stand in for a decision or declaration a rule leaves to the operator, such as affirming an experiment, committing on `master`, or deleting a branch. It brings the step to that decision, and asks it as the step's rule says.

# Package refresh and install run foundation's scripts

Source: system/foundation/source/package-refresh-and-install-run-foundations-scripts.md

Trigger: When the operator asks to refresh or install Slasher's packages, as with `/packages update`, `/package update`, or `/package install`

1. `/packages update [<package>...]` refreshes the installed packages from their repositories. Run foundation's `update-packages.sh` with the packages named, or none for every one. Report each package that moved and its changed rule files, as the script prints them. It rewrites `slasher/SLASHER.md` from the installed foundation, and says where `AGENTS.md` lacks the line `@slasher/SLASHER.md`. It runs the pulled installer's migrations, which ask nothing, reports what they changed, and leaves their changes uncommitted, for the operator to commit with the update.
2. `/package install` installs Slasher into the project the session is in. Run foundation's `install.sh` from that project's root. The installer asks before changing a file the project already has.
3. Act only on the project the session is in. Refreshing or installing in another project is the operator's to ask for there.
4. Never run `/package install` in the Slasher authoring source, whose root `AGENTS.md` it would change, and where it would write a Slasher project's bootstrap.
5. Say that a refreshed or installed rule is read at the next load of the rules: a session restart, or `load rules`.
6. Pass on what each script reports. Do not guess at the work it does.
7. `/package update <package>` refreshes one package the same way. With no package named, ask which, through the selection interface, from the packages installed. With more than one named, it is `/packages update` with those names.
8. Write `/packages update` wherever more than one package is updated, as in instructions to users. Write `/package update` only for one.

# Packages lists the installed packages

Source: system/foundation/source/packages-lists-the-installed-packages.md

Trigger: When the operator types `/packages`, or asks which packages are installed

**Trigger:** When the operator types `/packages`, or asks which packages are installed

**`/packages` lists every package installed in `slasher/system/`, one row each.** `foundation` comes first, since it defines the system, and the others follow by name. A package is a directory there that holds a `README.md`. Where the project has no `slasher/` directory, as in the Slasher authoring source, read `system/` instead.

**Each row is the package's name, its state, and what it is.** The state is *Active* or *Deactivated*, as the latest package set declaration records it, per the a-project-declares-which-installed-packages-are-active rule. Where no set is declared, every package is Active. What it is is the first line of prose in the package's `README.md`, below its title, cut to its first sentence.

**As the operator stated it:** "/packages" command

**Below the table, name the package set, as `package set: default`.** Where no set is declared, print nothing below the table.

**`/packages update [<package>...]` updates many packages.** It refreshes the packages named, or every installed package, under the package-refresh-and-install-run-foundations-scripts rule. `/package update <package>` updates one.

**`/packages` is a command domain of its own, and `/packages help` prints its help.** The help lists `/packages`, `/packages update`, and `/packages <package>`. `/package help` does not list them.

## One package

**`/packages <package>` acts on one installed package.** Where an act follows the name, carry it out. Where none does, show the package's row from the table, then ask which act is meant, through the selection interface, with the acts the package can take now:

- **update** — `/package update <package>`: refresh it from its repository, under the package-refresh-and-install-run-foundations-scripts rule.
- **deactivate** — `/package deactivate <package>`, offered only where the package is Active.
- **activate** — `/package activate <package>`, offered only where the package is Deactivated.

**Activating or deactivating writes a new package set declaration**, under the a-project-declares-which-installed-packages-are-active rule, and takes effect at the next session. An act the package cannot take now, such as `activate` for an Active package, changes nothing, and the command says so.

**Where the name is not an installed package, say so, and act on nothing.** Do not install it. Installing is `/install`.

## Reading

**Read the packages and the declaration when the command is typed, never from memory.** A package installed during the session is listed, whether its rules were read or not.

**Why:** the operator asks what is installed, and what each package does, without opening each README. `/package-set` answers which are active, and `/packages` answers what each one is.

**How to apply:** on `/packages`, read the package directories and the latest package set declaration. Print a table of name, state, and the README's first sentence, `foundation` first, then the package set's name below it where one is declared. On `/packages <package>`, carry out the act named, or ask which, offering only the acts the package can take now.

# `/priorities` and `/priority` act on the Priorities list

Source: system/foundation/source/priorities-and-priority-act-on-the-priorities-list.md

Trigger: When the operator types `/priorities`, `/ps`, or `/priority`

**Trigger:** When the operator types `/priorities`, `/ps`, or `/priority`

**As the operator stated it:** A priorities and priority management tool for the foundation package that is copied from the system project. If there is no list called "Priorities", then create one, and record which file it is so that the priorities commands can work on it. If there is a priorities list, then prompt the user whether to use it, or to create a new one. If there are already many priorities lists, then ask the user which is the one to use with the priorities commands, or whether to create a new one.

**As the operator later stated it:** It creates an individual priority. A bare "/priority" with non-subcommand text does the same. If there is no underlying priorities item, then one is created.

**As the operator later stated it:** A tag is prefered, but I don't know whether [priorities] is specific enough. Asked which tag, the operator selected `[priorities-list]`.

**As the operator later stated it:** A priorities list is not created when querying priorities and no backing list exists. In that case, the user is told that there are no recorded priorities.

**`/priorities` prints the Priorities list, and `/priority` changes it, without the list being named.** The Priorities list is the list that carries the tag `[priorities-list]` beside `[list]`. One list in a project carries it. Each subcommand does what the `/list` subcommand of the same name does, under the a-list-is-an-item-that-holds-entries-in-priority-order rule, with the Priorities list as the current list.

## The commands

- **`/priorities`** prints the Priorities list's entries, as `/list` prints a list, and leaves out the Completed section. **`/ps`** is its shortcut alias.
- **`/priority add <title> [at <n>]`** adds an entry, at the bottom or at position *n*. **`/priority new <title> [at <n>]`** does the same.
- **`/priority <title>`**, where the first word is no subcommand, adds the words as an entry at the bottom, as `add` does, and asks nothing.
- **`/priority move <n> to <m>`** moves entry *n* to position *m*.
- **`/priority top <n>`** moves entry *n* to position 1.
- **`/priority link <n> <record>`** gives entry *n* the path of the record the words name.
- **`/priority complete <n> [<date>]`** moves entry *n* to the Completed section, with the date given, or today's.
- A bare **`/priority`** prints the Priorities list, as `/priorities` does.
- **`/priority help`** prints the PRIORITY help. `/priorities help` and `/ps help` say that the command takes no `help`, name `/priority help`, and do nothing more.

**After each change, print the Priorities list as it now stands**, as the list rule says.

## Finding the Priorities list

Before acting, find the list, in this order:

1. Where a list carries `[priorities-list]`, use it, and ask nothing.
2. Where no list is titled *Priorities*, a query creates nothing. It prints *There are no recorded priorities.*, and does nothing more. A command that changes the list creates one: an item titled `# Priorities`, `**State:** Open`, `**Tags:** [list] [priorities-list]`, with no entries, and its log entry. Then carry out the command.
3. Where one list is titled *Priorities* and carries no `[priorities-list]` tag, ask through the selection interface whether to use it or to create a new one. Add the tag to the list selected, or create one as step 2 says. A query asks whether to use it or not, and offers no new list.
4. Where more than one list is titled *Priorities*, ask through the selection interface which to use, with each list an option, named by its title and its file name prefix, and *Create a new list* beside them. Add the tag to the list selected, or create one as step 2 says. A query offers *None of these* in place of *Create a new list*.
5. Where the operator declines every list a query offers, print *There are no recorded priorities.*, and add no tag.

**A query is `/priorities`, `/ps`, or a bare `/priority`.** It prints the list and changes nothing, so it does not create the list it would print. Every other `/priority` subcommand changes the list.

**A list's title is matched without regard to case.** A list concluded, or in any state but Open and Active, is not matched.

**Adding the tag is a change to the list's content, not to its state.** It takes a `Changed by` line in the list's footer and no log entry.

**Why:** a project keeps one list of what matters most, and the operator works with it often. Naming the list on each command adds a step that carries nothing. The tag is in the list itself and is committed with it, so the record of which list the commands use needs no path or setting kept anywhere else. `[priorities-list]` names the list's role, and cannot be read as a topic, as `[priorities]` could on an item about priorities.

**How to apply:** on `/priorities`, `/ps`, or `/priority`, find the Priorities list by its tag, or as the steps above say, then act on it as the `/list` subcommand of the same name does. Where a query finds no list, say that there are no recorded priorities, and create none.

# Projects lists the registry, and carries out an instruction in another project

Source: system/foundation/source/projects-lists-the-registry-and-carries-out-an-instruction-in-another-project.md

Trigger: When the operator asks for the Slasher projects on this machine, or asks for an instruction to be carried out in another project, as with `/projects`, `/projects -workspace`, `/workspace`, `/system`, `/projects -system`, `/slasher-home`, `/projects -slasher-home`, or `/projects <name>`

1. `/projects` lists the Slasher projects registered on this machine, from within any project. Run foundation's `list-projects.sh`, which reads `~/.config/slasher/projects.toml` and, in a workspace, the workspace list, and print its report. Where there is no list, say so.
2. `/projects -workspace <instruction>`, `/projects -system <instruction>`, `/projects -slasher-home <instruction>`, and `/projects <name> <instruction>` carry out the instruction in the workspace project, the machine's system project, the Slasher home directory, which holds the development version of Slasher, or the registered project with that name. `/workspace <instruction>` is an alias of `/projects -workspace <instruction>`, `/system <instruction>` of `/projects -system <instruction>`, and `/slasher-home <instruction>` of `/projects -slasher-home <instruction>`.
3. Resolve the target from the current project's root with `slasher/system/foundation/resolve-project.sh -workspace`, `-system`, `-slasher-home`, or `<name>`, or `system/foundation/resolve-project.sh` where there is no `slasher/` directory. It prints the target's root.
4. Where the script fails, report its message and do nothing more. It fails where `slasher.toml` or `system-project.toml` is missing, where `~/.config/slasher/slasher-home.toml` declares no Slasher home directory, and where no registered project, or more than one, has the name. On a machine that declares no Slasher home directory, `-slasher-home` does not resolve to a project.
5. Before acting, run the target's loader from the target's root: `slasher/system/foundation/load-rules.sh`, or `system/foundation/load-rules.sh` where the target has no `slasher/` directory. Follow the rules it prints for the act.
6. Carry out the instruction under the target's root, by the target's conventions. Report what was done and where.
7. A commit in the target waits for the operator's selection, whatever the current project allows.
8. With a target and no instruction, print the target's root, and act on nothing.
9. The registry, `slasher.toml`, `system-project.toml`, and `slasher-home.toml` are per-machine and stay outside every repository. Do not change them or the workspace list. Write no project's name into the project the session is in.
10. The workspace list is `projects.toml` in the workspace project's local directory. It is the one list inside a repository. Read it where `slasher.toml`, in the shared parent directory of a project and its workspace project, names a workspace project. It is added to the registry, and a project in both is listed once.
11. A workspace entry holds only a relative path, read from the directory that holds `slasher.toml`. Settings stay in the registry. `list-projects.sh` refuses any other entry, an absolute path, or a path that starts with `~`, and names its line.
12. The workspace list names a project because it is in the workspace, not because it installed the workspace project.

# Pros and cons gives each option of the last question with its pros and cons

Source: system/foundation/source/pros-and-cons-gives-each-option-of-the-last-question-with-its-pros-and-cons.md

Trigger: When the operator types `/pros-and-cons` or `/??`, or asks for the pros and cons of the last question's options

**Trigger:** When the operator types `/pros-and-cons` or `/??`, or asks for the pros and cons of the last question's options

**`/pros-and-cons` gives each option of the last question with its pros and cons.** The last question is the one the agent last put through the selection interface, answered or escaped. `/??` is its shortcut alias, and does exactly what it does. It is in the PROCESS command domain, so `/pros-and-cons help` says that the command takes no `help`, and names `/process help`.

**As the operator stated it:** A Pros and Cons command that refers to the last question. It pairs with ask-again.

**The answer leads with the trade between the options, in a sentence or two.** It says what one option gains and the other gives up, in plain words. Then each option follows under its label, as the question showed it, with a **Pros** list and a **Cons** list.

**Each pro and each con is a fact about what the option does or causes.** It could be false, and it names a concrete effect, such as a file changed, a case caught or missed, or work the operator must do. It is not a judgment of the option, such as *simpler* or *cleaner*, where the fact behind the judgment can be given instead. Give the cons as plainly as the pros. An option that is the agent's recommendation gets no softer cons.

**Words after the command say what the operator wants weighed.** `/pros-and-cons the printed list` weighs that option first. Answer those words first, then give the rest.

**Where the last question held several questions, give each one's options**, each under its own question. Where no question has been put, say so, and give nothing.

**The command does not put the question again.** It answers, and stops. `/ask-again` puts the question again, once the operator has weighed it. The two are used together: escape the question, read its pros and cons, then `/ask-again`.

**Why:** a question asks the operator to decide between options whose effects the option's description can only name. The operator who cannot decide needs to see what each option gains and gives up, not the agent's account of the question or its preference. Facts the operator can check let the operator decide, where a recommendation asks the operator to defer.

**How to apply:** on `/pros-and-cons` or `/??`, find the last question. Lead with the trade between its options. Then give each option's pros and cons as lists of facts, answering any words typed after the command first. Put nothing again, and stop.

# `/ready?` says whether a record is ready to implement

Source: system/foundation/source/ready-says-whether-a-record-is-ready-to-implement.md

Trigger: When the operator types `/ready?` or `/r?`, or asks whether a record is ready to implement

1. `/ready? <record>`, or the operator asking whether a record is ready to implement, answers whether an item or an implementation record is ready to implement. `/r?` is its shortcut alias. `/r` is not: it stays the `prose` package's `/prose reject`.
2. Name the record as `/work-status` does: its row in the last printed list, its datetime, or words from its title. A bare `/ready?` asks which record, through the selection interface, every time, with each current item and implementation an option. It does not take the record the conversation is on.
3. A record is ready only where every detail is a Settled resolution, defaults included. A detail the work would decide, or a default not stated, is open. A detail the intent states or a rule settles is not. The test is whether the work could start without asking the operator anything.
4. A yes answers *Ready to implement.*, then asks, through the selection interface, whether to start the work, by the `start` of the item or implementation, as its own rule says. A decline starts nothing.
5. A no answers *Not ready to implement.*, then the open questions as a numbered list, each one line naming the detail and why the work cannot settle it alone.
6. After a no, put each open question through the selection interface. Record each answer as a dated Settled resolution with its log entry. Where the operator escapes one, the later ones wait, as the selection rule says.
7. Once the answers are recorded, check the record again. Answer *Ready to implement.* with the offer to start, or *Not ready to implement.* with what is still open.
8. A record not meant to be implemented, such as a note, a design, a list, or a concluded record, answers *<record> is not implemented: it is a <kind>.*, as *it is a note*. Ask nothing after it.
9. `/ready?` is in the PROCESS domain, beside `/next?`, and `/process help` prints its help. `/ready? help` and `/r? help` say the command takes no `help`, name `/process help`, and do nothing more.

# Record a rule's authorship in a provenance footer

Source: system/foundation/source/record-a-rules-authorship-in-a-provenance-footer.md

Trigger: When authoring a new rule file or changing an existing one

1. Every rule file ends with a provenance footer. It records who authored the rule and when, and who has changed it since.
2. The footer sits at the end of the file, after the rule's content, below a `---` divider:

```
---

Authored by <name> on <datetime>
```

3. Each change appends a line. The footer is a running history, never rewritten:

```
---

Authored by <name> on <datetime>
Changed by <name> on <datetime>
Changed by <other name> on <datetime>
```

4. The datetime is human-readable local time, formatted `Mon Jan 1 2026 at 15:45:12 PT`.
5. It gives day-of-week, month, day, year, then the time as 24-hour hours, minutes, and seconds, and a timezone abbreviation. It carries no AM/PM. It is the date-time-text format in local time, under the dates-and-times-are-written-in-named-formats rule.
6. The time is in the author's local time.
7. The time carries minutes and seconds, per the a-time-value-carries-minutes-and-seconds rule.
8. The footer does not use the ISO-8601-UTC filename-prefix form.
9. The Authored line names the original author and when the rule was first written.
10. A Changed line is appended each time the rule is edited, oldest first.
11. Never rewrite or remove an earlier line.
12. Earlier lines keep the form they were written in. Lines written at hour resolution stay at hour resolution.
13. Only new lines take the full time. Both forms may coexist in one footer. Lines written in the 12-hour form keep it beside new 24-hour lines.
14. The name is the contributor's name, as in their git identity.
15. When authoring a new rule, end it with a `---` divider.
16. Below the divider, add an `Authored by <name> on <local datetime>` line.
17. When changing an existing rule, append a `Changed by <name> on <local datetime>` line to its footer.

# Rules may establish a mindset rather than a mechanic

Source: system/foundation/source/rules-may-establish-a-mindset-rather-than-a-mechanic.md

Trigger: When writing or changing a rule file

1. A rule's package names the surface it acts on, such as words, commits, tests, or code. It does not name the purpose the rule serves.
2. Many rules exist to establish a mental stance, a way of thinking about the code and the work, rather than to standardize a mechanic.
3. Purpose is not confined to category. Rules in different packages can serve the same purpose.
4. A rule's real justification is often not visible from its package.
5. Terminology rules are the purest case. Each is an X-not-Y substitution (controls-not-factories, name-concepts-literally-not-by-analogy-code-or-jargon rule) that swaps a word to swap the concept it installs.
6. Terminology rules do not change what the code does.
7. The same purpose recurs under other packages through other levers. The `git` subject-first commit-message rule is a mindset rule reached through grammar (passive voice, indicative mood).
8. That rule states what changed about the code, not what the operator did, because centering the operator reinforces anthropocentrism.
9. A rule's reach can exceed the artifact. The no-slang rule extends to conversation with the user, because the mindset it preserves lives in the person.
10. When writing or evaluating a rule, first ask *"what stance does this establish?"*. Do not ask only *"what does it standardize?"*.
11. Place a rule in a package by the surface it acts on.
12. State the rule's purpose, the mindset, in its body.
13. Cross-reference sibling rules that establish the same stance through a different lever, including rules in other packages.
14. When two rules seem to conflict, reconcile them at the level of purpose, not surface.
15. Do not treat package membership as the whole of a rule's meaning.
16. Judge a stance-establishing rule by the mindset it produces, not by surface conformance.
17. A rule that is technically obeyed while the intended stance is absent has failed.

# The harness announces Slasher's installation, and the agent never prints the notice

Source: system/foundation/source/the-harness-announces-slashers-installation-and-the-agent-never-prints-the-notice.md

Trigger: When changing the session-start notice, the startup display, the status line, or their hooks or scripts

1. The harness announces Slasher, through three surfaces it renders.
2. The agent prints no notice, at session start or at any other time.
3. An agent-printed copy would only duplicate the harness's.
4. The agent prints two things at the start, because each needs markdown: the package set stanza, where a project shows one, and the command domain table, at the end of the session-start read.

## The session-start notice

1. The Slasher plugin's `SessionStart` hook runs `slasher/system/foundation/session-start.sh`, which reads the package directories on disk and emits the notice:

```
Slasher installed at slasher/system/ — 5 packages: foundation, language, testing, design-by-efferent, git
```

2. The install line enumerates what is on disk.
3. A directory carrying a `README.md` is a package, which tells a grouped package from the grouping directory above it.
4. Nothing prints a fixed list.
5. The notice reports the install and nothing more. It names no experiment or feature. The status line's second line shows one that has not concluded, and `/current` lists every one.
6. The notice has no close of its own. It ends with what it reports. The startup display's load line, after it in the same message, says when the rules load and that `/load` loads them now. It is left out where Claude Code was started with `/load`.
7. Something the operator types is required in any case, since the agent produces nothing until the operator speaks.
8. This gives up a contentless foil word whose only effect came through the hook's channel. So that channel is no longer testable from ordinary use.
9. The trade of observability for legibility is deliberate.
10. The notice says `installed`, never `loaded`.
11. A hook runs before the session. It can observe that the packages are on disk and the configuration is live, and not that any rule was read.
12. The read instruction describes what the session does next, and reports no read.
13. Call it the session-start notice, not the load notice.
14. The status line reports the system active, a claim about the configuration rather than the agent.
15. The notice is plain text. The harness renders `systemMessage` literally, so markup reaches the operator as punctuation.
16. The notice carries no mark of its own. The startup display, which holds it, leads the same message, taken from `startup-display.sh message` (see the the-startup-display-prints-as-the-session-starts rule).
17. Put no quotation marks, and no lone backslash, in anything the hook emits.
18. `printf` interpolates the notice and the instruction into a JSON string with no escaping.
19. A double quote ends the string, and a lone backslash begins an invalid escape.
20. Either way the harness fails to parse the output, and the notice disappears with no error.
21. After a compaction, one line stands in place of the startup display and the notice: `Context compacted. Slasher is reloading its rules.` It says what the session does next, and reports no read.

## The read instruction

1. The same hook carries the read instruction to the agent on a separate channel.
2. The notice goes in `systemMessage`, for the operator.
3. The instruction goes in `hookSpecificOutput.additionalContext`, which reaches the agent and is never displayed.
4. They are different texts for different readers.
5. The read is unconditional. The apparent size of the first request is not a reason to defer it.
6. A session opened with a one-line request once skipped the read. It grew into rule edits and publishes governed by rules never read.
7. The hook carries the whole instruction, as the following points state.
8. The instruction tells the agent to run `foundation/load-rules.sh` in one command and read its whole output. The loader's output is the read, so no rule file is read one by one.
9. The loader prints each package's `rules-pre-loaded.md` and `vocabulary.md`, `foundation/` first, then the local rules, the project's vocabulary, and the journal. It leaves out each package's `source/` and `README.md`.
10. Its ON DEMAND section lists the rules it does not print, each with its trigger and the command that loads it. When the trigger's act comes up, the agent runs that command and follows the rule before acting.
11. Name `local/rules/` and `local/vocabulary.md` whether or not each exists, and say that the absence of either is ordinary, not an error. Never name `local/` as a whole.
12. Name the other working directories, as not read as binding rules at session start.
13. Do not print the startup display.
14. Print no package count.
15. Then wait for the operator's request.
16. After a compaction, the instruction opens by saying the rules now survive only as the compaction's summary, and that the loader is to be run again before the next act. The hook reads the event's source from its input. A start, a resume, and a clear get the instruction unchanged.
17. The instruction carries the core rules after it, the rules `foundation/core-rules` names, each as the loader prints it, under a line saying they hold before the read, which still runs in full. The core holds only the rules that shape the first answer, so the whole of what the hook gives the agent stays within 10,000 characters, the most a hook can give. The hook escapes their quotation marks and backslashes.
18. `load rules` asks for exactly that read and nothing more. The startup display's load line names `/load`, and the instruction names both. `/load`, its skill, typed `/load` or `/slasher:load`, is the same command. It follows the instruction `session-start.sh instruction` prints, the one text both follow.
19. This rule does not restate the directory list.
20. `session-start.sh` is the only place the list is enumerated, since a second copy drifted once.
21. The mark's art is not carried on this channel, and is not written into this hook's script. `startup-display.sh` reads it from the the-startup-display-prints-as-the-session-starts rule and escapes it.
22. Nothing verifies the read. The hook cannot observe what the agent does.
23. The instruction removes one excuse: an instruction buried in a file the agent may not open.
24. Instructing is not vouching: the notice still reports nothing about whether the agent read the rules.
25. The work honoring the rules is the verification.

## The status line

1. `slasher/system/foundation/statusline.sh` keeps the system's presence on screen all session:

```
slasher · master :: Slasher
slasher · master · uncommitted changes · untracked files · unpushed commits :: Slasher
```

2. The repository name leads, in bold. The bold is a terminal escape sequence the harness passes through.
3. The bold repository name is the only emphasis on the line.
4. A middle dot separates the operator's segments.
5. The Slasher segment trails after a double colon, which separates and does nothing else. So the segment reads as an annotation on the line.
6. The Slasher segment is one word, with no package count.
7. Presence is read from disk, by the same README test the notice uses.
8. The detail is the status report's (see the a-status-report-prints-a-fixed-whole-project-report rule).
9. `uncommitted changes` appears only when there is a modified tracked file, a staged change, or an untracked file that is not ignored.
10. It is words, not a mark like `master*`.
11. `untracked files` names the case whose remedy differs: add or ignore, not commit.
12. An untracked file raises both segments, deliberately, so `uncommitted changes` alone answers whether anything is uncommitted.
13. Segments that can show together are named in words that read distinctly.
14. `unpushed commits` appears when committed work exists only in this working copy. It carries no count and never reaches the network.
15. It compares against the remote-tracking ref, so it reflects the last fetch.
16. A branch with no upstream reports nothing, since unpushed is relative to an upstream.
17. An upstream missing by accident is a different fact, and is deliberately not folded into this segment.
18. Where a feature or an experiment is Open, Active, or Suspended, a second line shows its branch, or the branch of its phase under way, as `feature/receipt.tax-line`. `slasher/system/foundation/current-implementation.sh` finds it, in this repository's arrangement or an installed project's.
19. A phase is under way where its branch exists, and its commits count as work on its implementation. Where more than one implementation is current, show the one whose branch, or a phase's branch, has the latest commit.
20. Where none is current, print no second line.

## The startup display

1. As the session starts, the display's session-start part frames the notice's message: the title and the copyright and license ahead of it, and the load line after it, last, read from the the-startup-display-prints-as-the-session-starts rule.
2. On every prompt, the plugin's `UserPromptSubmit` hook runs `slasher/system/foundation/startup-display.sh`, which prints the loading part, the loading line and then the figure, on the session's first prompt only.
3. The first prompt is when the read starts, whatever the prompt is.
4. The agent does not print it.

## Wiring

1. The committed Slasher plugin, `.claude/skills/slasher/`, wires the notice and the display through its `SessionStart` and `UserPromptSubmit` hooks.
2. A committed `.claude/settings.json` wires the status line, since a plugin cannot set the main status line.
3. `install.sh` assembles the plugin and places `.claude/settings.json` in a Slasher project.
4. `install.sh` warns when git ignores `.claude/settings.json` or the plugin and the file is not tracked, and prints how to correct it.
5. The fix is `.claude/*` with `!.claude/settings.json` and `!.claude/skills/`, since git cannot re-include a file inside an excluded directory.
6. The fix keeps `.claude/settings.local.json` ignored.
7. A project-level `statusLine` replaces the operator's own, so the script renders the directory and branch too.
8. `install.sh` never merges into an existing `.claude/settings.json`. It prints the block, or the hook entries to remove where the file still runs the session-start scripts, and leaves the decision to the operator.

## There is no opt-out

1. These surfaces exist so that a system read every session says so.
2. The read instruction is emitted every session. Quieting a display never disables the mechanism that carries it.
3. Add no opt-out, such as a variable that quiets these surfaces.

## What this costs

1. The mechanism works only where a harness loads a plugin from `.claude/skills/` and reads `.claude/settings.json`.
2. Elsewhere the system loads through the bootstrap in `slasher/SLASHER.md`, which the project's `AGENTS.md` imports, silently.
3. A setting that disables hooks silences it too.
4. A newly placed plugin or `.claude/settings.json` may not take effect until the harness reloads.

# The implementations directory holds one record per implementation

Source: system/foundation/source/the-implementations-directory-holds-one-record-per-implementation.md

Trigger: When creating or starting an experiment, a feature, or content, or writing or changing an implementation record

1. `slasher/local/implementations/` holds implementation records, one file per implementation.
2. A record carries how the implementation started, where it is being worked, and what became of it.
3. An implementation is a bounded unit of work with a lifecycle.
4. The record is a persisted, dated artifact, kept after the implementation concludes.
5. An experiment is tagged `[experiment]`, a feature `[feature]`, and a piece of writing, called content, `[content]`. An implementation created directly, with no kind, is tagged `[implementation]`. These are ordinary square-bracket tags (see the a-record-may-be-categorized-with-square-bracket-tags rule).
6. The tags name what the work is. No rule reads them to decide how the work runs, except `[content]`. Content leaves out the steps that serve only code, as the content-is-an-implementation-without-the-steps-that-serve-only-code rule says.
7. Any kind opens with a question or an intent, whichever the work has.
8. No forecast question is asked. The work states a forecast only where the operator gives one without being asked.
9. Whether the work reaches a verdict is asked at the end, of work with a forecast only, and recorded as a confirmation. The lifecycle reads both. Neither follows from the kind, or from whether the work opens with a question or an intent.

## The record

1. Open with the **Question** or the **Intent**.
2. Then give the setup: a `**State:**` line, the upstream branch it merges into, the implementation branch, its base, the working location chosen when the implementation is started, and the forecast where the operator gives one. Add whether it reaches a verdict at the end.
3. The upstream branch is `master` or another topic branch.
4. The setup also includes a `**Tags:**` line carrying `[experiment]`, `[feature]`, `[content]`, or `[implementation]`.
5. Work with a forecast states it, what is expected to happen, before the work.
6. As the work proceeds, it records what actually happened against the forecast.
7. It then records the findings and any post-hoc misses, including outcomes the forecast did not account for.
8. Work without a forecast records no comparison against one, and no findings or misses. It concludes Completed, unless the operator concludes it with a verdict word.
9. Every record carries the confirmations the lifecycle required, so the work's authority is auditable.
10. Every record carries these: the working-location selection and the attended-or-unattended selection, each at the implementation's start, and the verdict selection at the end where the work has a forecast.
11. Every record also carries these: adding a worktree to work already under way, and branch deletion with worktree removal.
12. Work that reaches a verdict also records the affirmation declaration, concluding a superseded implementation, and merging untested code.
13. Where the implementation carries an item's work, it holds how the work went: the plan, the location, participation, confirmations, checks, tests, and the means of building and checking. A design decision goes on the item, even when made during the implementation. *What happened* names it in a line, points to the item, and says what was redone where it changes work already on the branch. Each fact is written in one place.

## The state

1. The state sits on a canonical `**State:**` line carrying one word and nothing else, for example `- **State:** Suspended`.
2. Write the line with the record, as `Open`, and change it as the record reaches another word.
3. That line is the only authoritative statement of the state.
4. The state words may appear freely in the record's prose. Nothing else in the file is read as the state.
5. `Active` is the in-progress state, as it is for an item.
6. A record without a line is a defect. Absence is not a state.
7. Do not invent a state word.
8. `new` writes the record `Open`, and creates no branch. An `Open` record names no implementation branch, base, or working location. `start` makes it `Active` and creates the branch. Where no implementation is in place, `start` creates the record and the branch, and writes the record `Active`.
9. The filename carries no state (see the a-records-file-name-carries-no-state rule).
10. The state words every implementation takes are these.
    - **Open**: the record and the branch exist, and the work has not started.
    - **Active**: the work is in progress.
    - **Deferred**: kept to do later, with no one working toward it.
    - **Suspended**: paused, not ended.
    - **Discontinued**: stopped, with no plan to do it. It is not current work: the list of current work and the status line leave it out. What it recorded may be merged.
    - **Obsolete**: it lost its relevance over time, with no one deciding.
    - **Superseded**: replaced by another implementation. Each of the two records names its counterpart. Supersede at any time, without suspending first.
    - **Abandoned**: dropped before concluding, by decision. It is not merged, and the record is kept.
11. The concluding words are these, and any implementation takes any of them, whether or not it has a forecast.
    - **Completed**: integrated into the upstream branch. It is the ordinary conclusion.
    - **Affirmed**: the question held, or the intent was met, as forecast where there is one. The operator declares it.
    - **Refuted**: the question was disproven, or the intent was not met.
    - **Inconclusive**: it ran and gave no clear verdict either way.
12. The operator concludes an implementation Affirmed, Refuted, or Inconclusive with `affirm`, `refute`, or `inconclusive`. `complete` concludes work without a forecast as Completed. Where the work has a forecast, ask which concluding word it takes.
13. Where the implementation is created for an item, make the item Implementation, and name each record in the other. An item started directly, without a kind named, takes an implementation, as the the-items-directory-holds-one-file-per-item rule says. When the implementation is Completed or Affirmed, conclude the item in its kind's concluding state. Otherwise, at its conclusion or when it is set aside, ask the operator what state the item takes.
    - Where the item is already on `master`, make each of these state changes on `master` too, not only on the implementation's branch. Commit the same item content and the same log entry on both, so the merge matches.
14. `resume` takes back any state but Open and Active, to Active. What resuming a Completed implementation does to its merged branch is settled when it first occurs.
15. Where the operator asks for an implementation to be concluded and names no state, put the concluding states it can take to the operator through the selection interface. Do not choose the state, and do not conclude the implementation before the operator selects one. *Conclude the feature* names no state. *The feature is completed* names one.

## Runs

1. Runs are optional.
2. Only work that reaches a verdict has runs.
3. Split an implementation into runs only when its question or intent is held fixed and one factor is varied to compare.
4. Each run is its own branch from the same base.
5. Each run carries its own forecast.
6. Runs are titled `Run 1`, `Run 2`, and so on.
7. A run is a deliberate variation, not a retry.

## It is the lifecycle record, not the design record

1. The same work's design belongs in a loop record under `slasher/local/logs/loops/`.
2. A loop record holds each cycle's hinge, the options put to the operator, and the decision.
3. The implementation record and the loop record divide by concern. Each names the other.
4. Keep them as separate files. `slasher/local/logs/loops/` belongs to `design-by-efferent`, which includes `foundation`, not the reverse.
5. A foundation rule must not require fields in that directory. That dependency is refused.
6. Naming the loop record in prose is a citation and is permitted. It is the only reference permitted.

## Format

1. Use the same frontmatter-free markdown as rules: a title, then prose and tables.
2. The title is `# Experiment — <name>`, `# Feature — <name>`, `# Content — <name>`, or `# Implementation — <name>`.
3. The kind reads in the title and is stated as data in the `**Tags:**` line.
4. A record whose title and tag name different kinds is defective.
5. The filename takes the ISO-8601-UTC prefix (see the file-names rule).
6. The filename carries no state.
7. End the file with the provenance footer.
8. Pair the record with a log entry (see the a-log-entry-is-written-for-an-implementation-record-and-the-concluding-entry-depends-on-whether-the-work-merged rule).
9. The reply that creates an implementation gives its ordinal, its row in `/current`, as `pB`. An implementation created for an item gives its own ordinal, since the item becomes Implementation and `/current` no longer lists it.

# The items directory holds one file per item

Source: system/foundation/source/the-items-directory-holds-one-file-per-item.md

Trigger: When creating an item, changing an item's state or content, or answering against what an item settled

1. `slasher/local/items/` holds the project's items, one file per item. Every record there is an item, and only an item.
2. An item is the thinking that settles what the work should be and how it should go.
3. Name the file with the ISO-8601-UTC prefix and a name. The name carries no state.
4. Write the item as frontmatter-free markdown.
5. Give it, in this order, a `# <title>`, a `**State:**` line, a `**Tags:**` line, and whatever the item has to say. A provenance footer ends it.
6. Write a log entry when the item is created and at each change of its state. The reply that creates an item gives its ordinal, as `i5`: its row in `/current`, or in `/items` where `/current` does not list it.
7. Put no code samples in an item that sequences work.
8. Nothing else is required. Add no shape the thinking does not have.
9. Where an item records decisions, record them as dated **Settled** resolutions.
10. Where an item that settles things deliberately leaves something out, mark it in an **Out of Scope / Deferred** tail.
11. An item that sequences work carries checkbox tasks stating behavior.
12. An item that neither settles things nor sequences work carries neither resolutions nor tasks.
13. An item may carry tags, such as `[design]`, `[plan]`, or `[aspiration]`.
14. Tag an item that has no tag at all `[idea]`.
15. Give `[idea]` to no item that already carries a tag.
16. Assign no tag but `[idea]` by default. Write `[aspiration]` only where an aspiration was asked for.
17. The tag set is open.
18. An item may carry several tags.
19. Tags are the ordinary square-bracket tags every working-state artifact takes (see the a-record-may-be-categorized-with-square-bracket-tags rule).
20. `[note]` and `[work]` mean what their rules say: the notes rule, and the work-item section below. `[list]` holds entries in priority order, with a Completed section of the entries that are finished, under the a-list-is-an-item-that-holds-entries-in-priority-order rule. `[instruction]` holds the operator's instructions, one to a paragraph, under the an-instruction-item-holds-instructions-the-agent-reads-on-command rule.
21. Create an item as a kind by tagging it with the kind's name. A kind needs no description beyond its name. A kind this rule does not list is as good as one it does. An item created with no kind is tagged `[idea]`.
22. `[idea]` is a thought proposed and not yet settled. An idea proposes something new. `[improvement]` is a proposed change to something that already exists, not yet settled, and concludes Realized when the change exists. `[correction]` is a proposed change that puts right something that exists and is wrong. It carries `[correction]`, `[work]`, and `[rework]` together, and concludes `Corrected` when the fix exists. An improvement changes something that is not wrong. `[rework]` is work to redo something already produced that turned out wrong, and carries `[rework]`, `[work]`, and `[correction]` together. Of the two, the first tag names which was asked for. `[design]` is settled direction, as dated Settled resolutions. `[plan]` is a sequence of work, as checkbox tasks stating behavior, with no code.
23. `[aspiration]` is an outcome hoped for, written only where one was asked for. `[goal]` is an outcome the project means to reach, which other items serve, open until reached or given up.
24. `[problem]` is something wrong or in the way, recorded without a solution named. `[mistake]` is an act that should have gone otherwise, recorded with what went wrong and why. `[brainstorm]` is the points of a brainstorm begun with no kind, reframed, under the brainstorming rule.
25. A kind takes the states every item takes, except where its own rule says otherwise.
26. An item may carry two optional lines, `**Waits for:**` and `**Priority:**`, and most items carry neither.
27. `**Waits for:**` states what must conclude before the item is actionable, and nothing more.
28. `**Priority:** N`, written as `- **Priority:** 3`, ranks the item from 1 to N, contiguous, one item to a number.
29. Rank 1 is worked next among the actionable items.
30. Ranking an item renumbers those below it. The several files that changes are the accepted cost.
31. A waiting item may still be ranked, and a rank does not clear a wait.
32. Nothing derives from either line.
33. An item's content is point-in-time.
34. A reference in an item that time has overtaken is not a defect.
35. Do not chase such a reference.
36. Every item carries a `**State:**` line from the moment it is written, holding one of the words below and no other. Absence is not a state, and an item without the line is a defect.
37. Start an idea, an improvement, a plan, a work item, a rework item, a list, an instruction item, a correction, a mistake, and a problem **Open**. **Open** means the work has not started, whether its thinking is settled or not. A kind not named here starts Open and concludes Realized.
38. Make an item **Active** when its work starts. **Active** is the in-progress state.
39. Start a goal, an aspiration, a design, a note, and a brainstorm **Recorded**. A design, a note, and a brainstorm stay Recorded. Make a goal or an aspiration Active from Recorded where the operator asks, or leave it Recorded.
40. **Realized** — what it describes exists. An idea, an improvement, a plan, a goal, and an aspiration conclude Realized. A goal or an aspiration is Realized only when the operator says so.
41. **Deferred** — kept to do later, with no date and no one working toward it.
42. An item merely waiting its turn is not **Deferred**. It carries `**Waits for:**` and whatever state its thinking has reached.
43. **Suspended** — paused, not ended.
44. **Superseded** — a later item replaced it, and the two name each other.
45. **Abandoned** — dropped by decision.
46. **Obsolete** — it lost its relevance over time, as the work moved past it with no one deciding. Where a decision dropped it, it is **Abandoned**. Any item that changes state takes it.
47. **Discontinued** — stopped, with no plan to do it. It is not current work, so the list of current items leaves it out. Deferred is kept to do later, and Discontinued has no plan to do it.
48. Take back any state but Open, Active, and Recorded with resume, to Open or Active as the operator's words say. Where they do not say which, ask. Conclude an item whose work is done on an experiment's branch when the work is done, in its kind's concluding state. Do not wait for the merge, and name the branch.
49. At each change of state, change the `**State:**` line. Do not rename the file.
50. At each change of state, write the log entry.
51. An item tagged `[work]` is a piece of work to be done.
52. **Corrected** — what was wrong is put right. A correction and a mistake conclude Corrected. **Resolved** — the problem no longer stands. A problem concludes Resolved. **Completed** — the work is complete. A work item and a rework item conclude Completed. A list and an instruction item conclude Completed only when the operator says it is done.
53. A work item and a rework item conclude `Completed`. Every item that changes state takes Deferred, Suspended, Discontinued, Obsolete, Superseded, and Abandoned.
54. A work item never takes `Realized`. Where an item carries two kind tags: `[idea]` with `[design]` concludes as an idea, and a correction or a rework item concludes as its first tag says.
55. Complete concludes an item in its kind's concluding state.
56. Supersede an item rather than rewrite it.
57. What a superseded item settled stays as written.
58. Amend an item by dated addition.
59. When amending, keep an outdated resolution's date and wording, and state what changed in a later resolution.
60. Answer a question that runs against what an item settled, and record the change.
61. Do not refuse to answer until the item is amended.
62. Reconcile a settled item; never regenerate it. Where one item names another as what it realizes, the named item is the source of truth. Reconcile it; never regenerate it from the work downstream.
63. Where the operator asks for an item to be concluded and names no state, put the concluding states the item can take to the operator through the selection interface. Do not choose the state, and do not conclude the item before the operator selects one. *Conclude that item* names no state. *That item is done* names one. The implementations rule asks the same for an implementation concluded with no state named. *Complete that item* names its kind's concluding state.
64. **Implementation** — when an implementation, such as a feature or an experiment, is created for an item, the item takes Implementation. The implementation carries the item's work, and the two records name each other. It is a current item, and its implementation is listed as current work too.
65. While an implementation carries an item's work, the item holds what the work should produce: design and analysis. A design decision, one that would still matter after the branch is deleted, goes on the item as a dated Settled resolution, even when made during the implementation, noting that. A point that settles nothing goes in the item's body, and new work becomes a new item. Each fact is written in one place, and the other record points to it. At the conclusion, the item takes a closing line naming the implementation's concluding state and its path. When the implementation is Completed or Affirmed, the item takes its kind's concluding state. When it reaches another concluding state, or is set aside, ask the operator what state the item takes.
66. An item started directly, where the operator asks to start it or do it without naming a kind, takes an implementation: titled `Implementation — <name>`, tagged `[implementation]`, on an `implementation/<subject>` branch. A request that names a kind creates an implementation of that kind. `/item start` and `/start` make an item Active and create no implementation.

# The log records why work was abandoned, and never says undone work was done

Source: system/foundation/source/the-log-records-why-work-was-abandoned-and-never-says-undone-work-was-done.md

Trigger: When writing a log entry, especially one recording abandoned work

1. A log entry never conveys that something was done when it was not done.
2. This prohibition holds whatever the entry is about.
3. The log on `master` never conveys that work from an abandoned branch landed on `master`.

## What an abandonment entry carries

1. When work is abandoned, write the entry as the decision to stop and the reasoning given for it.
2. Where no reason was given, the entry says so.
3. Write no reason that was not given. An agent's reading of why the operator stopped is not the operator's reason.
4. Say plainly that nothing merged.
5. Say plainly where the work was.
6. Do not carry the work that was not concluded: not the unexecuted plan, the unrun increments, or the unbuilt design.
7. Where an entry needs more than a line, it takes a body, as the the-log-holds-one-file-per-entry-with-a-one-line-title rule describes.

## Why the mood is not enough

1. Careful tense is necessary but not sufficient.
2. An entry written entirely in conditional mood, such as *It would have taken the package to `ext/`*, still must not record unexecuted planning.
3. The test is the entry's subject, not its grammar.
4. Reasoning for stopping belongs in the log. Work that stopped does not.

# The logs directory holds the contemporaneous, historical records

Source: system/foundation/source/the-logs-directory-holds-the-contemporaneous-historical-records.md

Trigger: When writing a record under local/logs/ or deciding which directory a new kind of record belongs in

1. `slasher/local/logs/` holds the project's contemporaneous, historical records, together. Every record here takes the ISO-8601-UTC prefix of the file-names rule.
2. `slasher/local/logs/log/` holds the log, one file per entry, with a one-line title (`the-log-holds-one-file-per-entry-with-a-one-line-title`).
3. `slasher/local/logs/loops/` holds the loop records, one file per feature, recording the cycles through the loop (`design-by-efferent`'s a-loop-record-holds-the-cycles-through-the-loop-one-file-per-feature rule).
4. `slasher/local/logs/work-sessions/` holds the narrative record of a work session (`the-work-sessions-directory-holds-one-record-per-work-session`).
5. Write a decision entry to `slasher/local/logs/log/`.
6. Write a loop record to `slasher/local/logs/loops/`.
7. Write a work session record to `slasher/local/logs/work-sessions/`.
8. A record belongs here only when it accrues chronologically and is never revised.
9. Each record here is a running account, entry after entry, in the order things happened, and it is reached by date.
10. Nothing here states what is currently true. Items, implementation records, and migration records do not belong here.
11. A migration record does not belong here. It is one document, revised while the migration runs, and prospective: steps written to be executed.
12. Keeping a record afterward makes it durable, not chronological. Durability does not qualify a record for this directory.
13. The three records keep their own names and their own conventions. This rule only groups them.
14. `log` stays `log`. Do not rename it to `decisions`, because every rule that says *write a log entry* means that directory.

## A fourth contemporaneous, historical record goes here

1. Put a contemporaneous, historical record this rule does not name under `slasher/local/logs/` too.
2. The convention that adds it names its directory under `slasher/local/logs/`.
3. That is all this rule asks of a later convention.

## The grouping crosses a package boundary, and does not invert it

1. `logs/loops/` is contributed by `design-by-efferent`, which includes `foundation`, not the reverse.
2. Foundation's naming of `logs/loops/` is only a citation.
3. Foundation requires nothing of what sits inside `loops/`, reads nothing there, and derives nothing from it.
4. A project that installs only `foundation` has `logs/log/` and no `logs/loops/`, and nothing is missing.

# The open command opens a named record in its default application

Source: system/foundation/source/the-open-command-opens-a-named-record-in-its-default-application.md

Trigger: When the operator types `/open`, or asks for a record they name to be opened

**Trigger:** When the operator types `/open`, or asks for a record they name to be opened

**As the operator stated it:** Create an "/open" command. It receives a record descriptor, and opens its file in the default application.

**`/open <record>` opens the record the words name, in the default application for its kind of file**, by its full, absolute path. Open it with `open` on macOS, and `xdg-open` on Linux. Where no such command is found, say so, and print the path so the operator can open it by hand. A record is any record the agent writes under `slasher/local/`: an item, an implementation record, a rule, a log entry, a journal entry, a work session record, a loop record, or a migration record.

**The words name a record in one of four ways.**

1. An ordinal from the list of records printed last in the session, or the ordinal given when the record was created: an item's row as `i3`, `3`, `#3`, or `#i3`, as in `/open i3` after `/items current`, and an implementation's as `pB`, `B`, `#B`, or `#pB`, as in `/open pB` after `/features`. Any of them may be typed in either case.
2. A file name prefix, the record's ISO-8601-UTC date and time, as `2026-03-02T10-15-00Z`, or enough of its start to match one record.
3. A path or a filename, as `slasher/local/items/2026-03-02T10-15-00Z-the-cart-keeps-its-contents.md`.
4. Words from the record's title or filename, as `/open cart contents`.

**Where the words match one record, open it.** Name it before opening it, so an ordinal is confirmed: after an open, say what was opened, in one line, with the record's title and its path from the project root, in backticks. Act on nothing else.

**Where the words match more than one record, ask which**, through the selection interface, each record an option, named by its title and its file name prefix. Where more match than the selection holds, offer the most recently created, and say how many others matched.

**Where the words match no record, say so, and open nothing.** Where an ordinal is given and no list of records was printed in the session, say so, and open nothing.

**As the operator later stated it:** For #2 and #3, they should act on either the last record or the last text that was generated and being worked on.

**Where no words were typed, open the last thing worked on: the more recent of the most recent principal record and the last text the agent generated that the operator is working on.** The principal record is the one the a-reply-that-writes-a-record-ends-with-the-records-path rule names, and `/record open` opens the same one. The text is a piece the agent wrote in the chat and the operator is working on, such as a draft under review. It is not every reply.

1. Where the more recent is the record, open it as `/record open` does.
2. Where the more recent is text already in a file, open that file.
3. Where the more recent is text in the chat only, write it, as it now stands, to a markdown file in the system's temporary directory, named for the text, as `$TMPDIR/cart-receipt-draft.md`. Then open that file.
4. Where there is neither, say so, and open nothing.

After the open, say what was opened, in one line, with its path: from the project root for a record, and in full for a file outside the project.

**`/open` is in the RECORD command domain.** `/record help` prints its help. `/open help` says that this command takes no `help`, names `/record help`, and does nothing more.

**Why:** the operator often wants to read or edit a record that is not the one just written, such as one a list just showed. `/record open` opens only the most recent principal record, and finding any other record takes a search. A bare `/open` most often means the thing just worked on, which can be a draft that is not a record.

**How to apply:** on `/open`, find the record the words name, and open it with the platform's command. Where the words name none, or more than one, say so or ask, as above. With no words, open the more recent of the last principal record and the last text being worked on.

# The print command prints the last record or text worked on

Source: system/foundation/source/the-print-command-prints-the-last-record-or-text-worked-on.md

Trigger: When the operator types `/print`, or asks for the last record or text worked on to be printed

**Trigger:** When the operator types `/print`, or asks for the last record or text worked on to be printed

**As the operator stated it:** "/print" should print the last record.

**As the operator later stated it:** For #2 and #3, they should act on either the last record or the last text that was generated and being worked on.

**As the operator later stated it:** Do #2 with the same reasoning as the "/open" command.

**A bare `/print` prints the last thing worked on: the more recent of the most recent principal record and the last text the agent generated that the operator is working on.** The principal record is the one the a-reply-that-writes-a-record-ends-with-the-records-path rule names, and `/record print` prints the same one. The text is a piece the agent wrote in the chat and the operator is working on, such as a draft under review. It is not every reply.

1. Where the more recent is the record, print it as `/record print` does: its contents as the file now stands, under a line naming its path from the project root.
2. Where the more recent is text already in a file, print that file's contents as the file now stands, under a line naming its path.
3. Where the more recent is text in the chat only, print it as it now stands.
4. Where there is neither, say so, and print nothing.

**Print the contents as they are, with nothing added and nothing left out.** Act on nothing else.

**`/print <record>` prints the record the words name**, in the same form, under a line naming its path from the project root. The words name a record as they do for `/open`, under the the-open-command-opens-a-named-record-in-its-default-application rule: an ordinal from the list of records printed last, a file name prefix, a path or a filename, or words from the record's title or filename. Where the words match more than one record, ask which, through the selection interface. Where they match none, say so, and print nothing.

**`/print` is in the RECORD command domain.** `/record help` prints its help. `/print help` says that this command takes no `help`, names `/record help`, and does nothing more.

**Why:** the operator often wants to read again the thing just worked on, in full, in the chat. That thing can be a record or a draft that is not a record. A bare `/print` most often means the thing just worked on, as a bare `/open` does, so the two commands choose it the same way.

**How to apply:** on a bare `/print`, take the more recent of the last principal record and the last text being worked on, and print it as it now stands. With words, print the record they name.

# The recent report says what was recently done, and what is next

Source: system/foundation/source/the-recent-report-says-what-was-recently-done-and-what-is-next.md

Trigger: When the operator types `/recent`, or asks what was recently done and what is next

1. `/recent` says in a few lines what was recently done and what is next.
2. What was recently done is read from the latest log entries and commits: a short list, newest last, each a fact about the work. It covers the branch the work is on, and `master` where work landed there too.
3. Say how many commits on each branch are not yet pushed.
4. What is next is the next step of the work under way, found as `/next?` finds it. Where more than one piece of work is under way, name the next step of each, the one the conversation is on first.
5. Carry no task table, no map of `slasher/`, and no suite run. Those belong to `/status-report`.
6. Read the log, the commits, and the records when the command is typed, never from memory. A record the status report rule hides is counted rather than listed.
7. Head the part that gives the next step *What's next*, not *What is next*.
8. Number the list of what was recently done from 1, not with bullets. Give the part that gives the next step bullets, not numbers.

# The record command copies, prints, or opens the most recent principal record

Source: system/foundation/source/the-record-command-copies-prints-or-opens-the-most-recent-principal-record.md

Trigger: When the operator types `/record`, or asks for the record just written to be copied, printed, or opened

**Trigger:** When the operator types `/record`, or asks for the record just written to be copied, printed, or opened

**`/record` acts on the most recent principal record: that of the latest reply that had one, however many replies have passed since.** A reply that wrote no record, such as a `/records show` or a `/record print`, leaves it as it was. The principal record is the record a reply's operation was about, the one its records line gives, as the a-reply-that-writes-a-record-ends-with-the-records-path rule has it. `/record copy` copies its path, `/record print` prints its contents, and `/record open` opens it. A bare `/record` prints its path.

**As the operator stated it:** Add a "/copy-last-line" command that copies the last line of output to the clipboard

**As the operator later stated it:** Give the "/copy-last-line" command the alias "/cll"

**As the operator later stated it:** Proceed with both of those changes, of a record's path written in backticks, and copied without them

**As the operator later stated it:** Change "/copy-last-line" to "/copy-record". Remove the "/cll" command.

**As the operator later stated it:** Create a "/open-record" command that opens the last record with the registered application

**As the operator later stated it:** Consolidate "/copy-record" and "/open-record" in a "/record" command, with the subcommands "copy", "print", and "open"

**As the operator later stated it:** The "/record" command should work on the most recent principal record, even if the previous reply wrote no record

**As the operator later stated it:** A bare "/record" command prints the filepath of the most recent principal record

**A bare `/record` prints the record's path from the project root**, as the file now stands, in backticks, as a records line gives it. Print nothing else.

**`/record copy` copies the record's full, absolute path to the clipboard**, as the file now stands, with no dash and no backticks. Copy it with the platform's clipboard command: `pbcopy` on macOS, and `wl-copy` or `xclip -selection clipboard` on Linux. Copy the path without a trailing newline. Where no clipboard command is found, say so, and print the path so the operator can copy it by hand.

**`/record print` prints the record's contents in the chat**, as the file now stands, under a line naming its path from the project root. Print the contents as they are, with nothing added and nothing left out.

**`/record open` opens the record in the default application for its kind of file**, by its full, absolute path. Open it with `open` on macOS, and `xdg-open` on Linux. Where no such command is found, say so, and print the path so the operator can open it by hand.

**After a copy or an open, say what was copied or opened, in one line, with the record's path.** Act on nothing else.

**Where that reply had more than one principal record, ask which**, through the selection interface, each path an option.

**Where no reply in the session has had a principal record, say so, and act on nothing.**

**Why:** the operator often wants to pass on, read, or edit the record just written. Claude Code's `/copy` copies the whole of the last reply, and finding a file to read or open it takes a search. One command acting on the principal record saves both.

**How to apply:** on `/record`, take the most recent principal record, and print its path, copy its path, print its contents, or open it, as the subcommand says. With no subcommand, print its path.

# The Slasher skills are delivered as a plugin named slasher

Source: system/foundation/source/the-slasher-skills-are-delivered-as-a-plugin-named-slasher.md

Trigger: When writing a Slasher skill, or installing, refreshing, or activating the packages that carry skills

1. The skills reach a project as one skills-directory plugin, called Slasher, at `.claude/skills/slasher/`, whose `.claude-plugin/plugin.json` gives `name` as `slasher`, the namespace, and `displayName` as `Slasher`, the name shown. A skill is typed `/slasher:<command>`, as in `/slasher:log`, or `/<command>` where no other command claims the name.
2. Each package carries its own skills, as `skills/<command>/SKILL.md`, one directory per root command or alias. A skill belongs to the package whose rule it hands its act to. A command whose name cannot be a directory's, as `/.`, or whose directory would show as the same name as another's, as `/'` beside `/?`, takes a directory named for it in words, such as `dot` or `apostrophe`, and gives the command in the skill's `name` field.
3. `assemble-plugin.sh` builds `.claude/skills/slasher/` from foundation's `plugin/` directory, which holds the manifest and the hooks, and the active packages' skills, leaving out a deactivated package's. `install.sh` and `update-packages.sh` run it, and `compile.sh` in the Slasher authoring source.
4. Commit the assembled directory, as `.claude/settings.json` is committed. Change a skill in its package, never in the assembled directory.
5. A skill's body stays thin: it only reads the words typed, loads the rule governing the act with `load-rules.sh`, and follows it. Where a script already prints the instruction the act follows, the skill runs it and follows its output instead, as `/load` runs `session-start.sh instruction`.
6. Each command domain's help command carries the domain's help, as `help.md` beside its `SKILL.md`: that domain's section of the help text. `/<command> help` prints it. A skill that is not its domain's help command carries no `help.md`.
7. `/slasher help` prints every active domain's help together, in the order of the help text. A bare `/slasher` offers topics to learn about.
8. A domain with no root command of its own name, such as PROCESS or LANGUAGE, has a skill that takes only `help`, as `/process` and `/language`.

# The startup display prints as the session starts

Source: system/foundation/source/the-startup-display-prints-as-the-session-starts.md

Trigger: When a session starts, or the operator types its first prompt, or when changing the startup display or its script

1. The display prints verbatim in two parts. The session-start part prints as the session starts: the title and the copyright and license ahead of the session-start notice, and the load line after it, last. The loading part, the loading line and then the figure, prints on the session's first prompt, whatever it is. These five are printed, in this file's order. The load line is left out where Claude Code was started with `/load`.
2. The package set is printed only where the project has declared one, after the loading part.
3. The harness prints both parts. The agent prints none of them.
4. As the session starts, the Slasher plugin's `SessionStart` hook runs `slasher/system/foundation/session-start.sh`, which prints the title and the copyright and license ahead of the session-start notice and the load line after it, in one `systemMessage`. It takes them from `startup-display.sh message` and `startup-display.sh load-line`, each of which prints its blocks alone.
5. On every prompt, the plugin's `UserPromptSubmit` hook runs `slasher/system/foundation/startup-display.sh`, which prints the loading part as a `systemMessage` on the session's first prompt only. A marker named for the session, under the temporary directory, records that the first prompt has passed. A prompt that names no session prints the loading part every time.
6. The agent prints the package set, at the head of the response that carries the rule read.
7. The script reads the five from the fenced blocks of this rule's body, in its source file, by position. It stops at the `## Compressed` heading.
8. The first, third, and fourth fenced blocks are the title, the copyright and license, and the load line. The fifth and sixth are the loading line and the figure.
9. The second fenced block is the package-set example, which the script skips.
10. Adding, removing, or reordering a fenced block in this rule's body changes what is printed, so the rule's sections stay where they are.
11. The automated test `test/automated/startup-display.sh` compares the printed display with the expected text. It fails when the two differ.
12. The fences mark where each printed part begins and ends. They are not printed.
13. First the title, with the tagline under it:

```
Slasher: Human in the Loop Harness

The operator decides. The agent generates. The human rules.
```

14. The title leads. It is the first line of the display, and nothing the agent writes stands ahead of it.
15. Each part opens with a line break, so its first line starts a line of its own after the harness's label, as in `SessionStart:startup says:`. Each part opens with one more, so a blank line stands between the label and the part's first line: the title, or the loading line. The breaks are the script's, not fenced blocks in this file.
16. The tagline stands under the title, as the root `README.md` gives it. No other subtitle or description is printed under it.
17. The title is the category line. The root `README.md` leads with the same line.
18. No description of Slasher is printed, beyond the tagline. What Slasher is and does belongs to the `README.md`.
19. The display carries nothing that argues for the system to a reader already using it.
20. The package set is described here, and prints after the display, where one is declared. The agent prints it after the harness has printed the display.
21. The stanza follows the display rather than sitting inside it.
22. Where no set is declared, this part is absent entirely. No line says there is none.
23. The declared set `default` prints nothing where nothing is deactivated.
24. The `default` set prints where it leaves an installed package deactivated, such as `ext/ruby-lang`.
25. The condition is that nothing is off, not that the name is `default`.
26. A suppressed stanza must never be the reason a deactivated package goes unmentioned.
27. A named set other than `default` prints even where nothing is deactivated.
28. The declaration is supplied to the agent by the read instruction, before any file is opened. The a-project-declares-which-installed-packages-are-active rule says where the record lives and what it carries.
29. The stanza takes this form:

```
*design-by-efferent*, **foundation**, **git**, **journal**, **language**, *testing*,
*ext/ruby-lang*, **versioning**
package set: content
(5 active of 8 installed)
```

30. The stanza's lines carry no gap between them.
31. The package list leads. The set's name follows it, above the count. The count closes the stanza.
32. The set is named in the operator's own wording, as in `package set: content`, not in a restatement of it.
33. Every installed package is listed, in the order the session-start notice lists them.
34. Active packages are bold. Deactivated packages are italic.
35. No package is omitted, and none is replaced by a count.
36. The count line states how many are active and the installed total, in the form `(N active of M installed)`.
37. No legend is printed.
38. Emphasis is available on the package set stanza and nowhere else in the display.
39. The harness display is plain text, where markup reaches the operator as literal asterisks.
40. Then one blank line, then the copyright notice and the license line, on consecutive lines with no gap between them:

```
Copyright © 2026 Scott Bellware
*Eventide Common Interest License*
```

41. The copyright and license belong on this display, not on the session-start notice. Any standing statement that never changes belongs here, not as a permanent segment of the notice.
42. The copyright line carries the owner and the year alone. It does not name the work.
43. The license line is the license's name alone, set in italics. It takes no leading words such as *Licensed under the*.
44. The block keeps the license line in italics. `startup-display.sh` removes the asterisks from a line wrapped in them, so it prints without them.
45. The gap falls after the license line, never between it and the copyright.
46. The printed license line points to the license. It does not carry the terms, and is not the place to put them.
47. The `LICENSE` file states the terms. A copy sits at this repository's root and in every package directory.
48. The year is the year of the notice, not of the session. It is written into this rule and printed verbatim.
49. The year is not computed. It changes only when the rule changes.
50. The load line follows the session-start notice, after one blank line, and ends the session-start message:

```
Slasher's rules will load on the first prompt, or enter: /load
```

51. The load line states that the rules load on the first prompt, whatever it is, and that `/load` loads them now. It names its subject, *Slasher's rules*, itself. The plugin that prints it carries the `/load` skill, so the command it names is always available. `session-start.sh` leaves it out where `started-with-load.sh` finds that Claude Code was started with `/load` or `/slasher:load` with no `help` after it, or with `load rules`. Where the script finds no Claude Code process, the line prints.
52. The session-start notice has no close of its own. The load line says what a close said.
53. The loading part opens with the loading line, which names the wait for the read:

```
Slasher is pre-loading its rules... this could take a minute
```

54. Then one blank line, then the block, which ends the loading part:

```
     __      /
    /  \    /
   |    |  /
    \__/  /
      | =/=
     _|_/
    / |
     / \
    /   \
   /    /
===========
    | |
  __|_|__
 (o)   (o)
```

55. Each gap is one blank line: after the title, after the license line, and ahead of the load line in the session-start part, and after the loading line in the loading part.
56. The harness renders the display as plain text, so the lines print exactly as the blocks hold them.
57. A blank line prints as a blank line. The figure keeps its spacing without a fence.
58. These are the whole of what is printed. No greeting, no account of what is about to be read, and no name for the block accompany them.
59. The package set's absence is the ordinary case, not an omission.
60. After a compaction, the session-start part is not printed. One line stands in its place, per the the-harness-announces-slashers-installation-and-the-agent-never-prints-the-notice rule.

# Unattended carries out a request without stopping for the operator

Source: system/foundation/source/unattended-carries-out-a-request-without-stopping-for-the-operator.md

Trigger: When the operator types `/unattended`

1. `/unattended <request>` has the agent carry out the request on its own. With no request typed, ask for one through the free-text option.
2. Show a plan first, through the selection interface: *Accept the plan?*, the plan as its list, and the options *Accept* and *Revise*. On *Revise*, revise it as the operator directs, and show it again. Generate nothing until it is accepted.
3. After acceptance, decide every question yourself: candidates, design, wording, confirmations, and commits on any branch but `master`. Record each decision where its convention records it, as the agent's, with its reasoning.
4. A commit on `master` and a push still wait for the operator's selection.
5. Where the request names a feature to build, start an unattended feature for it. Where it names an item to start or do, without naming a kind, start an unattended implementation for it, as the the-items-directory-holds-one-file-per-item rule says. Choose its working location, and record it as the agent's selection. It states no forecast unless the operator gave one in the request. The verdict question at its end waits for the operator. Otherwise work where the working tree is, creating no branch.
6. It holds for the one request. The next prompt is attended unless it also begins with `/unattended`.

# Work status reports on the work under way, or on the record named

Source: system/foundation/source/work-status-reports-on-the-work-under-way-or-the-record-named.md

Trigger: When the operator types `/work-status` or `/ws`, or asks for the status of the work under way

**Trigger:** When the operator types `/work-status` or `/ws`, or asks for the status of the work under way

**`/work-status` reports the status of one item, feature, experiment, or content implementation.** It finds the record, then reports on it as the command of its kind does: an item as `/item status` does, a feature as `/feature status` does, an experiment as `/experiment status` does, and content as `/content status` does. `/ws` is its shortcut alias, and does exactly what it does. It is in the PROCESS command domain, so `/work-status help` says that the command takes no `help`, and names `/process help`.

**As the operator stated it:** Add a root "/status" command

**As the operator later stated it:** "/work-status" instead of "/status", with the alias "/ws"

**A bare `/work-status` reports on the work under way.** That is the feature, experiment, or content the conversation is on. Where the conversation is on none, it is the one implementation whose `**State:**` line reads Active, and where none is Active, the one Active item. Where more than one record is a candidate at the step that decides, ask which, through the selection interface, each candidate an option. Where no record is a candidate, say that no work is under way, and report nothing.

**`/work-status <record>` reports on the record the identifier names.** An identifier is any of three forms:

- **an ordinal**, of a row in the last list of records printed in the session, or the ordinal given when the record was created: an item's row as `/work-status i3`, `3`, or `#i3`, and an implementation's as `/work-status pB`, `B`, or `#pB`, in either case
- **a datetime prefix**, the record's ISO-8601-UTC filename prefix, looked for among the items and the implementations, as `/work-status 2026-10-02T14-10-05Z`
- **words from the title**, which match the title of one item or implementation, as `/work-status cart payment`

**Where the identifier names no record, say so, and report nothing.** Where words match more than one record's title, ask which, through the selection interface, each match an option. Where an ordinal is given and no list of records was printed in the session, say so, and report nothing.

**The report ends with whether the record is ready to conclude**, for an item and for an implementation alike, as the rule for its kind says.

**As the operator later stated it:** "/status" invoked on either an item or a progression includes in the output whether it's ready to be concluded

**The report changes nothing.** It writes no record, changes no state, and offers no state change.

**Why:** the operator asks *where does this stand?* without stopping to name the kind of record. One root command finds the work under way, or the record named, and gives the report its kind gives.

**How to apply:** on `/work-status`, find the record from the identifier, or the work under way where none was given. Then report on it under the item-status-reports-an-items-state-what-exists-and-what-is-left rule for an item, or the implementation-status-reports-its-phases-its-state-what-exists-and-what-is-left rule for a feature or an experiment.

# Working-state artifacts carry a provenance footer

Source: system/foundation/source/working-state-artifacts-carry-a-provenance-footer.md

Trigger: When creating or changing a working-state document under slasher/

1. Every working-state artifact under `slasher/` that is a document with a body ends with a **provenance footer**.
2. The footer is the `Authored by … / Changed by …` block, in the record-a-rules-authorship-in-a-provenance-footer format, with a local human-readable datetime.
3. The footer goes on every implementation record, whether an experiment or a feature.
4. It goes on every item, whatever it is tagged, including designs, plans, notes, and deferred work.
5. It goes on every loop record and every work session record.
6. Write `Authored by <name> on <local datetime>` for the original author, on creation.
7. Append a `Changed by <name> on <local datetime>` line for each later change, oldest first.
8. Never rewrite an existing footer line.
9. The datetime is the artifact's true authoring time.
10. For a dated artifact, its ISO-8601-UTC filename prefix is the authoritative creation time.
11. A later git add-date from a migration is a false trail. Do not use it as the authoring time.

## The one exception — the log

1. Do not add a footer to a `slasher/local/logs/log/` entry.
2. A log entry is deliberately one line: a `# <title>`, with no body and no template. See the the-log-holds-one-file-per-entry-with-a-one-line-title rule.
3. A log entry records who and when by its ISO-8601-UTC filename and its commit history, not by an in-file footer.
