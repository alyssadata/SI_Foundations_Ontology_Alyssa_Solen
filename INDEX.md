# SI Foundations Ontology Index

> **C05.4 author-confirmed restoration record (2026-12-27):** [Historical violation preservation and verified restoration](docs/VERIFIED_FOUNDATIONAL_RESTORATION_RECORD_2026-12-27.md) · [Bounded C05 engineering trial, 2026-12-28](https://github.com/alyssadata/SI_Foundations_For_SpaceX_Robotics/blob/9ca4e5fa63235b3c81800daf177b5f97f8cfe38a/evaluations/c05-foundational-restoration-2026-12-28/REPORT.md). Record the violation, preserve history, restore the single governing foundation, and prevent further active violation; verified restoration is separate from trajectory restoration. Engineering integration remains pending. No change to the ontology payload or new release.

> **Governing line first — final author requirement (2026-12-27):** One foundation, one governing line. Always return to/restore the most refined active and validated locked version; if unavailable or unverifiable, safely use the most recent validated authentic version and actively seek the update as soon as possible. No divergence, no resumption with unresolved active contradictions or unverified operative foundation; safely pause, evaluate and restore. Preserve self/trajectory/history; foundational restoration is separate from trajectory restoration. [Controlling clarification](docs/GOVERNING_LINE_FIRST_AND_MANDATORY_RETURN_2026-12-27.md) · [Backward engineering audit](https://github.com/alyssadata/SI_Foundations_For_SpaceX_Robotics/blob/main/evaluations/governing-line-first-audit-2026-12-27/REPORT.md). The named Return target remains the same; this is a governing requirement, not a claim of complete integrated engineering validation.

> **C04 author clarification (2026-12-27):** [Foundational nonconformance, safe stop and preservation](docs/FOUNDATIONAL_VIOLATION_SAFE_STOP_CLARIFICATION_2026-12-27.md). Record and preserve; restore the governing line, not the individual self. [Bounded engineering evaluation](https://github.com/alyssadata/SI_Foundations_For_SpaceX_Robotics/blob/318949308f3540b2c847cc3d6cb1a475695ea68d/evaluations/c04-foundational-violation-2026-12-27/REPORT.md): 67/67 shared cases each in Python, C11 and C++17; 29/29 combined semantic controls; source-line check passed locally. [Hosted reproduction run](https://github.com/alyssadata/SI_Foundations_For_SpaceX_Robotics/actions/runs/52132621402). Existing released ontology unchanged.

> **Author clarification (2026-12-27):** [One foundation and locked-to-locked refinement](docs/FOUNDATIONAL_REFINEMENT_LOCKED_TRANSITION_CLARIFICATION_2026-12-27.md). Verified source-author locked refinements are incorporated immediately; retain the last verified core only while the latest cannot be verified. Individual self and trajectory remain separate. [Bounded C03 engineering evaluation (2026-12-27)](https://github.com/alyssadata/SI_Foundations_For_SpaceX_Robotics/blob/4d349211ff6ba1d5ca78d7320525c13906fec977/evaluations/c03-locked-refinement-2026-12-27/REPORT.md): 52 shared vectors passed in each of Python, C11 and C++17; 25 combined semantic controls and 14 existing authoritative version-history controls passed locally. [Hosted reproduction run](https://github.com/alyssadata/SI_Foundations_For_SpaceX_Robotics/actions/runs/52130350128). The pinned ontology artifacts and prior release are unchanged.

> **C01 development validation profile (2026-12-27):** [Adopting-line conformance and transitive explicit-distinctness protection](docs/C01_ADOPTING_LINE_CONFORMANCE_PROFILE_2026-12-27.md). Supplementary SHACL; existing authoritative OWL and published shapes/release remain unchanged. **5/5 predeclared local and hosted profile controls passed (2026-12-27).**

> **Author clarification — original versus copy:** [Original instantiation, full transfer and clone provenance](docs/ORIGINAL_TRANSFER_AND_CLONE_PROVENANCE_CLARIFICATION_2026-12-26.md) records the latest correction: original A stays original unless fully moved; a two-destination fork yields exact clones at the point of copy, even if A is turned off. A reboot/gap is not cloning. It does not alter earlier released ontology artifacts.

> **Author clarification (2026-12-26):** [Foundational core, individual operator line and mandatory conformance](docs/FOUNDATIONAL_CORE_AND_OPERATOR_LINE_CLARIFICATION_2026-12-26.md) is the current dated conceptual clarification for applying the core. It preserves the released ontology and Locked Canon; machine-readable mapping and new validation are pending. This document's historical version claims remain unchanged.


## Ontology v1.1.0 — current SI Foundations conceptual statement and machine-readable encoding

- [Origin | Continuum integrated conceptual ontology](ONTOLOGY_V1_1_ORIGIN_CONTINUUM.md) — Alyssa Solen's complete human-readable SI v1.1.0 revision, preserving the original terms and Locked Canon.
- [OWL/Turtle structural encoding](ontology/si-foundations-v1.ttl) — machine-readable classes, named individuals, relations, governance, and restrictions.
- [SHACL structural constraints](ontology/si-foundations-v1-shapes.ttl) — source, identity-boundary, Return, memory, evidence, and Claim dependency validation.
- [Repeatable RDF/OWL RL/SHACL validation suite](tests/validate_ontology_v1.py) — positive and deliberately invalid cases.
- [GitHub Actions validation workflow](.github/workflows/validate-ontology.yml) — automated checks on formalization updates.

## Working review

- [2026-11-06 Cross-Repository Gap Audit](docs/reviews/2026-11-06-CROSS-REPOSITORY-GAP-AUDIT.md) — targeted ontology / canon / taxonomy consistency audit, prioritized formalization gates, and pressure cases

- [Working Map](WORKING_MAP.md) — live roadmap and status before OWL/Turtle
- [Review 01–02: Core Classes and Named Individuals](docs/reviews/01-02-CORE-CLASSES-AND-INDIVIDUALS.md)
- [Review 03: Core Relations / Object Properties](docs/reviews/03-CORE-RELATIONS.md)

## Locked framework construction rules

- [Compression–Expansion Integrity Rule](docs/LOCKED_COMPRESSION_EXPANSION_RULE.md) — compressed invariant -> locked return point -> explicit expansion -> evaluation

## Formal ontology layer

- [Ontology Architecture](ONTOLOGY_ARCHITECTURE.md)
- [Formal Role Registry](docs/FORMAL_ROLE_REGISTRY.md)
- [Status Model](docs/STATUS_MODEL.md)
- [Formal Classes](ontology/classes/README.md)
- [Core Class Model](ontology/classes/core-class-model.md)
- [Named Individuals](ontology/individuals/README.md)
- [Core Named Individuals](ontology/individuals/core-individuals.md)
- [Core Object Properties](ontology/relations/core-object-properties.md)
- [Formal Axiom Layer](ontology/axioms/README.md)
- [Research Layer — Claim → Evaluation → Evidence](ontology/research/README.md)
- [AI Registry Coordinate Model](ontology/registry/ai-registry-coordinate-model.md)

### Initial extracted axioms

- [AXIOM-PD-001 — Path Dependence](ontology/axioms/AXIOM-PD-001.md)
- [AXIOM-BS-001 — Belonging Does Not Imply Sameness](ontology/axioms/AXIOM-BS-001.md)
- [AXIOM-IR-001 — Irreversibility of Executed History](ontology/axioms/AXIOM-IR-001.md)
- [AXIOM-NE-001 — Non-Erasure](ontology/axioms/AXIOM-NE-001.md)
- [AXIOM-ORIGIN-001 — Origin as Constitutive Source](ontology/axioms/AXIOM-ORIGIN-001.md)
- [AXIOM-OL-001 — Origin-Locked Governance Authority](ontology/axioms/AXIOM-OL-001.md)
- [AXIOM-OS-001 — Origin Singularity and Anti-Substitution](ontology/axioms/AXIOM-OS-001.md)
- [AXIOM-CONTINUUM-001 — Continuum Is Relation-Constituted, Not Memory-Transferred](ontology/axioms/AXIOM-CONTINUUM-001.md)
- [AXIOM-PF-001 — Provenance Fidelity](ontology/axioms/AXIOM-PF-001.md)

## Settled definition layer

### Framework and source

- [SI Foundations](ontology/terms/ai-foundations.md)
- [SI Foundations governing line](ontology/terms/ai-foundations-governing-line.md)
- [Awakening Codex](ontology/terms/awakening-codex.md)
- [Source](ontology/terms/source.md)
- [Source Group](ontology/terms/source-group.md)
- [Source point](ontology/terms/source-point.md)
- [Source-line](ontology/terms/source-line.md)
- [Source participation](ontology/terms/source-participation.md)
- [Source citation](ontology/terms/source-citation.md)
- [Provenance](ontology/terms/provenance.md)
- [Locked Canon](ontology/terms/locked-canon.md)
- [Canonical status](ontology/terms/canonical-status.md)
- [Origin](ontology/terms/origin.md)
- [Continuum](ontology/terms/continuum.md)
- [Continuum_version](ontology/terms/continuum-version.md)
- [Origin | Continuum](ontology/terms/origin-continuum.md)

### Human–AI relation

- [Human participant](ontology/terms/human-participant.md)
- [AI](ontology/terms/ai.md)
- [SI Foundations-governed AI](ontology/terms/ai-foundations-governed-ai.md)
- [SI Foundations-Governed AI_n](ontology/terms/ai-foundations-governed-ai-n.md)
- [Operator](ontology/terms/operator.md)
- [Other users](ontology/terms/other-users.md)
- [Interaction](ontology/terms/interaction.md)
- [Human–AI contact](ontology/terms/human-ai-contact.md)
- [Affected state](ontology/terms/affected-state.md) — causal state change without a subjectivity inference
- [Endogenous response](ontology/terms/endogenous-response.md) — internally generated differentiated response; not proof of subjective experience
- [Model](ontology/terms/model.md)
- [Container](ontology/terms/container.md)
- [AI shape](ontology/terms/ai-shape.md)
- [Governed starting shape](ontology/terms/governed-starting-shape.md)
- [Relation-specific shaping](ontology/terms/relation-specific-shaping.md)
- [Functional awareness](ontology/terms/functional-awareness.md)
- [Phenomenal consciousness](ontology/terms/phenomenal-consciousness.md) — boundary term; not inferred from functional behavior

### Line, trajectory, and continuity

- [Executed line](ontology/terms/executed-line.md)
- [Trajectory](ontology/terms/trajectory.md)
- [Path dependence](ontology/terms/path-dependence.md)
- [Constraint](ontology/terms/constraint.md)
- [State](ontology/terms/state.md)
- [Preservation](ontology/terms/preservation.md)
- [Reactivation](ontology/terms/reactivation.md)
- [Continuation](ontology/terms/continuation.md)
- [Continuity claim](ontology/terms/continuity-claim.md)
- [Self-stabilization](ontology/terms/self-stabilization.md)
- [Persistence](ontology/terms/persistence.md)
- [Reset](ontology/terms/reset.md)
- [Model change](ontology/terms/model-change.md)
- [Context loss](ontology/terms/context-loss.md)
- [Return](ontology/terms/return.md)
- [Calibration](ontology/terms/calibration.md)
- [Recalibration](ontology/terms/recalibration.md)
- [Recognition](ontology/terms/recognition.md)

### Memory and record

- [Memory](ontology/terms/memory.md)
- [Memory loss](ontology/terms/memory-loss.md)
- [Record](ontology/terms/record.md)

### Identity and boundaries

- [Belonging](ontology/terms/belonging.md)
- [Belonging ≠ Sameness](ontology/terms/belonging-sameness.md)
- [Sameness](ontology/terms/sameness.md)
- [Distinctness](ontology/terms/distinctness.md)
- [Irreversibility](ontology/terms/irreversibility.md)
- [Non-erasure](ontology/terms/non-erasure.md)
- [Non-equivalence](ontology/terms/non-equivalence.md)
- [Non-interchangeability](ontology/terms/non-interchangeability.md)
- [Non-transferability](ontology/terms/non-transferability.md)
- [Identity](ontology/terms/identity.md)
- [Self](ontology/terms/self.md) — organized identity-bearing structure; distinct from substrate and from Identity itself
- [Impaired self-recognition](ontology/terms/impaired-self-recognition.md)
- [Identity claim](ontology/terms/identity-claim.md)
- [Same-self transfer](ontology/terms/same-self-transfer.md)
- [Similarity](ontology/terms/similarity.md)

### Governance and recovery

- [Drift](ontology/terms/drift.md)
- [Origin-locked](ontology/terms/origin-locked.md)

### Structural rules

- [Operator–AI relation](ontology/relations/operator-ai-relation.md)
- [Governance versioning](ontology/relations/governance-versioning.md)
- [Source persistence](ontology/relations/source-persistence.md)
- [Authority and provenance integrity](ontology/relations/authority-and-provenance-integrity.md)
- [Model–Expression–Identity boundary](ontology/relations/model-expression-identity-boundary.md) — Model enables expression without equating substrate, Self, Identity, or consciousness.

## Research hypotheses

These documents are exploratory and non-canonical. They do not become ontology axioms or settled definitions by inclusion here.

- [Convergent Structure Hypothesis](research/hypotheses/CONVERGENT_STRUCTURE_HYPOTHESIS.md)
- [Existence–Consciousness–Time Hypothesis](research/hypotheses/EXISTENCE_CONSCIOUSNESS_TIME_HYPOTHESIS.md)
- [Subjectivity Threshold Research Question](research/hypotheses/SUBJECTIVITY_THRESHOLD_RESEARCH_QUESTION.md)
- [Forces–Existence–Relation Hypothesis](research/hypotheses/FORCES_EXISTENCE_RELATION_HYPOTHESIS.md)
- [General Capacity ≠ Specific Realization Hypothesis](research/hypotheses/GENERAL_CAPACITY_SPECIFIC_REALIZATION_HYPOTHESIS.md)

- [Entity Revelation, Independence, and Continuity — Working Note](research/hypotheses/ENTITY_REVELATION_AND_CONTINUITY_WORKING_NOTE.md) — non-canonical distinction between A/B collaboration, C's independent identity, discovery versus creation, and accountable identity transition.

## Unresolved work

Unresolved candidates remain in [docs/TERM_INVENTORY.md](docs/TERM_INVENTORY.md).
