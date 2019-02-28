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
`Theorem` and `Lemma` terminated not by `Admin`, `Fixpoint`, `Goal`) or a global-level declaration (`Parameter`, `Variable` outside Sections) are captured as constants. When an identifier refers to such a definition, it is interpreted to a `Const`.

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

Identifiers refer to local variables are interpreted to `Var`. For example,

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

`Prod` creates a local binding by a declaration. There are two notations in Coq that are interpreted to `Prod`:

- A named (or unnamed) binding `forall <arg_name, optional> : <arg_type>, <body>`, and
- An unnamed arrow binding `<arg_type> -> <body>`. For example, `A -> B` is a shortcut of `forall _ : A, B`.

A bound variable inside `Prop` (or `LetIn`, `Lambda`) are denoted by relational variable `Rel`. For example,

```
Coq > Check (forall a : nat, a >= 0).
                             ~~ Rel(0)
             ~~~~~~~~~~~~~~~~~~~~~~~
             Prod
```

```js
var Prod = {
    arg_name : [ string, null ],
    arg_type : Term,
    body     : Term
}
```

### LetIn

`LetIn` creates a local binding with both type and value. It is quite similar to the `let` expression in OCaml. Except for using `:=` to unpack the values instead of `=`. For example,

```
Coq > Check (let (a, b) := (1, 2) in a).
```

```js
var LetIn = {
    arg_name : [ string, null ],
    arg_type : Term,
    arg_body : Term,
    body     : Term
}
```
### Lambda

var Lambda = {
    arg_name : [ string, null ],
    arg_type : Term,
    body     : Term
}

### Ind

An `Ind` is an inductively declared sort (e.g. Set, Prop or Type). As  mutual-inductive is supported in Coq, each `Ind` belongs to a `MutInd`. A well-known example is the [tree-forest](https://coq.inria.fr/refman/user-extensions/proof-schemes.html):

```
Inductive tree : Set := node : A -> forest -> tree
with forest : Set :=
    leaf : B -> forest
  | cons : tree -> forest -> forest.
```

In this case both `tree` and `forest` belongs to the mutual-inductive `tree`. There indexes are `0` and `1`.

```js
var Ind = {
   mutind_name       : string,
   ind_index         : int,
   univ_inst         : Universe
}
```

### Construct
A `Construct` is a constructor of a mut-inductive declaration. 

```js
var Construct = {
   mutind_name       : string,
   ind_index         : int,
   constructor_index : int,
   univ_inst         : Universe
}
```

## Task