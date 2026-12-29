---
name: idea-to-spec
description: Turn a rough idea into a short, confirmed spec that a fresh agent can build from. Use to spec, plan, scope or define a feature, fix, refactor, migration or workflow change before any code is written.
---

# Idea to Spec

A spec exists to settle what only the user knows. Everything else you find out or decide yourself. The user reads on a phone: at most two or three messages, each short.

## 1. Find out

Trace the whole path in the code and run today's behaviour in a throwaway script, above all the case the user complains about. Find the cause, not the symptom. Never ask what the repo can answer.

## 2. Sweep for silent cases

Ideas fail on what nobody mentioned. Go through these for this change:

- **Every state** the thing can be in: deleted but restorable, paused, already used, owned by someone else, no owner recorded.
- **Every way in:** the other screens, tools, bulk operations and jobs that reach the same data.
- **Numbers:** the default, whether the caller can change it, the maximum, and the order when there are several.
- **Trouble:** done twice, at the same time, halfway through, or when the check itself fails.
- **What is reported back,** including what was skipped or kept, and why.
- **What must not move:** other data, history, statistics, schedules, limits.
- **What an eager builder would add** that nobody asked for.

Sort each open point. Settled by the user's words or the code: write it down. The user would care and could go either way: ask. Anything else: take the safest choice and list it as a default.

## 3. Ask once

One message, up to five numbered questions, most important first, two or three lettered options each, your pick first. Say what each option does to the user's own things, side effects included. Your pick must fit what they already said. Deleting, overwriting, access, money and messages to people are always asked. A second round only for what an answer opened up.

## 4. Play back

One message, under 200 words, no code words: what will happen, as concrete examples with numbers, then your defaults, the most surprising first. If an answer was vague, say what you take it to mean. Ask what is wrong with it. After a correction, confirm only the changed line.

## 5. Write

Aim for under 1,000 words:

- **Why:** the cause and the evidence.
- **Goals:** what must happen, as numbered rules, one behaviour each, with the edge cases and defaults from the sweep.
- **Non-goals:** what not to build.
- **Constraints:** what must not change.
- **Facts about the code** that a builder needs and could get wrong, each one read or run today, with file:line.
- **Proof:** for every rule, a check that fails if the rule is broken, on the real path and not a mock.

Say what and why, not how. Then compare the spec with the user's answers line by line: nothing lost, nothing added.
