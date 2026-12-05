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
