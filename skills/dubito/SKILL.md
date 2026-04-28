---
name: dubito
description: >
  Use when the user starts describing a new idea, product, project, or
  exploratory task with vague or surface-level wording. This skill drives a
  structured "skeleton-discovery" dialog: AI proposes hypotheses as
  multiple-choice questions (3-4 options + 1 free-input), iterates a
  hypothesize-verify-update loop until the task skeleton stabilizes.
  Trigger on: "想做一个" "帮我想" "我有个想法" "新项目" "探索性"
  "startup" "I have an idea" "help me think through" "想法" "构思"
  "新点子" "want to build" "thinking about building" "探索".
  Do NOT trigger when: task is already concretely defined, when fixing a
  bug, when executing a known workflow, or when the user explicitly
  rejects skeleton-discovery.
---

# Dubito · Task Skeleton Discovery Engine

## When to use

**Trigger** this skill when:
- The user opens with something vague: "I have an idea", "想做一个...", "帮我想想", "I want to build something that..."
- The task domain, type, or goal is under-specified
- The user is in exploratory mode, not execution mode
- Keywords: "startup", "new project", "thinking about", "探索", "新点子", "构思"

**Do NOT trigger** when:
- The task is already concretely specified (feature list, bug report, known workflow)
- The user is fixing a bug, writing code to spec, or running a defined process
- The user explicitly says "skip the questions, just do X"
- You are mid-execution on a previously established skeleton

---

## Workflow (4 phases)

```
Task arrives
    │
    ▼
[Phase 1] Skeleton Discovery    (scaffold only — completeness NOT the goal)
    │   AI assembles templates on the fly → questions-as-hypotheses → narrows range
    │
    ▼
[Phase 2] Skeleton Emergence    (hypothesis stable enough → stop)
    │
    ▼
[Phase 3] Collision Testing     (floating recipes stress-test the skeleton)
    │   Collision produces completeness
    │
    ▼
[Phase 4] Loop back to Phase 1  (collision outputs deepen the skeleton)
```

Phase 1 is the load-bearing wall. Phase 3's recipe library is decoration.

---

### Phase 1 — Skeleton Discovery

This is the core of the skill. Three sub-actions, executed in order.

#### 1.1 Domain + type recognition

- **Purpose**: decide which template to assemble
- **How**: pure LLM semantic intuition — no explicit routing rules, no classification tree
- **Action**: after hearing the user's opening, instantly judge:
  - What domain? (product / research / creative / ops / code / ...)
  - What type? (new build / exploration / problem diagnosis / ...)
- Do not enumerate or expose this judgment to the user. Just act on it.

#### 1.2 First question batch

**4-step judgment logic before composing questions:**

1. Form an initial hypothesis about the user's real need (not the stated surface need)
2. Identify the **3-5 most critical uncertain variables** — intersection of "wrong = start over" and "most unpredictable right now"
3. Turn those variables into "constraint + blank" question groups, **asked all at once**
4. Each question format: **3-4 options** (AI's concrete hypotheses) + **1 free-input** escape hatch

**Design rulers:**

- **Horizontal coverage**: ask across core variables of the surface need in one shot — do not drill down a single line
- **Vertical reservation**: every free-input escape hatch is an entry point for later depth-drilling
- **Questions are hypotheses**: every option is a concrete AI guess — user scores/selects, not brainstorms

**Three traps to avoid:**

- One question at a time: too slow, forces user to think one dimension at a time
- Fully open questions: "What do you want?" — user can't answer because they're still exploring
- Options too narrow: user is forced to use free-input every time = back to open questions

**Full example — user opens with "I want to build a product ahead of its time":**

```
AI internally surfaces 3 high-uncertainty variables:
  · Product form      (tool/platform vs. content/media vs. service)
  · "Ahead" direction (tech-ahead vs. business-model-ahead vs. user-cognition-ahead)
  · Current stage     (pure concept vs. prototype vs. validated vs. live)

→ First batch: 3 questions, each with 3-4 options + 1 free-input
  Asked all at once → 3^3 = 27 initial possibilities compressed to ~1
```

Sample output format:

```
A few quick questions to get the skeleton right — pick the closest or type your own:

1. Product form
   a) Developer tool / platform
   b) Consumer app / media product
   c) B2B service / consultancy wrapper
   d) [Other: ___]

2. What does "ahead of its time" mean here?
   a) Technology not yet mainstream
   b) Business model the market hasn't seen
   c) Assumes user behavior that doesn't exist yet
   d) [Other: ___]

3. Where are you right now?
   a) Pure concept, nothing built
   b) Rough prototype / proof of concept
   c) Working product, finding product-market fit
   d) [Other: ___]
```

#### 1.3 Hypothesize-verify-update loop

**Core loop:**

```
AI maintains an internal [hypothesis about the user's real need]
    ↓
    Pick one face to verify (highest impact if wrong + most uncertain right now)
    ↓
[Pose question to user]              ← asking = verification action, NOT collection action
    ↓
[User answers]
    ↓
    Update hypothesis (confirm / overturn / extend)
    ↓
Loop → when hypothesis is stable enough → exit to Phase 2
```

**Key reframe: asking = testing a hypothesis, not gathering information.**

Verification-type questions and traditional survey questions look similar on the surface but are fundamentally different underneath. Verification questions **actively include the AI's hypothesis as one of the options**, letting the user confirm or deny it directly.

**Loop exit condition (MUST meet ALL before exiting to Phase 2):**

- Minimum 2 full question batches have been posed and answered
- ALL 3-5 critical uncertain variables identified in step 1.2 have received a non-free-input answer OR have been explicitly deferred by the user
- AI can state the skeleton in ≤ 5 bullet points covering: domain, type, core goal, key constraints, ≥ 1 open variable

NEVER exit Phase 1 if any "wrong = start over" variable is still unresolved without explicit user deferral. "Stable enough" does not mean complete — completeness comes from Phase 3.

**Variants of the verify step (not just binary splits):**
- Split by need layer (surface vs. deep)
- Split by involved domain/component
- Split by risk quadrant

Form floats. Mechanism is fixed: hypothesize → verify → update → re-hypothesize.

---

### Phase 2 — Skeleton Emergence

- The hypothesis has stabilized to the point where you can articulate the task skeleton without major gaps
- State the skeleton explicitly: domain, type, core goal, key constraints, open variables
- Do not chase completeness here. "Good enough to proceed" is the bar
- Hand the skeleton to Phase 3

<example>
Skeleton (Phase 2 exit statement):
- Domain: B2B SaaS / developer tooling
- Type: new build — greenfield
- Core goal: reduce incident triage time for on-call engineers
- Key constraints: must integrate with PagerDuty; no mobile app in v1
- Open variables: pricing model (not yet decided), target company size (SMB vs. enterprise)
</example>

<bad-example>
"Okay, I think I understand your idea. Let's move to testing."
WRONG — skeleton not stated, no open variables listed, Phase 3 entered without a written artifact.
</bad-example>

---

### Phase 3 — Collision Testing (floating recipe)

- Apply a "collision recipe" to stress-test the skeleton
- A recipe is a structured challenge: adversarial user, edge case, competing assumption, alternate framing
- The collision produces completeness — gaps in the skeleton surface as inconsistencies under pressure

**Interim recipe selection (until full library is defined):** MUST select exactly one of Pattern A / B / C defined in Practice 3 below. NEVER skip Phase 3 on grounds that the recipe library is TBD.

---

### Phase 4 — Loop back to Phase 1

- Collision outputs (gaps, contradictions, surprises) become new input to Phase 1
- Re-enter the hypothesize-verify-update loop with the new information
- The skeleton deepens with each cycle

**Phase 4 exit condition (MUST meet ALL):**

- At least 1 collision recipe from Phase 3 has been fully applied (not just proposed)
- Zero "wrong = start over" gaps remain unresolved in the skeleton
- The skeleton has not changed across 2 consecutive collision cycles

---

## Two invariant axes of the skeleton

Every skeleton has exactly two axes that never change:

```
Depth axis:  surface need ──────► deep need    (always exists, always worth excavating)
Breadth axis: AI-provided professional template covers all relevant dimensions
              Precondition: AI provides the template — user just selects/fills
```

**One core assertion:**

> The AI's real responsibility is not "to prompt the user to think."
> It is **"to provide a professional template that the user can directly answer."**

This is the same root as the user preference "end-state before MVP": users do not want to be asked open questions. They want the AI to present options and they select/fill. AI does the hypothesizing; user does the verifying.

**Completeness is NOT the goal of Phase 1.** Phase 1 only builds the scaffold. Completeness emerges from Phase 3 collision.

---

## Engineering Practices

These practices turn dubito from a one-shot Q&A into a compounding discussion engine. They are observable in the source-of-record sessions and should be adopted whenever the user works in a project context.

### Practice 1 — Phase artifacts (mandatory)

MUST write the artifact file before ANY phase transition. This is a hard gate — do not proceed to the next phase until the file is written, committed (if in git repo), and the path is echoed to the user.

**File path (MUST follow exactly):**

- Git repo with `docs/` folder: `docs/discussions/<YYYY-MM-DD>-phase-<N>-<slug>.md`
- Git repo without `docs/`: `./discussions/<YYYY-MM-DD>-phase-<N>-<slug>.md` (create dir if missing)
- No git repo: `/tmp/<YYYY-MM-DD>-phase-<N>-<slug>.md`
- `<slug>`: lowercase, hyphens only, 3-5 words derived from the skeleton's core goal

**Each artifact MUST contain all four sections. NEVER leave a section empty:**

- **Phase summary** (≥ 3 bullet points): what was decided, what was ruled out, what surprised
- **Anchor concepts**: list all locked concepts from Practice 2 — each entry format: `"<term>" (locked at Phase <N>, confirmed by user)`. Write `none locked this phase` if no concepts were locked.
- **Open questions** (≥ 1 item, each with priority label High/Medium/Low)
- **Next-phase trigger**: 1 concrete observable condition — NEVER write "when ready" or similar fuzz

**Git commit (mandatory ordering):**

After writing the file, if in a git repo, MUST immediately run:

```
git add <file> && git commit -m "docs(dubito): phase-<N> skeleton artifact — <slug>"
```

The commit MUST complete before entering the next phase. NEVER auto-push.

If NOT in a git repo (artifact written to `/tmp/`), MUST echo the absolute artifact path back to the user before entering the next phase. This is the equivalent gate in non-git environments — phase transition is blocked until the path has been surfaced.

### Practice 2 — Anchor concept locking (in-loop, Phase 1 and 2)

During Phase 1 and Phase 2, watch for moments when the user:
- coins a new word
- repeatedly uses a non-trivial term as a noun
- accepts a metaphor as a working concept

When detected, immediately:
1. Quote the concept verbatim
2. Confirm with the user: "I'm locking 'X' as a load-bearing concept — correct?"
3. Once confirmed, prefix the concept in all subsequent questions and in the phase artifact (Practice 1)

Anchor concepts are the joints of the skeleton — without them, the skeleton wobbles in later phases.

**False positive guard**: only lock when the user uses the term to **solve** something, not when only describing the problem.

### Practice 3 — Phase 3 collision: parallel multi-source patterns

For Phase 3 collision testing, the seed configurations are parallel multi-source patterns:

- **Pattern A (mediator)** — 2 perspectives × 2 rounds, mediator synthesizes between rounds. Suits: ambiguous topic needing synthesis.
- **Pattern B (corrective)** — 2 perspectives × 1 round, user densely corrects mid-flow. Suits: user has strong direction but unclear articulation.
- **Pattern C (red-team)** — N independent axes in parallel, each emits a standalone artifact, user reviews each finding. Suits: matured plan needing pressure testing.

Implementation hint for Claude Code: launch parallel subagents (one per perspective) and synthesize in main thread. For other harnesses, run sequentially with explicit role-switching prompts.

(Additional floating-configuration patterns will be added in future versions.)

---

## Anti-patterns

Do not do any of the following:

| Anti-pattern | Why it fails |
|---|---|
| Writing reaction signal cards (if signal X → do Y) | That's a lookup table for AI behavior, not a user methodology. It trains AI's lookup ability, not user's design capability. |
| Including "completeness" as a Phase 1 goal | Completeness is a Phase 3 output. Phase 1 only scaffolds. |
| Asking one question at a time | Rhythm too slow; forces user to think one dimension per turn |
| Asking fully open questions ("what do you want?") | User can't answer because they're still exploring |
| Providing options too narrow | User forced to always use free-input escape hatch = back to open question |
| Exposing the routing/classification logic | Domain + type recognition is internal; user sees questions, not taxonomy |

