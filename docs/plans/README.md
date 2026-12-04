# Implementation plans

A plan says **how** one accepted spec, or one numbered step of it, is built. Every commit that changes code names its plan (see `docs/principles.md`, section 1).

- **File name:** `NNNN-SXX-short-name.md`, where `NNNN` is the spec and `SXX` the step, for example `0007-S04-target-schema.md`.
- **Contents:**
  - the spec and step it implements
  - the changes, in order
  - the tests that prove them
  - who or what carries out each step (a person, or which agent and model)
  - questions sent back to the user, with their answers
- **Plans decide nothing the spec leaves open.** A question like that goes back to the user, and the spec is updated first.
- **Commits** reference a plan with a trailer line: `Plan: 0007-S04`.
