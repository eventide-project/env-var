# `/ready?` says whether a record is ready to implement

**Trigger:** When the operator types `/ready?` or `/r?`, or asks whether a record is ready to implement

**As the operator stated it:** A "/ready? <record>" command that responds whether the item is ready to implement. It has a "/r" shortcut alias

**`/ready? <record>` answers whether the record is ready to implement, and `/r?` is its shortcut alias.** The record is an item or an implementation record, named as `/work-status` names one: its row in the last printed list, as `i3`, its datetime, or words from its title. `/r` is not its alias. `/r` stays the `prose` package's shortcut for `/prose reject`.

**A record is ready to implement only where every detail is a Settled resolution, defaults included.** A detail the work would have to decide, or a default the record does not state, is an open question. A detail that the record's intent states, or that a rule already settles, is not open. The test is whether the work could start without asking the operator anything.

**A bare `/ready?` asks which record, through the selection interface, every time.** It does not take the record the conversation is on. Each current item and implementation is an option.

**A yes answers *Ready to implement.*, then asks, through the selection interface, whether to start the work.** Starting it is the `start` of the item or the implementation, as its own rule says. Where the operator declines, nothing is started.

**A no answers *Not ready to implement.*, then the open questions as a numbered list.** Each question names the detail and why the work cannot settle it alone, in one line.

**After a no, `/ready?` puts each open question to the operator, through the selection interface, and records each answer as a Settled resolution.** Each answer is a dated resolution in the record's `## Settled` section, with its log entry, as the item rules say. Where the operator escapes a question, the questions after it wait, as the selection rule says.

**Once the answers are recorded, `/ready?` checks the record again.** It answers *Ready to implement.*, with the offer to start, or *Not ready to implement.*, with the questions still open.

**A record not meant to be implemented answers *<record> is not implemented: it is a <kind>.*, as *it is a note*.** A note, a design, a list, and a concluded record are not implemented. Nothing is asked after this answer.

**`/ready?` is in the PROCESS command domain, beside `/next?`.** `/process help` prints its help. `/ready? help` and `/r? help` say that the command takes no `help`, name `/process help`, and do nothing more.

**Why:** work started with an open question stops at that question, or settles it without the operator. One command shows what is still open and settles each part before the work starts, so the work can run unattended on what the operator decided.

**How to apply:** on `/ready?` or `/r?`, find the record, or ask which. Answer *Ready to implement.* and offer to start, or *Not ready to implement.* and list the open questions. Then put each question, record each answer, and check again. A record not meant to be implemented gets the answer that it is not implemented.

## Compressed

1. `/ready? <record>`, or the operator asking whether a record is ready to implement, answers whether an item or an implementation record is ready to implement. `/r?` is its shortcut alias. `/r` is not: it stays the `prose` package's `/prose reject`.
2. Name the record as `/work-status` does: its row in the last printed list, its datetime, or words from its title. A bare `/ready?` asks which record, through the selection interface, every time, with each current item and implementation an option. It does not take the record the conversation is on.
3. A record is ready only where every detail is a Settled resolution, defaults included. A detail the work would decide, or a default not stated, is open. A detail the intent states or a rule settles is not. The test is whether the work could start without asking the operator anything.
4. A yes answers *Ready to implement.*, then asks, through the selection interface, whether to start the work, by the `start` of the item or implementation, as its own rule says. A decline starts nothing.
5. A no answers *Not ready to implement.*, then the open questions as a numbered list, each one line naming the detail and why the work cannot settle it alone.
6. After a no, put each open question through the selection interface. Record each answer as a dated Settled resolution with its log entry. Where the operator escapes one, the later ones wait, as the selection rule says.
7. Once the answers are recorded, check the record again. Answer *Ready to implement.* with the offer to start, or *Not ready to implement.* with what is still open.
8. A record not meant to be implemented, such as a note, a design, a list, or a concluded record, answers *<record> is not implemented: it is a <kind>.*, as *it is a note*. Ask nothing after it.
9. `/ready?` is in the PROCESS domain, beside `/next?`, and `/process help` prints its help. `/ready? help` and `/r? help` say the command takes no `help`, name `/process help`, and do nothing more.

## Compression

- 2026-12-16, compressed: compression 37%; checked: 26 directives, 21 kept, 3 less precise, 2 lost, 5 repairs; re-checked: 26 directives, 25 kept, 1 less precise, 0 lost. Left less precise: the compressed text does not name the record's `## Settled` section as where an answer is recorded, the one place a Settled resolution goes, which the items rule in the Related list settles

Related:

- the the-items-directory-holds-one-file-per-item rule — the item's Settled section and its start
- the a-log-entry-is-written-for-an-item-on-creation-on-each-settled-resolution-and-on-a-change-of-state rule — the log entry for each answer
- the present-every-prompt-to-the-operator-through-the-selection-ui rule — the questions, the offer to start, and an escaped question
- the an-implementation-runs-on-a-branch-to-a-declared-end rule — an implementation's start
- the next-takes-the-next-step-of-the-work-under-way rule — `/next?`, beside it in the PROCESS domain

---

Authored by Scott Bellware on Wed Dec 16 2026 at 12:40:27 PT
