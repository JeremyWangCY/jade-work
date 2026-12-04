---
name: judge-me
description: "Independent-review-driven iterative development. Use for Worker + Judge quality improvement loops or Best-of-N multi-branch selection on complex tasks."
---

# Judge Me

Let the Worker build and the Judge decide; keep only versions proven better by independent review.

## 1. Roles & Acceptance Criteria

- **Worker** executes the task, submits artifacts and verification evidence, and revises based on feedback.
- **Judge** evaluates each version in a fresh, isolated context, receiving only the original requirements, fixed rubric, candidate artifact, verification evidence, and current baseline score (`null` on initial review). The Judge never inherits Worker conversation history and never implements changes.
- **Orchestrator** manages versions, scoring, and adoption, and validates JSON and score math. Never let the same agent self-edit repeatedly inside one context in place of independent judging.
- Fix acceptance criteria, scoring dimensions, weights, target score, and round limit before starting. Defaults: target score `0.90`, up to `5` modification rounds after the initial baseline (`v1`); user-specified values override defaults.

## 2. JSON Scoring

The Judge scores the candidate independently against the rubric first, then fills comparison fields against the orchestrator-supplied baseline score (`previous_score`). Output JSON only:

```json
{
  "version": "v2",
  "total_score": 0.85,
  "dimensions": { "correctness": 0.85, "robustness": 0.80, "quality": 0.90 },
  "deductions": [
    { "dimension": "correctness", "reason": "Missing one acceptance requirement", "evidence": "Requirement #3 is unimplemented" },
    { "dimension": "robustness", "reason": "Empty input unhandled", "evidence": "Empty-input unit test failed" },
    { "dimension": "quality", "reason": "Duplicated handler logic", "evidence": "Two entrypoints share identical flow" }
  ],
  "suggestions": ["Implement requirement #3", "Cover empty-input test case", "Extract shared helper"],
  "blocking_issues": [],
  "previous_score": 0.80,
  "delta": 0.05
}
```

Constraints:
- All dimension scores and `total_score` are in `0~1`. Default dimensions are `correctness`, `robustness`, and `quality` (equal-weighted average); any custom dimensions or weights must be fixed before start and kept constant throughout.
- Every dimension scoring `< 1` must have locatable evidence in `deductions` and an actionable item in `suggestions` (`[]` when all dimensions are `1.0`). Unverified or un-evidenced items must never pass—record them in `deductions` (and `blocking_issues` when critical) marked `unverified`.
- `blocking_issues` is a string array listing severe defects that block adoption (missing core functionality, build/critical test failures, security or data-loss risks); `[]` when none.
- Initial baseline review sets `previous_score: null` and `delta: null`; re-reviews compute `delta = total_score - previous_score`.
- Invalid JSON, missing required fields, out-of-range scores, or inconsistent `total_score` / `delta` math are returned to the Judge for correction and never enter adoption decisions.

## 3. Improvement Loop

1. **Establish Baseline**: Worker submits initial version (`v1`) and saves a recoverable snapshot; Judge scores independently and records version and score. If `v1` already meets the target score with empty `blocking_issues`, deliver directly via Step 5.
2. **Generate Candidate**: Worker modifies starting from the currently adopted baseline, documenting each fix and verification result.
3. **Independent Re-review**: A fresh-context Judge scores using identical requirements, rubric, and verification conditions, computing `delta` against the adopted baseline.
4. **Adopt or Revert**: Adopt and update the baseline only when `blocking_issues` is empty and `delta > 0` (or when the current baseline still has blocking issues and this round clears all `blocking_issues` with `delta >= 0`). Otherwise keep the current baseline and revert this round's changes. Always start the next round from the adopted baseline, never from a reverted candidate.
5. **Stop & Deliver**: Stop when any condition holds:
   - Adopted baseline `total_score >= target` with empty `blocking_issues` (Passed);
   - Net baseline gain is `< 0.02` for 2 consecutive modification rounds (unadopted rounds count as `0`; Converged);
   - Max modification rounds reached (Limit reached).
   Deliver the adopted baseline version, full scoring history, and remaining issues; explicitly report pass/fail status (converged or limit-reached does not mean passing; if unresolved blocking issues remain, report as failed).

Snapshots and reverts must touch only task changes (use an isolated directory/worktree or task-scoped diff snapshot) and preserve existing uncommitted user edits; never run destructive repo-wide resets.

## 4. Parallel Branches (Best-of-N)

Use only when comparing distinct approaches:

1. Dispatch multiple Workers in parallel from the same initial state or adopted baseline using isolated directories or worktrees so edits do not collide.
2. An independent Judge evaluates all candidates under the same rubric and outputs JSON only, containing each candidate's Section 2 scoring object (with `previous_score` and `delta` set to `null` if no prior baseline exists) plus `winner_version` (`null` when no candidate qualifies):

```json
{
  "candidates": [],
  "winner_version": "v2-a"
}
```

3. Select the highest-scoring candidate with empty `blocking_issues`. Break ties by keeping an existing qualified baseline (if present), then highest `correctness` (or primary acceptance dimension), then lower complexity. If no candidate qualifies, keep the baseline or report failure without stitching low-scoring drafts.
4. When a baseline exists, the winner must still satisfy Section 3's adoption gate to update the baseline. If the adopted version meets the target score with no blocking issues, deliver directly; otherwise continue Section 3 from the highest-scoring adopted baseline. Archive losing branches without deleting user files.
