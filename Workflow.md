If you cannot see this figure clearly and elegantly plz either:

- but or apply for a new (and large, high-resolution) monitor
- Press `<Ctrl>+<->` to zoom the page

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