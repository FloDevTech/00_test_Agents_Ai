---
name: python-docstring-assistant
description: >
  Enforce rich Python function docstrings with parameter details and usage examples
  so help() and IDE hints provide complete guidance at call sites.
  Trigger: When writing or updating Python functions, or when user asks for
  better function documentation/autodoc/help output.
license: Apache-2.0
metadata:
  author: project
  version: "1.0"
---

## When to Use

- User asks to create or modify Python functions.
- User asks for better `help()` output, autodoc output, or IDE assistance.
- A Python function lacks argument documentation or usage examples.

## Goal

Write docstrings that explain HOW to call the function correctly, not only what it does.

Every documented function must include:

- Clear one-line summary.
- `Args` section with every argument.
- `Returns` section when function returns a value.
- `Raises` section when function can throw meaningful exceptions.
- `Example` section with at least one realistic usage snippet.

## Required Docstring Style

Use Google-style docstrings for consistency.

```python
def function_name(arg1: str, arg2: int = 0) -> bool:
    """Short action-oriented summary.

    Optional extra context in one or two sentences.

    Args:
        arg1: What this argument represents and expected format.
        arg2: Meaning of the argument, default behavior, and constraints.

    Returns:
        True when condition is met, otherwise False.

    Raises:
        ValueError: If arg2 is negative.

    Example:
        >>> function_name("demo", arg2=2)
        True
    """
```

## Quality Rules

- Document ALL parameters that appear in the signature.
- Keep argument descriptions behavioral and concrete (types, valid ranges, units, defaults).
- Example must be executable-looking and aligned with real return values.
- If side effects exist (I/O, DB writes, external calls), mention them explicitly.
- Keep summary imperative and concise (for example: "Parse CSV content into records.").

## Anti-Patterns

- Missing docs for one or more parameters.
- Generic descriptions like "The input value" without constraints.
- Example that does not match real function signature or output.
- Copy-pasted placeholder text that does not describe real behavior.

## Enforcement Checklist

Before considering a Python function done, verify:

- Signature and `Args` names match exactly.
- Defaults and optional behavior are explained.
- Return semantics are explicit.
- At least one practical example is included.
- Docstring stays in sync when function signature changes.
