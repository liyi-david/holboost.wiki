All definition of vernac commands are located in `<holboost>/coq-plugin/src/holboost.ml4`.

## Query Commands

- `Boom Print <id>.` prints a definition or declaration. It is similar with `Print`, but whatever it prints can (and should) be easily customized in Python. For example,
    ```
    Coq < Boom Print list.
    list :
            CONTEXT: [A : Type@{Coq.Init.Datatypes.44}]
            ARITY  : Type@{Coq.Init.Datatypes.44} -> Type@{Set+1}
    ---
            | nil : ∀ (A: Type@{Coq.Init.Datatypes.44}), (list A)
            | cons : ∀ (A: Type@{Coq.Init.Datatypes.44}), A -> (list A) -> (list A)
    ```
    Shows the detailed type information together with the universe (inside `@{}`).

- `Boom Check <constr>.` prints the type of an expression. Currently, as the notation system in Coq is not exported, the expression it displayed may become quite complex, for example.
    ```
    Coq < Boom Check (S 1).

    (S (S O)) :

            nat
    ```
    Also `Boom Check` renders full type information including type universes.

    **NOTE**: `Boom Check` does not evaluate the types through the kernel in Python backend. Instead it obtains the type information directly from the Coq kernel. If you want to check the result from our Python kernel please switch to `Boom TypeOf`.
- `Boom TypeOf <constr>.` passes the expression to the kernel, evaluates its type and then renders it on the Coq side. **In ideal case** it should be exactly the same as `Boom Check`. But who knows?
- `Boom Print [Env|Sigma|Universes].` TBD


## Controlling Flags

- `Boom [Enable|Disable] OpaqueProofExtraction.` By default opaque proof extraction is disabled. When activated, Holboost extract the details of all global constants, including definitions, theorems (lemmas, goals, etc.). Otherwise it only extracts definition and theorems (lemmas, goals, etc.) terminated by `Defined`, not `Qed`.

    Of course, activating this flag will make Holboost much slower especially when large libraries like `ZArith` is imported.

## Auxiliary Commands

- `Boom Refresh.` that force the backend to clear the cache.
- `Boom Remote "<string>".` that runs arbitrary python command on the backend. This is dangerous so it is authorized only when the client and the server run on the same computer (i.e. when the request comes from `127.0.0.1` or `localhost`).

## Debugging Commands

In most cases, these commands are mainly designed for the developers. But users are also welcomed to debug Holboost when they are faced with errors.

- `Boom Debug [On|Off].` Activating or de-activating debug mode. Only when the flag is activated the function `debug` in `<holboost>/debug.ml` will take effect.
- `Boom Profiling [On|Off].` When profiling is activated, Holboost automatically prints the time-consumption in different phases. We use this feature to optimize Holboost.
