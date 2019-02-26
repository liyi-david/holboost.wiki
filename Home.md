Welcome to the holboost wiki!

On this page you will find:

- what is holboost
- installation
- how to use
- several basic examples

For more documents please refer to [documents](Documents).

# what is holboost

TBD.

# installation
## requirements

- operating system: (tested under ubuntu 16.04, ubuntu 18.04, Mac OS Sierra, Mac OS High Sierra)
- coq (tested under version: 8.7.1)
- rlwrap (optional, but it will provide better user experience especially you want to interact with holboost shell under terminal)
- ocaml library `yojson`, which is suggested to be installed through `opam`
- python (3.6+, since some static typing annotations are used)

## running the python backend


## compiling coq-plugin

Holboost includes a coq-plugin which serializes environments (including inductives, constants, variables etc.) and goals (if needed) in Coq through following a JSON-based protocol (documented [here](#)). Currently the plugin is only tested under Coq 8.7.1 (as Coq's ocaml interface changes rapidly in later versions, we do not have enough time to keep the plugin updated).

The plugin is located in `<holboost>/coq-plugin`. You can simply compile and install them by

    cd <holboost>/coq-plugin
    make install
    make test

Fortunately you should find a set of

    testing <holboost>/coq-plugin/tests/<file>.v ... done.

otherwise it's time to open an issue here.

## hello, world

Jump to Coq (coqtop, coqide, etc.) and type

    Require Import Holboost.plugin.