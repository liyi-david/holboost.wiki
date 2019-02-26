```
                  ┌----------------┐                                          -----------
                  | Mut-Inductives |                                               ^
        / Globals |   Constants    | --- serialized if not cached ---┐             |
Environ           |----------------|                                 |             |
        \ Context |   Variables    | --------- serialized -----------|         Coq Plugin
                  |  Rel Bindings  |                                 |             |
                  |----------------|                                 |             |
                  |    Subgoal     | ----- serialized if exist ------|             |
                  └----------------┘                                 |        -----------
                                                                     
```