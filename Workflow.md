If you cannot see this figure clearly and elegantly plz either:

- but or apply for a new (and large, high-resolution) monitor
- Press `<Ctrl>+<->` to zoom the page

```
                  ┌────────────────┐
                  │    Command     │
                  │    Tactic      │ ---- serialized (Command)-------┐
                  ├────────────────┤                                 │               ─────┬──────
                  │ Mut-Inductives │                                 │                    |
        / Globals │   Constants    │ --- serialized if not cached ---┤                    |
Environ           ├────────────────┤                                 |                    |
        \ Context │   Variables    │ --------- serialized -----------|                Coq Plugin
                  │  Rel Bindings  │                                 |                    |
                  ├────────────────┤                                 |                    |
                  │    Subgoal     │ ----- serialized (Goal)   ------|                    |
                  └────────────────┘   only when running a tactic    |               ─────┼──────
                                                                     |                    |
                  ┌────────────────┐ ┌────────┐                <JSON string>              |
                  |   Constants    | | Cached |             posted to the server          |
                  | Mut-Inductives | └────┬───┘                 through curl              |
                  |   Variables    |      |                           |                 Python
                  ├────────────────┤ <─────── de-serialize────────────┘                 Backend
                  |      Goal      |
                  ├────────────────┤
                  |    Command     |
                  └────────────────┘
```