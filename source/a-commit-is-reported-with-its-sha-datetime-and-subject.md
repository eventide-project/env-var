# A commit is reported with its SHA, datetime, and subject

**Trigger:** When creating a commit

**As the operator stated it:** After commiting, show the commit sha, datetime, and commit message heading

**After each commit it creates, the agent reports the commit in one line: its short SHA, its datetime, and its subject.** The SHA is in backticks. The datetime is the commit's, in the date-time-text format, in local time, with the zone. The subject is the first line of the commit message.

```
`e3ab6817` Sat Nov 21 2026 at 18:01:28 PT Cart totals include the shipping charge
```

**This holds for every commit the agent creates,** whatever led to it: `/commit`, `/commit-and-push`, a commit the operator selected, a commit made on a branch under unattended work, or a commit that records a merge. Where one act makes more than one commit, report each, one line to a commit, oldest first.

**Take the line from git, not from memory.** Read it from the commit just made: `` git log -1 --format='`%h` %cd %s' --date=format-local:'%a %b %-d %Y at %H:%M:%S' ``, with the local zone's abbreviation after the time. A SHA or a time written from memory can be wrong.

**A merge that fast-forwards creates no commit, so it takes no line.** Report it as the branch it moved to, as `master` fast-forwarded to `5027e80b`.

**Why:** the operator sees which commit holds the work, when it was made, and what it says, without running `git log`. The line is the same for every commit, so it reads the same wherever it appears.

**How to apply:** after each commit, read the commit's short SHA, datetime, and subject from git, and print them as one line, in that order.

## Compressed

1. After each commit the agent creates, report it in one line: the short SHA in backticks, the commit's datetime in date-time-text, local, with the zone, and the subject, the message's first line.

```
`e3ab6817` Sat Nov 21 2026 at 18:01:28 PT Cart totals include the shipping charge
```

2. This holds for every commit the agent creates: by `/commit`, by `/commit-and-push`, on the operator's selection, under unattended work, or recording a merge.
3. Where one act makes several commits, report each, one line to a commit, oldest first.
4. Read the line from git, never from memory: `` git log -1 --format='`%h` %cd %s' --date=format-local:'%a %b %-d %Y at %H:%M:%S' ``, with the local zone's abbreviation after the time.
5. A fast-forward merge creates no commit and takes no line. Report it as the branch it moved to, as `master` fast-forwarded to `5027e80b`.

## Compression

- 2026-12-16, compressed: compression 46%; checked: 10 directives, 10 kept, 0 less precise, 0 lost

Related:

- the commit-commits-the-work-on-the-current-branch rule — the report of a `/commit`
- the commit-and-push-commits-the-work-then-pushes-the-current-branch rule — the report of a `/commit-and-push`
- the `foundation` package's dates-and-times-are-written-in-named-formats rule — the date-time-text format

---

Authored by Scott Bellware on Wed Dec 16 2026 at 13:48:42 PT
