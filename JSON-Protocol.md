All JSON elements are specified in [js-schema](https://github.com/molnarg/js-schema).

On the Coq side, all JSON-related functions are put in `<holboost>/coq-plugin/src/json*.ml`.

## Term

All the serialization and de-serialization of terms (or constr in Coq's implementation) are encoded in

- `<holboost>/coq-plugin/src/jsonConstr.ml`
- `<holboost>/kernel/term.py`
- `<holboost>/interaction/formats/json.py` (to be removed)

```
var Term = [ Sort, Cast, Const, Case, Evar, Var, Rel, Apply,
             Prod, LetIn, Lambda, Construct, Ind ]
```

### Sort

Examples of sorts in Coq: `Set`, `Prop` and `Type`.

```
var Sort = {
    sort: [ 'Prop', 'Set', 'Type' ],
    univ: Universe
}
```

### Cast

Examples of Cast in Coq: `1 : nat`, `nat <: Set`.

**TODO**: As far as I am concerned, different strategies of casting are designed to enforce the same typing rules. In other words, whether we need to keep this information in the JSON protocol remains undetermined.

```
var VMCast = 0
var NATIVECast = 1
var DEFAULTCast = 2
var REVERTCast = 3

var Cast = {
    cast_kind : [ VMCast, NATIVECast, DEFAULTCast, REVERTCast ],
    //            ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    body : Term,
    guaranteed_type : Term
}
```

### Const

Constant is a large scope in Coq. Generally, any definition with a body provided (for example, `Definition`,
`Theorem` and `Lemma` terminated not by `Admin`, `Fixpoint`, `Goal`). When an identifier refers to such a definition, it is interpreted as a `Const`.

Examples of Const in Coq: `Nat.even`.

```
var Const = {
    name : string,
    univ_inst : Universe
}
```

###

## Task