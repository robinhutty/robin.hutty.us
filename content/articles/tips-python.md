---
title: "Tips: Python"
date: 2026-11-19
modified: 2026-12-22T17:20:37
categories: programming
tags: tips, python
type: docs
draft: true
---

During the refreshing of my knowledge of Python[^three], I am collecting some nuggets[^complete] that I have [re-]discovered - in order that I find it easier next time.

[^three]: Long ago, I wrote quite a lot of Python; much of it, but not all, was Python 2.x. This document attempts to be Pythonic for modern Python 3 (itself nearly twenty years old at the time of writing). Go [search][3v2] the web for information about the differences and/or history if you like.
[^complete]: No part of this is intended to be comprehensive, let alone "complete".

[3v2]: https://pythonguides.com/python-3-vs-python-2/

## Built-In Basics

### Types

See [Built-in Types](https://docs.python.org/3/builtins/stdtypes.html)

* Boolean types and their operators: `True`, `False`, `and`, `or`, `not`
* Numeric types: `int`, `float`
* Sequence types: `list`, `tuple`, `range`, [`str`](https://docs.python.org/3/builtins/stdtypes.html#string-methods)
* Set/Mapping types: [`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict), [`set`](https://docs.python.org/3/builtins/stdtypes.html#set)

Note:

* A `set` is approximately an unordered `tuple`. A `tuple` can contain generic elements. A `set` may only contain [hashable](https://docs.python.org/3/glossary.html#term-hashable) elements.
* A `dict`ionary is Python's hash or map - an unordered (by default[^orderedDict]) collection of `key => value` pairs.

[^collections]: The [collections](https://docs.python.org/3/library/collections.html) module provides [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict).

## Functions

### Definition/Signature

Python3 [function definitions](https://docs.python.org/3/reference/compound_stmts.html#function-definitions) allow for specifying parameters, with optional [Types and Defaults](https://typing.python.org/en/latest/reference/best_practices.html)[^typespec].

* Parameters can be positional arguments or keyword arguments: `myFunc(positional_argument, keyword_arg_name=kw_arg_value)`
* A parameter with a default is optional; one without a default is required.
* `*args` gathers any extra positional arguments into a tuple, while `**kwargs` gathers any extra keyword arguments into a dictionary.

The following function definition says:
* Pass in a single required argument which should be a list of `int`s; it will be bound to the function-scoped variable `x`.
* Expect a single `int` to be returned.

```python
def myFunction(x: list[int]) -> int:
    print(x)
    return 0
```

[^typespec]: See the [Specification for the Python type system](https://typing.python.org/en/latest/spec/index.html) for comprehensive details.

### Misc built-in functions

See https://docs.python.org/3/builtins/functions.html

* [`chr()`](https://docs.python.org/3/builtins/functions.html#chr) and [`ord()`](https://docs.python.org/3/builtins/functions.html#ord) are inverse operations; `chr()` returns the character for a codepoint, `ord()` returns the ordinal for a character.

## `Argparse`

Bundled with Python, [argprse](https://docs.python.org/3/library/argparse.html) is the default parser for arguments, options, and subcommands.
But for anything "real" and non-trivial, it's almost certainly better to use a mature package such as [Click][1] rather than reinvent the wheel.

## Ecosystem

- [ruff][2]: reasonable modern choice for linting and formatting; written in Rust and so faster. Claims to obsolete many older tools such as flake8, black, isort.
- [pytest](https://github.com/pytest-dev/pytest) and [tox](https://tox.readthedocs.io/)/[nox](https://nox.readthedocs.io/)
* [pyperf](https://pyperf.readthedocs.io/): benchmarking toolkit
- [bpython](https://bpython-interpreter.org/)[^bpython_config]: better(?) REPL experience than [`IPython`](https://ipython.readthedocs.org/)

[^bpython_config]: See the `bpython` [configuration documentation](https://docs.bpython-interpreter.org/en/latest/configuration.html#sample-config)

## Popular libraries, etc.

- [Requests](https://github.com/psf/requests): "an elegant and simple HTTP library for Python, built for human beings".
- [FastAPI](https://fastapi.tiangolo.com/): framework for building (web) APIs.
- [Flask](https://flask.palletsprojects.com/): micro web framework or [Quart](https://palletsprojects.com/projects/quart) (which is effectively async Flask)
- [Click][1]: for fancier CLIs than `argparse`.

[1]: https://palletsprojects.com/projects/click
[2]: https://docs.astral.sh/ruff/

## DevX

Probably a good idea to have pre-commit hooks that run formatting/linting, eh?
Well, fortunately we have [prek][3] and [ruff][2] to help out.

```shell
prek install
```

## Other Resources

- [Awesome Python](https://awesome-python.com/): Answers "I want to do X in Python. Which tool should I use?"
- [TheAlgorithms/Python](https://thealgorithms.github.io/Python/): Python implementations of _many_ algorithms for learning purposes (only)
- [Xonsh](https://xon.sh/): a python-based shell - python <=> shell integration.
