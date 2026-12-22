---
name: spec-driven-development
description: >-
  Structured spec-driven development workflow. Load this skill whenever starting a new feature, building a system from scratch, requirements are unclear, or a user asks to "plan", "spec out", "design", or "architect" something — even if they don't use the word "spec".
  Two independent questions route the work: a spec exists only when a contract changes — new, amended, or consolidated — and a plan exists only when a decision is open, so effort size scales the plan and never the spec. Always review existing specs before creating new ones, and amend by editing the requirement in place rather than appending. Clear requests proceed straight to implementation without phase approvals; ask the user only for a material product decision or a blocker.
license: MIT
metadata:
  author: shaunburdick
  version: "3.0.0"
---

# Spec-Driven Development

A disciplined approach to software development based on the [SDD philosophy](https://github.com/github/spec-kit/blob/main/spec-driven.md): **specifications are the source of truth — code serves specifications, not the other way around**.

Use the lightest path that fits the work: a spec only when a consumer contract changes, a plan only when a decision is open, and neither for clear routine work. A spec describes what the system must do; the change that gets it there is a plan.

## Tooling: spec-kit

The [spec-kit CLI](https://github.com/github/spec-kit) scaffolds and drives
this workflow; the **`spec-kit` skill** covers installation, the slash
commands, and state detection.

## Directory Structure

**No spec ⇒ no new `specs/NNN` directory;** the plan is a design note in the
issue or PR body.

```
project/
├── .specify/
│   ├── memory/
│   │   └── constitution.md          # Project principles — scaffolded at init, refined FIRST
│   └── scripts/bash/                # spec-kit helper scripts
└── specs/                           # One directory per feature, at the repo root
    ├── 001-feature-name/
    │   ├── spec.md                  # Feature specification (/speckit.specify)
    │   ├── changelog.md             # Why requirements changed — opt-in, kept out of spec.md
    │   ├── plan.md                  # Created during planning phase
    │   ├── research.md
    │   ├── data-model.md
    │   ├── contracts/
    │   ├── quickstart.md
    │   └── tasks.md
    └── 002-feature-name/
        └── ...
```

> For full CLI setup, slash commands, and state detection, see the **`spec-kit` skill**.

## Two Questions

Specs and plans are independent. Routing a change through a single size decision is how a
rewrite becomes a feature spec: it has decisions, so it is "not small", so it
gets a spec, and the spec describes the rewrite.

**Spec — does the contract change?** The contract is whatever a consumer
relies on: behaviour, a name, a path, a schema, a default. Consumers are
people, other repos and other agents; maintainers of this repo are not.

- **No** — no spec. If the document itself is wrong (drifted from the code,
  written around a migration, or one contract split across several specs),
  repair it.
- **Yes, nobody owns it** — new spec (Phase 2).
- **Yes, one spec owns it** — amend it in place (Phase 2, Triage).
- **Yes, several specs own it** — consolidate into one owner, then amend.

**Plan — is a decision open?** A decision is open when the request does not
settle it and a wrong pick would be costly to reverse or surprise a consumer:
an interface others build against, a parity strategy, a migration, a target to
adopt. Routine implementation choices inside a clear request are the
implementer's to make — decide, note why in the commit or PR body, and proceed.

- **No** — no plan. The commit or PR body carries what changed, what was
  removed, and why.
- **Yes** — a design note sized to the decision (Phase 4), with tasks when it
  spans more than one sitting (Phase 5).

Both axes at once is normal. Effort size appears on the plan axis only: a
ten-line contract change still amends, and a 500-file refactor with no open
decision still needs no spec. Nothing changing — a question, a review, an
explanation — gets an answer, not an artifact.

### Work type to process

| Work | Process |
| --- | --- |
| A question or review | Answer |
| No contract change, no decision | The change + commit/PR body |
| No contract change, a decision open | Plan (design note in the issue or PR body; no new `specs/NNN` directory), then change |
| Contract change, one owner | Amend in place + `changelog.md`; plan if a decision is open |
| Contract change, no owner | Phases 2–3, then plan/tasks if decisions are open |

No row waits for user approval at a phase transition. Ask the user only for a
material product decision the request does not settle, or a blocker that needs
owner action; everything else proceeds in the same turn. Automated verification
and the git/security boundaries still run automatically — they are not approval
steps.

The phases below apply in full only to a new spec. An amendment edits the
owning spec; a plan exists only when a decision is open, and its weight follows
the decision, not the size of the spec or the diff.

These rules apply to every change:

- **Premise check** — verify claims about third-party behaviour before building
  on them (see [Premise check](#premise-check-mandatory-for-any-external-api)).
- **Escalate mid-flight** — a material product decision that surfaces during
  implementation is still the owner's: stop and ask rather than quietly picking
  a default for it. Technical choices inside the request's scope are yours to
  make; note the call and proceed.
- **Triage** — if the change belongs to an existing spec, amend it; do not
  create a parallel one (see [Phase 2](#triage-existing-specs-first)).
- **Executable criteria** — write each acceptance criterion as a command and
  its expected output wherever the change allows (a test, a grep, a diff). A
  prose criterion ("output is byte-identical", "at least five rows") is what
  turns a cheap conformance check into a long adjudication; rewrite it before
  dispatch.

---

## Phase 1: Constitution

Create `.specify/memory/constitution.md` **before anything else**. This is the north star for all decisions. It is project setup, not a per-change phase.

Include:

- **Core principles** (5–7 max — more dilutes them)
- **Technical decisions** (stack, deployment, storage) with rationale for each
- **Quality standards** (linting, type safety, what a test must earn)
- **Anti-patterns to avoid** with examples

A constitution clause that demands artifacts (examples, tests, docs, schemas)
for every change is itself an anti-pattern: it multiplies every downstream
spec. Clauses demand evidence of behaviour, not inventory.

Create the constitution at project setup, before the first feature specs; on an existing project, use the one that is there. Do not block spec work on approving it — amend it in place when a decision changes it, with the rationale in its changelog. All subsequent decisions must reference it. If a requirement conflicts with the constitution, resolve the conflict explicitly — don't silently ignore either.

---

## Phase 2: Specification

A spec is a durable contract for a feature: a capability someone can name and ask
for. Months later, someone who was not in the room opens it to learn what the
system must do. So before creating one, name who would open it again; if nobody
would, there is nothing to write. If you cannot name, in one sentence, what a
consumer relies on that this file now owns, stop: you are writing a plan.

### Triage: Existing Specs First

Before creating any new spec, **scan all existing specs** to determine whether this work belongs to an existing spec. Find the owner by the surface the change touches — a delivery channel, an interface, a store — not by the data it reads. Amend when the request changes or extends a contract an existing spec describes; create a new spec only for a distinct user goal or capability, not merely because it depends on existing features. See [references/spec-triage-guide.md](references/spec-triage-guide.md) for the full decision matrix and examples.

**Process:** list `specs/`, read each spec's title, problem statement and
first FRs, and ask whether this work changes a contract an existing spec owns.
If yes, **amend by editing**: rewrite the changed requirements in place so the
body describes only current behaviour, update the matching ACs, and add one
`changelog.md` entry; never leave a superseded FR standing with a "superseded
by" note. If the spec has drifted from the code and nothing it requires
changes, repair it instead — no changelog entry. Each new FR names what it
replaces, and a change that would net-add more than ~3 FRs, or lands on a spec
past ~15, goes through the Amendment Gate in the triage guide. If no spec owns
it, create one (below). If which spec owns the contract is genuinely ambiguous,
ask — that is a material decision, not a routing step to guess at. "Improve
combat" is an amendment; "add inventory system" is new. A spec that has accreted
a hundred lines of amendments is rewritten, not split.

**Amend in one pass per section.** Apply a findings list by rewriting each
affected requirement once rather than patching it finding by finding, and never
chain an edit onto text an earlier edit already rewrote. Past a handful of
edits to one file, prefer a single scripted replacement pass over a stream of
anchored edits.

### Create the Spec

Before creating one, name — in one sentence of your own, in your reply or the
work-tracking note — what capability the spec would name and who would read it
later. If you cannot, there is nothing to write: do the work as a plan or a
plain change instead. If you can, create it now; a clear request to build the
named capability is the go-ahead, and no separate approval step intervenes.

Create `specs/###-feature-name/spec.md` for each such feature (the
`/speckit.specify` command scaffolds this via the helper scripts). See
[references/feature-spec-template.md](references/feature-spec-template.md) for the full template.

Key sections:

- **Problem Statement** — one paragraph, what and why, in the user's words
- **Done when** — one sentence an operator could check
- **Functional Requirements** — `FR-001`, `FR-002`, … (WHAT, not HOW)
- **Acceptance Criteria** — observable behaviour, binary pass/fail, not inventory of controls or closed string sets
- **Not doing** — explicitly named exclusions, so nobody downstream adds them back
- **Edge Cases** — only those the request names or that would plausibly break

**If the request does not say it, do not specify it.** No documentation,
comment, logging, coverage, performance, or observability requirements unless
the user asked for them by name. A missing section stays missing — omit it
rather than filling it with a reasonable default, and ask the user (Phase 3)
only when the answer is a material product decision. A spec that says more
than the request is the most expensive bug in this workflow: every later agent
treats it as settled.

**Two shape rules, enforced at creation as much as at amendment:**

1. **The spec is a live document.** It describes the application's entire
   intended feature set at this moment. Reading `## Functional Requirements`
   alone must produce correct behaviour — no superseded entries, no
   contradictions, nothing the code no longer does. History lives in
   `changelog.md`; behavioural detail lives in ACs and Edge Cases.
2. **One FR = one capability.** One implementation task could deliver it.
   Field-level behaviour, error messages, and edge cases are ACs, not FRs.
   The FR list fits on one screen — past ~15 FRs the spec is enumerating
   behaviour instead of capability, and the fix is to consolidate or split,
   never to keep adding.

**What makes a requirement "executable":**

- Concrete, not abstract: "respond within 500ms" not "respond quickly"
- Observable: "a second submit within 5s returns the first order" not "handles double submits"
- Error behaviour only where the request names it or a user would hit it
- Example inputs/outputs where the words are ambiguous

**What does not belong in `spec.md`:** provenance, rejected alternatives, and
implementation mechanics. Those go to `changelog.md` (requirement-level why)
and `research.md` / the commit body (what and how). A spec that records its own
history stops being readable as a statement of current behaviour — and the
requirement it is read for is usually in the part that gets skipped.

---

## Phase 3: Clarification

Clarify only material ambiguity: a product decision the request does not settle
whose wrong guess changes what a consumer gets or is costly to reverse. Routine
ambiguity is not a reason to stop — make the reasonable choice inside the
request's scope, state the assumption where the work is tracked, and proceed in
the same turn.

**Process, when a material question exists:**

1. Write the questions into your message text **first**, then call the
   `question` tool with the same content. A `question` call that times out ends
   the turn as an error and leaves nothing on screen — a question the user
   cannot see silently stalls until they happen to notice.
2. Ask only questions that meet the threshold above, batched together (not a
   wall of 20)
3. For each question, explain _why_ the answer matters
4. Give an example of what a complete answer looks like
5. Record each answer where it belongs: an answer that changes what a consumer
   gets edits an FR (or adds one beside it); an answer that constrains how the
   work is delivered — sequencing, parity strategy, module split — goes to the
   plan, not into a requirement
6. Bump the spec version and record the question, answer, and any requirement
   change in `changelog.md` — not in `spec.md`

**Exit criteria:** Zero `[NEEDS CLARIFICATION]` markers remain — each is either
answered and recorded (as a requirement only where behaviour changed) or
resolved as a stated assumption. A developer could implement from this spec
without asking further *material* questions.

---

## Phase 4: Plan

A plan exists when a decision is open, and its weight follows the decision. An
interface choice gets a paragraph in the issue; a rewrite with a module split, a
parity strategy and a migration gets `plan.md` and tasks.

**No spec ⇒ no new `specs/NNN` directory.** The plan is a design note in the
issue or PR body; never invent a `specs/###-feature-name/` directory to hold it.

### Premise check (mandatory for any external API)

Before planning on a claim about a third party's behaviour ("GitHub does not
record X"), fetch the endpoint and read it. One `curl` or one doc lookup.
Record the response shape in `research.md`, or in the plan when there is no
spec.

If a premise cannot be verified, do not specify on it. An unverified premise
encodes a guess into the spec, and every FR derived from it multiplies the cost
of the guess.

Read the response shape, not just the field list; a worked example of a
premise that was half right is in
[references/premise-check.md](references/premise-check.md#a-premise-that-was-half-right).

Create a branch (see `git-safety`). When a spec owns the work, run the planning
setup:

```bash
git checkout -b 001-feature-name
.specify/scripts/bash/setup-plan.sh --json
```

Produce `plan.md` beside the spec, or a design note in the issue or PR body
when there is no spec: technical context the implementer cannot infer from the
repository, constitution check, concrete project structure (no "Option A /
Option B"), and key decisions with the alternative each was chosen over. A
plan or task never schedules a code comment — the engineer decides on comments
while writing the code. A planned doc or test appears only with the reader
question or regression it answers.

Supporting artifacts only when earned, never by default:

- **`research.md`** — a premise about a third party had to be verified; record the response shape.
- **`data-model.md`** — a persisted entity is added or changed. See [references/data-model-guide.md](references/data-model-guide.md).
- **`contracts/`** — the spec names a contract consumed outside this repo.
- **`quickstart.md`** — verification needs steps a reader cannot infer from the test command.

Say which you skipped.

After planning, agent context files are managed by the integrations system — if you changed agents or upgraded spec-kit, refresh with `specify integration upgrade`.

Phases 4 and 5 are **one pass** when a plan exists: write `plan.md` and
`tasks.md` together, then implement them in the same flow — no approval step
between plan, tasks, and code. Splitting them doubled the hops for no extra
decision; the task list is the plan made concrete, and a reader can only judge
one against the other.

## Phase 5: Tasks

Create the tasks in the same pass — `tasks.md` beside the spec, or in the
issue or PR body when there is no spec:

```markdown
# Tasks: <Feature Name>

- [ ] T001 Add the Order entity in src/models/order.py (FR-001)
- [ ] T002 Implement order placement in src/services/orders.py (FR-001, depends on T001)
- [ ] T003 Expose POST /orders in src/api/orders.py (AC-001)
- [ ] T004 Test: a second submit within 5s returns the first order, fails without T002 (AC-002)
```

Rules:

- Every task names the FR or AC it serves. A task with nothing behind it is cut.
- Each task completable in one sitting; mark parallel-safe tasks with `[P]`
- Order by dependency, riskiest first where dependencies allow
- A test task exists only when the spec names a behaviour this project's own logic would otherwise leave unprotected, and names the regression it catches
- No documentation, logging, validation, hardening, cleanup, or optimization tasks unless an FR asks for them

**Proceed:** Write the plan and tasks together, then start implementing. If
writing them surfaces a material product decision only the owner can make, ask
that one question and continue with everything that does not depend on it.

---

## Phase 6: Implement

Execute the plan's tasks, or the change itself when there is no plan, following the plan (or the request itself when there is none) and referencing the constitution for quality standards.

For all code quality rules, lint suppression policy, type safety requirements, and the pre-commit verification protocol, load and follow the **`code-quality` skill**.

Key reminders:
- ✅ Make the smallest change that satisfies the task, then remove anything in the diff that does not contribute
- ✅ A new test must fail without the source change; if it cannot, do not add it
- ✅ Check off tasks where they live as you complete them
- ✅ When implementation changes what a requirement means, the spec edit lands in the same change — a spec that drifts from the code is a bug
- ✅ Three acceptable outcomes: done; done with less than the task implied, with the reason; nothing needed
- ❌ No lint suppressions of any kind — fix the code instead
- ❌ Nothing from `Not doing` comes back, and no comments, docs, or tests appear that no task asked for

---

## References

- [references/feature-spec-template.md](references/feature-spec-template.md) — Full spec template to copy
- [references/constitution-template.md](references/constitution-template.md) — Constitution template
- [references/data-model-guide.md](references/data-model-guide.md) — Data model authoring guide
- [references/spec-triage-guide.md](references/spec-triage-guide.md) — When to amend an existing spec, create one, or repair the document
- [references/premise-check.md](references/premise-check.md) — Verifying a third-party claim before building on it
- **`spec-kit` skill** — CLI installation, slash commands, project state detection
- [SDD philosophy](https://github.com/github/spec-kit/blob/main/spec-driven.md) — The full spec-driven development manifesto
- [spec-kit repo](https://github.com/github/spec-kit) — Tooling source and docs
