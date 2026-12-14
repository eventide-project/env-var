# A command domain carries its rows of the command table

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

## History

Until Thu Dec 3 2026 there was no `/priority` domain, and `/priorities, /ps` had no row.

Until Wed Dec 2 2026 there was no `/list` domain, and `/lists` had no row.

Until Tue Dec 1 2026 the startup table's sentence left out a shortcut alias whose name starts with no letter, as `/?` for `/clarify`. Only a shortcut alias whose name starts with a letter stood in parentheses after its command.

Until Mon Nov 30 2026 the startup table's sentence named the other commands in the command table's order, which the help order sets.

Until Mon Nov 30 2026, later that day, the top rows named `/recent, /?, /.`, and the rows of their own began with `/pros-and-cons, /??`. The engineer made `/?` the shortcut alias of a restored `/clarify`, whose row `/clarify, /?` begins the rows of their own.

Until Mon Nov 30 2026 the top rows named `/recent, /?` and `/next, /proceed, /.`. The engineer made `/.` a second shortcut of `/recent`, and left `/next` with none.

Until Mon Nov 30 2026 `plugin/shortcuts.md` held every shortcut, another package's included, as `/p`. The table listed a package's shortcuts where the package was absent or deactivated.

Until Sat Nov 21 2026 the top rows had no `/conclude, /cw` row, since `/conclude` had no shortcut alias and no row.

Until Sat Nov 21 2026 the top rows had no `/work-status, /ws` row, since `/status` had no shortcut alias and no row.

Until Sat Nov 21 2026 the startup sentence named a shortcut alias whose name starts with a letter as a command of its own, after its command, as `/commit`, `/c`.

Until Fri Nov 20 2026 there was no `/contents` row, since there was no content kind.

Until Fri Nov 20 2026 the table had no `/progression` row.

Until Thu Nov 19 2026 the `/print-and-review, /pr` row was an example of another package's row with a shortcut alias. The engineer removed the command.

Until Thu Nov 19 2026 the `/current` rows named `/current, /', /c`. The engineer made `/c` the alias of `/commit`, and the `/commit, /c` row stands beside its skill in the `git` package.

Until Mon Nov 16 2026 the rows of their own began with `/clarify, /??` and `/idk`, ahead of `/ask-again, /aa`. Both commands were removed, and `/pros-and-cons, /??` took their place.

Until Mon Nov 16 2026 `/packages` had a row below `/package`, in the `/package` rows file. The engineer made `/packages` a command domain of its own.

Until Sun Nov 15 2026 the shortcut of `/print-and-review` was `/rr`. The engineer changed it to `/pr`.

Until Sun Nov 15 2026 the `/print-and-review, /rr` row was the `/reprint-and-review, /rr` row. The engineer renamed the command.

Until Sun Nov 15 2026 the `/reprint-and-review, /rr` row was in the `language` package. The engineer moved the command to the `prose` package.

Until Sun Nov 15 2026 the shortcut of `/recent` was `/.`, the shortcut of `/next` was `/..`, and the shortcut of `/next?` was `/?`. The engineer made `/?` the shortcut of `/recent` and `/.` the shortcut of `/next`, and left `/next?` with none.

Until Fri Nov 13 2026 the `/shortcuts` row read `/shortcuts, /sc`. The engineer added `/:`.

Until Fri Nov 13 2026 `/reprint-and-review` had no row.

Until Fri Nov 13 2026 the `/current` rows named only `/'`. The engineer gave `/current` a second shortcut, `/c`.

Until Fri Nov 13 2026 the shortcut of `/unattended` was `/#`, from Thu Nov 12 2026. The engineer changed it back to `/!`.

Until Fri Nov 13 2026 `/packages` had no row of its own.

Until Fri Nov 13 2026 `/notes` had no row of its own.

Until Fri Nov 13 2026 `/idk` had no row of its own.

Until Thu Nov 12 2026 the rows named `/estimate-confidence, /#` and `/unattended, /!`. The engineer changed the shortcut of `/unattended` to `/#`, and of `/estimate-confidence` to `/%`.

Until Thu Nov 12 2026 every shortcut alias was foundation's, and only the top rows carried one.

Until Thu Nov 12 2026 the shortcut of `/next` was `/>>`. The engineer changed it to `/..`.

Until Wed Nov 11 2026 the top rows named `/next, />>`, where they now name `/next, /proceed, />>`. For part of that day they named `/proceed, />>, /next`, and a command with two aliases named the shortcut first.

For part of Wed Nov 11 2026, `/!` was an alias of `/next`, `/#` the alias of `/unattended`, and `/%` the alias of `/estimate-confidence`, and a command with two aliases named both. The engineer reverted it, since `/>>` already proceeds.

Until Wed Nov 11 2026 this rule named an observation, tagged `[observation]`, where it now names a note, tagged `[note]`.

Until Wed Nov 11 2026 the rows of `/??, /clarify`, `/#, /estimate-confidence`, `/!, /unattended`, and `/.., /ask-again` stood among the table's top rows, in `plugin/command-table-header.md`.

Until Wed Nov 11 2026 a row of the full table named the shortcut alias first and the command after it, as `/., /recent`. The startup table's rows were the reverse.

Until Wed Nov 11 2026 the shortcut alias of `/ask-again` was `/..`.

Until Wed Nov 11 2026 at 10:37:48 AM PT it was `/,`.

Related:

- the the-command-domain-table-prints-when-the-rules-have-loaded rule — the startup table, printed at the end of the session-start read
- the the-slasher-skills-are-delivered-as-a-plugin-named-slasher rule — the plugin the tables are built into

---

Authored by Scott Bellware on Tue Nov 10 2026 at 21:49:16 PT
Changed by Scott Bellware on Tue Nov 10 2026 at 23:45:30 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 00:04:38 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 00:06:56 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 00:30:49 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 00:43:37 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 00:45:55 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 10:33:27 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 10:37:48 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 10:44:56 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 12:58:17 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 13:03:09 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 13:15:04 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 13:20:46 PT
Changed by Scott Bellware on Thu Nov 12 2026 at 22:49:31 PT
Changed by Scott Bellware on Thu Nov 12 2026 at 23:25:24 PT
Changed by Scott Bellware on Thu Nov 12 2026 at 23:48:54 PT
Changed by Scott Bellware on Fri Nov 13 2026 at 00:01:15 PT
Changed by Scott Bellware on Fri Nov 13 2026 at 14:56:41 PT
Changed by Scott Bellware on Fri Nov 13 2026 at 15:01:31 PT
Changed by Scott Bellware on Fri Nov 13 2026 at 15:02:14 PT
Changed by Scott Bellware on Fri Nov 13 2026 at 15:39:16 PT
Changed by Scott Bellware on Fri Nov 13 2026 at 16:16:43 PT
Changed by Scott Bellware on Fri Nov 13 2026 at 16:43:31 PT
Changed by Scott Bellware on Sun Nov 15 2026 at 13:29:39 PT
Changed by Scott Bellware on Sun Nov 15 2026 at 15:09:34 PT
Changed by Scott Bellware on Sun Nov 15 2026 at 15:12:02 PT
Changed by Scott Bellware on Sun Nov 15 2026 at 15:14:22 PT
Changed by Scott Bellware on Mon Nov 16 2026 at 12:41:19 PT
Changed by Scott Bellware on Mon Nov 16 2026 at 15:11:33 PT
Changed by Scott Bellware on Thu Nov 19 2026 at 16:38:48 PT
Changed by Scott Bellware on Thu Nov 19 2026 at 18:31:25 PT
Changed by Scott Bellware on Fri Nov 20 2026 at 10:25:21 PT
Changed by Scott Bellware on Fri Nov 20 2026 at 12:21:01 PT
Changed by Scott Bellware on Sat Nov 21 2026 at 13:27:10 PT
Changed by Scott Bellware on Sat Nov 21 2026 at 13:46:54 PT
Changed by Scott Bellware on Sat Nov 21 2026 at 14:15:22 PT
Changed by Scott Bellware on Mon Nov 30 2026 at 20:09:34 PT
Changed by Scott Bellware on Mon Nov 30 2026 at 22:17:42 PT
Changed by Scott Bellware on Mon Nov 30 2026 at 22:25:26 PT
Changed by Scott Bellware on Mon Nov 30 2026 at 23:32:14 PT
Changed by Scott Bellware on Tue Dec 1 2026 at 12:11:34 PT
Changed by Scott Bellware on Wed Dec 2 2026 at 15:35:17 PT
Changed by Scott Bellware on Thu Dec 3 2026 at 14:30:17 PT
Changed by Scott Bellware on Sun Dec 13 2026 at 13:47:23 PT
Changed by Scott Bellware on Mon Dec 14 2026 at 12:04:12 PT
