![Ray Amjad's skills. Spec it, ship it: /idea-to-spec turns a rough idea into a spec you decided, /task-lifecycle builds, reviews, verifies and ships it as a PR](assets/skills-banner.png)

# Ray Amjad's skills

**Agent skills for shipping real changes with a coding agent: spec it, then ship it reviewed and verified.**

Works with Claude Code, Codex and any agent that reads `SKILL.md` files. Free and MIT licensed.

| Skill | What it does |
|---|---|
| [`/idea-to-spec`](./skills/idea-to-spec/SKILL.md) | Turns a rough idea into a short, evidence-backed spec: starting point, goals and non-goals, constraints, and proof. Every line is a decision you made or confirmed |
| [`/task-lifecycle`](./skills/task-lifecycle/SKILL.md) | Ships a change as a reviewed and verified PR: one builder, an independent review, then a fresh agent that runs the change for real. Never merges: it asks you |

![How they fit: /idea-to-spec outputs the spec, /task-lifecycle builds it, reviews it, verifies it on the real app and opens a PR; a flow that ran wrong goes back to the builder. The spec's Proof section is the answer key, and the builder fixes the app, never the key](assets/skills-chain.png)

They chain: the spec's Proof section is the answer key, and `/task-lifecycle` builds and verifies against it.

## Install

<details open>
<summary><strong>Claude Code</strong></summary>

```text
/plugin marketplace add ray-amjad/skills
/plugin install ray-amjad-skills@ray-amjad
```

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add ray-amjad/skills
codex plugin add ray-amjad-skills@ray-amjad
```

</details>

<details>
<summary><strong>Any other agent, or files you can edit</strong></summary>

```bash
npx skills@latest add ray-amjad/skills
```

Or copy the folders you want from `skills/` into `~/.claude/skills/` (Claude Code) or `~/.agents/skills/` (Codex).

</details>

## idea-to-spec

You give it a rough idea. It does the homework first (reads the code, probes the facts, never asks you something it can look up), drafts a spec and has a fresh agent attack it, then interviews you one decision at a time. It plays the whole spec back before it writes anything, and publishes it as a GitHub issue or a file.

## task-lifecycle

The short path from "build this" to a PR you can merge. One builder writes the change. A fresh agent reviews it, the builder fixes what matters, and another fresh agent runs the result for real. It never merges: it stops with the PR open and asks you. It also works on a change that already exists: "review this PR and fix what it finds".

- **Nobody checks their own work.** Reviewers and verifiers never see the builder's reasoning.
- **Risky changes get more checking.** A change to a screen, saved data, sign-in, money or email gets three agents: one sets up the app, one uses it, and one judges the result.
- **The proof belongs to one commit.** After the last commit, a fresh agent runs every check on it, and the PR shows the commands, the output and what could not be run.

It is short on purpose. It says what done looks like and leaves the how to your agent and your repo.

## License

MIT. See [LICENSE](./LICENSE).
