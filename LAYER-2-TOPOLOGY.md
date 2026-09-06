# ROFS-8 — Layer 2: Topology

*Reflexive-audit note (2026-08-15): three sections were cut, two were merged
into a closing note, and two are kept but explicitly flagged as unproven.
See the end of this file for the audit log.*

## Purpose

Layer 2 defines how the eight Single Semantic Responsibilities relate,
interact, and carry implicit meaning through topology. It answers one
question:

> **What is my relationship with the others?**

---

## 1. Topology

**ROFS-8 is the topology of Single Semantic Responsibility.**

The eight dimensions are distinct responsibilities, but they do not exist in
isolation. Their positions and relationships form a semantic topology.

> SSR defines what each dimension is responsible for.
> ROFS-8 defines how those responsibilities relate.

---

## 2. Positional Semantics

A semantic dimension may carry meaning through its position in a topology,
not only through what it explicitly states.

> **Semantic position may exist without explicit representation.**

> **Absence of expression does not imply absence of semantic position.**

This is the load-bearing claim of this layer. Everything below either
applies it or depends on it.

---

## 3. Compression and Reconstruction

When sender and receiver share enough topology, only the part of a semantic
state that cannot be inferred needs to be said explicitly.

```text
Full Semantic State → Shared Topology → Known/Inferable → Explicit Difference
```

Worked case: **"Have you eaten?"** does not state who, which meal, or why.
A shared topology (relationship, time of day, prior exchange) supplies the
rest. The receiver reconstructs meaning from:

```text
Explicit Input + Shared Topology + Context → Semantic Reconstruction
```

Reconstruction is valid only as far as the available structure supports it.
Where it does not, ambiguity remains — see §6 below, and Layer 0.5's
`AMBIGUOUS` state, which this section anticipated before it had a name.

---

## 4. Adjacency and Opposition — asserted, not yet instantiated

> **Adjacency tends toward association and propagation.**
> **Opposition tends toward resistance, constraint, and verification.**

These two relation types are named and given a general behavior. They have
**not** been committed to a single worked topology over the actual eight
dimensions — no document specifies, with a concrete example, which pairs are
adjacent and which are opposed for Human/Machine/Material/Method/
Environment/Measurement/Epoch/End-state, the way §3 was worked through
concretely for positional semantics. Treat Adjacency and Opposition as an
open mechanism, not a settled result, until that example exists.

---

## 5. Relationship Does Not Erase Boundary

```text
Human ↔ Machine   does not merge Agency and Capability.
Method ↔ Measurement   does not merge Transformation and Verification.
```

A relationship connects responsibilities. It does not merge them.

---

## 6. Multiple Topologies

ROFS-8 does not prescribe one universal arrangement. The same eight
dimensions may form different topologies depending on purpose, context, and
state.

> **The dimensions are stable; the topology may vary.**

*(The earlier drafts of this file gave this same point a second name,
"Topological Dynamics," and a third framing, "Topology as Communication
Protocol" / "Topology as Thinking Module." Both restated this section and
§2–3 rather than adding new mechanism, and were cut. A topology can serve a
conversation or a reasoning process; that is a statement about where the
topology is *used*, not a new property of the topology itself.)*

A formal graph notation (`G = (V,E)`) was also proposed here in an earlier
draft. It was never used anywhere else in this project and added no
operational content beyond restating that dimensions and relationships
exist. It is deferred to a future Specification document, if one is ever
built and needs it — not asserted here as settled.

---

## 7. Topology and Verification

Topology generates possible interpretations. Measurement determines which
of them can be established.

```text
Topology → Interpretation → Operation → Observation → Measurement → Verification
```

> **Topology generates possible semantic structure; verification constrains
> what may be accepted as established.**

This prevents inference from being mistaken for evidence — the same
distinction Reco72 marks as "Not Refuted" versus "Verified."

---

## Layer 2 Boundary

Layer 2 defines positions, relationships, and topology. It does not define
execution, concrete operators, or runtime behavior — those belong to Layer 3
and later specification work.

## Core Principle

> Position carries potential meaning.
> Adjacency enables association; opposition enables resistance — the second
> half of that sentence is a hypothesis, not yet a result.
> Explicit representation may omit what topology already establishes.
> Verification determines what can be established from what topology
> generates.

---

## Audit Log (2026-08-15)

| Original section | Verdict | Disposition |
|---|---|---|
| Topology, Positional Semantics, Explicit/Implicit, Compression, Reconstruction | Generative | Kept |
| Adjacency, Opposition | Named but uninstantiated | Kept, flagged |
| Relationship-does-not-erase-boundary, Multiple Topologies | Generative | Kept |
| Topology as Communication Protocol / as Thinking Module | Restated §2–6 under new headers | Cut, folded into §6 note |
| Topological Graph | Never used elsewhere; no operational content | Cut, deferred |
| Topological Dynamics | Restated Multiple Topologies + Epoch's own definition | Cut |
| Topology and Information | Generative — anticipated Layer 0.5's `AMBIGUOUS` state | Kept, folded into §3 |
| Topology and Verification | Generative | Kept |
