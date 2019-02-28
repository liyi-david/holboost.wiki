All JSON elements are specified in [js-schema](https://github.com/molnarg/js-schema).

On the Coq side, all JSON-related functions are put in `<holboost>/coq-plugin/src/json*.ml`.

## Term

All the serialization and de-serialization of terms (or constr in Coq's implementation) are encoded in

- `<holboost>/coq-plugin/src/jsonConstr.ml`
- `<holboost>/kernel/term.py`
- `<holboost>/interaction/formats/json.py` (to be removed)

```js
var Term = [ Sort, Cast, Const, Case, Evar, Var, Rel, Apply,
             Prod, LetIn, Lambda, Construct, Ind ]
```

### Sort

Examples of sorts in Coq: `Set`, `Prop` and `Type`.

```js
var Sort = {
    sort: [ 'Prop', 'Set', 'Type' ],
    univ: Universe
}
```

### Cast

Examples of Cast in Coq: `1 : nat`, `nat <: Set`.

**TODO**: As far as I am concerned, different strategies of casting are designed to enforce the same typing rules. In other words, whether we need to keep this information in the JSON protocol remains undetermined.

```js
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
`Theorem` and `Lemma` terminated not by `Admin`, `Fixpoint`, `Goal`) or a global-level declaration (`Parameter`, `Variable` outside Sections) are captured as constants. When an identifier refers to such a definition, it is interpreted as a `Const`.

Examples of Const in Coq: `Nat.even`.

```js
var Const = {
    name : string,
    univ_inst : Universe
}
```

### Case

### Evar

### Var

Identifiers refer to local variables are interpreted as `Var`. For example,

```
Coq < Section A.
Coq < Variable a : nat.
Coq < Print a.
            ~~~ a is Var
```

and

```
Coq < Goal False -> True.
Unnamed_thm < intro H.
1 subgoal

  H : False
  ~~~ H is a Var
  ===================
  True
```
```js
var Var = { name : string }
```

### Rel

Relational variables denoted by [de brujin index](https://en.wikipedia.org/wiki/De_Bruijn_index) are `Rel`s. `Rel` is **unnamed**, however, in most cases we still give an alias for clarity. In our JSON protocol, aliases are not considered. For example,

```
Check (forall a : nat, a > 0).
                      ~~~ a is a Rel, whose alias is `a`
```

```js
var Rel = { index: int }
// here index always starts from zero.
// in coq, there are different cases where indexes have different base value.
// for clarity, in the JSON protocol all indexes start from 0
```

### Apply

Application of a function to a list of arguments. For example in Coq, `(eq a b)`.

```js
var Apply = {
    func : Term,
    args : Array.of(Term)
}
```

### Prod

`Prod` creates a local binding by a declaration. There are two notations in Coq that are interpreted as `Prod`:

- A named (or unnamed) binding `forall <arg_name, optional> : <arg_type>, <body>`, and
- An unnamed arrow binding `<arg_type> -> <body>`. For example, `A -> B` is a shortcut of `forall _ : A, B`.

```js
var Prod = {
    arg_name : [ string, null ],
    arg_type : Term,
    body     : Term
}
```

### LetIn

### Lambda

## Task