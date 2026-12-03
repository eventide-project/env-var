# `/priorities` and `/priority` act on the Priorities list

**Trigger:** When the operator types `/priorities`, `/ps`, or `/priority`

**As the engineer stated it:** A priorities and priority management tool for the foundation package that is copied from the system project. If there is no list called "Priorities", then create one, and record which file it is so that the priorities commands can work on it. If there is a priorities list, then prompt the user whether to use it, or to create a new one. If there are already many priorities lists, then ask the user which is the one to use with the priorities commands, or whether to create a new one.

**As the engineer later stated it:** It creates an individual priority. A bare "/priority" with non-subcommand text does the same. If there is no underlying priorities item, then one is created.

**As the engineer later stated it:** A tag is prefered, but I don't know whether [priorities] is specific enough. Asked which tag, the engineer selected `[priorities-list]`.

**`/priorities` prints the Priorities list, and `/priority` changes it, without the list being named.** The Priorities list is the list that carries the tag `[priorities-list]` beside `[list]`. One list in a project carries it. Each subcommand does what the `/list` subcommand of the same name does, under the a-list-is-an-item-that-holds-entries-in-priority-order rule, with the Priorities list as the current list.

## The commands

- **`/priorities`** prints the Priorities list's entries, as `/list` prints a list, and leaves out the Done section. **`/ps`** is its shortcut alias.
- **`/priority add <title> [at <n>]`** adds an entry, at the bottom or at position *n*. **`/priority new <title> [at <n>]`** does the same.
- **`/priority <title>`**, where the first word is no subcommand, adds the words as an entry at the bottom, as `add` does, and asks nothing.
- **`/priority move <n> to <m>`** moves entry *n* to position *m*.
- **`/priority top <n>`** moves entry *n* to position 1.
- **`/priority link <n> <record>`** gives entry *n* the path of the record the words name.
- **`/priority done <n> [<date>]`** moves entry *n* to the Done section, with the date given, or today's.
- A bare **`/priority`** prints the Priorities list, as `/priorities` does.
- **`/priority help`** prints the PRIORITY help. `/priorities help` and `/ps help` say that the command takes no `help`, name `/priority help`, and do nothing more.

**After each change, print the Priorities list as it now stands**, as the list rule says.

## Finding the Priorities list

Before acting, find the list, in this order:

1. Where a list carries `[priorities-list]`, use it, and ask nothing.
2. Where no list is titled *Priorities*, create one: an item titled `# Priorities`, `**State:** Open`, `**Tags:** [list] [priorities-list]`, with no entries, and its log entry. Then carry out the command.
3. Where one list is titled *Priorities* and carries no `[priorities-list]` tag, ask through the selection interface whether to use it or to create a new one. Add the tag to the list selected, or create one as step 2 says.
4. Where more than one list is titled *Priorities*, ask through the selection interface which to use, with each list an option, named by its title and its file name prefix, and *Create a new list* beside them. Add the tag to the list selected, or create one as step 2 says.

**A list's title is matched without regard to case.** A list concluded, or in any state but Open and Active, is not matched.

**Adding the tag is a change to the list's content, not to its state.** It takes a `Changed by` line in the list's footer and no log entry.

**Why:** a project keeps one list of what matters most, and the operator works with it often. Naming the list on each command adds a step that carries nothing. The tag is in the list itself and is committed with it, so the record of which list the commands use needs no path or setting kept anywhere else. `[priorities-list]` names the list's role, and cannot be read as a topic, as `[priorities]` could on an item about priorities.

**How to apply:** on `/priorities`, `/ps`, or `/priority`, find the Priorities list by its tag, or as the steps above say, then act on it as the `/list` subcommand of the same name does.

Related:

- the a-list-is-an-item-that-holds-entries-in-priority-order rule — the list, its entries, and how it prints
- the a-record-may-be-categorized-with-square-bracket-tags rule — the tag that marks the list
- the present-every-prompt-to-the-operator-through-the-selection-ui rule — the questions the steps ask

---

Authored by Scott Bellware on Thu Dec 3 2026 at 14:27:06 PT
