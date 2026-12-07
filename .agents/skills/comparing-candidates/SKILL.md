---
name: comparing-candidates
description: Runs an explicitly requested bake-off between independent solutions to the same task, using common acceptance criteria.
---

# Arena

## Phase A: Frame

Every candidate gets the same prompt, so the prompt is the contract.

1. State the artifact each candidate is producing.
2. Derive the rubric, 3-6 concrete gradeable criteria for what success looks like on *this* task. It is the picker's tool in Phase D. Candidates only see the task.
3. Pick the runners. Use parallel `Task` calls for same-model candidates; for a requested multi-model bake-off, confirm available models with `list_agent_modes` and run each model in its own thread with `create_thread`. If an explicitly requested model is unavailable, keep at least two runners and disclose the missing seat. Spawn more for multiple design directions, and repeat one model when the work is generation-bound, not judgment-sensitive.
4. Give each candidate its own output location (a git worktree, separate output directory, or separate thread orb), per `principle-separate-before-serializing-shared-state` (in `applying-engineering-principles`).

## Phase B: Fan out

Launch all N candidates in one turn (`Task` with `mode: "async"`, or `create_thread` with `intent: "parallel-work"` and `upload_thread_file` when uncommitted inputs are needed), each with the task, the path to the shared grounding, its own output path, and instructions to produce the artifact and a short rationale naming the alternatives it considered and what it rejected.

If a candidate produces no output, proceed with N-1 and note the dropout.

## Phase C: Cross-judge

After all Phase B candidates complete, run one read-only judge on a model from a vendor other than this thread's (using `create_thread` with a model from `list_agent_modes`, or Poteto's reviewer model). If no other-vendor model is available, skip the judge and say so. While you read in Phase D, the judge scores each candidate, by path label, on each rubric criterion and recommends a base.

## Phase D: Pick a base

Read every candidate end to end before picking. Score each against the rubric criterion by criterion, not on holistic feel, and compare with the cross-judge when Phase C ran one. Agreement on the base confirms the pick. Disagreement means one of you is biased or the rubric was ambiguous. Read both rationales before deciding.

Pick the base a future maintainer can extend most easily without breaking invariants. When two feel tied, prefer the cleaner boundary or smaller API, per `principle-laziness-protocol` (in `applying-engineering-principles`).

## Phase E: Graft

Walk each losing candidate once more for what is worth porting into the base, usually one or two things per candidate, not most of it. Fold each graft in by hand, per `principle-redesign-from-first-principles` (in `applying-engineering-principles`), so the result stays coherent under one mental model. Don't paste mechanically.

If the candidates converge on one shape, that is strong agreement. Note it and ship the consensus shape. No graft is needed. If they wildly diverge, Phase A was under-specified. Reframe and re-run rather than averaging the divergence.

## Phase F: Verify

Verify the synthesized artifact like any other output, per `principle-prove-it-works` (in `applying-engineering-principles`). If verification finds a problem the arena missed, either Phase A was wrong (re-frame and re-run) or a candidate caught it and you missed the graft (go back to Phase E). Don't paper over it.

## Outputs

One synthesized artifact, with a short synthesis note alongside naming the base and why, the cross-judge's verdict or that Phase C skipped the judge, each graft with its source candidate, what was rejected and why, any convergence or dropouts, and the verification result.
