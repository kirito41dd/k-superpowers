---
name: brainstorming
description: Use when the user requests design work or a behavior change has unresolved material decisions before implementation; not for clear implementation requests without material ambiguity, or read-only familiarization, analysis, review, or status requests
---

# Brainstorming

Resolve material behavior and design choices before implementation. A clear,
bounded implementation request can itself supply approval for the specified
behavior and scope. Match design depth to the remaining decisions.

Read-only familiarization, analysis, review, status, and preparation requests
are not design work. Perform them and stop.

For designs involving backend business use cases, transaction/state boundaries,
or permission-sensitive queries, consult the relevant
[use-case-driven service guidance](../type-driven-verification/use-case-driven-transactional-services.md).
For persistence, schema, migration/backfill, or ownership/sharding decisions,
consult the [database guidance](../type-driven-verification/backend-database-schema-and-migrations.md).
Apply only relevant constraints under the project's own architecture rules;
these references do not prescribe document sections or expand the design scope.

## Choose Depth

### Direct

Use when the goal is clear, the change is reversible and single-domain, and no
material architecture, scope, dependency, public contract, compatibility,
security, migration, or permission choice is unresolved.

For a small design question, give the recommendation and the trade-off that
matters.

### Compact

Use for bounded multi-step or tightly coupled work that benefits from a concise
shared design. Ask only questions whose answers materially affect the result.
Present one coherent design. Once the design is settled and implementation
is authorized, implement inline or use `k-superpowers:writing-plans` if a
plan helps with staging, continuity or delegation.

### Full

Use for cross-domain, irreversible, security/permission, protocol, migration,
or major public compatibility work. Read `full-flow.md`. Full makes material
decisions explicit and normally records a durable spec, but it does not require
longer prose, ceremonial alternatives, or approval after every prose section.

## Maintaining a Spec

Start with the project document that owns the affected behavior or decision.
For a changed contract, update that document with the agreed outcome and how
a caller or maintainer can tell it holds. If the project keeps dated decision
records, follow its convention for superseding them. A fix that restores an
existing contract can be verified against it as written.

Create a spec when people need to review or retain a consequential decision
and there is no suitable existing document. A short Compact design can suffice.
Follow the project's spec location, defaulting to
`docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`. Apply settled decisions
directly. Resolve a material discrepancy between the agreed behavior and the
implementation before treating either as the new contract.

## Design Content

Write for engineers who know the domain but have not seen the conversation.
Discuss the design in the user's language. For a spec that will live in
the repository, follow the target project's guidance and comparable docs.
Match identifiers and comments to the surrounding code.

Lead with the goal, scope, chosen approach and execution order. Label open
proposals and planned work clearly. Walk through a concrete scenario when it
helps explain how the mechanism works, why it fits and what happens on failure.
Include acceptance criteria. Where dependencies or rollout boundaries call
for stages, explain what each delivers and how to verify it.

Keep the rationale, accepted costs and limits of consequential decisions.
Revisit alternatives only on request or when new evidence warrants it.
Explain the risks that affect feasibility, compatibility, safety or migration,
including release conditions and realistic recovery options. Link detailed
evidence and keep the conclusions in the body. Leave execution details to
the plan.

Self-review once. Can a reader grasp the direction and release conditions
within a minute, then explain the mechanism, trade-offs and failure boundaries
after a few minutes with the body? Cut repetition and superseded discussion.
Resolve contradictions, placeholders and material ambiguities before handoff.

## Approval Boundary

For a design-only request, deliver the design and finish.
A later material architecture, scope, dependency, public-contract, compatibility,
or risk decision returns to the user. Approval plus an explicit implementation
request authorizes in-scope edits, but never Git publication, commits,
destructive actions, or unrelated changes.
