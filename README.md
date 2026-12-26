# McCarthy Lisp in Python

A tiny educational Lisp interpreter inspired by Paul Graham's
[Roots of Lisp](https://paulgraham.com/rootsoflisp.html). The interpreter is written in Python.
[`core.lisp`](mclispy/core.lisp) also defines the paper's `eval` in Lisp itself; a program that calls
it, like `examples/subst.lisp`, runs Lisp inside Lisp.

It is a small project to read and play with, not a Lisp for real programs.

It stays close to the original idea: only atoms, lists and the paper's few primitives, plus a few
helpers in `core.lisp`. There are no numbers, strings, macros, comments, IO or sequential execution:
a file is one expression. Unlike in the paper, a `lambda` remembers the variables from the place where
it was created.

## Run

You need [uv](https://github.com/astral-sh/uv).

```bash
uv run mclispy-repl
uv run mclispy-eval examples/subst.lisp
uv run pytest
```

In the REPL, try `(car '(a b))`, which prints `a`. Outside a `lambda`, `label` gives a value a
name for the rest of the session. An error ends the session, and so does Ctrl-C.

The programs in [`examples/`](examples) are a good place to start:

- `firstatom.lisp`, `member.lisp`, `reverse.lisp` and `flatten.lisp` work with lists.
- `compose.lisp` composes two functions.
- `subst.lisp` is the example from the paper.
- `fixpoint-map.lisp` builds `map` without `label`, using a fixed-point combinator.
