---
name: council
description: >-
  Convene the council (Fable, Sol, Neon): three independent reviews from three providers' flagship
  models of one design, standard or risky change, verified and ruled on by a chair, re-reviewed
  after fixes. Use when the user says "council", before building from a design doc, when setting a
  coding standard or architecture decision, or before merging a change to routing, sign-in or
  sessions, stored data, encryption or the release path.
---

# Council

The **council** is three **seats** that review the same material independently, and a **chair**
(you, the agent that convened it) who verifies every finding, fixes what holds up, and rules.
Independence is the point: three reads anchored neither on each other nor on the chair.

## Seats

This table and the role notes under it are the part to edit for your own setup; everything
below stays the same.

| Seat | Provider | Model (2026-12) | Options |
| --- | --- | --- | --- |
| Fable | `claudeAgent` | `claude-fable-5-2` | `effort: high` |
| Sol | `codex` | `gpt-6.2-sol` | `reasoningEffort: high` |
| Neon | `antigravity` | `gemini-4-neon` | `thought_level: high` |

- In T3 Code, call `orchestrator_capabilities` before seating and take the current ids and option
  names from it; a newer flagship in the same family replaces the one in the table.
- Implementation is a separate role: Opus (`claude-opus-5-5`) and Neon write code. A seat that wrote
  the change under review gives its seat to Astra (`codex`, `gpt-6.2-astra`) for that review.
- Neon is also offered through `cursor` (`reasoning_effort: high`), which spends paid credits: use
  that route only when Antigravity is signed out, and then only in round 1 and the sign-off round.
- A seat whose provider is unavailable stays empty: tell the user and seat the other two. Fill a
  seat with another model only when the user names it.

## When to convene

A design doc before it is built; a coding standard or architecture decision; any change to
routing, sign-in or sessions, stored data, encryption or the release path; and whenever the user
says "council". A repo's `AGENTS.md` may name more triggers. Everything else gets one reviewer
through the `code-review` skill.

## Before round 1

Bring the work up to date: address open PR comments, fix known issues, run the relevant checks.
The council reviews the current state; known fixes land before the review, not after it.

## A round

1. **Brief.** Write one file holding: the question the council answers, the material (a diff
   command or doc paths), the originating issue or spec, what is already decided and out of scope,
   and the report format from step 2. Keep your own conclusion out of it; a seat handed a
   hypothesis returns it confirmed. Done when a stranger could review from the file alone.
2. **Seat.** Start every seat in one message, each as a new `delegate_task` (`role: "review"`) in
   T3 Code, or the harness's subagent tool elsewhere; read-only, each writing `<scratch>/<seat>-review.md` and reading no other seat's file. Each
   report holds: findings, most severe first, each with `file:line`, the failure scenario (inputs
   or state → wrong result) and the smallest fix; what the seat did not check; a score out of 10;
   and a verdict of `pass`, `pass with fixes` or `block`.
3. **Verify.** Open the cited code for every finding and mark it `confirmed`, `refuted` or
   `can't tell`. A seat's mistakes arrive in the same confident tone as its findings. Done when
   every finding has a mark.
4. **Cross-examine, only on a split.** When seats disagree on a `block`, or one seat alone raised a
   confirmed finding that changes the decision, hand that finding to the other two as new
   `delegate_task`s and ask them to refute it.
5. **Fix** every confirmed finding in scope. Decline the rest with a reason: repeated reviews pull
   toward scope creep, and holding the line is the chair's job. A product decision goes to the
   user, never to the council.

## Rounds and the ruling

After fixes, run the **sign-off round**: every seat re-reviews the current state with a fresh
brief (new `delegate_task`s). The council ends when no seat holds a confirmed `block`. Three rounds
is the cap; if a confirmed `block` survives round 3, stop and hand the user the open disagreement.

Post the ruling on the PR (in its description, before the model and harness line) or, with no PR,
in your final reply: the verdict; each confirmed finding with its outcome (fixed, issue filed, or
accepted with the reason); each refuted finding in one line; and the scores.

```markdown
## Council review

| Seat | Round 1 | Round 2 |
| --- | --- | --- |
| Fable | 7/10 block | 9/10 pass |
| Sol | 8/10 pass with fixes | 9/10 pass |
| Neon | 7/10 pass with fixes | 10/10 pass |
```

Write `skipped` for a round a seat sat out, `unavailable` when it could not run. Every cell is a
real result from that seat.

## Design rounds

When the council designs rather than reviews, each seat writes its own design from the brief, then
each reviews the other two, then the user picks the base and the chair merges the best of the rest
into it.
