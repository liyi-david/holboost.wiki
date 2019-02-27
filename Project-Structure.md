# Overview

Under the root directory of Holboost, there are following packages.

- `coq-plugin` is a ocaml project which defined the coq-plugin. It is responsible for serializing the Coq environment and sending it (together with the serialized task) to the python backend.
- `kernel` is a re-implemented version of Coq kernel, but there are also other unique features in Holboost, including macros, dsl support, etc.
- `interaction` defines some classes that are mainly used in communication with backend, including communication formats (deprecated feature, we prefer to support only JSON in the future), commands (each task contains a command, when tasks are received, there corresponding commands will run).
- `lib` implements the features that are related neither to the proof kernel nor auxiliary functions. Currently, it includes the encapsulation of the web server and the interactive shell.
- `plugin` implements the auxiliary functions outside kernel. Every plugin (sub-directory under `plugin`) will be automatically imported when Holboost server starts (you may find the implementation of this in `plugin/__init__.py`.
- `server.py` starts Holboost backend.
- `.holboostrc` and `.holboostrc.local` are Python scripts that will be automatically loaded when the backend starts. Both file will be executed under the namespace defined in `lib/top.py`. In other words, write a line in these two files is equal to manually type it in the interactive shell.

# File Organization

## coq-plugin

Let us jump to `<holboost>/coq-plugin`, where

- `src` the ocaml source codes directory
- `tests` a set of coq scripts, can be regarded both as test cases and examples
- `theory` a set of coq scripts, which play the role of

    - loading the ocaml libraries
    - defining some auxiliary theorems and constants we will use in Holboost

- `_CoqProject` the coq project file of the plugin
- `Makefile.conf.local` tells `coq_makefile` the ocaml libraries it should be linked with

### ocaml source files in coq-plugin

The coq-plugin is responsible for the following major goals.

1. Extending the syntax of Gallina in `src/holboost.ml4`
2. (De-)Serializing the Coq environments (including global constants and local contexts, structures of terms, etc.) and our own tasks (what do we need Holboost to do). They are implemented in `src/json*.ml`.
3. Implementing new tactics, either Holboost-backend-based or ocaml-only, in `src/hbtactics.ml`.
4. Auxiliary functions.

    - `debug.ml` implements debugging functions and pretty-printing functions
    - `hbcommon.ml` implements commonly-used functions (currently only str containing checker function)
    - `hbprofile.ml` profiling library
    - `hbsync.ml` handles communication with server
    - `declbuf.ml` stores a map between identifiers and there corresponding constant/mutind declarations. This is a small trick that encapsulates some ugly implementation in (de-)serialization.

## kernel