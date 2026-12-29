---
name: task-lifecycle
description: 'Ship a repo change as a reviewed, verified PR. Use to implement, build, add, fix or ship a non-trivial change, or to review this PR and fix what it finds. Not for a read-only review.'
---

# Task lifecycle

You get a change to these outcomes. Choose the stages it needs and how to run them; keep your hands off the code. The how-tos are short: read one when you use it.

| Stage | Done when | How |
|---|---|---|
| Build | One builder's PR does what was asked, with tests, and every CI check is green locally | |
| Review | No Important finding is open | `references/review.md` |
| Verify | A fresh agent has seen the changed behaviour work, for real | `references/verify.md` |
| Evidence | Rule 3 holds for the commit you hand over | `references/verify.md` |
| Hand over | The user has the PR, what was fixed, what is open, and the merge question | |

Every change to code gets Build, Review, Verify and Evidence.

**Order: review, then verify.** Review the commit and have the builder fix what it finds. Then start the verifier on the fixed commit.

**Risky changes get three verifiers.** When the change touches a screen, saved data, sign-in, money or email, use three fresh agents: one sets up the app with test data, one only uses it like a real user, and one that did neither judges from the screen, the database and what was sent.

## Hard rules

1. **Never merge.** Stop with the PR open and ask "Merge PR #<n>?". Never push to the default branch or force-push.
2. **Nobody checks their own work.** One builder writes the change and gets every fix. Reviewers and verifiers are fresh agents that never saw the builder's reasoning.
3. **Final evidence is independent.** After the last commit, a fresh agent runs every check CI runs and every requirement of the ask on that exact commit. A verifier can be that agent. Its commands, output and verdict go in the PR's `## Verified`, with the commit SHA. What could not be run is "unverified", said plainly.
4. **Never skip, weaken or delete a check.** A failure this change didn't cause is reported, not fixed here.
5. **Never use production or real people's data.**
