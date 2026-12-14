---
name: implementation
description: Start an implementation with no other kind, show its status, or change its state.
argument-hint: "[new [with phases] | status [<implementation>] | start | complete | affirm | refute | inconclusive | defer | suspend | discontinue | obsolete | supersede | abandon | resume | help]"
disable-model-invocation: true
---

The operator typed `/implementation $ARGUMENTS`.

1. Load each rule this skill names with the loader. From the project root, run `slasher/system/foundation/load-rules.sh <rule-name>`. Where the project has no `slasher/` directory, run `system/foundation/load-rules.sh <rule-name>`. Follow the rule it prints, and the rules its triggers then name.
2. Read the first word typed as the subcommand. `new with phases` is one subcommand.
3. Where the first word is `help`, print the text of `help.md`, in this skill's directory, and do nothing more.
4. Where nothing was typed, ask which subcommand is meant, through the selection interface, in these groups. Then ask again within the group selected, where it holds more than one.
   - **Start:** `new`, `new with phases`, `start`
   - **Conclude:** `complete`, `affirm`, `refute`, `inconclusive`
   - **Set aside:** `defer`, `suspend`, `discontinue`, `obsolete`, `supersede`, `abandon`
   - **Other:** `resume`, `status`, `help`
5. **`new`**: write the implementation's record Open, and create no branch. Ask neither the working-location question nor the participation question: `start` asks them, and creates the branch. An implementation this command creates has no other kind: it is titled `Implementation — <name>`, tagged `[implementation]`, on a branch named `implementation/<subject>`. Load the-implementations-directory-holds-one-record-per-implementation and an-implementation-runs-on-a-branch-to-a-declared-end. The words after it, where any were typed, state the implementation's intent or question.
6. **`new with phases`**: create the implementation as `new` does, and ask for its phases. Load a-phase-starts-by-stating-its-goal too.
7. **`status [<implementation>]`**: report the implementation's phases, its state, what exists, and what is left, for the implementation named, or the one the conversation is on. Load implementation-status-reports-its-phases-its-state-what-exists-and-what-is-left and a-phase-starts-by-stating-its-goal.
8. **A change of state**, `start`, `complete`, `affirm`, `refute`, `inconclusive`, `defer`, `suspend`, `discontinue`, `obsolete`, `supersede`, `abandon`, or `resume`: change the implementation's state, as the root command of the same name does for an implementation. Load an-implementation-runs-on-a-branch-to-a-declared-end and the-implementations-directory-holds-one-record-per-implementation. `affirm` is the operator's declaration only, so the skill acts on it only when the operator typed it.
9. **`realize`** maps to no state an implementation takes. Say so, name `complete`, which concludes an implementation, and do nothing more.
10. **`start`** where no implementation is Open: create an implementation as `new` does, and write its record Active. The words after it, where any were typed, state its intent or question.
11. Step 8 acts on the implementation the conversation is on. Where that is not clear, or more than one implementation is open, ask which, through the selection interface.
12. Any other first word is not guessed at. Say it is not one of this command's subcommands, and ask which is meant, as step 4 does.
