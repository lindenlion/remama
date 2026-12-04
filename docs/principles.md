# Principles

Language models have made code cheap to change. Code is no longer chiselled stone; it is clay. That makes it flexible, and it also makes it easy to lose track of what the code is meant to do. So in remama the value lies in the parts that do *not* move: the decisions and their reasons, the database schema and its constraints, the types, and the tests. Code can be regenerated from these; they cannot be regenerated from code.

These principles apply to every change, whoever or whatever writes it: a person, Claude, Amp, DeepSeek or any other tool.

## 1. The development process is transparent

**No code changes without an implementation plan in this repository. No implementation plan without a spec in this repository that the user has drilled and accepted.**

```
spec (docs/specs/)  →  implementation plan (docs/plans/)  →  code change
 what and why           how, in which steps                   the commits
 decided by the user    written by the planner                 refer to the plan
```

- **Spec.** A spec says what should happen and why. It follows the template: Goal, Non-goals, Decisions (each with its reason), Implementer's defaults, Example cases (given–when–then), Proposed tests, Open risks. A spec counts only once the user has worked through it and marked it `Status: accepted`. Every decision in it was made by the user, or was offered to the user as a default that they accepted.
- **Implementation plan.** A plan says how one accepted spec, or one numbered step of it, will be built. It names its spec and step, lists the changes, and says which tests prove them. A plan may not decide anything the spec leaves open. When planning turns up such a question, or a clash with the spec, the question goes back to the user, and the spec is updated before the plan continues.
- **Code change.** Every commit that changes code names its plan, for example `Plan: 0007-S04`. Changes the plan doesn't cover don't belong in the commit.
- **Specs and plans are kept up to date and never rewritten after the fact.** If something turns out differently, the spec or plan records what changed, when and why.

The rule covers all code: application code, database migrations, tests, build and deployment configuration, and scripts. Pure documentation does not need a plan, but a document must not contradict an accepted spec.

The rule is to be checked by a machine, not by memory. A planned CI check will reject a commit that touches code if it names no plan, or if its plan names no accepted spec.

## 2. Make wrong states impossible, not just tested

A test checks the examples someone thought of; a constraint holds for every input. Wherever possible, a rule lives where the machine enforces it:

- **Types** in Gleam and Elm rule out whole classes of errors.
- **Typed SQL** (squirrel) checks every query against the real schema.
- **Database constraints** guard every rule that more than one program relies on, whichever program writes.

Each rule moved from a test into a type or constraint stops depending on anyone remembering it, and that includes a language model, which only sees what the code makes impossible.

## 3. Intent lives apart from the code, and stays in step with it

- Every given–when–then example in a spec becomes a test, so spec and code cannot drift apart silently.
- When code and spec disagree, the user decides which one is wrong. Neither is updated silently to match the other.
- Comments say *why*, not *what*. Every comment and every name is a claim, and a claim can be wrong.

## 4. The author of a claim does not also write its check

Language-model output is fluent, and fluency hides errors: names, comments and docstrings sound right whether they are or not.

- Tests are written from the spec, in a step separate from the code they test.
- Now and then, mutation testing checks that the tests would actually fail if the code were wrong.
- Diffs are kept small enough that a person reads every one.

## 5. Less code, fewer concepts

When adding is cheap, the temptation is to add. Understanding is still expensive. A feature that is not built is code nobody has to trust, so we drop what we don't need (see `docs/parity-checklist.md`) and delete what we no longer use.

## 6. Watch what the system actually does

Tests show what the code did on the day they ran. Production shows what it does now:

- **An audit trail** for every change to research data: who or what changed which value, and when.
- **Invariant checks** run regularly against the live database, for example "no record has two current decisions" or "every AI label names its model and prompt version". A failed check raises an alert.
- **Backups are restored as a test**, regularly, so recovery is proven rather than assumed.

## 7. Mistakes are cheap to undo

- Database migrations run forward safely and are rehearsed on a copy of real data.
- Changes ship in small steps.
- Big moves are rehearsed before they happen, such as the cutover from the old app.
- Data is never silently overwritten: a conflicting save is refused and shown to the user.

## 8. Users can check, not just trust

Researchers have to defend their review to supervisors, peer reviewers and journals. remama gives them evidence they can show others:

- **Provenance on every value:** whether a person or which model produced it, with which prompt version.
- **Quotes with their position in the source** for every extracted value, so anyone can check it.
- **A measured error rate for the AI**, not a promise. The blind quality-control track shows how often people disagree with the AI's decisions in *this* project.
- **A complete, exportable decision log**, so a review can be reproduced and audited outside remama.
- **Honest limits**, stated where the user makes the decision, not hidden in documentation.

Maintainers trust what the machine enforces. Users trust what they can check themselves. Tests sit in between.
