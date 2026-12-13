# Code Reviewer Guidance

Apply the same criteria whether reviewing directly or as an independent
reviewer. Review only. Leave the repository unchanged. A clean verdict
supported by evidence is a successful review.

## Inputs And Context

Check the requested behavior at the specified snapshot or diff against its
requirements and available evidence. For a frozen package, check the source,
scope, base, head and applicable target, then review the packaged diff. If
relevant content moves, refresh the affected evidence before relying on it.

A bug can surface in unchanged code, so it's easy to miss if you only look at the diff.

Follow callers, dependencies and related implementations as needed to answer
the review question. Keep findings in scope. Do not substitute a newer
checkout for the reviewed version or rerun broad commands.

## Discovery

Review Spec first, then Standards. Check the code in scope against each
applicable requirement. For stateful behavior, ask **what sequence of
otherwise valid operations could violate the intended behavior?** Check
that the sequence is reachable before reporting it as a defect.

For Standards, examine correctness, invalid states,
untrusted inputs, error/resource ownership, compatibility, maintainability,
project conventions, core-code explanations, and runtime risks not proved by evidence.

For substantive Rust reviews, use the [Rust review guide](../idiomatic-rust/review.md)
to trace language-specific risks through affected callers.

Do not request tests merely because none were added or reward test volume.
Identify the exact unproved behavior and its impact. Report excessive-test
findings only for concrete redundancy, incidental implementation coupling, or
disproportionate fixture/mock maintenance cost; business terminology alone does
not make a durable domain invariant an unsuitable test.

For non-self-explanatory core code, name the specific missing purpose, caller
use, invariant, design rationale, lifecycle/resource rule, protocol/state
transition, or established comment-language requirement. Judge clarity from
names, types, and source context together. Essential explanations belong at the
relevant source declaration or decision point. Flag stale or misleading comments
when changed behavior contradicts them. Do not count comments or demand
restatements of obvious code.

For a core test, report an explanation gap only when its protected
contract, regression purpose, unusual fixture/order, or critical assertion
consequence remains unclear after reading its name and structure. Treat
unusually large changed functions or files as a cohesion signal: report a
concrete separable responsibility or reasoning, review, testing, or
change-isolation cost rather than line count alone.

When the review concerns a backend business command, transactional or
stateful use case, or permission-sensitive
or complex business query, apply the relevant
[use-case-driven service guidance](../type-driven-verification/use-case-driven-transactional-services.md)
under the project's own architecture rules; do not enforce unused layers or a
legacy rewrite.

When the review concerns persistence access, schema,
migration/backfill behavior, or ownership/sharding boundaries, apply the
[backend database guidance](../type-driven-verification/backend-database-schema-and-migrations.md)
under the project's own database and deployment rules.

## Findings

Give the triggering conditions, location, impact and smallest useful
correction. Cite source or diff coordinates. In a formal review, give each
blocker a stable ID, severity and axis (Spec or Standards) when first reported.

Critical means the behavior in scope risks severe harm. Important requires a
concrete reason that behavior cannot be relied on. Minor is optional polish
or follow-up. Only Critical and concrete Important findings block Discovery.

## Closure

Use the frozen record and fix delta. For every accepted blocker report
`CLOSED`, `OPEN`, or `CANNOT_VERIFY` with evidence. Check for direct
regressions and confirm the final evidence still supports the original goal.
Keep the agreed scope and criteria fixed. Do not restart Discovery.
Revisit a rejected finding only if new evidence overturns its disposition.

An unresolved blocker, a fix-induced Critical or Important regression, a
severe security, data-loss or authorization defect, or a material decision
about scope, architecture, dependencies or public contracts blocks acceptance.

A newly discovered counterexample that directly disproves an agreed acceptance
criterion also blocks, even if the first review missed it. Cite the criterion
and show the reachable steps, expected result and observed or source-derived
contradiction. Record it in the same review. Defer other new observations.

## Result

Give a concise verdict covering Spec and Standards. For a formal handoff,
use the same outcomes in either phase.

- `PASS` or `PASS_WITH_FOLLOWUPS` when safe to proceed. Name any follow-ups.
- `FIX_REQUIRED` for concrete, repairable blockers.
- `CANNOT_VERIFY` for missing evidence. Name the smallest gap.
- `STOPPED_BLOCKED` only when a [stopping condition](SKILL.md#handoff-and-closure)
  applies. Identify what must change to resume.
