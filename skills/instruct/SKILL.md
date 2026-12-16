---
name: instruct
description: Create, read, list, or open an instruction item. An alias of /instructions.
argument-hint: "[new [<title>] | read | list | open | help]"
disable-model-invocation: true
---

The operator typed `/instruct $ARGUMENTS`. `/instruct` is an alias of `/instructions`, and does exactly what it does.

1. Where the first word is `help`, print the text of `instructions-help.md` in the `instructions` skill's directory, beside this skill's, and do nothing more.
2. Otherwise, load the rule that governs instruction items. From the project root, run `slasher/system/foundation/load-rules.sh an-instruction-item-holds-instructions-the-agent-reads-on-command`. Where the project has no `slasher/` directory, run `system/foundation/load-rules.sh` with the same rule name. Follow the rule it prints, and the rules its triggers then name.
3. Read the first word typed as the subcommand. **Nothing typed**: create a new instruction item, as `new` does. **`new`**: create one, with the words after it as its title. **`read`**, **`list`**, or **`open`**: do what the rule says of it.
4. Any other first word is not guessed at. Say it is not one of this command's subcommands, and ask which is meant, through the selection interface: `new`, `read`, `list`, `open`, or `help`.
