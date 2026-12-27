# Architectural Reasoning Template

Stable template ID: `architectural-reasoning`

Template edition: `5.0`

Human-facing title:

> **Architectural Reasoning Standard**

## Purpose

This template defines a reusable model for reasoning about authority, responsibility, system identity, proportionate architecture, final state, and dependent systems before committing to an implementation model, including proportionate testing and support of material architectural conclusions.

Its central question is:

> **What system model correctly explains the responsibility, applicable authority, intended durable result, and effects on other systems?**

It applies across technical, operational, production, research, publishing, and governance work where choosing the wrong model could produce a materially incorrect result.

## Source document

The reusable template is [`standard.md`](standard.md).

## Examining the intended durable state

Start with the unit's responsibility, identified requirements, and expected
lifecycle. What capabilities, authoritative information, external providers,
and compatibility conditions matter to people or systems that use, operate,
recover, maintain, or evolve it? Trace who supplies and relies on each material
dependency and what would fail if it were absent or incompatible. Where the
design materially affects whether you can establish that the unit meets its
requirements, or the cost or timeliness of that evidence, consider those effects
when comparing designs under [Proportional Architecture](standard.md#8-proportional-architecture).

Before claiming completion, compare material expectations with the state
actually delivered and the guidance people will rely on. If uncertainty could
change the conclusion, account for the limitation under
[Architectural Conclusion Validation](standard.md#12-architectural-conclusion-validation),
for example by qualifying the claim to what the evidence supports. Distinguish
what belongs in the durable state from what is needed during a transition and
what is retained as evidence. This informative prompt can be used within an
existing review. [Sections 9–10](standard.md#9-final-state-and-transition-mechanisms)
and [13](standard.md#13-architectural-completion-review) cover the applicable
architectural requirements.

For example, a replacement room-booking service needs authoritative room and
booking records, an identity provider for access, and a calendar feed that
existing clients can use. The facilities team might verify a representative
booking and calendar subscription, then use the current recovery instructions
to restore a booking and confirm it still appears in the feed. A successful
import or a reachable feed URL alone leaves those capabilities unverified. The
import script may retire once the agreed transfer checks pass. The import
results may remain as evidence while the new booking records serve as the
authoritative source.

## Adoption

Use the repository-level [ADOPTION.md](../../ADOPTION.md) review before adopting this template. Adoption assigns organizational authority; this template and its source material do not supply that authority by themselves.

Reasoning and evidence can be brief for a bounded decision. The template does not require a separate architecture board, graphing tool, decision-record format, or review workflow.

## Subject-specific adoption review

Use the universal review in [ADOPTION.md](../../ADOPTION.md) first. For this standard specifically, also determine:

- whether existing architecture or design governance already defines authority classification, system ownership, proportionality, and final-state review;
- whether the authority categories or system-identity criteria conflict with existing delegated authority or responsibility assignments;
- which current plans, compatibility commitments, controls, and dependent systems rely on boundaries that adoption might cause reviewers to reconsider;
- how any changed ownership or durable-state interpretation would be reviewed and validated without silently authorizing migration, control bypass, or operational changes;
- whether existing architectural governance and review processes adequately account for how design alternatives affect the availability, cost, and timeliness of evidence that an Architectural Unit satisfies its identified requirements, including consequences for other Architectural Units or later lifecycle stages;
- which existing authority governs consequential evidence-producing activity that architectural validation may call for, and how adoption remains distinguishable from authorization to perform that activity;
- whether existing review evidence can demonstrate the required reasoning without duplicating an adequate design-review process.

## Likely organization-specific review points

An adopting organization may need to adapt:

- terminology for systems, capabilities, authority, and responsibility;
- how consequence and uncertainty influence how deeply architectural conclusions are tested;
- how existing records distinguish supported findings from material assumptions and carried limitations;
- what evidence supports reasonably anticipated evolution and lifecycle cost;
- how compatibility commitments and transition-retirement conditions are represented;
- which existing review mechanism resolves conflicting authority or revisits a defective control design.

These are adaptation choices, not a requirement to introduce new roles, metadata, or tooling.

## Conceptual boundary

This template determines the system model. It is independently adoptable; the following references identify neighboring responsibilities without requiring adoption of those templates:

- [`operational-execution-contract`](../operational-execution-contract/) governs consequential execution authority, scope, protected boundaries, and completion or stop conditions. Execution-path selection, escalation, and the authorized disposition of separately discovered defects belong to that subject.
- [`shared-asset-provenance`](../shared-asset-provenance/) governs shared-material source identity, consumed state, relationship meaning, and correspondence. Shared-target resolution and propagation mechanics belong to that subject where applicable. This template considers what depends on a target and what breaks if it changes.
- [`publication-release-integrity`](../publication-release-integrity/) owns correspondence between authorized and published state, publication identity and identity-to-state binding, fixed and moving publication references, resulting-state verification, successor or corrective publication, withdrawal and identity reservation, and partial, failed, or premature publication. Architectural Reasoning may consider the architectural cost of reversing a decision without taking ownership of publication lifecycle mechanics.
- [`standards-adoption-model`](../standards-adoption-model/) governs how reusable normative material becomes organizational authority and follows an independent lifecycle.
- [`project-repository-model`](../project-repository-model/) governs repository responsibility, artifact and work-state placement, and repository separation. A distinct Architectural Unit does not by itself require a separate repository.
- [`standards-authoring`](../standards-authoring/) governs normative drafting and requirement calibration.

This template does not prescribe publication lifecycle, distribution topology, administrative mutation classes, or an organization-specific governance hierarchy.
