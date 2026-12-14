# The work-sessions directory holds one record per work session

`slasher/local/logs/work-sessions/` holds **work session records**: the communicable, chronological narrative of a discrete work session between an operator and Claude. A work session is a unit of the operator's work. It may run a few hours, a whole day, or span more than a day. Its boundaries are the discrete piece of work, not a fixed clock.

- **What a work session record is.** The **guided tour** of the work session — what was asked and what was concluded at each step, in order, with the settled vocabulary defined as it arises. It is written to be *read by a person*, so its job is orientation and reasoning, not truth-of-record.
- **It is not the source of truth.** The durable records are: the binding rules (`slasher/system/`, `slasher/local/rules/`), the project's items (`slasher/local/items/`), the log (`slasher/local/logs/log/`), and the implementation records (`slasher/local/implementations/`). The work session record **points to** them throughout. They are authoritative, and the work session record is the narrative that ties them together and preserves the reasoning behind each fork.
- **When it is written.** At the end of a work session that produced substantial dialogue, decisions, or discovery worth a durable narrative — on the operator's request, or when the agent recognizes the work session has accumulated such work and proposes recording it. A trivial work session needs no record. The work session record is not a per-session obligation. **The agent also proposes recording at a conclusion it carries out:** when it concludes a feature, an experiment, or a phase, or takes an item to Completed, Realized, Abandoned, or Superseded. Each is a discrete act the agent takes, so the proposal cannot be missed there.
- **How the recording is asked.** When the agent raises the question of recording a work session, it puts the decision through the **AskUserQuestion** selection UI, not a free-text prose question. It offers three options, each naming it a **work session record**: **write a new work session record** for the work, **amend the previous work session record**, or **don't write a work session record**. The amend option names the previous record in a few words, as in *Amend the previous work session record, "Checkout payments"*, so the operator knows which record it is. The operator's selection decides it. **The prompt says "work session"** — the directory is `work-sessions/`, a work session here is a unit of the operator's work, and the shortened form invites the reader to supply some other sense of "session". (A direct instruction from the operator to write or amend a record needs no such prompt — the question isn't being asked.)
- **Naming.** A work session record is a dated working-state artifact, so it takes the ISO-8601-UTC filename prefix (see the file-names rule): `YYYY-MM-DDTHH-MM-SSZ-<name>.md`.

## The shape of a work session record

Titled `# Work Session — <name>`, it reads in this order. Its title carries no date, since its file name prefix carries the moment it was written. **Records written before 2026-08-03 are titled `# Session — …`** and keep that word. A record states what it stated when it was written. Retitling it would edit a historical record to suit a later convention.

- **Opening summary** — a short paragraph naming what the work session *was*: its arc (started as X, became Y, ended with Z).
- **Framing note** — that this is the communicable record / guided tour, and that the durable records are the source of truth the narrative points to.
- **Chronological body** — numbered sections (`## 1.`, `## 2.`, …) walking the work session in order. Each states what was asked and concluded at that step, with settled vocabulary defined as it arises, and inline pointers to the durable records the step produced.
- **Takeaways** — the settled conclusions, compressed to a few bullets.
- **Glossary** — the terms settled during the work session, each with its literal definition.
- **Where the durable records live** — pointers to the rules, notes, log entries, experiments, and code the work session produced.
- Optionally, a **reflective closing note** on the work session itself.
- A **provenance footer** — like every working-state artifact, a work session record ends with the `Authored by … / Changed by …` footer, so the file stands on its own. See the working-state-artifacts-carry-a-provenance-footer rule (the shared convention and its reason) and the record-a-rules-authorship-in-a-provenance-footer rule (the format).

**Why:** the durable records capture *what* was decided. The reasoning and the arc of a work session are easy to lose and expensive to reconstruct. That is how the thinking moved, why a fork was taken, and what vocabulary settled.

A narrative work session record preserves that arc as a communicable whole. It points to the durable records rather than restating them. So it stays a route through the records rather than a second source of truth. The format lives here, with the directory convention, the same way the experiment and loop-record formats live with theirs.

**A work session record is not shaped like a plan.** It records the *past*, while a plan and a design look forward.

**How to apply:** at a substantial work session's end, write a work session record here. It narrates the work session chronologically per the shape above. It defines the settled vocabulary, and points to the durable records it produced. It ends with a provenance footer in the record-a-rules-authorship-in-a-provenance-footer format.

When *you* raise the question of recording, rather than being told to, put it through the AskUserQuestion selection UI. It carries the three options, each naming a **work session record**: a new one, amending the previous one, named in a few words, or none. Let the operator's selection decide.

## Compressed

1. `slasher/local/logs/work-sessions/` holds work session records.
2. A work session record is the chronological narrative of one discrete work session between an operator and Claude.
3. A work session is a unit of the operator's work. It may last hours, a day, or longer.
4. The discrete piece of work sets a work session's boundaries, not a fixed clock.
5. A work session record is the guided tour of the work session. It gives what was asked and concluded at each step, in order.
6. It defines settled vocabulary as that vocabulary arises.
7. It is written for a person to read. Its job is orientation and reasoning, not truth-of-record.
8. It is not the source of truth. The durable records are authoritative.
9. The durable records are the binding rules (`slasher/system/`, `slasher/local/rules/`), the items (`slasher/local/items/`), the log (`slasher/local/logs/log/`), and the implementation records (`slasher/local/implementations/`).
10. The record points to the durable records throughout. It does not restate them.
11. The record keeps the reasoning behind each fork in the work. It ties the durable records together as a narrative and keeps the arc.
12. Write a record at the end of a work session that produced substantial dialogue, decisions, or discovery worth keeping as a narrative.
13. Write it when the operator asks. Or propose it when the agent sees the work session has built up such work.
14. A trivial work session needs no record. A record is not required for every session.
15. Also propose it when the agent concludes a feature, an experiment, or a phase, or takes an item to Completed, Realized, Abandoned, or Superseded.
16. When the agent raises the question of recording, it asks through the AskUserQuestion selection UI, not as a prose question. The prompt offers three options, each naming a **work session record**: **write a new work session record**, **amend the previous work session record**, or **don't write a work session record**. The amend option names the previous record in a few words.
17. The operator's selection decides.
18. The prompt says "work session", never the shortened "session".
19. A direct instruction from the operator to write or amend a record needs no prompt.
20. Name a record with the ISO-8601-UTC filename prefix, per the file-names rule: `YYYY-MM-DDTHH-MM-SSZ-<name>.md`.

## The shape of a work session record

1. Title the record `# Work Session — <name>`. The title carries no date.
2. Records written before 2026-08-03 are titled `# Session — …`. Keep that word. Do not retitle them `# Work Session — …`.
3. The parts appear in the order below.
4. **Opening summary**: a short paragraph naming what the work session was, as its arc. For example, it started as X, became Y, and ended with Z.
5. **Framing note**: states that this is the communicable record, or guided tour. It states that the durable records it points to are the source of truth.
6. **Chronological body**: numbered sections (`## 1.`, `## 2.`, …) walking the work session in order.
7. Each section states what was asked and concluded at that step.
8. Each section defines settled vocabulary as it arises.
9. Each section points inline to the durable records that step produced.
10. **Takeaways**: the settled conclusions, compressed to a few bullets.
11. **Glossary**: the terms settled during the work session, each with its literal definition.
12. **Where the durable records live**: pointers to the rules, notes, log entries, experiments, and code the work session produced.
13. Optionally, a **reflective closing note** on the work session itself.
14. A **provenance footer**: the record ends with the `Authored by … / Changed by …` footer, like every working-state artifact.
15. The footer follows the working-state-artifacts-carry-a-provenance-footer rule and the record-a-rules-authorship-in-a-provenance-footer format.
16. A work session record is not shaped like a plan. It records the past. This convention defines that format, alongside the directory.

## Compression

- 2026-10-24, compressed: compression 0.33, change 0.61, solubility 18 → 45, clarity 0.32 → 0.75, 38 directives, 38 kept, 0 less precise, 0 lost, after 2 repairs, re-checked kept
- 2026-10-25, revised: point 18 takes the new wording, that every prompt says work session; not checked
- 2026-10-27, re-checked: 34 directives, 34 kept, 0 less precise, 0 lost
- 2026-10-28, revised: Why points removed, solubility 45 → 46, clarity 0.75 → 0.77; checked: 36 directives, 36 kept, 0 less precise, 0 lost
- 2026-11-05, revised: the agent also proposes a record at a conclusion it carries out; checked: 36 directives, 34 kept, 1 less precise, 1 lost, 1 repair, restoring that a design is read against the records and never regenerated from them; re-checked: 36 directives, 36 kept, 0 less precise, 0 lost
- 2026-11-07, revised: the design reconciliation asked after a record is written is removed, as the engineer directed; checked: 36 directives, 35 kept, 1 less precise, 0 lost, 1 repair, restoring that the recording question is asked through the selection UI; re-checked: 36 directives, 36 kept, 0 less precise, 0 lost
- 2026-11-07, revised: the second option reads *amend the previous work session record* and names that record in a few words, and a direct instruction is to write or amend; checked: 40 directives, 40 kept, 0 less precise, 0 lost
- 2026-11-11, revised: an observation item is a note, a term the engineer settled; not re-checked
- 2026-11-14, revised: *started* replaces *began*, and Completed replaces Done in point 15; not re-checked
- 2026-11-15, revised: a record is written at a work session's end, where it said close, as point 12; not re-checked
- 2026-11-20, revised: progression replaces implementation in the record sense, a term swap the engineer settled; not re-checked
- 2026-11-22, revised: dates and times take the named formats, a record's title carries no date, and a journal entry carries no datetime line; checked: 27 directives, 27 kept, 0 less precise, 0 lost
- 2026-12-14, revised: *implementation* replaces *progression*, a swap of one term for another the operator settled; not re-checked

## History

Until Sun Nov 22 2026 the record was titled `# Work Session — <name> (<date>)`, with the date written as `Mon Jan 1 2026 18:06`. The dates-and-times-are-written-in-named-formats rule settled that a record's title carries no date, and the titles already written lost their dates in the datetime-normalization migration.

Until Fri Nov 20 2026 this rule said implementation where it now says progression, in the sense of a feature or an experiment and its record. The progression-replaces-implementation work item settled the change.

Until Sun Nov 15 2026 this rule said a record is written at a work session's *close*, where it now says its *end*. The begin, start, end, conclude work item settled that a work session ends.

Until Sat Nov 14 2026 this rule said a work session *began* as something, where it now says *started*, and named Done among the states that prompt a work session record. The begin, start, end, conclude work item settled *start* as the standard word, and Completed as a work item's concluding state.

Until Wed Nov 11 2026 this rule named an observation, tagged `[observation]`, where it now names a note, tagged `[note]`.

Until Sat Nov 7 2026 the second option read *append the previous work session record*, and did not name the record. The engineer settled that it reads *amend*, since bringing a record up to date changes more than its end, and that it names the record in a few words.

Until Sat Nov 7 2026, after a record was written, the agent asked whether the work session's output changed the design or the design had fallen behind it, with the options *update the design*, *the design stands*, and *no design bears on this work session*. The engineer removed the question as obsolete.

Until Thu Nov 5 2026 the agent proposed a record only at a work session's close.

Later on Thu Nov 5 2026 the engineer had it pre-loaded, so the agent offers a work session record as a session closes, as it did before its trigger was reworded.

Until Thu Nov 5 2026 its trigger read *When a work session is closing, or the engineer asks for a work session record*, which was not a safe one.

The rule was written in `foundation` rather than in the `plan` package on that ground. That package was included in `foundation` on 2026-08-03, so the distinction no longer decides where a format lives.

Until Sun Oct 25 2026 the statement that the prompt always says "work session" sat in the recording prompt's bullet alone, and How to apply worded the design reconciliation's third option as "no design bears on this session". The engineer settled that every prompt this convention puts says "work session", and How to apply now says it too.

Until Sun Oct 25 2026 this rule was named work-sessions-convention and titled "`waytide/local/logs/work-sessions/` — the narrative record of a work session".

Until Mon Oct 26 2026 this rule called the log "the decision log". The engineer settled that it is the log, since its entries record more than decisions.

Until Mon Oct 26 2026 this rule called the records under `logs/` "the running records". The engineer settled that they are the contemporaneous, historical records.

Until Mon Oct 26 2026 this rule was named a-work-session-record-is-the-narrative-of-one-work-session and titled "A work session record is the narrative of one work session".

Related:

- the the-implementations-directory-holds-one-record-per-implementation rule and the the-items-directory-holds-one-file-per-item rule — the sibling artifact conventions
- the record-a-rules-authorship-in-a-provenance-footer rule — the footer's format
- the present-every-prompt-to-the-operator-through-the-selection-ui rule — why every prompt goes through the selection UI
- the the-log-holds-one-file-per-entry-with-a-one-line-title rule
- the notes rule
- the the-logs-directory-holds-the-contemporaneous-historical-records rule — the contemporaneous, historical records this sits among

---

Authored by Scott Bellware on Wed Jul 22 2026 at 8 PM PT
Changed by Scott Bellware on Wed Jul 22 2026 at 8 PM PT
Changed by Scott Bellware on Wed Jul 22 2026 at 10 PM PT
Changed by Scott Bellware on Mon Jul 27 2026 at 14:30:44 PT
Changed by Scott Bellware on Thu Jul 30 2026 at 10:27:32 PT
Changed by Scott Bellware on Thu Jul 30 2026 at 10:43:27 PT
Changed by Scott Bellware on Fri Jul 31 2026 at 23:37:12 PT
Changed by Scott Bellware on Sat Aug 1 2026 at 16:34:12 PT
Changed by Scott Bellware on Mon Aug 3 2026 at 13:42:18 PT
Changed by Scott Bellware on Mon Aug 3 2026 at 14:36:41 PT
Changed by Scott Bellware on Mon Aug 3 2026 at 14:41:55 PT
Changed by Scott Bellware on Tue Aug 4 2026 at 00:05:31 PT
Changed by Scott Bellware on Wed Aug 5 2026 at 01:03:00 PT
Changed by Scott Bellware on Wed Aug 5 2026 at 10:57:02 PT
Changed by Scott Bellware on Wed Aug 5 2026 at 11:16:34 PT
Changed by Scott Bellware on Wed Aug 5 2026 at 12:13:51 PT
Changed by Scott Bellware on Wed Aug 5 2026 at 21:32:50 PT
Changed by Scott Bellware on Wed Aug 5 2026 at 22:15:04 PT
Changed by Scott Bellware on Sat Aug 8 2026 at 14:32:48 PT
Changed by Scott Bellware on Sun Aug 9 2026 at 18:06:52 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 18:14:48 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 20:18:59 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 21:29:23 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 21:43:08 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 22:40:54 PT
Changed by Scott Bellware on Tue Aug 11 2026 at 00:34:07 PT
Changed by Scott Bellware on Tue Aug 11 2026 at 02:41:09 PT
Changed by Scott Bellware on Tue Aug 11 2026 at 05:06:31 PT
Changed by Scott Bellware on Mon Aug 17 2026 at 22:31:36 PT
Changed by Scott Bellware on Mon Aug 17 2026 at 23:16:30 PT
Changed by Scott Bellware on Tue Aug 18 2026 at 09:24:07 PT
Changed by Scott Bellware on Tue Aug 18 2026 at 13:41:52 PT
Changed by Scott Bellware on Tue Aug 18 2026 at 17:26:42 PT
Changed by Scott Bellware on Sat Oct 10 2026 at 09:18:53 PT
Changed by Scott Bellware on Tue Oct 20 2026 at 21:03:38 PT
Changed by Scott Bellware on Wed Oct 21 2026 at 09:37:27 PT
Changed by Scott Bellware on Sat Oct 24 2026 at 15:50:33 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 15:57:38 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:22:03 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:22:14 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:22:19 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:22:48 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:23:04 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:23:41 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 14:42:32 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:02:18 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:03:07 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:12:23 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:13:10 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:38:10 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:06:51 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:19:36 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:29:24 PT
Changed by Scott Bellware on Thu Nov 5 2026 at 20:41:02 PT
Changed by Scott Bellware on Thu Nov 5 2026 at 20:51:20 PT
Changed by Scott Bellware on Thu Nov 5 2026 at 20:54:41 PT
Changed by Scott Bellware on Fri Nov 6 2026 at 20:47:18 PT
Changed by Scott Bellware on Sat Nov 7 2026 at 02:26:13 PT
Changed by Scott Bellware on Sat Nov 7 2026 at 11:56:50 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 10:44:56 PT
Changed by Scott Bellware on Sat Nov 14 2026 at 16:03:08 PT
Changed by Scott Bellware on Sat Nov 14 2026 at 17:31:35 PT
Changed by Scott Bellware on Fri Nov 20 2026 at 00:22:11 PT
Changed by Scott Bellware on Sun Nov 22 2026 at 13:01:15 PT
Changed by Scott Bellware on Sun Nov 29 2026 at 10:08:08 PT
Changed by Scott Bellware on Mon Dec 14 2026 at 12:04:12 PT
