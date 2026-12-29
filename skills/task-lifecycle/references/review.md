# Review

A fresh agent reads `git diff origin/<base>...HEAD` and tags each finding Important (this change breaks something), Nit or Pre-existing. Fix Important ones; list the rest in the PR.

- Walk each failure through the code before you send it to the builder. The defect may be proven; the suggested fix is a guess.
- Findings with one cause get one fix.
- A second round looks at the fix commits, not the whole diff. Two rounds at most.
