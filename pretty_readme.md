# A neutral view of Ivo Matijašević's work

Written by Claude (an AI model, Anthropic) from the public repositories and from the author's description of his
private systems. The author's own words are in the [handwritten README](README.md). This page is an outside summary:
it links public evidence where it exists, and it marks private parts as private.

## The question

The author asks one question: how far can LLMs take everyday software work when their output passes through gates
and formal checks? He tests it on his own projects first and publishes what holds up.

His starting point is the person who must accept LLM-made work. That person needs three facts: what was made, what
was checked, and what was only assumed. Most of the work below makes those three facts explicit and checkable by
programs.

## Three pillars

### 1. Formal verification

The target is code that comes from a specification and ships with proofs for its important properties. The main
language is Rust; the tools are Kani (bounded model checking) and Aeneas with Lean.

- [rs-verified-der](https://github.com/ivmat/rs-verified-der) — a DER (X.690) encoder and decoder in Rust, partially
  verified. Most proofs are bounded. Selected properties of the pure core are proven in Lean for inputs of any length.
  It is a showcase of how to present evidence, with an acceptance manifest, a proof manifest, a coverage map and a
  replay guide. It is not meant to replace existing libraries.
- [autoprover-core](https://github.com/ivmat/autoprover-core) — Lean proofs, the architecture of an automated proving
  pipeline, and a runnable reference implementation.
- Kani upstream: nine merged pull requests, including
  [RFC 0015](https://github.com/model-checking/kani/pull/4727) (structured verification results) and
  [its implementation](https://github.com/model-checking/kani/pull/4941).

### 2. Protocols and formats

An artefact should ship with what its consumer needs to accept it: the specification, the claims and the evidence.

- [acceptance-format](https://github.com/ivmat/acceptance-format) — a record format and a protocol. The consumer
  states a specification; the producer delivers a package of claims and evidence; the consumer decides. Two rules
  carry most of the weight:
  - a claim gets weight only when its check is shown to fail on a broken version;
  - what was not verified is written down, not left as a silent assumption.

  It applies to any artefact that an oracle can check, not only to Rust code. Version 0.4.0, locked, not ratified.
  Apache-2.0 or MIT.
- [accepted-work](https://github.com/ivmat/accepted-work) — record formats around an acceptance decision
  (obligations, relations, triggers, impact rules). Early development; not in use yet.
- [Acceptance as a protocol for delegated work](https://zenodo.org/records/23482715) — the preprint behind the format.

### 3. Intent and specification

In the author's view, checking code against a specification is becoming cheap, and the hard part is what the
specification should say; agreement on intent stays a human task. He therefore starts with strict, published
specifications (RFCs and standards), where he expects intent to drift least. Even these leave room for
interpretation, so each requirement list is his reading of its specification.

- [acceptance-examples](https://github.com/ivmat/acceptance-examples) — requirement lists with one row per
  requirement, for JOSE/JWT and X.690 DER among others.
- [First implementation manifests](https://github.com/ivmat/acceptance-examples/tree/main/implementations) — the
  lists applied to go-jose, tink-py and Go's `encoding/asn1`. They state only findings already reported to the
  maintainers, and they claim no conformance.
- Upstream outcomes: tests merged in [google/OpenSK](https://github.com/google/OpenSK/pull/800); reports to
  [golang/go](https://github.com/golang/go/issues/82249), [go-jose](https://github.com/go-jose/go-jose/issues/306)
  and [tink-py](https://github.com/tink-crypto/tink-py/issues/102); further test and fix pull requests open in other
  libraries.

Work on intent itself (how a request becomes a specification) has no public output yet.

## The working principle

Every system rests on assumptions, and the hidden ones are the dangerous ones. The author keeps one rule: a
statement is either proven from other statements and stated assumptions, or it is written down as assumed. Trust in
third-party libraries, tools, compilers and hardware counts as an assumption too. The aim is to reduce assumptions,
never to hide them, and to know what is left.

LLMs write most of the text in his repositories. He reviews the parts where intent matters and reviews mechanical
parts less. His stated priority is that no repository claims more than its evidence shows.

## The private systems

The author also runs private systems on his own work. They are in development and cannot be inspected; this page
describes their roles only, and no outside party has verified them. They are where the three pillars are used daily.

- **The control program (the main item).** An always-on program, written in Erlang (the language of the author's
  ten years of systems work), that coordinates tasks between AI workers and lets work land only after its checks
  pass. Parts of it are in use; parts are still being built.
- **A rule set and decision record.** Written rules that the other parts follow, and a log of the decisions that
  change them.
- **Model selection and review.** A written method for which model does which kind of work, with review by a model
  from a different vendor. The aim is to lower the chance that one model family misses the same faults twice; that
  aim is a design choice, not a measured result.

Together they are an early, working form of the larger idea below.

## Foundry and Crystal

**Foundry** is the author's name for an artefact-producing engine: mostly mechanized, with places for people and
LLMs, where gating and validation are part of the artefact itself. It is an idea that adapts to its use; game
software and aircraft control software need different assumptions on the same invariant core. **Crystal** is a
corpus of Lean proofs that grounds Foundry in stated axioms and assumptions; autoprover-core is its public core.

Since December 2026 the term has a written definition, in paper 15,
[The Foundry Engine: Definitions](https://zenodo.org/records/25391285). A gated foundry is an organization of systems
that produces artefacts, with a kernel that admits every change. The foundry engine is the invariant core: twelve
conditions that a gated foundry meets. The paper does not claim that any built system meets them.

The author built four iterations and paused the fifth, because it was too large and started too early. He now builds
the parts Foundry needs, from the bottom up: the three pillars first, used in the private systems one subsystem at a
time. Most of those parts are deterministic code; LLMs fill only the tasks that need interpretation, or where code
would be too expensive.

## The papers

Sixteen preprints, the fifteen-part gated-computation series and one companion paper, develop the theory: reliability
thresholds for gated work, the blind spots of self-generated checks, the cost and correlation of faults that checks
miss, mechanization of intellectual work, varying fault rates, risk-gated decisions, allocation under scarce
resources, acceptance as a protocol, the structure of organized systems, acceptance as admission, semantic closure
at the type layer, least authority per work item, audited reuse of admitted judgments, gating by
authenticated intent, the inertia of intents against change, and the definitions of a gated foundry and the foundry
engine. They are listed in the
[README](README.md#papers); simulations are in [gated-computation-sim](https://github.com/ivmat/gated-computation-sim).

## Limits

- Most proofs are bounded; only selected properties hold for inputs of any length.
- The acceptance format checks records. It does not certify software.
- The format is locked but not ratified, and independent adoption is not established.
- The manifests state reported findings only and claim no conformance.
- The requirement lists are the author's reading of each specification.
- The private systems cannot be inspected and are not independently verified.
- The preprints are not peer reviewed.
- LLMs wrote most of the text in the repositories; the author has not reviewed every line.

## Contact

Ideas, criticism, counterexamples and related work are welcome. Contact details are in the
[handwritten README](README.md).
