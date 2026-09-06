# ROFS-8 — Layer 1: Boundary

*Reflexive-audit note (2026-08-15): the per-dimension exclusion lists in the
original draft of this file ("Human does not define Method, Capability,
Resource...") were cut. They were mechanically derivable from the
orthogonality principle already stated once below and added length without
adding a checkable claim. What survived the audit is kept.*

## Purpose

Layer 1 defines the **Single Semantic Responsibility (SSR)** of each ROFS-8
dimension. It answers one question:

> **What am I responsible for?**

Each dimension defines its own semantic responsibility. It does not define
how it interacts with other dimensions — that is Layer 2.

---

## Single Semantic Responsibility

| Dimension | Responsibility | Core Question |
|---|---|---|
| **Human** | Agency | Who holds intention and responsibility? |
| **Machine** | Capability | What can be performed or enabled? |
| **Material** | Resource | What is available, consumed, or transformed? |
| **Method** | Transformation | How does one state become another? |
| **Environment** | Context | Under what conditions does this hold? |
| **Measurement** | Verification | How is a claim or outcome checked? |
| **Epoch** | Evolution | How does this change across time? |
| **End-state** | Purpose | What terminal state is this directed toward? |

No dimension defines another's responsibility. A dimension that starts
covering for a neighbor is a sign the boundary was drawn wrong, not a sign
the system is flexible.

---

## Boundary Principle

The eight dimensions remain semantically orthogonal at the level of
*definition*. A dimension may participate in relationships with other
dimensions (Layer 2) without assuming their responsibility.

> **Interaction does not erase boundary.**

A relationship may connect two dimensions. It does not merge what each one
is answerable for. This does not require every real semantic unit — a
sentence, a decision, a working prompt — to touch only one dimension; that
would confuse a property of the *definitions* with a property of everything
built from them. See the Whitebook, Chapter 3.

---

## Layer 1 Constraint

Layer 1 does not define:

- relationships between dimensions (Layer 2);
- how relationships operate in reality (Layer 3);
- whether a given input even belongs in this decomposition at all
  (Layer 0.5, which runs *before* this file, not after it);
- execution, operators, or implementation.

---

## Layer 1 Summary

**Layer 1 establishes the semantic boundaries.**
**Layer 2 determines how those boundaries may relate.**
**Layer 0.5 determines whether a given unit reaches Layer 1 at all.**
