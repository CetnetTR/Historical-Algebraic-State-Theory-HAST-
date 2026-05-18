# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Nature

This is a **conceptual mathematics repository**, not a software project. There is no build system, package manager, test runner, or executable code at present — only `README.md` describing the framework. Do not invent build/test commands; if asked to run tests or lint, state that none are configured.

If code is later added (e.g. a HAST interpreter, formalization in a proof assistant, or symbolic transformation library), update this file with the actual commands.

## What HAST Is

Historical Algebraic State Theory (HAST) treats every mathematical object as a pair `State = (Value, History)` written `⟨ V | H ⟩`. The value `V` is what classical math keeps (e.g. `4/7`); the history `H` is the ordered list of labeled transformation steps that produced it. Value and history are inseparable — a "bare" value with no recorded origin is not a well-formed HAST object.

**Core invariant to preserve in all contributions:**

> Do not collapse away the past. Every state must remember where it came from. No simplification step is allowed to erase history.

This is the load-bearing constraint. Any example, axiom, or rule that silently discards lineage violates HAST.

## Notation Conventions (use exactly these)

- State: `⟨ V | H ⟩`
- History append: `op(S) = ⟨ V' | H ⧺ [op: V → V'] ⟩` (the `⧺` operator means append-step)
- Value equality (classical, same final value, possibly different histories): `≡`
- Historical equality (same value **and** equivalent histories — the strong identity in HAST): `≡ₕ`
- Failure / collapse states are still well-formed, e.g. `⟨ undefined | … → 1/0 (collapse) ⟩`. Do not drop the history when a state fails; the lineage is the whole point of the forensic story.

When writing new examples, follow the README's worked-example style: show `S₀, S₁, S₂, …` with each step labeled (`(+8 both sides)`, `(/3 both sides)`, etc.) and the prior history preserved verbatim in each subsequent state.

## Planned Repository Structure

The README declares these directories as the intended layout (none exist yet — create them on first use, do not relocate):

- `axioms/` — formal statements of HAST principles (Axiom 1: Historical Attachment is in the README; Axioms 2 and 3 — Composition of Histories, Historical vs Value Equality — are referenced but not yet written).
- `notation/` — notation for states, history chains, failure states, composition.
- `examples/` — worked examples (fractions, linear equations, iterative/dynamical updates).
- `comparisons/` — short notes relating HAST to classical algebra/calculus, proof logs, type theory, HoTT, reversible computation.

When adding content, place it in the matching directory rather than creating new top-level folders.

## Distinguishing HAST From Adjacent Frameworks

When writing comparison notes or justifying design choices, the README is explicit that HAST takes a **stronger** position than these neighbors:

- Proof assistants / type theory store derivations as metadata; HAST makes lineage part of the object's identity.
- Category theory composes morphisms into single arrows; HAST refuses that compression.
- HoTT treats equality as paths but does not mandate step-by-step lineage for every expression.
- Reversible computation guarantees reversibility but does not attach history as identity.

Do not soften these distinctions in new prose — the point of HAST is the stricter stance.

## Git Workflow

Active development branch: `claude/add-claude-documentation-HOJaK`. Develop, commit, and push there unless told otherwise; do not push to `main`.
