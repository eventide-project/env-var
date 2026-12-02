# Present every prompt to the operator through the selection UI

Every time you prompt the operator to make a selection, a decision, or an answer, present it through the interactive **selection UI**. That is the `AskUserQuestion` tool. That holds for **any** prompt. Never use a prose question or a hand-typed list. Each genuine candidate is an option.

**The UI requires at least two options. Do not invent an option to reach the floor.** Present every genuine candidate the agent finds.

**The agent cannot establish that no other option exists**, only that it found no other genuine one. Its candidates are drawn from what it has seen, and the best answer is often one only the operator can produce. So a search made to reach two options finds something whether or not it is real, and presents an absurdity as a viable choice. Do not search to fill the place, and do not say the lone candidate is the only possibility.

**Where there is one genuine candidate, offer it and its negative.** The negative reads *Something else — say what to change*, so its label says what happens next: the operator describes the alternative. The negative is a real answer to the question, not an invented option.

**As the operator stated it:** The option "Don't accept" is hard to understand when presented to the user as a selection.

**Why:** the selection UI is what makes responsibility transfer legibly and the same way every time. Routing *all* prompts through it keeps the operator's decision points consistent and easy to act on, and stops a decision from being buried inside prose. The two-option floor is a forcing function. It pushes toward finding the real decision rather than presenting a single proposal for approval. A single proposal puts the operator in the position of ratifying an answer rather than producing one.

**How to apply:** whenever you would ask the operator to decide or answer. That covers a design decision, a "which approach", a confirmation to proceed or commit, and a clarification between interpretations. Use the selection UI, one option per genuine candidate.

Present the genuine candidates you find. Never invent an option to reach two, and never claim the one you found is the only one.

Reserve plain prose for statements, reports, and explanations that are **not** asking the operator to choose.

**Where the operator escapes a selection, do not put it again on your own.** The operator escapes it by refusing it, by stopping it to clarify, or by interrupting it. Say where the work stopped, and wait. Put the question again only when the operator asks for it, as with `/ask-again` or `/aa`, or after a clarification the operator asked for. The question the work reaches next is still put without waiting.

**As the operator stated it:** Desist from presenting the selection UI in a loop automatically. It doesn't provide opportunity for the user to digest. And: I want the original question put to the user automatically, but not the repeat of the question if the user escapes the selection UI.

## The selection carries the explanation

**The selection is the part of a prompt the operator sees.** Text written before it in the same response may be hidden. Focus mode shows only the last text of a response, and a tool call ends what comes before it. An open selection may show only itself. So put everything the operator needs to answer in the selection, and write none of it only in the chat.

**The question states the point first, in a sentence or two, and what it depends on.** Where the options need setting out, the question numbers them in its own text, each with what it does.

**Each option's description says what that option does and what it gives up**, in enough words to decide by.

**Where an option has a code example, its description carries the example's key line**, the one that tells it apart. Where the operator needs the whole example to decide, it does not fit the selection. Show the examples as the next paragraph says, in the response before the selection. Use no preview. A preview shows a few lines, with no way to the rest.

**Where the explanation will not fit the selection, end the response with the explanation, and ask nothing.** It is then the response's last text, which focus mode shows. Put the selection in the next response. Show a code example there in a fenced code block with a language tag, its indentation kept, under a short label.

**As the operator stated it:** The selection UI is hiding/replacing the explanitory text after the explanitory text is presented. And, of a code example in an option's preview: The preview only shows a few lines with no wat to the hidden content

**Why:** the explanation printed in the chat before a selection was not seen. Focus mode hides text written before a tool call, and the open selection can hide it too. The part the operator does see, the question and its options, was the part this rule kept small. The selection now carries the substance, and an explanation too long for it ends a response on its own.

## Compressed

1. Every time you prompt the operator for a selection, a decision, or an answer, present it through the selection UI, the `AskUserQuestion` tool.
2. This holds for any prompt.
3. Never use a prose question or a hand-typed list.
4. Each genuine candidate is an option.
5. The UI requires at least two options. Do not invent an option to reach that floor.
6. Present every genuine candidate you find.
7. Do not search for options just to fill the second place.
8. Do not say that a lone candidate is the only possibility.
9. Where there is one genuine candidate, offer it and its negative, labelled *Something else — say what to change*.
10. A prompt includes a design decision, a "which approach", a confirmation to proceed or commit, and a clarification between interpretations.
11. Keep plain prose for statements, reports, and explanations that do not ask the operator to choose.
12. Where the operator escapes a selection, by refusing it, stopping it to clarify, or interrupting it, do not put it again on your own. Say where the work stopped, and wait. Put it again when the operator asks, as with `/ask-again` or `/aa`, or after a clarification they asked for. Put the next question the work reaches without waiting.

## In the selection

1. Put all the operator needs to answer in the selection. Text before it may be hidden.
2. The question opens with the point and what it depends on, in a sentence or two. Where options need setting out, it numbers them, each with what it does.
3. Each option's description says what it does and gives up, enough to decide by.
4. An option's code example appears in its description as the line that tells it apart. Use no preview.
5. Where the explanation does not fit, or the operator needs a whole code example, end the response with it, ask nothing, and ask in the next. Fence the example with a language tag, its indentation kept, under a short label.

## Compression

- 2026-10-24, compressed: compression 0.56, change 0.78, solubility 33 → 69, clarity 0.54 → 0.85, 28 directives, 28 kept, 0 less precise, 0 lost, after 2 repairs, re-checked kept
- 2026-10-25, revised: point 20 takes the new wording, that no candidate is dropped; not checked
- 2026-10-27, re-checked: 31 directives, 30 kept, 1 less precise, 0 lost, 1 repair, re-checked kept
- 2026-10-28, revised: Why points removed, solubility 69 → 69, clarity 0.85 → 0.90; checked: 27 directives, 27 kept, 0 less precise, 0 lost
- 2026-10-29, revised: the `Explain` option and every statement about the free-text option are removed, at the engineer's direction; checked: 17 directives, 16 kept, 1 less precise, 0 lost; what is not kept was left out on purpose, in this revision or an earlier one, or is stated in the pre-loaded present-every-prompt-to-the-operator-through-the-selection-ui rule
- 2026-11-10, revised: the negative reads *Something else — say what to change*, at the engineer's direction; not re-checked
- 2026-11-10, revised: an escaped selection is not put again unasked, at the engineer's direction; not re-checked
- 2026-11-11, revised: `/ask-again` and `/..` are named as how the engineer asks; not re-checked
- 2026-11-11, revised: the shortcut alias `/..` becomes `/,`, a swap the engineer settled; not re-checked
- 2026-11-11, revised: the shortcut alias `/,` becomes `/aa`, a swap the engineer settled; not re-checked
- 2026-11-15, revised: a question's code examples are shown in the chat, labeled, and in each option's preview; checked: 24 directives, 23 kept, 1 less precise, 0 lost, 1 repair; re-checked: 24 directives, 23 kept, 1 less precise, 0 lost. Left less precise: the quoted words against putting the selection in a loop, which the body applies only to an escaped selection, and which one checker judged kept
- 2026-11-22, revised: every option is printed in the chat in full before the selection, the selection carries short options, and no option takes a preview, at the engineer's direction; checked: 29 directives, 28 kept, 1 less precise, 0 lost. Left less precise: James Hughes's quoted words, whose behavior the compressed text carries
- 2026-11-22, revised: points 2 to 4 shortened, so the session-start context stays within its 10,000 characters; re-checked: 29 directives, 28 kept, 1 less precise, 0 lost. Left less precise, for the length: that the numbered list sits under the question
- 2026-12-02, revised: the selection carries the explanation, and an explanation or whole code example that does not fit it ends a response on its own, at the engineer's direction; checked: 27 directives, 26 kept, 1 less precise, 0 lost, 1 repair; re-checked: 27 directives, 27 kept, 0 less precise, 0 lost; then shortened so the session-start context stays within its 10,000 characters, which dropped point 9's second sentence and point 10's first; re-checked: 27 directives, 25 kept, 2 less precise, 0 lost, 2 repairs; re-checked: 27 directives, 27 kept, 0 less precise, 0 lost

## History

Until Wed Dec 2 2026 every option was printed in full in the chat before the selection, and the selection carried short options with a few words each. Focus mode and the open selection hid the chat text, and the engineer settled that the selection carries the explanation.

Until Sun Nov 29 2026 this rule was named present-every-prompt-to-the-engineer-through-the-selection-ui. The person it names is the operator where no kind of work applies.

Until Sun Nov 22 2026 an option was printed in the chat only where it carried a code example, and a single-select question put each example in its option's preview too. The engineer settled that every option is printed in the chat in full, the selection carries short options, and no option takes a preview.

Until Sun Nov 15 2026 the rule did not say how a question's code examples are shown. James Hughes proposed it in the Eventide Slack, and the engineer built it.

Until Wed Nov 11 2026 the rule named `/..` as the shortcut alias of `/ask-again`.

Until Wed Nov 11 2026 at 10:37:48 AM PT it named `/,`.

Until Tue Nov 10 2026 the rule did not say what follows an escaped selection.

Until Tue Nov 10 2026 the negative was given as *Don't accept*, beside *Accept*. The engineer found it hard to understand, and it reads *Something else — say what to change*.

Until Sun Oct 25 2026 the rule said that where a prompt has four genuine candidates, the fourth is dropped to keep `Explain`, while it also said to present every genuine candidate the agent finds. The engineer settled that where there are more than three, the question says so and points to `Explain`, whose answer gives every candidate, and that a candidate beyond the third is chosen through the "Other" answer.

Until Sun Oct 25 2026 this rule was named present-every-prompt-through-askuserquestion.

Until Thu Oct 29 2026 the rule told the agent to offer an `Explain` option on every prompt, which answered with a summary and an explanation, then redisplayed the prompt with `Explain briefly`, at the cost of one of the four option slots. It also said the harness supplies the free-text "Other" answer, that the agent adds no free-text option of its own, and that "Other" is how the engineer answers outside the options.

Related:

- the `design-by-efferent` package's the-hinge-cycle-is-actuation-observation-controls-implementation-and-naming and the-actuation-gate-offers-candidate-actuations-as-options rules — the gates this is the mechanism for, and the fuller account of why a gate offers alternatives rather than a single proposal
- its vocabulary — where **mean-bias** is defined
- the ask-again-puts-the-last-question-again rule — how the operator asks for a question again

---

Authored by Scott Bellware on Fri Jul 3 2026 at 8 AM PT
Changed by Scott Bellware on Wed Aug 5 2026 at 22:15:04 PT
Changed by Scott Bellware on Wed Aug 5 2026 at 23:11:13 PT
Changed by Scott Bellware on Sun Aug 9 2026 at 18:06:52 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 13:05:45 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 18:14:48 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 20:18:59 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 21:29:23 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 22:40:54 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 23:41:53 PT
Changed by Scott Bellware on Tue Aug 11 2026 at 01:12:44 PT
Changed by Scott Bellware on Tue Aug 11 2026 at 02:41:09 PT
Changed by Scott Bellware on Tue Aug 11 2026 at 05:06:31 PT
Changed by Scott Bellware on Wed Aug 12 2026 at 13:12:44 PT
Changed by Scott Bellware on Fri Aug 14 2026 at 14:06:30 PT
Changed by Scott Bellware on Sun Aug 16 2026 at 01:04:10 PT
Changed by Scott Bellware on Tue Oct 20 2026 at 20:49:17 PT
Changed by Scott Bellware on Tue Oct 20 2026 at 20:54:56 PT
Changed by Scott Bellware on Sat Oct 24 2026 at 15:50:22 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 15:27:43 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:20:12 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:20:33 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:22:48 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:45:31 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:06:51 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:19:36 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:29:24 PT
Changed by Scott Bellware on Thu Oct 29 2026 at 13:34:54 PT
Changed by Scott Bellware on Thu Oct 29 2026 at 13:40:05 PT
Changed by Scott Bellware on Tue Nov 10 2026 at 11:06:08 PT
Changed by Scott Bellware on Tue Nov 10 2026 at 18:32:55 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 00:30:49 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 10:33:27 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 10:37:48 PT
Changed by Scott Bellware on Wed Nov 11 2026 at 10:48:44 PT
Changed by Scott Bellware on Sun Nov 15 2026 at 16:26:49 PT
Changed by Scott Bellware on Sun Nov 22 2026 at 15:10:20 PT
Changed by Scott Bellware on Sun Nov 29 2026 at 10:20:30 PT
Changed by Scott Bellware on Wed Dec 2 2026 at 11:43:33 PT
