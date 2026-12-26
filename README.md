# McCarthy Lisp in Python

A tiny educational Lisp interpreter inspired by Paul Graham's
[Roots of Lisp](https://paulgraham.com/rootsoflisp.html). Your code is evaluated by an `eval`
written in Lisp, which is evaluated by one written in Python.

It stays close to the original idea: atoms and lists, dynamic scope, and only the primitives `quote`,
`atom`, `eq`, `car`, `cdr`, `cons`, `cond`, `lambda` and `label`. A few helpers are defined in
[`core.lisp`](mclispy/core.lisp). There are no numbers, strings, macros, comments, side effects or
sequential execution.

## Run

You need [uv](https://github.com/astral-sh/uv).

```bash
uv run mclispy-repl
uv run mclispy-eval examples/subst.lisp
uv run pytest
```

[`examples/`](examples) has more programs. `subst.lisp` is the example from the paper, and
`fixpoint-map.lisp` builds `map` without `label`, using a fixed-point combinator.
