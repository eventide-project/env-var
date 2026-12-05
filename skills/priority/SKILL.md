---
name: priority
description: Add, reorder, link, and finish the entries of the Priorities list, or print it.
argument-hint: "[add <title> [at <n>] | new <title> [at <n>] | <title> | move <n> to <m> | top <n> | link <n> <record> | complete <n> [<date>] | help]"
disable-model-invocation: true
---

The operator typed `/priority $ARGUMENTS`.

1. Where the first word is `help`, print the text of `help.md` in the `priority` skill's directory, and do nothing more.
2. Otherwise, load the rule that governs the act. From the project root, run `slasher/system/foundation/load-rules.sh priorities-and-priority-act-on-the-priorities-list`. Where the project has no `slasher/` directory, run `system/foundation/load-rules.sh` with the same rule name. Follow the rule it prints, and the rules its triggers then name.
3. Read the first word typed as the subcommand: `add`, `new`, `move`, `top`, `link`, or `complete`. Any other words are the title of an entry to add. With no words typed, print the Priorities list.
