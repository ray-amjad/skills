# Verify

A fresh agent runs the changed behaviour for real, the way a user would, including edge cases and the nearest thing the change could break.

- Write down what should happen, from the ask, before running anything.
- A refactor must behave the same: run the old and new code on the same inputs and compare.
- Wrong result: send the evidence to the builder, then check the fix with a fresh agent.
- Could not run it: say "unverified" and why.
