# A project does not name its downstream consumers in its own files

A project's own files do not name the projects that **consume** it. Not the installed packages under `slasher/system/`, not the project's own working state under `slasher/local/`, and not the code or documentation beside them. This holds for a library, a package, a rule system, or anything else other projects install.

**What a consumer is, here.** A project named **only because it installed this one**. That is the whole of the test, and it is narrow on purpose — see what it does not reach, below.

## Why a consumer list does not belong in the project

Three reasons, and each would be sufficient on its own:

- **It inverts the dependency direction.** A package is depended *upon*. It does not depend on who depends on it. A package that knows its consumers has a reference running the wrong way, and every argument that keeps a package unaware of its use sites applies here unchanged.
- **A maintained list drifts, and its drift is silent.** A consumer added today is absent from the list until someone remembers, and nothing detects the omission. That is the same drifting corpus this system argues against wherever it appears — a record someone has to keep current beside a fact that changes without it.
- **The consumers are frequently not the project's to name.** A repository is public, and an installed rule is read on other people's machines. Another party's project, client, or repository named in passing is disclosed to everyone who reads the file, whatever the file was for. This is the disclosure concern, arriving through a list nobody thought of as a disclosure.

## What it does not reach

**A project named because a decision was about it.** The test is *why* the name is there, not whether the named project happens to consume this one. A project that is part of this project at large may be named. So may a reference project the method is shown through. Each is named because something was decided about it.

That is ordinary, and removing such a name would cost the record its subject. Slasher's own two are `website`, which is part of Slasher at large, and `constant`, the worked example the method is shown through. Neither is named as a consumer.

**A historical record that already names one.** A record states what was true when it was written and is not revised to suit a later convention. The one exception is disclosure, and it is the disclosure rule that governs it. The correction removes the name and keeps every claim true by stating it at a lower resolution.

The operator is the authority on what counts. This rule governs what is **written from now on**. It does not license going back through the records.

## Where the operational need goes instead

A tool sometimes genuinely has to reach the Slasher projects — to survey them, or to drive a refresh over them. What it reads is **per-machine configuration outside the repository**, under `~/.config/`. So the constraint holds without depending on a `.gitignore` staying correct. And the list is what it actually is: one operator's machine, not a fact about the project.

The tool itself is committed and names no consumer. It reads the configuration. That separation is what lets the tooling be shared while the list stays local.

**Why:** the pull toward a consumer list is real. It is the obvious way to answer *who needs this change*. Each of the three reasons above defeats it separately. The one that is easiest to miss is the third.

A list of consumers reads as internal bookkeeping right up until the repository is public. At that point it is a list of other people's projects, published by someone who was not thinking about publishing. Putting the operational answer in per-machine configuration keeps the capability without any of the three costs. So the rule forbids something that has an available substitute, rather than something that has none.

**How to apply:** do not name a downstream consumer in the project's files. Do not add a list of them for convenience. Where a tool must reach them, have it read a per-machine configuration file under `~/.config/`. Commit the tool without the list.

A decision may have been about that project, and its name is there for that. Leave it. The rule is about naming a project *as a consumer*. Leave historical records as written. Treat a name already in one as the disclosure rule's concern rather than this one's.

## Compressed

1. A project's own files do not name the projects that consume it.
2. This covers the installed packages under `slasher/system/`, the working state under `slasher/local/`, and the code and documentation beside them.
3. It holds for a library, a package, a rule system, or anything else other projects install.
4. A consumer is a project named only because it installed this one. That is the whole test.
5. Do not add a list of consumers for convenience.

## What it does not reach

1. The test is why the name is there, not whether the named project consumes this one.
2. A project named because a decision was about it may be named. Leave its name.
3. A project that is part of this project at large may be named, such as Slasher's `website`.
4. A reference project the method is shown through may be named, such as Slasher's `constant`.
5. Leave a historical record that already names a consumer as written. It is not revised to suit a later convention.
6. The one exception is disclosure, governed by the disclosure rule, not this one. A consumer's name already in a record is that rule's concern.
7. That correction removes the name and keeps every claim true by stating it at a lower resolution.
8. The operator is the authority on what counts as a consumer.
9. This rule governs what is written from now on. It does not license going back through the records.

## Where the operational need goes instead

1. Where a tool must reach the Slasher projects, such as to survey or refresh them, it reads per-machine configuration outside the repository.
2. That configuration lives under `~/.config/`, not in a gitignored file inside the repository.
3. Commit the tool. It names no consumer and only reads the configuration.

## Compression

- 2026-10-24, compressed: compression 0.56, change 0.73, solubility 43 → 83, clarity 0.60 → 0.86, 16 directives, 16 kept, 0 less precise, 0 lost, after 2 repairs, re-checked kept
- 2026-10-28, revised: Why points removed, solubility 83 → 84, clarity 0.86 → 0.89; checked: 17 directives, 17 kept, 0 less precise, 0 lost

## History

Until Sun Nov 15 2026 this rule said "consuming project" for a Slasher project, and named the registry `consuming-projects.toml` and its reader `read-consuming-projects.sh` where it named them.

Until Sun Oct 25 2026 this rule was named a-project-does-not-name-its-consumers.

Related:

- the disclosure-is-the-one-reason-to-edit-a-historical-record rule — a name already recorded
- the a-projects-binding-rules-are-recorded-in-its-packages-and-its-local-rules-directory rule

---

Authored by Scott Bellware on Tue Aug 4 2026 at 10:16:51 PT
Changed by Scott Bellware on Sun Aug 9 2026 at 18:06:52 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 18:14:48 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 20:18:59 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 21:29:23 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 21:43:08 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 22:40:54 PT
Changed by Scott Bellware on Tue Aug 11 2026 at 00:34:07 PT
Changed by Scott Bellware on Wed Oct 14 2026 at 21:08:35 PT
Changed by Scott Bellware on Wed Oct 21 2026 at 14:57:52 PT
Changed by Scott Bellware on Sat Oct 24 2026 at 15:50:21 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:13:00 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:23:15 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:22:08 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 18:45:53 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:06:51 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:29:24 PT
Changed by Scott Bellware on Fri Nov 6 2026 at 20:47:18 PT
Changed by Scott Bellware on Sun Nov 15 2026 at 23:44:42 PT
Changed by Scott Bellware on Sun Nov 29 2026 at 10:08:08 PT
