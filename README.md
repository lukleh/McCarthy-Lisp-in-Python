# McCarthy Lisp in Python

A tiny educational Lisp interpreter inspired by Paul Graham's
[Roots of Lisp](https://paulgraham.com/rootsoflisp.html). The interpreter is written in Python.
[`core.lisp`](mclispy/core.lisp) also defines the paper's `eval` in Lisp itself; a program that calls
it, like `examples/subst.lisp`, runs Lisp inside Lisp.

It stays close to the original idea: only atoms, lists and the paper's few primitives, plus a few
helpers in `core.lisp`. There are no numbers, strings, macros, comments, side effects or sequential
execution.

## Run

You need [uv](https://github.com/astral-sh/uv).

```bash
uv run mclispy-repl
uv run mclispy-eval examples/subst.lisp
uv run pytest
```

[`examples/`](examples) has more programs. `subst.lisp` is the example from the paper, and
`fixpoint-map.lisp` builds `map` without `label`, using a fixed-point combinator.
