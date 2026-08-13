ROFS-8 — Layer 0.5: Scope Gate
Purpose
Layer 0.5 sits between Layer 0 (Foundation) and Layer 1 (Boundary). It answers one question:
Is this semantic unit in scope for ROFS-8?
Layer 1 assumes a semantic unit is already worth decomposing into eight responsibilities. Layer 0.5 tests that assumption before decomposition begins, and before any dimension is asked to carry content it was not built for.
________________________________________
Why This Layer Exists
The claim "every semantic unit has eight dimensions" was never falsification-tested against heterogeneous cases before Layers 1–3 were built on top of it. A test run against nine cases — including the one example already used as evidence in Layer 2 ("Have you eaten?") — found the claim does not hold universally, and found it fails for more than one reason.
The deeper finding is not that some content is "out of scope." It is this:
Filling eight columns is not evidence. Changing the decision is.
Any sentence can be forced into eight columns if the analyst is generous enough with "~". A dimension earns its place only when it carries information a smaller representation would lose — the same test Layer 2's own redundancy principle already applies to prompt bloat in general. Layer 0.5 applies that test to the dimensions themselves, before they are populated.
________________________________________
The Gate
Step 0 — Atomicity Check
Does this unit bundle more than one independent sub-claim — typically a checkable factual clause fused with an evaluative one?
•	Yes → split into sub-claims; run Steps 1–2 on each independently.
•	No → proceed to Step 1.
Step 1 — Predicate Operationalization Check
Does the unit's core assertion have — or can it acquire, in one clarifying round — an explicit, checkable criterion?
•	Yes, explicit already → proceed to Step 2.
•	Possibly, but unstated → tag AMBIGUOUS: needs-operationalization. Emit one clarifying question to obtain the criterion. Do not guess it on the unit's behalf. Re-run Step 1 once an answer is given; if none is given, resolve as RESIDUAL.
•	No, categorically (see residual classes below) → tag RESIDUAL, proceed to Step 3.
Step 2 — Three-Condition Gate
Does the unit simultaneously: (a) imply or involve an agent, (b) concern an observable state transformation, (c) place that transformation inside an environment/time in which it can be verified?
•	All three → IN-SCOPE. Enter full Layer 1–3 decomposition.
•	Any one fails → RESIDUAL, proceed to Step 3.
Step 3 — Residual Subtyping
Residual units are not decomposed across the eight columns. They are indexed by subtype instead, so the system records why a unit was excluded rather than discarding it silently.
Subtype	Failure reason	Example
expressive	Subjective internal state, no falsifiable criterion	"I miss you"
aesthetic	Taste judgment, criterion does not converge across observers	"This painting is beautiful"
propositional	Analytic/formal truth — agent-, environment-, and time-independent	"2+2=4"
phatic	Social ritual function, no cognitive content payload	"Welcome"
normative-general	Unspecified policy/value claim, not yet tied to a verifiable instance	"Customer service should be empathetic"
A normative-general unit converts to IN-SCOPE the moment it is tied to a specific, verifiable instance (compare: "Agent X failed to acknowledge the customer's complaint on call Y" — this passes Step 2 cleanly).
________________________________________
Worked Cases
Nine cases were run; the last four are new since the prior round. Testing stopped at nine, not the originally planned ten — the newest cases were confirming already-found failure modes rather than surfacing new ones (diminishing returns).
#	Unit	Result	Note
1	"Turn left at the next light"	IN-SCOPE, 8/8	Positive control — procedural instruction
2	"Have you eaten?"	IN-SCOPE, 6/8	Layer 2's own example never populated Machine or Environment — the gap was real but had gone unnamed
3	"I miss you"	RESIDUAL: expressive	—
4	"This painting is beautiful"	RESIDUAL: aesthetic	—
5	"2+2=4"	RESIDUAL: propositional	Fails for a different reason than #3/#4: not subjectivity, but total agent/context/time independence
6	"This spec is badly written"	AMBIGUOUS → operationalize	"Badly" may mean measurable defects (ambiguous terms, missing sections) — IN-SCOPE — or pure stylistic dislike — RESIDUAL: aesthetic. Same surface sentence, two possible verdicts; the gate must ask, not assume
7	"Should this meeting be cancelled?"	IN-SCOPE, 8/8	Positive control — decision/recommendation
8	"Welcome"	RESIDUAL: phatic	Third distinct failure mode — social-bonding function, not informational
9	"This sculpture's proportions violate the golden ratio, so it's a failed work"	Splits at Step 0	Sub-claim A (measured proportions) → IN-SCOPE. Sub-claim B ("therefore failed") → RESIDUAL: aesthetic, and does not follow deductively from A — the fusion is doing rhetorical work, not logical work
________________________________________
Relationship to the Existing Health Check
The Notebook Compiler already carries a rule: health: OK|WARNING # 義佔比>40%→WARNING. That rule was reacting to a real symptom without a named mechanism. A RESIDUAL unit, forced through the eight-column table anyway, tends to collapse onto 義 — because 義 is the only column loose enough to accept almost anything placed in front of it. That collapse is exactly what the 40% rule was detecting downstream, after the fact.
With Layer 0.5 in place, a unit that would have tripped the 40% warning is instead never scored on the eight columns at all. It is tagged RESIDUAL at the gate, before it can pollute 義's column average.
________________________________________
Layer 0.5 Constraint
Layer 0.5 does not:
•	make the aesthetic, emotional, or normative judgment itself — a RESIDUAL unit may still deserve a good answer, just not an eight-column one;
•	forbid discussing out-of-scope content elsewhere in the system;
•	replace Layer 1–3 decomposition for units that pass;
•	guarantee an operationalization exists — an AMBIGUOUS unit that gets no answer to its clarifying question resolves to RESIDUAL, never to a forced guess.
________________________________________
Core Principle
Not every sentence is a task. Not every judgment is a measurement. The eight dimensions describe situated, verifiable action — not all of meaning, only the part meaning can act on.
A unit earns entry to Layer 1 by carrying information a smaller representation would lose. Eight filled columns are not proof of fit. A changed decision is.

