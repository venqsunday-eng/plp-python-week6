# Week 6 Assignment: Safe Tools

- `safe_tools.py` — Defines and tests safe functions using `try` and `except` to handle division, integer conversion, and missing dictionary keys.
- `README.md` — Describes the assignment files and explains why exception handling is needed for invalid input.

An `if` check can test simple conditions, but it cannot reliably tell whether any text can be converted into an integer. Trying `int("abc")` raises a `ValueError`, which `try/except` can catch safely.
