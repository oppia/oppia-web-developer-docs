# Table of Contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Reproduce the mypy errors](#reproduce-the-mypy-errors)
- [Read and fix the errors](#read-and-fix-the-errors)
- [Clean up](#clean-up)

# Introduction

This tutorial walks through a small Python example in the Oppia repository. You will add type hints, run Oppia's mypy checker on one file, read the reported errors, and update the code until the type check passes.

# Prerequisites

- A working Oppia development environment. Follow the [installation instructions](https://github.com/oppia/oppia/wiki/Installing-Oppia) if you do not have one yet.
- Basic Python knowledge, including functions, parameters, and return values.
- A terminal opened at the root of your local `oppia` repository, with its Python environment active.

For more background on Oppia's type annotation conventions, see [Backend Type Annotations](https://github.com/oppia/oppia/wiki/Backend-Type-Annotations).

# Reproduce the mypy errors

The patch adds a temporary Python file with two type problems. Download the patch from the developer docs repository and apply it from the root of your Oppia checkout:

```console
curl -L -o type-annotations-tutorial.patch https://raw.githubusercontent.com/oppia/oppia-web-developer-docs/develop/patchFiles/type-annotations-tutorial.patch
git apply type-annotations-tutorial.patch
```

In Windows PowerShell, download the patch with:

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/oppia/oppia-web-developer-docs/develop/patchFiles/type-annotations-tutorial.patch -OutFile type-annotations-tutorial.patch
```

Then apply the downloaded patch:

```console
git apply type-annotations-tutorial.patch
```

The patch creates `core/tests/type_annotations_tutorial_example.py`. Run Oppia's checker on that file:

```console
python -m scripts.run_mypy_checks --files core/tests/type_annotations_tutorial_example.py
```

The command should report an `[operator]` error in `format_score()` and a `[no-untyped-def]` error in `average()`. Mypy error codes appear in square brackets at the end of each error message.

# Read and fix the errors

The `[operator]` error says that the expression adds a string to an integer. Keep the input as an integer and convert it when formatting the output:

```python
def format_score(score: int) -> str:
    return f'Score: {score}'
```

The `[no-untyped-def]` error says that `average()` is missing type annotations. Its input can be any sequence of integers, and division returns a float:

```python
from typing import Sequence


def average(scores: Sequence[int]) -> float:
    return sum(scores) / len(scores)
```

Update the temporary file with these fixes, then run the same `scripts.run_mypy_checks --files` command again. It should finish without a mypy error for this file. If you see another error, use the message and its error code to identify the expression or annotation that needs attention. The [mypy error code list](https://mypy.readthedocs.io/en/stable/error_code_list.html) explains each code.

# Clean up

This file exists only for the exercise. Delete it and the downloaded patch after you finish. Do not include the exercise file in a pull request:

```console
rm core/tests/type_annotations_tutorial_example.py type-annotations-tutorial.patch
```

On Windows PowerShell, use:

```powershell
Remove-Item core/tests/type_annotations_tutorial_example.py, type-annotations-tutorial.patch
```

