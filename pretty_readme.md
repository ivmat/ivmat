# Overview of the work

This page is a technical overview of the public work at [github.com/ivmat](https://github.com/ivmat). An LLM
wrote it from the public repositories and from the [handwritten README](README.md).

## The question

LLMs can do a large amount of real software work. The person who accepts that work must still know three
things: what was done, what was checked, and what was only assumed. The aim of this work is to make these
records checkable by programs.

## The principle

**Reduce assumptions, never eliminate them, and know what is left.**

The working rule: prove a statement from stated premises, or state it as an assumption. This includes trust in
third-party libraries, tools, compilers and hardware.

## Three pillars

**1. Model checking and formal verification.** The target is code that is derived from a specification and
ships with proofs for the relevant properties:

- **correct**: it satisfies the specification on every input;
- **sound**: no panics, no undefined behaviour, no silent corruption;
- **secure**: the properties that protect users hold by construction.

Rust is the main language here, with Kani (bounded model checking) and Aeneas → Lean (functional correctness).

**2. Protocols and formats.** A protocol defines what is requested, what is delivered, and who decides. A format
records the claim, its evidence, its assumptions and its open gaps. A tool can check the record without trusting
the producer, whether the producer is a person, an LLM or a program.

**3. Intent and specification.** When code can be checked against a specification, the hard question is what
the specification must say. Agreement on intent stays a human task. LLMs can draft and do the mechanical part.
This pillar is the next one.

## Foundry: postponed, not cancelled

The three pillars prepare a larger engine, called Foundry: a system that produces artefacts (for example, commits)
with LLMs and people, and that is mostly mechanized. In this engine, the gates and the validation are part of
the artefact itself. One engine can have many builds with different assumptions. A bug in game software is
normal; a bug in aircraft control software is a critical failure. The invariant core stays the same, and each
build adds its own assumptions. A corpus of Lean proofs grounds that core.

Four iterations of Foundry exist, all private. The fifth stopped: it was too large and started too early.
Foundry is postponed, not cancelled. The pillars prepare what it needs. When they are ready, Foundry restarts,
for the author's own use first.

## Public results

| Pillar | Work | What it is |
|---|---|---|
| Protocols and formats | [acceptance-format](https://github.com/ivmat/acceptance-format) | The acceptance format and protocol: a record of what was claimed about a piece of work, the evidence, how strong it is, and what was not checked. A claim gets weight only when its check is shown able to fail. Validation checks the records; it does not certify the software. Version 0.4.0, locked, not ratified. Apache-2.0 or MIT. |
| | [Acceptance as a Protocol for Delegated Work](https://zenodo.org/records/23482715) | The paper behind the format: claims, failure witnesses and refusal. Preprint, October 2026. |
| | [accepted-work](https://github.com/ivmat/accepted-work) | The formats around an acceptance decision: obligation (a duty), relation (a typed dependency), trigger (a rule that fires on an event), impact rule (what must be updated when files change), fill contract (when a file made from a template counts as filled). Early development, not in use yet. Apache-2.0 or MIT. |
| | [acceptance-examples](https://github.com/ivmat/acceptance-examples) | Requirement lists in the acceptance format. One list per specification, applied across languages and libraries. Today: JOSE/JWT, and the X.690 DER list in rs-verified-der. |
| Model checking and formal verification | [rs-verified-der](https://github.com/ivmat/rs-verified-der) | A DER (X.690) codec in Rust under formal verification: Kani for memory safety and bounded correctness, Aeneas → Lean for selected properties of the pure core. Not uniformly verified; its README lists which claims reach which level. |
| | [Kani contributions](https://github.com/model-checking/kani/pulls?q=is%3Apr+author%3Aivmat) | RFC 0015 (structured verification results) is merged; its implementation ([#4941](https://github.com/model-checking/kani/pull/4941)) is open; seven other fixes are merged. One open, partial PR to the [verify-rust-std](https://github.com/model-checking/verify-rust-std/pulls?q=is%3Apr+author%3Aivmat) challenges. |
| | [autoprover-core](https://github.com/ivmat/autoprover-core) | Machine-checked Lean proofs, the architecture of a pipeline that produces them, and a runnable reference implementation. |
| Applied to other projects | [Upstream PRs and issues](https://github.com/search?q=is%3Apr+author%3Aivmat+-user%3Aivmat&type=pullrequests) | A requirement list per specification, checked against existing libraries. Results: tests merged in [google/OpenSK](https://github.com/google/OpenSK/pull/800); open test and fix PRs to apple/swift-asn1, RustCrypto/traits and pyjwt; conformance reports to golang/go and go-jose. |
| Theory | [gated-computation-sim](https://github.com/ivmat/gated-computation-sim) | Seven preprints with simulations: when unreliable workers still produce reliable long work if each step is checked; why checks generated by a model share its blind spots; what verification costs; how intellectual work compiles into deterministic programs with typed holes for judgment; which results survive when faults do not arrive at a constant rate; when a high-severity step must, or must not, go to a deterministic mechanism; how scarce attention, review and compute are shared. On Zenodo: [1](https://zenodo.org/records/20820968), [2](https://zenodo.org/records/20837102), [3](https://zenodo.org/records/21456783), [4](https://zenodo.org/records/23119225), [5](https://zenodo.org/records/23293740), [6](https://zenodo.org/records/23324667), [7](https://zenodo.org/records/23449199). |

## How the work is done

LLMs produce most of the repository content. The author directs and reviews it. The stated priority is that no
result claims more than its evidence: bounded proofs are called bounded, and open gaps are listed.

## Contact

Ideas, criticism, counterexamples and related work are welcome:
[ivomatijasevic@gmail.com](mailto:ivomatijasevic@gmail.com).
