# Overview

Under the root directory of Holboost, there are following packages.

- `coq-plugin` is a ocaml project which defined the coq-plugin. It is responsible for serializing the Coq environment and sending it (together with the serialized task) to the python backend.
- `kernel` is a re-implemented version of Coq kernel, but there are also other unique features in Holboost, including macros, dsl support, etc.
- `interaction` defines some classes that are mainly used in communication with backend, including communication formats (deprecated feature, we prefer to support only JSON in the future), commands (each task contains a command, when tasks are received, there corresponding commands will run).