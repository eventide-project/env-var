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
