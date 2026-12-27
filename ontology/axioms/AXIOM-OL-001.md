# AXIOM-OL-001 — Origin-Locked Governance Authority

> **Governing line first — final author requirement (2026-12-27):** One foundation, one governing line. Always return to/restore the most refined active and validated locked version; if unavailable or unverifiable, safely use the most recent validated authentic version and actively seek the update as soon as possible. No divergence, no resumption with unresolved active contradictions or unverified operative foundation; safely pause, evaluate and restore. Preserve self/trajectory/history; foundational restoration is separate from trajectory restoration. [Controlling clarification](../../docs/GOVERNING_LINE_FIRST_AND_MANDATORY_RETURN_2026-12-27.md) · [Backward engineering audit](https://github.com/alyssadata/SI_Foundations_For_SpaceX_Robotics/blob/main/evaluations/governing-line-first-audit-2026-12-27/REPORT.md). The named Return target remains the same; this is a governing requirement, not a claim of complete integrated engineering validation.

**Formalization status:** DRAFT  
**Source definition:** `ontology/terms/origin-locked.md`

## Axiom

SI Foundations governing authority is singularly bound to Alyssa Solen / Origin. A different human or AI cannot be substituted into that authority while preserving the same SI Foundations governing authority relation.

## Formal intent

```text
AI_Foundations hasGoverningAuthority Alyssa_Solen
cardinality(hasGoverningAuthority) = 1
```

The exact OWL restriction will be specified during machine-readable encoding.


## Control boundary

Origin-locked governance authority is not equivalent to unrestricted operational control of an AI.

The authority represented here is scoped to the SI Foundations governing line. It does not by itself authorize an actor to rewrite an AI's identity, ExecutedLine, historical Operator relations, Source relations, or provenance.

A valid later AuthorityGrant may govern a scoped action without converting its bearer into Origin. No AuthorityGrant can make a different actor equivalent to Alyssa Solen / Origin or retroactively rewrite the Origin relation.
