# ROFS-8 — Layer 3: Operation

*Reflexive-audit note (2026-08-15): four sections that each restated the
same structure→behavior transition from a different angle were merged into
one. What survives is the part that changed something later — the closed
loop, and its connection to Epoch and End-state.*

## Purpose

Layer 3 defines how a topology becomes active through operation and
interaction with reality. It answers one question:

> **How do these relationships operate?**

---

## From Structure to Operation

```text
Boundary → Topology → Operation → Reality → Measurement → Verification
```

An operation realizes a relationship within a context and a state: it may
transform a state, exercise a capability, consume a resource, or produce a
result that becomes evidence for verification. The same topology can
produce different outcomes under different contexts, resources, or
purposes — topology describes the structure; operation reveals what it
actually does when run.

Operation does not redefine the responsibilities set in Layer 1.

---

## Reality and Verification

> **A topology or operation is not established merely because it is
> logically described. Its consequences must be observable.**

Measurement holds the responsibility for verification. Layer 3 closes the
loop rather than leaving it open-ended:

```text
Operation → Result → Measurement → Verification → Feedback → Updated Topology/Operation
```

Verification does not replace operation; it evaluates what operation
produced. Feedback lets a result change what happens next — this is what
makes ROFS-8 capable of describing a system that changes, rather than only
a single frozen description of one.

---

## Temporal Evolution

Operations occur within an Epoch. As states change across time:

```text
Epoch₀ → Operation → State₁ → Epoch₁ → Operation → State₂ → ...
```

This is not decorative sequencing. It is what later let this project connect
directly to an external result (SkillOpt): an evolving system needs a
version boundary between improving *how* it acts and silently redefining
*what it is trying to achieve*. Epoch is that boundary.

---

## Purpose as Reference, Not Parameter

Operation is evaluated relative to an End-state, and the loop closes on it:

```text
Purpose → Topology → Operation → Reality → Verification → Evolution ↺
```

Purpose provides the terminal reference the loop is judged against. It is
deliberately not treated as an ordinary variable the loop is free to
optimize — a system that quietly lowers its own goal to make its score look
better has not improved; it has substituted a cheaper goal without saying
so. Holding Purpose fixed while the Semantic State (topology, operation,
method) is allowed to evolve is what keeps "the system got better" and "the
system moved the goalposts" from being indistinguishable from the outside.

---

## Layer 3 Constraint

Layer 3 does not yet define specific operators, execution syntax, compiler
implementation, or domain-specific algorithms. Those are derived from this
semantic model when and if they are actually built — not assumed into
existence by being named in a roadmap.

## Three-Layer Model

```text
Layer 1 — Boundary     What am I responsible for?
Layer 2 — Topology      What is my relationship with the others?
Layer 3 — Operation     How do these relationships operate?
Reality                 What actually happens?
Verification            What can be established from what happened?
```

(Layer 0.5 — Scope Gate runs before all of this: is the unit in front of you
one this pipeline was built to hold?)

## Core Principle

> Define the boundaries first.
> Map the relationships second.
> Operate and test them in reality third.
> Hold the purpose fixed while everything else is allowed to change —
> otherwise "evolution" and "goalpost-moving" produce the same chart.
