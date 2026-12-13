# The first DBE gate is the actuation and an unnamed assert

**Trigger:** When starting a feature by writing its first test file

Start a feature by writing a test file, not implementation. The first turn produces that file and nothing more. It starts at the **first gate**, where responsibility first transfers to the human, and the file is assembled once the three test hinges are accepted — not before them, unless the operator chose unattended work at the start.

What the first gate puts down is small and fixed:

1. **The actuation** — the invocation of the unit under test, the first efferent reference, bound to an explaining variable. State any inputs just above it (via controls or literals).
2. **An unnamed assert** — a single bare `test` block asserting that explaining variable (or the variable against a control value). No inner outcome `context`, and so no outcome to name yet.

The file is still nested to mirror its folder path, per the folder-mirroring rule. There is an outer `context` per path segment. The actuation and the unnamed `test` block sit inside the innermost of those.

```ruby
context "Constant" do
  context "Module" do
    context "Namespace" do
      control_value = Controls::Constant.example

      constant = Constant::Module.new(control_value)

      namespace = constant.namespace
      control_namespace_constant = Constant::Module.new(Object)

      comment "Namespace: #{namespace.inspect}"

      test do
        assert(namespace == control_namespace_constant)
      end
    end
  end
end
```

The assertion is made against an **explaining variable** — a named local whose name states what is being asserted — not against an inline expression. That variable holds the result of actuating the concern. Actuate first, bind the result, then assert it.

**Naming the outcome is deferred to the end.** The **shell of the cradle** is the actuation and its unnamed assert. Once it is implemented, the test is left unnamed through the rest of the feature's development. Only **at the end** does the work come back and **name the test**. The outcome `context` each observation establishes is added then. That is the "one inner `context` per outcome" structure of the test-structure rule.

In practice this closing step is the seam where the next feature starts. So a feature in progress carries bare unnamed asserts, and a feature left behind carries named outcome contexts. The first gate deliberately withholds that naming, so its hinge stays the shape of the actuation and the truth of the one observation. It is not about how outcomes are named or carved up.

**Why:** The first turn is where the unit is designed from the efferent side. The actuation is the first efferent reference, and writing it before any implementation forces the interface to be designed from the use site. See the DBE-as-design-tool rule.

Keeping the first gate to the actuation and a single unnamed assert keeps that gate's hinge undiluted. It is the actuation's shape and the observed truth, with no premature commitment to an outcome taxonomy. Asserting against an explaining variable keeps the test reading as a statement of the concern rather than a mechanical check. Binding it to the actuation result keeps the efferent view in the frame.

**How to apply:** When starting a feature, settle the actuation, the observation, and the controls, then write only the test file this turn. Nest one `context` per folder segment. Actuate the unit under test and bind the result to an explaining variable. Write one bare unnamed `test` block asserting that variable. Do not name an inner outcome context yet. Do not write the implementation, and do not pause to run the inevitably-failing test.

**Acceptance is separate gates, not one.** The *content* of turn one is as above. The human accepts it in separate hinges: **actuation, then observation, then controls**. The implementation is the fourth hinge, and the naming is the fifth, at the feature's close.

Each is proposed and accepted before the next, per the the-hinge-cycle-is-actuation-observation-controls-implementation-and-naming rule. Do not present the whole test file for a single accept, unless the operator chose unattended work at the start (see the attended-or-unattended-is-chosen-when-the-work-is-started rule). Settle the three test hinges first, then assemble and show the file.

## Compressed

1. Start a feature by writing a test file, not implementation.
2. The first turn produces that test file and nothing more.
3. The first turn starts at the first gate, where responsibility first transfers to the human.
4. The first gate puts down only the actuation and an unnamed assert.
5. Bind the actuation to an explaining variable.
6. State any inputs just above the actuation, via controls or literals.
7. The unnamed assert is a single bare `test` block asserting the explaining variable, or the variable against a control value.
8. Write no inner outcome `context` yet, so no outcome is named.
9. Place the actuation and the unnamed `test` block inside the innermost `context`.

```ruby
context "Constant" do
  context "Module" do
    context "Namespace" do
      control_value = Controls::Constant.example

      constant = Constant::Module.new(control_value)

      namespace = constant.namespace
      control_namespace_constant = Constant::Module.new(Object)

      comment "Namespace: #{namespace.inspect}"

      test do
        assert(namespace == control_namespace_constant)
      end
    end
  end
end
```

10. The shell of the cradle is the actuation and its unnamed assert.
11. Once the shell is implemented, leave the test unnamed through the rest of the feature's development.
12. Name the test only at the end of the feature.
13. Add the outcome `context` each observation establishes at that time, giving the test-structure rule's "one inner `context` per outcome" structure.
14. This naming step is the seam where the next feature starts.
15. A feature in progress carries bare unnamed asserts. A concluded feature carries named outcome contexts.
16. The first gate's hinge is the actuation's shape and the truth of the one observation, not how outcomes are named or divided.
17. Before writing the file, settle the actuation, the observation, and the controls.
18. Do not write the implementation in the first turn.
19. Do not pause to run the inevitably-failing test.
20. The human accepts the first turn's content in separate hinges: actuation, then observation, then controls.
21. The implementation is the fourth hinge.
22. The naming is the fifth hinge, at the feature's close.
23. Propose each hinge and get it accepted before the next, per the the-hinge-cycle-is-actuation-observation-controls-implementation-and-naming rule.
24. Do not present the whole test file for a single accept.
25. Settle the three test hinges first, then assemble and show the file.
26. The exception to points 24 and 25 is when the operator chose unattended work at the start, per the attended-or-unattended-is-chosen-when-the-work-is-started rule.

## Compression

- 2026-10-24, compressed: compression 0.19, change 0.52, solubility 44 → 59, clarity 0.61 → 0.76, 24 directives, 24 kept, 0 less precise, 0 lost
- 2026-10-28, revised: Why points removed, solubility 59 → 61, clarity 0.76 → 0.76; checked: 21 directives, 21 kept, 0 less precise, 0 lost
- 2026-11-14, revised: *start* replaces *begin*; not re-checked
- 2026-11-15, revised: *conclude* replaces *finish*; not re-checked
- 2026-12-13, revised: *operator* replaces *engineer*, a swap of one term for another the operator settled; not re-checked

## History

Until Sun Nov 15 2026 this rule said *finish* where it now says *conclude*. The begin, start, end, conclude work item settled that *conclude* replaces *finish*.

Until Sat Nov 14 2026 this rule said *begin* where it now says *start*. The begin, start, end, conclude work item settled *start* and *end* as the standard words for beginning and ending work.

Until Sun Oct 25 2026 this rule was named dbe-first-turn-test-file and titled "DBE, first turn: the first gate is the actuation and an unnamed assert".

Related:

- the DBE-as-design-tool rule
- the test-structure rule — the grown form
- the folder-mirroring rule
- the each-hinge-displays-the-actuation-as-its-anchor-and-the-contexts-once rule
- the actuation-gate options-or-chat rule
- the `control_` test-variable prefix rule

---

Authored by Scott Bellware on Sat Jun 20 2026 at 11 AM PT
Changed by Scott Bellware on Mon Aug 10 2026 at 13:05:45 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 18:14:48 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 20:18:59 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 21:29:23 PT
Changed by Scott Bellware on Mon Aug 10 2026 at 22:37:36 PT
Changed by Scott Bellware on Tue Aug 11 2026 at 01:47:26 PT
Changed by Scott Bellware on Thu Aug 13 2026 at 09:04:18 PT
Changed by Scott Bellware on Tue Oct 20 2026 at 12:26:52 PT
Changed by Scott Bellware on Tue Oct 20 2026 at 20:35:02 PT
Changed by Scott Bellware on Sat Oct 24 2026 at 02:38:25 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:20:17 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:20:25 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:20:33 PT
Changed by Scott Bellware on Sun Oct 25 2026 at 16:21:09 PT
Changed by Scott Bellware on Mon Oct 26 2026 at 15:45:31 PT
Changed by Scott Bellware on Tue Oct 27 2026 at 14:29:24 PT
Changed by Scott Bellware on Sat Nov 14 2026 at 16:03:08 PT
Changed by Scott Bellware on Sat Nov 14 2026 at 16:42:17 PT
Changed by Scott Bellware on Sat Nov 14 2026 at 17:36:24 PT
Changed by Scott Bellware on Sun Dec 13 2026 at 13:47:23 PT
