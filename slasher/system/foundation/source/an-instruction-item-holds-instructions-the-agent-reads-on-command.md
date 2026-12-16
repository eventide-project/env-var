# An instruction item holds instructions the agent reads on command

**Trigger:** When the operator types `/instructions`, `/instruct`, or `/ir`, or asks for an instruction item to be created, read, listed, or opened

**As the operator stated it:** When giving instructions, write them in a file and have the agent read what's new for new things to do. Can reset by re-writing. This requires a new item type: instruction.

**An instruction item is an item tagged `[instruction]`, in `slasher/local/items/`, that holds the operator's instructions.** Its kind is *Instruction*. It starts Open, becomes Active at its first read, and concludes Completed when the operator says it is done. It takes the other states every item takes. A project may have several. Each command that acts on one names which, and asks, through the selection interface, where that is not clear.

**Each instruction is a paragraph, separated from the next by a blank line.** The operator writes and changes the item in an editor, then tells the agent there are new instructions. A paragraph with no `[read]` mark is a new instruction.

**The agent reads an instruction item only on a command.** It is not read at session start, and an instruction in it is not acted on until `/instructions read` reads it.

## The commands

- **`/instructions`**, with **`/instruct`** as its alias, acts on instruction items. Its subcommands are `new`, `read`, `list`, `open`, and `help`.
- **A bare `/instructions`**, or **`/instructions new [<title>]`**, creates a new instruction item: `**State:** Open`, `**Tags:** [instruction]`, with no instructions, and its log entry. Given no title, it asks for the title through the selection interface, then creates the item.
- **`/instructions read`**, with **`/ir`** as its shortcut, reads the item for new instructions, as the next section says.
- **`/instructions list`** lists every instruction item, whatever its state, oldest first, as `/items` lists items.
- **`/instructions open`** opens the instruction item in its default application, as `/open` does, so the operator can write in it.
- **`/instructions help`** prints its own help: the help of `/instructions`, its alias, its shortcut, and its subcommands. It is an exception to the rule that only a command domain's help command takes `help`, as `/commit help` is. The commands are in the ITEMS command domain, and `/item help` prints their help too.

## Reading the new instructions

1. Read the item as it now stands, and find the new instructions, the paragraphs with no `[read]` mark.
2. Mark each new one `[read]` with the read date, at the start of the paragraph, as `[read] [Wed Dec 16 2026]`.
3. Where the item is Open, make it Active, with its log entry.
4. List the new instructions, and confirm your understanding of each with the operator.
5. Ask, through the selection interface, whether to proceed.
6. Once the operator confirms, carry out the instructions unattended, in order.
7. When an instruction is carried out, mark its paragraph `[completed]` with the date, after the `[read]` mark, as `[read] [Wed Dec 16 2026] [completed] [Wed Dec 16 2026]`.
8. Leave the item Active. The operator concludes it.

**Where no paragraph is new, say so, and do nothing more.** Where the operator declines to proceed, carry out nothing. The `[read]` marks stay.

**Rewriting an instruction item resets it.** The agent reads it as it now stands. An instruction read and not completed that the rewrite removed is dropped, and is not carried out.

**A mark is a change to the item's content, not to its state.** It takes a `Changed by` line in the item's footer, and no log entry.

**Why:** an instruction typed into the chat is gone once the conversation moves on, and a long one is awkward to write there. Written in a file, the instructions stay where the operator can add to them, and the marks show which the agent has read and which it has done. Confirming before proceeding lets the agent then work unattended on what the operator agreed to.

**How to apply:** on `/instructions`, `/instruct`, or `/ir`, find the instruction item, or ask which. Create, list, or open it as the subcommand says. On a read, mark each new paragraph `[read]`, confirm what it asks, ask whether to proceed, then carry the instructions out unattended and mark each `[completed]`.

## Compressed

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

## Compression

- 2026-12-16, compressed: compression 32%; checked: 28 directives, 27 kept, 1 less precise, 0 lost, 1 repair; re-checked: 28 directives, 28 kept, 0 less precise, 0 lost

Related:

- the the-items-directory-holds-one-file-per-item rule — the item, its kinds, and its states
- the a-log-entry-is-written-for-an-item-on-creation-on-each-settled-resolution-and-on-a-change-of-state rule — the log entries for its creation and its states
- the a-printed-list-of-records-is-formatted-as-a-table-or-as-a-list-of-rows rule — how `/instructions list` prints
- the the-open-command-opens-a-named-record-in-its-default-application rule — how `/instructions open` opens
- the unattended-carries-out-a-request-without-stopping-for-the-operator rule — how the instructions are carried out
- the present-every-prompt-to-the-operator-through-the-selection-ui rule — the questions it asks

---

Authored by Scott Bellware on Wed Dec 16 2026 at 13:37:37 PT
