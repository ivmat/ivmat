## in few words

goal: see how far llms plus gating and formalization can take us, starting with my own projects, and share what holds up.

reduce assumptions, never silently omit them — and know what's left.

also, check [acceptance-format](https://github.com/ivmat/acceptance-format).

try it on your own system - clarify actual requirements and see if your system is compliant to the spec and that your tests properly verify things they should, i.e implementations is up to the requirements.

ideas, criticism, counterexamples and similar work are welcome: [ivomatijasevic@gmail.com](mailto:ivomatijasevic@gmail.com).

## preface

why does this page exist? because i want to share how i envision what software (in general artefact) production will be in 10 years, not bound by legacy limitations. also i would like to find people interested in same topics and results. especially if you have any more ideas, critcisms, counterexamples or similar work ( ivomatijasevic@gmail.com ).

missing element in building larger things without faults are the 3 pillars bellow. in short, formalization and grounding of logic, assumptions, defintions and protocols.

i do work here in my personal time as a personal project - i want to build a system that automates many aspects of my life but also would like to share findings with the world. other reason why i publicize most of it: to show the world i know what i'm talking about and direction of what im doing (most of the time). a short talk or mail correspondance doesnt show much and i am not involed in academia.... so best way is to show and produce something useful to the world in open format.

## what i work on now

### pillar 1 — model checking and formal verification

my view is that llms change the economics. writing verifiable code and actually verifying it becomes cheap at scale.

i would say the future has 3 paths for software:

- legacy code and apps — not optimized for llm autonomy
- "disposable code" — an llm-produced app for a use case
- "correct code" — not just unit-tested code: code derived from a spec, shipped with proofs for the relevant characteristics

what does this mean:

- we need good & fast & llm-friendly model checkers for the relevant languages (my assumption is rust will be most relevant in the future, so i choose to rely on kani and aeneas for now)

- the most critical parts of the core of a system need to be:

  - **CORRECT** — satisfies the SPEC on *every* input, covered by proofs and tests

  - **SOUND** — no panics, no undefined behavior, no silent corruption

  - **SECURE** — the properties that protect users hold by construction, not by testing effort

two active repos i have:

- [rs-verified-der](https://github.com/ivmat/rs-verified-der) - work in progress, a partially formally verified DER encoder/decoder (most proofs are bounded; selected properties are proven in lean for inputs of any length), more of a showcase rather than a library i expect to replace exising solutions. but i do plan to use it for my internal systems.

  question i try to answer: how do i show you that this DER encoder/decoder is *good*?

  answer is i try to do it via acceptance.

  - [acceptance manifest](https://github.com/ivmat/rs-verified-der/blob/main/der-verified/acceptance.toml) — claims, evidence and grades
  - [proof manifest](https://github.com/ivmat/rs-verified-der/blob/main/PROOF_MANIFEST.md) — proven properties, bounds and assumptions
  - [coverage](https://github.com/ivmat/rs-verified-der/blob/main/COVERAGE.md) — which X.690 rules are covered, and how
  - [replay](https://github.com/ivmat/rs-verified-der/blob/main/REPLAY.md) — re-run the evidence yourself

  - [autoprover-core](https://github.com/ivmat/autoprover-core) — lean proofs, an automated proving pipeline architecture, and a runnable reference implementation used in automating formal verication work but also as core of the crystal mentioned below.

also, have few [kani upstream contributions](https://github.com/model-checking/kani/pulls?q=is%3Apr+author%3Aivmat) since it pairs well with the project. i also back kani, since my work relies on it.

### pillar 2 — protocols and formats

we need an easy way to ship code (or really any artefact in the world where most artefacts are partially or fully AI generateed) together with its spec and its evidence: proofs, tests, reviews (per authority) and also evidence of proofs, thest runs and signs of review of the authority.

an artefact should come with what its consumer needs to accept it, not just the artefact itself. the acceptance format is one such format: a contract between the producer and the consumer (who may be the same person/organization) on what was produced, how well it was checked, and with what evidence, so the consumer can check it.

two things that are most important:
- a claim gets more weight only when its test or proof is shown to FAIL on a broken version. a check that cannot fail proves nothing. it requires mutation in code and rerun of test. manually its cumbersome but llm can do it or -- better yet, automate it in code :)
- what was NOT VERIFIED is written down too. if something is too hard to check, the record says IT WAS NOT CHECKED rather than leave it assumed. i use it like that in my own systems, so i know it is useful. many things will stay hidden assumptions, we are all limtied and its hard to enumerate every assumption or requirement but we simply expand them as we find them or get better models which will find more of them.

the format checks the records -- it does not certify the software. really it enumerates the requirements in a good way.

- [acceptance-format](https://github.com/ivmat/acceptance-format) — the format (claims and their evidence) and the protocol (consumer's spec → producer's package → consumer's decision). version 0.4.0, locked, not ratified. apache-2.0 or mit. artifact agnostic, so its not only for rust code but any artifact that can be grounded by an oracle.
- [acceptance as a protocol for delegated work](https://zenodo.org/records/23482715) — the paper behind the format (preprint).
- [accepted-work](https://github.com/ivmat/accepted-work) — record formats around an acceptance decision: obligation, relation, trigger, impact rule, fill contract. early development, not in use yet. apache-2.0 or mit.

### pillar 3 — intent and specification

llms make it easy to check code against the spec, but the hard part then is: what should the spec say.

this still stays critically people endeavour due to intent agreement.

thats why we firstly focused doing acceptance examples on well defined RFCs - but even then they may be ambiguous.

strictest specifications become the easiest in world of LLMs since intent drift is much smaller there.

intent projection is one of most important items that i focus on -- but no public works on it (yet).

examples of acceptance for existing RFCs and standards (still this is just our interpretation of it) - note list below is autocurrated:

- [acceptance-examples](https://github.com/ivmat/acceptance-examples) — requirement lists, one row per requirement: JOSE/JWT, X.690 DER and others.
- [first acceptance manifests](https://github.com/ivmat/acceptance-examples/tree/main/implementations) — the lists applied to go-jose, tink-py and Go's `encoding/asn1`. only findings already reported to the maintainers; no conformance claimed.
- [X.690 DER requirement list](https://github.com/ivmat/rs-verified-der/blob/cbde6732daabf1f75a4bcd6554371f494c8d334b/docs/requirements/x690-der.clauses.toml) — the DER list used by rs-verified-der (pinned commit).

applying the lists found some irregularities in code and missing test cases in public repositories.

#### public plans

- [acceptance roadmap](https://github.com/ivmat/acceptance-format/blob/main/ROADMAP.md) — next versions of the format
- more acceptance manifests, one per library, in [acceptance-examples](https://github.com/ivmat/acceptance-examples)
- requirement lists as trees: a row can split into child rows (today the lists are flat)
- [DER verification map](https://github.com/ivmat/rs-verified-der#verification-map) — what is proven, and what is planned next

## working principle — ground what can be grounded

every system rests on assumptions. the dangerous ones are the hidden ones — trust taken without ever being named.

our way of work: either a statement is proven correct from other statements and/or assumptions OR it is stated as assumed.

one obvious place where we assume correctness without explicitly stating it: we trust 3rd party libs, tools, compilers, hw, etc. with llms we should make these assumptions loud... also acceptance format is created exactly for that.

one of only handwritten texts in the repos i own is this one -- rest are LLM produced but mostly reviewed/adapted (the relevant ones where intent is critical. where things are mechanical i mostly do not review). priority is that repos do not overstate their results and claims while also not losing the history and all important data (and rules for llm workers).

## foundry engine and crystal

i started with the idea of 'foundry' and the underlying 'crystal' - just my illustrative way to describe it.

what it is - an artefact producing engine with spaces for LLMs and people both but mostly mechanized - really consider an automatic code producing machine. LLMs can do this today, i understand but there is no guarantee the code is correct. main point of foundry is the gating and validation become critical elements of the artefact itself.

and crystal - its a corpus of lean proofs underlying the foundry GROUNDING it in assumptions and axioms.

autoprover core is really a crystal core.

foundry is not one program: its an idea which can be adapted.

consider producing game software and control software for airplane. you cannot model a producing engine in same way: one accepts bugs as normal - fix can be done in next release - but if other one has a bug, well not good.

so foundry can have different assumptions and definitions but - the core - is invariant.

note (december 2026): foundry is now defined, in paper 15, [The Foundry Engine: Definitions](https://zenodo.org/records/25391285). a *gated foundry* is an organization of systems that produces artefacts, where every change must be admitted and is recorded. the *foundry engine* is that invariant core: 12 conditions (FE1-FE12) a gated foundry has to meet. what differs between foundries (assumptions, definitions, risk tolerance) is in its profile. these are definitions, not an implementation: no built system is claimed to meet them yet.

model of such foundry is in the crystal - deepest grounding possible.

variant theorems are also to be added to the crystal as need grows but really every foundry build is better built to a larger crystal which grows.

ive built 4 iterations of foundry and i postponed the work on 5th - too large of a project and started way too early. what i DO REALLY NOW -- is elements NEEDED for the foundry, ie protocls are the nervous system, used to build coded elemeents, so most items are MECHANICAL (code) with LLMs only in places where we need semantic openeness or coding is too expensive.

every pillar mentioned above is really a pillar of the foundry... those builds are private and not really worthy sharing.

as mentioned, i now focus on 3 pillars that first need to be well developed before i consider reopening the full foundry implementation.

i do activley work on implementing all 3 pillars in my own systems, kind of simple protofoundry, directly applying mechanization to my subsystems, one item at a time.

building from bottom up rather from top down.

of course none of the steps here are easy or really manageable by one person but i think steps are feasible and necessary longterm for llm-generated code in serious enough systems.

autonomous artefact-producing-systems still need to be easily auditable, person-overridable and safe -- that's the point of "shift left" move: reduce problem-source surfaces to specs and mechanize most elements so no hidden non-wanted intent leaks into produced artefacts (in general, we talk about code, i.e commit or an application as primary example of a produced artefact).

## papers

i looked for existing papers on the subject and 'did not find the same synthesis or threshold formulation', to be more precise, so i prepared few preprints.

then it grew and now its really a precrystallized foundry theory in preprint-form.

it kind of helps with organization of theory but also allows easier sharing. list below is autocurated:

1. [A Fault-Tolerance Threshold for Gated Agentic Computation: Reliable Long-Horizon Work from Unreliable Executors](https://zenodo.org/records/20820968) — Models work as segments checked by imperfect gates. Under stated assumptions, more gates can extend reliable work, but shared blind spots limit that extension.
2. [Generated Gates Inherit Their Generator's Blind Spots: A Diversity Floor for Self-Generated Verification](https://zenodo.org/records/20837102) — Models why checks generated within one model family retain that family's blind spots. Reducing this limit requires a source that can distinguish faults the family cannot.
3. [Escape, Cost, and Correlation at the Verification Floor of Gated Agentic Computation](https://zenodo.org/records/21456783) — Studies how faults that pass verification affect larger outputs. It also compares verification costs and examines faults that share a source.
4. [Progressive Semantic Mechanization: Compiling Intellectual Work into Deterministic Programs with Typed Semantic Holes](https://zenodo.org/records/23119225) — Models work as a program with typed gaps for model or human calls. It studies when acceptance checks can support moving that work to deterministic programs.
5. [Beyond Constant Fault Rates: Reliability Bounds for Gated Computation and Semantic Mechanization](https://zenodo.org/records/23293740) — Examines which earlier reliability results hold when fault rates change, work segments depend on each other, or retries retain defects. It separates results that still hold from formulas that need replacement.
6. [Risk-Gated Mechanization: Severity, Verifiability, and Decisions Invariant to the Executor's Error Law](https://zenodo.org/records/23324667) — Adds fault severity and a risk budget to decisions about replacing work with deterministic programs. It gives conditions under which that replacement is required, allowed, or forbidden.
7. [Allocation and Coordination under Scarce Resources: Admissible Routing, Prices, Review Sets, and Containment for Gated Work](https://zenodo.org/records/23449199) — Studies how to share limited resources among work options that meet their safety conditions. It distinguishes resource allocation from executable schedules and examines the value of reviews.
8. [A Structural Theory of System Organization: Requirements, Authority and Change in Gated Computation](https://zenodo.org/records/24945727) — Asks which distinctions a structural description of an organized system needs: identity, containment, use, kinds, intended and observed values, history and authority. It gives conditions for interface stability, substitution, confinement, capacity and risk comparisons.
9. [Acceptance as Admission: Evidence, Authority and Verdicts in Gated Computation](https://zenodo.org/records/24945734) — Treats an acceptance decision as admission under the authorization of the previous paper. It shows what evidence-based verdicts guarantee and what they do not: replay checks the calculation, not authenticity or truth.
10. [Semantic Closure at the Type Layer: Mechanizing the Passive Part of a System before Its Programs](https://zenodo.org/records/24955417) — Closes meanings in formats, link types, vocabularies and protocols before any program reads them. It shows what this buys and where it stops: typing a link does not close the claim it carries, and no check over the description separates correct from premature closure in general.
11. [Least Authority per Work Item: Ceilings, Grants and Revocation in Gated Computation](https://zenodo.org/records/25391287) — Gives each work item only the authority it needs, under a grant that grows only by checked requests and shrinks or ends on time. It proves containment and a revocation deadline, states noninterference only as a conditional target, and pre-registers a study that has not been run.
12. [Does Memoized Judgment Pay? Audited Reuse and Promotion in Gated Computation](https://zenodo.org/records/25391289) — Asks whether reusing admitted judgments, and promoting them to rules, pays once it is done safely and every overhead is counted. It proves the conditions under which a reuse count means something: no hit outside its validity rule, a bound on unchecked reuse, and a promotion test valid under repeated looks. It pre-registers the measurement and reports no empirical results.
13. [Gating by Intent: Authenticated Intent Issuance and Intent-Triggered Step-Up in Gated Computation](https://zenodo.org/records/25391291) — Gates high-stakes commands by what principals intend, when the intents themselves are a target. An intent counts only when a principal signs it in a ceremony on a trusted path, and a command that contradicts a standing intent draws added friction. It proves under stated assumptions that, given the ceremony schedule, a session thief without an issuance key cannot add, reinterpret, weaken or replay an intent; that what was shown is what was signed stays an assumption, and the pre-registered study has not been run.
14. [Intent Inertia: Identity-Bound Admission of Change to Governing Intents, with Brake-Only Emergencies, in Gated Computation](https://zenodo.org/records/25391293) — Makes resistance to change of a real intent, by many small authorized steps or by renaming, splitting, merging or re-creating it, a mechanical admission property. Each change pays a price set by its class, by what depends on it and by its history, and that history survives identity operations. It proves under stated rules that brakes are free but cannot steer, that "stop is free, steer is priced" holds under named conditions, and that delay is detection time under full-force capture; the pre-registered study has not been run. A five-page [reader's companion](https://zenodo.org/records/25497344) summarizes it.
15. [The Foundry Engine: Definitions](https://zenodo.org/records/25391285) — Fixes two terms that the earlier parts use. A gated foundry is an organization of systems that produces artefacts, with a kernel that admits every change and a profile that holds what differs between kinds of artefact. The foundry engine is twelve conditions, FE1–FE12, that a gated foundry meets; each names the part of the series that supports it and the kind of support. It does not claim that any built system meets the conditions, and meeting them does not make an artefact correct: it makes the production auditable and its trust stated.

companion paper, outside the series numbering:

- [Acceptance as a Protocol for Delegated Work: Claims, Failure Witnesses and Refusal](https://zenodo.org/records/23482715) — Describes a consumer's specification, a producer's claims and evidence, and a recorded acceptance decision. Claims receive weight only with a recorded failure witness and a command that can be run again; gaps remain visible.

simulations: [gated-computation-sim](https://github.com/ivmat/gated-computation-sim).

corrections: [known errors in these papers](https://doi.org/10.5281/zenodo.25166220).

## some thoughts on llms

i consider llms necessary but kind of like mitochnordria is for cell. yes, you would not have complex mulicellular organisms without it but still its not the main target. its a neccessray ingreedeint (not ideal comparison but - just for scale of multiceluar organism and systems i woudl say llms could build)

another comparisson id to use: llms used today are like 18th century clerks, they do everything manually, or maybe build themselves some useful tools. to get "nonviby" output we need to first gate but maybe more importantly formalize the way work output is combined into larger outputs.

## some thoughts on mathematics

i think the future needs more mathematicians, not fewer. machines will increasingly produce the proofs... but - what i consider at least, mathematics is the science (or if you want to be more strict, investigation) of structures: every possible combination of definitions, axioms and logics (what does this not cover? --it does not cover meassurments, the measurement part is the science. rest is math imho). point is people with math bacground are good with formalizations and generalizations and this is something really missing in the vibed world.

## me

- masters in math and CS
- 10+ years in Erlang systems

## pretty readme

[pretty readme](pretty_readme.md) — claude's neutral view of the system, written from this page and the public repos.