# The migration directory holds the plans for moving or restructuring content

`slasher/local/migration/` holds **migration records**: the execution plans for moving or restructuring content, and the record of how each move actually went. **A migration is a structural change**: content moved across a repository boundary, or the layout of a project's files changed within one. **A change to a norm or standard that existing content must be conformed to is a migration too**: a tag renamed, a term substituted, or a format changed, where records already written carry the old form.

- **When to use:** content is to cross out of this repository or into it, or the structure it sits in is to change. A library extracted into its own repository, a body of work moved to a project that will own it, one repository split into several or several merged into one, or existing conventions migrated into an installed system. A directory renamed or regrouped, as the contemporaneous, historical records were grouped under `logs/`, or a set of files restructured, is a migration too. If content ends up under a different root, or in a different structure, it belongs here. So does a change to a norm or standard, such as the `[work-item]` tag becoming `[work]`, when existing content in this repository or in a Slasher project has to be conformed to it.
- **A migration may change a historical record to conform it to the changed norm or standard.** A log entry, a loop record, a work session record, a concluded implementation record, and a record's file name are each conformed with the rest, so the old form does not survive in them. **As the operator stated it:** migrations are permitted to make changes to historical information in order to conform it to new contracts. Outside a migration, a historical record is still edited only for disclosure, per the disclosure-is-the-one-reason-to-edit-a-historical-record rule. **Within a migration, this rule takes precedence over that one.** **As the operator stated it:** The migration rule takes precedence. Outside of a migration, the disclosure rule stands.
- **What distinguishes it from an item that sequences work.** Such an item sequences a **build**, against something this repository settled. A migration plan sequences a change to **where existing content lives, or to the form it is written in**: the order matters because content is unavailable or duplicated in between, a reference to the old place breaks until it is reconciled, and content in the old form does not match its rules until it is conformed. Across repositories, the increments land in two, and the plan is not concluded when this repository's part is done.
- **The record stays after the content has moved.** This is the reason the directory is separate and the reason a migration record is not deleted on completion. When content moves, the trail of **where it went and why** is lost unless something here holds that trail. A reader asking what became of something finds the answer here, rather than having to know where to look next.
- **Format:** the same frontmatter-free markdown as rules — a `# <title>`, then prose. State the **source and destination** outright — the repositories, or the old and new places within one — the **increments in order**, and what is true in between — what is duplicated, what is unavailable, and what is authoritative while the move is under way. Record what actually happened against the plan as the work proceeds.
- **Provenance footer:** end the file with the `Authored by … / Changed by …` footer, like every working-state artifact — see the working-state-artifacts-carry-a-provenance-footer rule.
- **Naming:** the filename follows the ISO-8601-UTC prefix convention (see the file-names rule). **Records written before this convention reached a project keep the names they were given** — a datetime is not revised to a resolution it never had, per the a-time-value-carries-minutes-and-seconds rule.

**Why:** a structural change is the operation most likely to lose content and least likely to be recoverable when it does. It is ordered. Content has to arrive before it can be depended on. It has to stop being authoritative in one place before it becomes authoritative in another. And the state in between is a state neither the old place nor the new one fully describes.

Planning it where the content is before it moves puts the plan beside it. Keeping the record afterward leaves a trail from the place a reader will look first. Without a named home, such a plan goes in with the project's items, where it reads as ordinary build work. Or it goes into a chat, where it does not survive the session.

**How to apply:** before moving content across a repository boundary, restructuring where it lives, or conforming it to a changed norm or standard, write a record here. It names the source and destination, the increments in order, and what is true while the move is under way. Record what happened against it as the work proceeds, and **keep the record** once the content has moved. Do not use an ordinary item for a migration. Do not delete a migration record on completion.

## Compressed

1. `slasher/local/migration/` holds migration records.
2. A migration record is the execution plan for moving or restructuring content, and the record of how the move actually went. A migration is a structural change: content moved across a repository boundary, or the layout of a project's files changed within one.
3. Plan and record here any content leaving this repository for another, or arriving from one, and any change to the structure content sits in.
4. Plan a move here when content ends up under a different root, or in a different structure.
5. Examples: a library extracted into its own repository, or work moved to a project that will own it.
6. Further examples: one repository split into several, several merged into one, existing conventions migrated into an installed system, or a directory renamed or regrouped.
7. A change to a norm or standard that existing content must be conformed to is a migration too: a tag renamed, a term substituted, or a format changed, where records already written carry the old form. Example: the `[work-item]` tag becoming `[work]`, in this repository or in a Slasher project. The migration conforms historical records too: log entries, loop records, work session records, concluded implementation records, and record file names. Outside a migration, a historical record is edited only for disclosure, per the disclosure-is-the-one-reason-to-edit-a-historical-record rule. Within a migration, this rule takes precedence over that one.
8. Do not use an ordinary item for a migration.
9. An item sequences a build, against something this repository settled.
10. A migration plan sequences a change to where existing content lives, or to the form it is written in. Across repositories, its increments land in two.
11. Its order matters because content is unavailable or duplicated in between, a reference to the old place breaks until it is reconciled, and content in the old form does not match its rules until it is conformed. Content arrives in its new place before anything depends on it there, and stops being authoritative in the old place before it becomes authoritative in the new.
12. Across repositories, the plan is not concluded when this repository's part is done.
13. A migration may realize a settled item, or be mechanical enough to need none.
14. A migration record is one document, not entries that accrue like the contemporaneous, historical records under `logs/`.
15. Revise the record while the migration runs.
16. Write it where the content is, before moving content across a repository boundary, restructuring where it lives, or conforming it to a changed norm or standard.
17. Use the same frontmatter-free markdown as rules: a `# <title>`, then prose.
18. State the source and destination outright: the repositories, or the old and new places within one.
19. State the increments in order.
20. State what is true in between: what is duplicated, what is unavailable, and what is authoritative while the move is under way.
21. Record what actually happened against the plan as the work proceeds.
22. Keep the record after the content has moved, as the trail of where it went and why. Do not delete it on completion.
23. End the file with the `Authored by … / Changed by …` footer, per the working-state-artifacts-carry-a-provenance-footer rule.
24. The filename follows the ISO-8601-UTC prefix convention of the file-names rule.
25. Records written before this convention reached a project keep their names. A datetime is not revised to a resolution it never had, per the a-time-value-carries-minutes-and-seconds rule.

## Compression

- 2026-10-24, compressed: compression 0.34, change 0.63, solubility 33 → 68, clarity 0.33 → 0.76, 14 directives, 14 kept, 0 less precise, 0 lost
- 2026-10-27, re-checked: 16 directives, 15 kept, 1 less precise, 0 lost, 1 repair, re-checked kept
- 2026-10-28, revised: Why points removed, solubility 68 → 64, clarity 0.76 → 0.76; checked: 15 directives, 15 kept, 0 less precise, 0 lost
- 2026-10-29, revised: a change to a norm or standard is a migration too; checked: 21 directives, 19 kept, 2 less precise, 0 lost, 2 repairs; re-checked: 21 directives, 21 kept, 0 less precise, 0 lost
- 2026-11-15, revised: *conclude* replaces *finish*; not re-checked
- 2026-11-19, revised: a migration conforms historical records too; checked: 44 directives, 40 kept, 1 less precise, 3 lost, 4 repairs; re-checked: 44 directives, 43 kept, 1 less precise, 0 lost, 1 repair; re-checked: 44 directives, 43 kept, 1 less precise, 0 lost, 1 repair; re-checked: 44 directives, 44 kept, 0 less precise, 0 lost
- 2026-11-20, revised: within a migration, this rule takes precedence over the disclosure rule; checked: 45 directives, 45 kept, 0 less precise, 0 lost
- 2026-11-20, revised: progression replaces implementation in the record sense, a term swap the engineer settled; not re-checked
- 2026-12-14, revised: *implementation* replaces *progression*, a swap of one term for another the operator settled; not re-checked

## History

Until Fri Nov 20 2026 this rule said implementation where it now says progression, in the sense of a feature or an experiment and its record. The progression-replaces-implementation work item settled the change.

Until Fri Nov 20 2026 this rule did not say it takes precedence over the disclosure-is-the-one-reason-to-edit-a-historical-record rule within a migration.

Until Thu Nov 19 2026 this rule did not say a migration may change a historical record. A historical record was edited only for disclosure, migration or not.

Until Sun Nov 15 2026 this rule said "consuming project" for a Slasher project, and named the registry `consuming-projects.toml` and its reader `read-consuming-projects.sh` where it named them.

Until Sun Nov 15 2026 this rule said *finish* where it now says *conclude*. The begin, start, end, conclude work item settled that *conclude* replaces *finish*.

Until Thu Nov 5 2026 this rule was loaded on demand, on the trigger *When planning to move content across a repository boundary, to restructure, rename, or regroup a project's files, or to conform existing content to a changed norm or standard*. Its trigger was not a safe one, so it is pre-loaded.

Until Sun Oct 25 2026 the Related entry for the logs-directory rule said a migration record "is written to be executed rather than to account for what happened", while the body says the record also holds how the move actually went. The engineer settled that the record is written ahead of the move and then records what happened against the plan.

Until Sun Oct 25 2026 this rule was named migration-convention and titled "`waytide/local/migration/` — execution plans for transitions of content between repository boundaries".

Until Mon Oct 26 2026 this rule called the records under `logs/` "the running records". The engineer settled that they are the contemporaneous, historical records.

Until Mon Oct 26 2026 this rule was named the-migration-directory-holds-the-plans-for-moving-content-across-a-repository-boundary and titled "The migration directory holds the plans for moving content across a repository boundary".

Until Mon Oct 26 2026 a migration was defined as a move of content across a repository boundary, and work inside the repository went to an ordinary item. The engineer settled that a migration is a structural change, which includes restructuring content within one repository.

Until Thu Oct 29 2026 a migration was a structural change only: content moved across a repository boundary, or restructured within one. The engineer settled that a change to a norm or standard that existing content must be conformed to is a migration too.

Related:

- the project's planning records — a migration sequences a change to where existing content lives, where those sequence a build, and a migration may realize a settled item or be mechanical enough to need none
- the file-names rule — the filename prefix
- the working-state-artifacts-carry-a-provenance-footer rule
- the disclosure-is-the-one-reason-to-edit-a-historical-record rule — the one reason a historical record is edited outside a migration
- the the-logs-directory-holds-the-contemporaneous-historical-records rule — the contemporaneous, historical records, which a migration record is not: it is one document rather than entries that accrue, it is revised while the migration runs, and it is written ahead of the move to be executed, then records what happened against the plan as the move runs

---

Authored by Scott Bellware on Sun Aug 2 2026 at 20:13:27 PT
Changed by Scott Bellware on Wed Aug 5 2026 at 01:03:00 PT
Changed by Scott Bellware on Wed Aug 5 2026 at 10:57:02 PT
Changed by Scott Bellware on Thu Aug 6 2026 at 00:21:42 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 18:14:48 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 20:18:59 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 21:29:23 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 22:50:46 PT
Changed by Scott Bellware on Tue Aug 11 2026 at 02:41:09 PT
Changed by Scott Bellware on Mon Aug 17 2026 at 22:31:36 PT
Changed by Scott Bellware on Tue Aug 18 2026 at 16:22:08 PT
Changed by Scott Bellware on Tue Aug 18 2026 at 16:41:26 PT
Changed by Scott Bellware on Tue Aug 25 2026 at 10:52:18 PT
Changed by Scott Bellware on Wed Oct 21 2026 at 09:37:27 PT
Changed by Scott Bellware on Sat Oct 24 2026 at 15:50:22 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 14:36:54 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:22:19 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:22:25 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:12:23 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:13:10 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:16:22 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:18:41 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:06:51 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:29:24 PT
Changed by Scott Bellware on Thu Oct 29 2026 at 18:38:54 PT
Changed by Scott Bellware on Thu Nov 5 2026 at 20:41:02 PT
Changed by Scott Bellware on Fri Nov 6 2026 at 20:47:18 PT
Changed by Scott Bellware on Sat Nov 14 2026 at 17:36:24 PT
Changed by Scott Bellware on Sun Nov 15 2026 at 23:44:42 PT
Changed by Scott Bellware on Thu Nov 19 2026 at 23:55:45 PT
Changed by Scott Bellware on Thu Nov 19 2026 at 23:58:05 PT
Changed by Scott Bellware on Fri Nov 20 2026 at 00:06:33 PT
Changed by Scott Bellware on Fri Nov 20 2026 at 00:22:11 PT
Changed by Scott Bellware on Sun Nov 29 2026 at 10:08:08 PT
Changed by Scott Bellware on Mon Dec 14 2026 at 12:04:12 PT
