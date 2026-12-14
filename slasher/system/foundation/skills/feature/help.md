FEATURES
  A feature builds something the project needs, on its own branch or worktree,
  to a declared end. Features and experiments are both kinds of implementations.

  /feature new                     Write an Open record. start creates
                                   its branch
  /feature new with phases         Create it, asking for its phases
  /feature status [<feature>]      Phases, state, what exists, and
                                   what is left. <feature>: its row in
                                   the last list, as pB, a datetime, or
                                   words from the title
  /feature start, /start           Open -> Active, or, where none is
                                   Open, create one Active
  /feature complete, /complete     -> Completed, or asks which state
                                   where there is a forecast
  /feature affirm, /affirm         -> Affirmed (operator's declaration only)
  /feature refute, /refute         -> Refuted
  /feature inconclusive, /inconclusive
                                   -> Inconclusive
  /feature defer, /defer           -> Deferred (kept to do later)
  /feature suspend, /suspend       -> Suspended
  /feature discontinue, /discontinue
                                   -> Discontinued (no plan to do it)
  /feature obsolete, /obsolete     -> Obsolete
  /feature supersede, /supersede   -> Superseded, naming the replacement
  /feature abandon, /abandon       -> Abandoned
  /feature resume, /resume         Any state but Open or Active -> Active
  /features [current] [<n>]        The current features, or the n most recent
  /feature help                    Print this command's help

  Any kind opens with a question or an intent. No forecast question is
  asked. A forecast is stated where you give one, and the verdict is asked
  when work with a forecast completes.
