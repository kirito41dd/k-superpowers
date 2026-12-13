---
name: requesting-code-review
description: Use when reviewing code, checking readiness to commit or integrate, or assessing changes with costly permission, persistence, cross-module or concurrency risks
---

# Code Review

Use [Code Reviewer Guidance](code-reviewer.md) for both direct and independent
reviews. One reviewer checks the agreed behavior (Spec) and engineering quality
(Standards). For a readiness check, compare the intended final diff with
the existing verification and any required independent review. Reuse evidence
that still applies. For review or readiness alone, report the verdict,
findings and evidence gaps, then stop. Repairs and Git actions need their
own authority.

## When to use an independent reviewer

Review directly by default. Use an independent reviewer when the user or
approved plan requests one, or when the change affects permission decisions,
persisted-data semantics, cross-module contracts, or comparably costly risks
such as concurrency bugs that can lose work. Judge the changed behavior and
its consequences.

Self-review suffices only when no independent-review trigger applies. A
one-line permission fix still needs independent review. A local, low-risk
bug can finish with a verified reproduction and correction. Routine docs,
glue and human-readable log changes can rely on strong local evidence.
Name any remaining question a reviewer could resolve. Missing runtime
evidence still needs an appropriate check or an explicit limitation.

An independent reviewer must have taken no part in implementing the change
or its fixes. An assigned reviewer performs the review directly. If required
independent review is unavailable, report the outstanding review and existing
evidence. Keep acceptance pending.

## Evidence

Identify the question, scope, applicable requirements or plan, code version
and available verification evidence. Give the same inputs and the shared
guide to a delegated reviewer.

A bug can surface in unchanged code, so it's easy to miss if you only look at the diff.

Review a specified snapshot, commit range or stable working diff directly.
Freeze a package when transferring the diff, when the tree may move, or when
the handoff must survive a context change.

```text
scripts/review-package pr TARGET HEAD SCOPE_FILE OUTFILE
scripts/review-package committed BASE HEAD SCOPE_FILE OUTFILE
scripts/review-package working-tree BASE SCOPE_FILE OUTFILE
```

- For a PR or MR, use `pr`. It pins the target and feature head, then compares
  their unique merge base to the feature head. If no unique base exists,
  establish the intended comparison before relying on a diff.
- Use `committed` to compare two snapshots directly, even on diverged branches.
- For `working-tree`, BASE must resolve to the current HEAD. A change to an
  untracked file's executable bit also invalidates the snapshot. If an
  in-scope path has `skip-worktree` or `assume-unchanged` set, packaging
  stops. Inspect its actual contents against the intended baseline or
  report the evidence gap. Preserve the user's index flags.

SCOPE_FILE contains sorted, unique repo-relative paths, each terminated by a
NUL byte. Check that they cover the intended change. Bind the verdict to the
reviewed content and pinned IDs. Correct any mismatch before relying on it.

## Handoff and closure

Apply the [review verdict](code-reviewer.md#result). A clean review or minor
follow-ups need no recheck. For authorized repairs, use
`k-superpowers:receiving-code-review` to assess findings. Preserve the original
goal, reviewed version, findings and their disposition in one record.

After a coherent fix batch, resume the same reviewer for
[Closure](code-reviewer.md#closure) with the frozen record, final snapshot,
fix delta and evidence. A replacement needs the complete record. Assess any
new blocker in that record and recheck accepted fixes there.

Continue focused repairs and evidence gathering within existing authority
while making progress. An open blocker or missing essential evidence prevents
acceptance but does not revoke repair authority. Pause affected work only
for a material user decision, missing authority, essential evidence or access
that cannot be obtained, or repeated attempts without new evidence or
progress. Name the concrete obstacle.
