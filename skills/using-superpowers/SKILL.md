---
name: using-superpowers
description: Use when starting any conversation
---

# Choosing a skill

When starting repository work or switching targets, recheck the applicable
instructions, conventions and authorization. Match comments, docs and commits
to the target project's examples, regardless of chat language or prior projects.

<SUBAGENT-STOP>
Delegates can start from their brief.
</SUBAGENT-STOP>

Answer ordinary questions directly. For inspection, diagnosis, review,
design or planning alone, stop at the requested result.

Clear implementation requests authorize scoped local edits. Check existing
changes, implement and verify. Ask only about unresolved material decisions.
Commits, publication and destructive actions need separate authorization.
Report only what current evidence supports.

Implement and verify against agreed behavior (spec-driven development, SDD).
[Record contract changes and consequential decisions](../brainstorming/SKILL.md#maintaining-a-spec)
even for small edits. Verify fixes against the existing spec when applicable.

Use explicitly requested skills where applicable.

- `k-superpowers:brainstorming` for open design questions.
- `k-superpowers:systematic-debugging` for symptoms, `k-superpowers:reasoning-based-testing`
  for independent checks of expected behavior against source.
- `k-superpowers:writing-plans` for requested plans or handoffs. Execute approved
  plans inline with `k-superpowers:executing-plans` or delegate with
  `k-superpowers:subagent-driven-development`.
- `k-superpowers:type-driven-verification` before consequential code edits.
  Developer log wording usually needs only a diff review and a focused check.
- `k-superpowers:idiomatic-rust` for substantive Rust edits and reviews or
  Rust-specific diagnosis.
- `k-superpowers:requesting-code-review` for reviews, commit readiness and
  high-risk changes. Review directly unless the risk or request calls for
  an independent reviewer.
  Use `k-superpowers:receiving-code-review` for supplied findings.
- `k-superpowers:finishing-a-development-branch` for requested Git actions,
  including cleanup of unused worktrees.
