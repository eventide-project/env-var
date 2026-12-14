IMPLEMENTATIONS
  An implementation is a bounded piece of work on its own branch or
  worktree, to a declared end. These commands create one with no other
  kind, and list the current implementations of every kind: features,
  experiments, content, and those with no other kind.

  /implementation new              Write an Open record, titled
                                   Implementation — <name>. start creates
                                   its branch
  /implementation new with phases  Create it, asking for its phases
  /implementation status [<implementation>]
                                   Phases, state, what exists, and
                                   what is left
  /implementation start            Open -> Active, or, where none is
                                   Open, create one Active
  /implementation complete         -> Completed, or asks which state
                                   where there is a forecast
  /implementation affirm, refute, inconclusive
                                   -> the verdict (affirm is the
                                   operator's declaration only)
  /implementation defer, suspend, discontinue, obsolete, supersede, abandon
                                   -> that state
  /implementation resume           Any state but Open or Active -> Active
  /implementations [current] [<n>] The current implementations of every
                                   kind, or the n most recent
  /implementation help             Print this command's help
