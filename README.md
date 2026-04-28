# dubito

**A Cartesian skeleton-discovery engine for Claude Code skills**

> *Dubito ergo cogito ergo sum* — "I doubt, therefore I think, therefore I am." — Descartes

---

## Why dubito?

Descartes built his entire epistemology on systematic doubt: before accepting any claim, strip it down to its most defensible core. Dubito applies the same logic to task discovery — before building anything, AI systematically doubts the surface-level framing and excavates the real skeleton underneath.

When a user says "I have an idea" or "help me think through this," the surface words are almost never the actual task. Dubito drives a structured dialog where AI proposes hypotheses (as multiple-choice questions), the user verifies, and the true skeleton gradually emerges.

---

## What it does

Dubito runs a 4-phase skeleton-discovery workflow:

| Phase | Name | Goal |
|---|---|---|
| 1 | Skeleton Discovery | AI assembles questions-as-hypotheses; hypothesize-verify-update loop narrows the space |
| 2 | Skeleton Emergence | Hypothesis stabilizes — AI states the skeleton explicitly |
| 3 | Collision Testing | Floating recipes stress-test the skeleton; completeness surfaces from pressure |
| 4 | Loop back | Collision outputs deepen the skeleton; re-enter Phase 1 |

**Core insight**: Completeness is NOT the goal of Phase 1. Phase 1 only scaffolds. Completeness emerges from Phase 3 collision. The AI's job is to provide a professional template that the user can directly answer — not to prompt the user to think.

---

## Installation

**Via Claude Code skills manager (recommended):**

```bash
npx claude-skills add aquarius-wing/dubito
```

**Manual install (global):**

```bash
git clone https://github.com/aquarius-wing/dubito ~/.claude/skills/dubito
```

**Manual install (per project):**

```bash
git clone https://github.com/aquarius-wing/dubito .claude/skills/dubito
```

---

## Usage

Dubito activates automatically when you describe a vague or exploratory task. Example triggers:

```
"I want to build a product ahead of its time"
"Help me think through a new startup idea"
"I have an idea for a tool, not sure where to start"
"想做一个新产品，不知道从哪里切入"
"帮我想想这个方向值不值得做"
```

Dubito will respond with a first question batch — 3-5 questions in parallel, each with 3-4 concrete hypotheses plus a free-input escape hatch. After a few rounds, the skeleton emerges.

**Do not trigger** when the task is already concretely specified, when fixing a bug, or when running a known workflow.

---

## Engineering Practices

Beyond the 4-phase workflow, SKILL.md defines three compounding practices that turn dubito into a discussion engine across sessions: **phase artifacts** (write a structured `.md` file when each phase exits, commit to git on confirmation), **anchor concept locking** (detect and lock load-bearing terms coined during Phase 1 and 2 before they drift), and **parallel collision patterns** (three seed configurations — mediator, corrective, red-team — for structuring Phase 3 pressure tests with parallel subagents).

---

## See also

- [`SKILL.md`](./SKILL.md) — executable instructions for the AI (4-phase workflow, engineering practices, anti-patterns, examples)

---

## License

MIT — see [LICENSE](./LICENSE)
