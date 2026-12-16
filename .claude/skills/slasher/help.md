SLASHER SKILLS

Usage: /<command> [<subcommand>] [<arguments>]
       A command typed with no subcommand asks which one is meant,
       except where a bare command has its own meaning, shown below.
       A bare /slasher offers topics to learn about. /commands prints
       the command domain table, one line for each command domain, and
       /; is an alias of /commands. /shortcuts
       prints the shortcuts table, and /sc and /: are aliases of /shortcuts.
       /slasher help prints this help, and /help is an alias of
       /slasher help.

ITEMS
  Items hold the project's thinking: ideas, plans, designs, notes, and work
  to be done, each with a state.

  /item new [<kind>]               Create an item tagged [<kind>], or [idea]
                                   with no kind. Any kind may be named.
  /item <kind>                     An alias of /item new <kind>, where the
                                   kind is not also a subcommand of /item
  /item idea, /idea                Create an item tagged [idea]
  /item improvement, /improvement  Create an item tagged [improvement]
  /item correction, /correction    Create an item tagged [correction] [work]
                                   [rework]
  /item rework, /rework            Create an item tagged [rework] [work]
                                   [correction]
  /item work, /work, /work-item    Create an item tagged [work]
  /item plan, /plan                Create an item tagged [plan]
  /item design, /design            Create an item tagged [design]
  /item aspiration, /aspiration    Create an item tagged [aspiration]
  /item goal, /goal                Create an item tagged [goal]
  /item note, /note                Record a note
  /notes [<n>]                     List the notes, or the n most recent
  /item mistake, /mistake          Create an item tagged [mistake]
  /item problem, /problem          Create an item tagged [problem]
  /item brainstorm                 Create an item tagged [brainstorm]. A
                                   brainstorm that names no kind ends as one
  /instructions [new [<title>]]    Create an item tagged [instruction]
  /instructions read, /ir          Read the new instructions, confirm them,
                                   and carry them out
  /instructions list               List every instruction item
  /instructions open               Open the instruction item
  /instruct                        An alias of /instructions
  /item list <state>               List items in a state
                                   <state>: any item state, or "current"
                                   (Open, Active, and Implementation)
  /item status [<item>]            The item's state, what exists, and what
                                   is left. <item>: its row in the last
                                   list, as i6, a datetime, or words
                                   from the title. With none, the Active
                                   item

  /item start, /start              Open, or Recorded for a goal or an
                                   aspiration -> Active
  /item complete, /complete        -> the kind's concluding state:
                                   Realized, Completed, Corrected, or
                                   Resolved
  /conclude [<record>]             The work under way, or the record named,
                                   -> the concluding state you select
  /cw [<record>]                   An alias of /conclude
  /item realize, /realize          -> Realized
  /item defer, /defer              -> Deferred (kept to do later)
  /item suspend, /suspend          -> Suspended
  /item discontinue, /discontinue  -> Discontinued (no plan to do it)
  /item obsolete, /obsolete        -> Obsolete
  /item supersede, /supersede      -> Superseded, naming the replacement
  /item abandon, /abandon          -> Abandoned
  /item resume, /resume            Any state but Open, Active, or
                                   Recorded -> Open or Active

  Each state change also acts on a feature or an experiment, and
  asks which record is meant where the words do not say. A state
  the record cannot take is refused. /affirm, /refute, and
  /inconclusive act on a feature or an experiment only.

  /item help                       Print this command's help

  /note help                       Print this command's help

  /instructions help               Print this command's help

  A bare /idea is /idea new. A bare /note is /note new.
  A kind that is also a subcommand, such as list, is created with
  /item new list.

LIST
  A list holds entries in priority order, with a Completed section of
  the entries that are finished. Each entry may name the record that
  carries its work.

  /list new <title>                Create a list
  /list <list>                     Print the list, and make it the current
                                   list. <list>: its row in the last list,
                                   as i6, a datetime, or words
  /list add <title> [at <n>]       Add an entry to the current list, at the
                                   bottom or at position n
  /list move <n> to <m>            Move entry n to position m
  /list top <n>                    Move entry n to the top
  /list link <n> <record>          Name the record that carries entry n
  /list complete <n> [<date>]      Move entry n to the Completed section,
                                   with the date given or today's
  /lists                           List the Open and Active lists
  /list help                       Print this command's help

PRIORITY
  These commands act on the Priorities list without naming it. The
  Priorities list is the list tagged [priorities-list].

  /priorities, /ps                 Print the priorities, without the
                                   Completed section
  /priority add <title> [at <n>]   Add an entry, at the bottom or at
                                   position n
  /priority <title>                Add an entry at the bottom, as
                                   /priority add does
  /priority new <title> [at <n>]   An alias of /priority add
  /priority move <n> to <m>        Move entry n to position m
  /priority top <n>                Move entry n to the top
  /priority link <n> <record>      Name the record that carries entry n
  /priority complete <n> [<date>]  Move entry n to the Completed section,
                                   with the date given or today's
  /priority help                   Print this command's help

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

EXPERIMENTS
  An experiment tests a question on its own branch or worktree, to a declared
  end. Features and experiments are both kinds of implementations.

  /experiment new                  Write an Open record. start creates
                                   its branch
  /experiment new with phases      Create it, asking for its phases
  /experiment status [<experiment>]
                                   Phases, state, what exists, and
                                   what is left. <experiment>: its row in
                                   the last list, as pB, a datetime, or
                                   words from the title
  /experiment start, /start        Open -> Active, or, where none is
                                   Open, create one Active
  /experiment complete, /complete  -> Completed, or asks which state
                                   where there is a forecast
  /experiment affirm, /affirm      -> Affirmed (operator's declaration only)
  /experiment refute, /refute      -> Refuted
  /experiment inconclusive, /inconclusive
                                   -> Inconclusive
  /experiment defer, /defer        -> Deferred (kept to do later)
  /experiment suspend, /suspend    -> Suspended
  /experiment discontinue, /discontinue
                                   -> Discontinued (no plan to do it)
  /experiment obsolete, /obsolete  -> Obsolete
  /experiment supersede, /supersede
                                   -> Superseded, naming the replacement
  /experiment abandon, /abandon    -> Abandoned
  /experiment resume, /resume      Any state but Open or Active -> Active
  /experiments [current] [<n>]     The current experiments, or the n most recent
  /experiment help                 Print this command's help

CONTENT
  Content is a piece of writing, built on its own branch or worktree to a
  declared end. It is a kind of implementation, without the steps that serve
  only code.

  /content new                     Write an Open record. start creates
                                   its branch
  /content status [<content>]      Phases, state, what exists, and
                                   what is left. <content>: its row in
                                   the last list, as pB, a datetime, or
                                   words from the title
  /content start, /start           Open -> Active, or, where none is
                                   Open, create one Active
  /content complete, /complete     Offer a review, then -> Completed
  /content defer, /defer           -> Deferred (kept to do later)
  /content suspend, /suspend       -> Suspended
  /content discontinue, /discontinue
                                   -> Discontinued (no plan to do it)
  /content obsolete, /obsolete     -> Obsolete
  /content supersede, /supersede   -> Superseded, naming the replacement
  /content abandon, /abandon       -> Abandoned
  /content resume, /resume         Any state but Open or Active -> Active
  /content list                    The current content, as /contents
  /contents [current] [<n>]        The current content, or the n most recent
  /content help                    Print this command's help

  Content states no forecast and reaches no verdict. Where the prose package
  is active, /content complete offers a critique, numbered suggestions, or
  a line edit before the merge.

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

PHASE
  Phases split a feature or an experiment into steps, run one at a time, each on
  its own sub branch.

  /phase, /phase current           The current phase, its goal, and its branch
  /phase status                    The phases, the current one emphasized,
                                   and its goal
  /phase new <name>                Create a phase after the last
  /phase start                     Start the next phase
  /phase complete                  -> Completed, merged into the implementation
  /phase affirm                    -> Affirmed (operator's declaration only)
  /phase refute                    -> Refuted (the phase's proposition is
                                   not realized)
  /phase inconclusive              -> Inconclusive

  A phase is not asked whether it states a forecast. It states one
  where you give one.
  A phase with one is asked the verdict question when it completes.

  /phases                          List the phases, the current one emphasized

  /phase help                      Print this command's help

PROCESS
  These commands move the work under way along: take its next step, or say what
  was done and what's next.

  /items                           Every item, whatever its state
  /items current                   The current items (/item list current)
  /i                               An alias of /items current
  /current [<n>]                   The current items, or the n most recent,
                                   then the current features and experiments
  /' [<n>]                         An alias of /current
  /recent                          Brief summary of recent work, and what's
                                   next
  /.                               An alias of /recent
  /work-status [<record>]          The status of the work under way, or of
                                   the item, feature, experiment, or
                                   content named
  /ws [<record>]                   An alias of /work-status

  /next                            Proceed to the next step in the current
                                   multi-step process or with the action
                                   that the agent is suggesting, or resume
                                   interrupted work
  /proceed                         An alias of /next
  /next?                           "What are we doing?" or "what's next?"
                                   The next step in the current multi-step
                                   process, or the step that has been
                                   interrupted.
  /ready? [<record>]               Whether the item or implementation is
                                   ready to implement, and settle what is
                                   still open
  /r? [<record>]                   An alias of /ready?

  /unattended <request>            Carry out the request on the agent's own,
                                   after a plan is proposed
  /! <request>                     An alias of /unattended

  /ask-again                       Repeat the agent's previous multiple-choice
                                   question
  /aa                              An alias of /ask-again

  /pros-and-cons [<words>]         Give each option of the agent's last
                                   question with its pros and cons. Then
                                   /ask-again puts the question again
  /??                              An alias of /pros-and-cons

  /estimate-confidence             The agent's confidence of proceeding
                                   unattended from where the work stands
  /%                               An alias of /estimate-confidence

  /process help                    Print this command's help

LOG
  The log records what was decided and when, and a work session record tells the
  story of a stretch of work.

  /log                             Write a log entry for the current work
  /log <message>                   Write a log entry with this message
  /log summary                     Summarize the log

  /decision [<decision>]           Log a decision

  /work-session new | amend        Write or amend a work session record

  /log help                        Print this command's help

RECORD
  These commands print or copy the path of, print, or open the most recent
  principal record, open or print any record by name, and open or print the
  last record or text worked on.

  /record                          Print the record's path
  /record copy                     Copy the record's path to the clipboard
  /record print                    Print the record's contents
  /record open                     Open the record in its default application
  /open <record>                   Open the record named in its default
                                   application. <record>: its row in the
                                   last list, as i3 or pB, a file name
                                   prefix, a path, or words from its title
  /open                            Open the last record or the last text
                                   worked on, whichever is more recent
  /print <record>                  Print the record named. <record>: as
                                   for /open
  /print                           Print the last record or the last text
                                   worked on, whichever is more recent
  /record help                     Print this command's help

RECORDS
  The records line ends a reply that wrote a record, with the full path of the
  record it is about.

  /records, /records show          Print every record the previous reply
                                   wrote. A reply prints its principal
                                   record alone
  /records help                    Print this command's help

JOURNAL
  The journal is the writer's own record of what they think, either stored with
  the project or kept in a private journal.

  /journal, /journal new, /journal entry
                                   Write an entry in the project journal
  /journal private                 Write a private journal entry
  /journal read private            Read the private journal
  /journal list [<timespan>]       List entries by date, all or within
                                   a timespan
  /journal publish-private         Move a private entry to the project journal
                                   (requires confirmation)
  /journal help                    Print this command's help

PRIVATE
  Anything given to /private is recorded only in the private directory,
  outside the project's repository, and is read only on command.

  /private                         Start a private session, whose records
                                   all go to the private directory
  /private end                     End the private session. After 4 minutes
                                   with no prompt, the agent asks whether
                                   to continue it or end it
  /private <file path>             Copy the file to the private directory
  /private <instruction>           Carry out the instruction in a private
                                   session, then end the session
  /private item <words>            Write a private item
  /private log <words>             Write a private log entry
  /private journal <words>         Write a private journal entry
  /private session <instruction>   Carry out the instruction in a private
                                   session, then end the session
  /private session end             End the private session, as /private end
                                   does
  /private read <name>             Read a private record
  /private list [<kind>]           List the private records

  Starting a private session ends an unrecorded one, and the reverse.

  /private help                    Print this command's help

UNRECORDED
  An unrecorded session writes no record anywhere, in the project or in the
  private directory. The agent still answers and prints every reply,
  and files that are not records still change.

  /unrecorded                      Start an unrecorded session
  /unrecorded <instruction>        Carry out the instruction unrecorded,
                                   then end the unrecorded session
  /unrecorded end                  End the unrecorded session. After 4
                                   minutes with no prompt, the agent asks
                                   whether to continue it or end it

  Starting an unrecorded session ends a private one, and the reverse.

  /unrecorded help                 Print this command's help

BRAINSTORMING
  Brainstorming records points as they are said, freeform in no order, and
  organizes them when the writer is done.

  /brainstorm, /brainstorm start   Start brainstorming
  /brainstorm end                  End it, and organize what was said into a
                                   [brainstorm] item
  /brainstorm suspend              Suspend the brainstorm
  /brainstorm resume               Resume a brainstorm that has ended or is
                                   suspended
  /brainstorm <kind>               Brainstorm and record it in an item of
                                   that kind
                                   <kind>: idea, work, plan, design,
                                   aspiration, goal, note, mistake,
                                   or problem
  /brainstorm into <record>        Brainstorm and add it at the end of an
                                   existing item or implementation record
                                   <record>: its row in the last list, as
                                   i3, a datetime, or words
  /brainstorm <text>               Brainstorm the text as one point, and end
  /brainstorm <kind> <text>        Brainstorm the text as one point into an
                                   item of that kind, and end
  /brainstorm help                 Print this command's help

TESTS
  These commands run the project's tests, or other compliance routines,
  quality checks, and report on them.

  /test                            Run the automated suite
  /test interactive [<test>]       Run an interactive test, or ask which
  /test report, /test-report       Classify the suite
  /test tree, /test-tree           Run the suite and print its context tree
  /test help                       Print this command's help

PUSH
  These commands commit the work and push the current branch to its remote,
  and never force.

  /push                            Push the current branch to its upstream
  /p                               An alias of /push
  /commit                          Run the suite, then commit the work on
                                   the current branch, and push nothing
  /c                               An alias of /commit
  /commit-and-push                 Run the suite, commit the work, then push
                                   the current branch
  /cp                              An alias of /commit-and-push
  /push help                       Print this command's help
  /commit help, /c help            Print this help too

PROJECTS
  This command lists the Slasher projects registered on this machine. The list
  helps move ideas, new patterns, and corrections into other projects.

  /projects                        The machine's registry of Slasher projects, and
                                   the workspace's own list in a workspace
  /projects -workspace <instruction>    Carry out the instruction in this project's workspace project
  /workspace <instruction>              An alias of /projects -workspace
  /projects -system <instruction>  Carry out the instruction in the machine's system project
  /system <instruction>            An alias of /projects -system
  /projects -slasher-home <instruction>  Carry out the instruction in the Slasher home directory
  /slasher-home <instruction>      An alias of /projects -slasher-home
  /projects <name> <instruction>   Carry out the instruction in the registered project of that name
  /projects help                   Print this command's help

RELEASE
  This command presents the candidates for a package's next version, for the
  operator to choose.

  /release                         Choose the next version
  /release help                    Print this command's help

PACKAGE
  These commands manage the installed packages: which are active, updating
  them, and installing Slasher.

  /package activate <package>      Activate an installed package
  /package deactivate <package>    Deactivate an installed package
  /package update <package>        Update one installed package, and run
                                   the migrations it brings. To update
                                   many, /packages update
  /package install                 Install Slasher
  /install [<set or packages>]     Install Slasher where it is not installed

  /package-set                     Show the active package set
  /package-set <set or packages>   Declare the package set

  /package help                    Print this command's help

PACKAGES
  These commands list the installed packages, update them, and act on one
  package.

  /packages                        List the installed packages, whether
                                   each is active, and what each is
  /packages update [<package>...]  Update every installed package, or
                                   the packages named, and run the
                                   migrations they bring
  /packages <package> [<act>]      Act on one package. <act>: update,
                                   activate, or deactivate. With no act,
                                   asks which

  /packages help                   Print this command's help

LANGUAGE
  These commands work on language: reserving a word, ETE, Slasher's
  implementation of STE and its extensions, and clarifying language, often the
  agent's.

  /clarify                         Explain the previous answer again using
                                   what the agent knows of the operator's
                                   understanding
  /?                               An alias of /clarify
  /expand                          Expand the previous answer
  /brief [<request>]               Answer the request in brief, or give the
                                   previous answer again in brief

  /reserve <word>                  Reserve a word, in six steps

  /ete [<text>]                    Say the previous answer, or the text, in
                                   Eventide Technical English

  /language help                   Print this command's help

LOAD
  This command loads the rules now, without waiting for the first prompt.

  /load                            Load the rules now
  /load help                       Print this command's help
