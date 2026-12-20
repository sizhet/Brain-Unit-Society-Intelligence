# IHGIP — Claims and Evidence

## Intelligence Handshaking and Growing Interaction Protocols

**Subtitle:** From Greeting and Mutual Understanding to Negotiation, Structural Contracts, and Growing Cooperation Intelligence  
**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** v0.1.0  
**Parent research:** Brain Unit Society Intelligence (BUSI)  
**Research asset:** RP-001 / L2 Research Relay Piece  
**Status:** Architecture proposal; EV0–EV1; empirical validation pending

## 1. Purpose and epistemic boundary

This register separates the intellectual contributions of IHGIP from their empirical support. Its purpose is to make the research cumulative, auditable, falsifiable and transferable. It records what is proposed, what has been specified, what would count as evidence, and what remains unresolved. A research claim may be conceptually valuable before its implementation exists. Conversely, a working implementation does not establish comparative superiority, generality or historical novelty.

IHGIP investigates whether interaction protocols can become explicit intelligence objects that are generated, qualified, retained, inherited and revised. It treats mutual understanding, cooperation localization, negotiation, commitment, contract generation and interaction-method learning as distinct responsibilities. These responsibilities are not necessarily distinct physical services, nor do they require a mandatory linear workflow.

The present release is a research design, not an implemented interoperability standard. No benchmark result, production deployment, statistical advantage or autonomous protocol emergence is asserted here. Examples and numerical cost models are illustrative unless accompanied by separately recorded execution evidence.

## 2. Evidence maturity scale

| Level | Evidence category | Minimum requirement |
|---|---|---|
| EV0 | Conceptual proposal | Explicit claim, definitions, scope and plausible mechanism |
| EV1 | Specification and analytical design | Inspectable candidate interface, algorithm, analytical model or experimental design |
| EV2 | Deterministic conformance evidence | Executed tests with versioned fixtures, expected and observed outputs, and failure records |
| EV3 | Controlled comparative evidence | Matched baselines, predefined metrics, repeated trials and uncertainty reporting |
| EV4 | Replication and transfer evidence | Independent replication or controlled transfer to additional partners, tasks or domains |
| EV5 | Sustained operational evidence | Longitudinal deployment evidence including maintenance, failures, recovery and governance |

Evidence levels apply to a particular claim, configuration and scope, not automatically to an entire repository. An EV2 conformance result cannot promote a comparative economic claim to EV3. Evidence from a synthetic task cannot establish real-world statistical validity. EV1 denotes the existence of a candidate formulation, not successful implementation.

The release ceiling is EV1. The levels assigned below are provisional classifications of the planned research assets and must be reconciled against the final repository during release review.

## 3. Claim registry

| ID | Candidate research claim | Status | Primary test |
|---|---|---|---|
| C01 | Social interaction protocols can be explicit intelligence objects | EV1 | Primitive and lifecycle conformance |
| C02 | Progressive disclosure can reduce unnecessary interaction expenditure | EV1 | H1 |
| C03 | Caller-side mapping can reduce repeated responder translation burden | EV1 | H2 |
| C04 | Multi-perspective localization can improve qualified cooperation selection | EV1 | H3 |
| C05 | Structural contracts can reduce responsibility ambiguity and execution deviation | EV1 | H4 |
| C06 | Qualified partner knowledge can be reused economically | EV1 | H5 |
| C07 | Contract-to-method transformation can be independently qualified | EV1 | Coverage and execution conformance |
| C08 | Qualified protocol-method learning can improve long-run interaction economy | EV1 | H6 |
| C09 | Stable shared semantics and local method growth can coexist | EV1 | H7 |
| C10 | Interaction and cooperation intelligence may grow with fixed individual base intelligence | EV0–EV1 | Joint H5–H7 and controlled ablations |

H1–H7 are local IHGIP identifiers, not the parent BUSI hypothesis numbering. C01 and C07 contain architectural and conformance propositions; their comparative benefits require additional experiments. C10 is a synthesis hypothesis, not an established consequence of the other claims.

## 4. C01 — Interaction protocols as explicit intelligence objects

**Proposition.** An interaction can generate or modify inspectable structures rather than merely transmit information. A GREET can establish a conversation context; DISCLOSE can contribute a capability record; COMMIT can create a scoped commitment; CONTRACT can assemble a cooperation structure; VERIFY can attach evidence; LEARN can propose an intelligence increment.

**Mechanism.** The candidate sixteen primitives are organized into six families, with message envelopes, preconditions, generated objects, state transitions, evidence and residuals. A transition can be expressed as `T(state, event, context) -> (new_state, objects, evidence, residuals, status)`.

**Design support:** [IHGIP-001](../papers/IHGIP-001-From-Social-Protocol-ABC-to-Intelligence-Interaction.md), [IHGIP-002](../papers/IHGIP-002-Brain-Unit-Society-Interaction-Primitives.md), [SPEC-001](../specs/SPEC-001-Interaction-Primitives-and-Message-Envelope.md), [SPEC-003](../specs/SPEC-003-Interaction-Lifecycle-and-State-Transitions.md).

**Required evidence.** Demonstrate reproducible transitions, version-bound references, idempotency, rejection of unauthorized operations and explicit residual production. Compare expressiveness and composition with established agent communication and workflow approaches.

**Boundary.** Sixteen primitives are a candidate vocabulary, not a proven minimal, complete or independent basis. Existing speech-act and agent communication research already addresses structured interaction; historical priority is not claimed.

## 5. C02 — Progressive disclosure and interaction economy

**Proposition.** Selective disclosure of task-relevant capability information may reduce unnecessary exchange and processing compared with full-profile exchange or repeated discovery, while preserving sufficient information for qualified action.

**Mechanism.** P0 Greeting, P1 Basic Capability, P2 Qualified Capability, P3 Problem-Specific, P4 Cooperation and P5 Contract profiles organize progressively richer information. They are not mandatory sequential steps, trust levels or permission grants. Offline preparation, online projection and qualified reuse are separate cost-bearing activities.

**Design support:** [IHGIP-003](../papers/IHGIP-003-Progressive-Handshaking-and-Intelligence-Disclosure.md), [SPEC-002](../specs/SPEC-002-Progressive-Digital-Handshaking-Profile.md), [EX-001](../examples/EX-001-From-Greeting-to-Qualified-Interaction.md).

**Required evidence.** Compare full disclosure, demand-driven disclosure and optimized cached discovery under identical task quality and authorization constraints. Measure bytes, rounds, latency, processing, omitted required information and inappropriate disclosure.

**Counterexample.** For a small, stable profile, one complete exchange may cost less than several selective inquiries. Excessive fragmentation can increase latency or hide relevant constraints. H1 must permit these outcomes.

## 6. C03 — Caller-side perspective mapping

**Proposition.** Assigning default responsibility for learning the responder's published perspectives to the caller may reduce repeated translation burden on professional responders.

**Mechanism.** A directional mapping transforms a caller expression into a responder-compatible expression, with explicit context, evidence and residuals. The return mapping is independently qualified. Index conversion is a deterministic example; differing definitions of a peak require semantic qualification rather than arithmetic conversion.

**Design support:** IHGIP-003, SPEC-002 and EX-001. DSMEI provides the cross-system perspective-translation research context.

**Required evidence.** Measure caller, responder and total costs separately. Compare caller-local, responder-local and shared adapter placement with equivalent caching and verification. Record semantic error rates and maintenance cost under interface changes.

**Boundary.** Responsibility does not dictate physical deployment. Central or responder-side translation can be preferable when many callers share the same mapping. A reduction in responder cost alone is not proof of total computational economy. H2 should report both effects.

## 7. C04 — Multi-perspective cooperation localization

**Proposition.** Qualified cooperation may be discovered more effectively by localizing complementary capabilities and feasible group structures rather than ranking isolated agents by a single relevance score.

**Mechanism.** Six candidate perspectives are identity, capability, relevance, complementarity, feasibility and commitment readiness. Candidate SI mechanisms include UTN, differential trees, CCC, Mountain-Echo, Two-Ways CCC and scoring trees with uncertainty. Sequential differentiation can reduce expensive comparisons, but uncertain candidates with potentially valuable complementarity may require protection from premature exclusion.

**Design support:** [IHGIP-004](../papers/IHGIP-004-Multi-Perspective-Cooperation-Localization.md), [EX-003](../examples/EX-003-Market-Pattern-Research-Cooperation-Lab.md).

**Required evidence.** Compare exhaustive feasible-group search on small fixtures, relevance ranking, constrained scheduling and sequential localization. Measure feasible-group recall, false exclusion, verified cooperation success, search cost and sensitivity to perspective ordering.

**Counterexample.** A cheap early filter can eliminate the only feasible complementary partner. A joint search can outperform sequential filtering when dependencies are strong. H3 must evaluate quality and cost together.

## 8. C05 — Structural cooperation contracts

**Proposition.** Explicit versioned responsibilities, dependencies, commitments and verification criteria may reduce ambiguity and execution deviation relative to less structured coordination.

**Mechanism.** Proposal, counterproposal, agreement, commitment and contract are distinct intelligence objects. The obligation graph represents required responsibilities and dependencies. Acceptance is not commitment; contract qualification is not execution authorization. A technical cooperation contract does not automatically establish legal enforceability.

**Design support:** [IHGIP-005](../papers/IHGIP-005-Negotiation-Commitment-and-Structural-Contracts.md), [SPEC-004](../specs/SPEC-004-Negotiation-and-Cooperation-Contract.md), [EX-002](../examples/EX-002-From-Mutual-Exploration-to-Cooperation-Contract.md).

**Required evidence.** Compare structured contracts with strong workflow and contract-net-style coordination baselines. Inject missing obligations, stale acceptances, conflicting resources and unauthorized commitments. Measure omissions, deviation, resolution cost and correct refusal.

**Counterexample.** A trivial one-off task may not justify contract construction. Excessive detail may create ambiguity of its own or increase revision cost. H4 is conditional on task complexity and contract quality.

## 9. C06 — Growing partner intelligence

**Proposition.** Directional, evidence-bearing knowledge of another Brain Unit can become a reusable intelligence asset when its scope and dependencies remain valid.

**Mechanism.** Partner records retain capability knowledge, perspective mappings, observed interaction evidence, limitations and validity conditions. Reverse dependency indexes support targeted invalidation. Conditional inheritance preserves unaffected evidence without automatically transferring trust, authority or commitments.

**Design support:** IHGIP-003, SPEC-002, EX-001 and [EX-004](../examples/EX-004-Growing-Protocol-and-Partner-Intelligence-Lab.md).

**Required evidence.** Compare persistent qualified partner records against optimized ordinary caches and repeated discovery. Test cold and warm interactions, changed profiles, partner substitution and expired evidence. Measure total cost, erroneous reuse, recovery time and retained task quality.

**Boundary.** Familiarity is not authorization. Stale knowledge may be more expensive than rediscovery. H5 must include maintenance and invalidation expenditure.

## 10. C07 — Independently qualified contract-to-method transformation

**Proposition.** A cooperation contract can serve as an input to candidate method generation, with a separately inspectable obligation-to-method coverage relation and typed transformation residuals.

**Mechanism.** Distinguish contract, cooperation method, execution instance, verification record and reusable method asset. Candidate FIU compositions and Calling Paths must cover obligations, resolve dependencies, match interfaces, respect resources and include verification paths. Authorization is checked separately before action.

**Design support:** [IHGIP-006](../papers/IHGIP-006-From-Structural-Contracts-to-Executable-Cooperation.md), [SPEC-005](../specs/SPEC-005-Contract-to-FIU-and-Calling-Path-Adapter.md), EX-003.

**Required evidence.** Execute deterministic coverage tests, missing-verifier tests, resource conflict tests, interface perturbations and bounded recovery tests. Compare observed outputs with independent oracles. Record failures to generate a feasible method as legitimate residuals rather than successful compilation.

**Boundary.** Not every qualified contract has an executable method. Rollback cannot undo arbitrary external effects. The finite acyclic MVP does not establish support for unrestricted recursion or general planning.

## 11. C08 — Growing interaction protocol methods

**Proposition.** Residual-driven generation, independent qualification and conditional retention of interaction methods may reduce long-run interaction cost without degrading task quality or safety.

**Mechanism.** Experience leads to residual localization, candidate generation, qualification, authorized deployment, verification and retention or rejection. Candidate learning objects include selective disclosure, mapping, composite interaction paths, negotiation templates and recovery methods. MET separates generation, execution and verification. MTE (Minimal Threshold Evolution) motivates controlled local changes; it is distinct from MET (Method Evolution and Transfer).

**Design support:** [IHGIP-007](../papers/IHGIP-007-Growing-Interaction-Protocol-Intelligence.md), [SPEC-006](../specs/SPEC-006-Protocol-Learning-Qualification-and-Versioning.md), EX-004.

**Required evidence.** Compare frozen qualified methods with learned methods using identical base intelligence, task distributions and budgets. Include qualification and failed-candidate costs, held-out episodes, adverse perturbations and rollback tests. H6 fails within a tested scope if growth consistently adds cost without compensating quality or resilience gains.

## 12. C09 — Stable skeleton and evolutionary freedom

**Proposition.** Stable public protocol semantics may coexist with independently evolving local interaction methods and mutually qualified shared extensions.

**Mechanism.** Three evolution scopes distinguish public semantics, shared extensions and local methods. Changes affecting another participant's interpretation require mutual confirmation and compatibility qualification. Versions are pinned to active interactions; invalidation and rollback preserve evidence and existing responsibility boundaries.

**Design support:** IHGIP-007, [IHGIP-008](../papers/IHGIP-008-Interaction-Protocol-Architecture-and-Research-Outlook.md), SPEC-006.

**Required evidence.** Test old/new partner combinations, unsupported extensions, semantic drift, concurrent updates and downgrade recovery. Compare fixed protocols, governed extensions and locally adaptive methods. H7 requires interoperability and specialization measures, not merely a count of new methods.

**Boundary.** Stability does not mean immutability. Local evolution does not grant unilateral authority to change shared semantics. Open-ended autonomous protocol emergence remains an unresolved research question.

## 13. C10 — Collective growth with fixed base intelligence

**Proposition.** Interaction and cooperation performance may improve through relational knowledge and qualified method assets even when participating units' individual base intelligence remains fixed.

**Design support:** IHGIP-008 and EX-004. The candidate cumulative treatments are E0 optimized fixed API, E1 standardized interaction, E2 progressive handshaking plus structural contracts, E3 persistent partner intelligence, and E4 qualified protocol-method learning. These are local IHGIP treatments, distinct from the parent BUSI E0–E5 design.

**Required evidence.** Freeze model weights, base algorithms, tools, task access and resource ceilings. Record permitted changes to external method and partner registries. Compare matched episode schedules and independent held-out tasks. Ablate partner memory, protocol learning and cooperation-method learning separately; E2 also requires disclosure and contract ablations.

**Boundary.** Improved performance can arise from ordinary caching, additional computation or task memorization. Such alternatives must be tested. A successful experiment would establish a scoped system-level effect, not a universal theory of intelligence evolution.

## 14. Evidence collection and promotion rules

Each executed test or experiment should create an immutable evidence record. A proposed record is:

```json
{
  "evidence_id": "IHGIP-EV-EXAMPLE-001",
  "claim_refs": ["C06"],
  "hypothesis_refs": ["H5"],
  "asset_version": "0.1.0",
  "evidence_level": "EV1",
  "status": "planned",
  "configuration_ref": "EX-004:E3",
  "baseline_ref": "EX-004:E2",
  "fixture_refs": [],
  "implementation_revision": null,
  "observed_results": null,
  "uncertainty": null,
  "limitations": ["No experiment executed"],
  "review_status": "pending"
}
```

A planned record must not be counted as an executed test. Promotion requires the actual implementation revision, environment, fixtures, outputs, failure records, metric definitions and review decision. Comparative claims additionally require matched baselines, repeated trials where appropriate, and uncertainty estimates. Negative findings must remain accessible. Evidence invalidated by a dependency change should be marked stale rather than erased; replacement evidence must be linked to the earlier record.

The total-cost ledger should include preparation, discovery, mapping, negotiation, execution, verification, learning, maintenance and recovery. For illustration, fixed cost `15N` and growing cost `40 + 10N` are equal at eight episodes; the growing configuration becomes cheaper at nine. These assumed values are not measurements. Equal task quality and complete cost accounting are prerequisites for interpreting any measured break-even point.

## 15. Research interfaces and closing principle

The companion [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md) should operationalize H1–H7. [BASELINES-AND-RELATED-WORK](BASELINES-AND-RELATED-WORK.md) should document strong comparators and verified literature. [MVP-VALIDATION-ROADMAP](MVP-VALIDATION-ROADMAP.md) should define execution gates. [OPEN-RESIDUALS-AND-RELAY](OPEN-RESIDUALS-AND-RELAY.md) should preserve unresolved questions and counterexamples. These companion links are planned repository-relative references and require release verification.

The primary research home of these claims is IHGIP. BUSI provides the broader society-level hypothesis; SISL, DSMEI, MET, FIU, NCII and EFI provide candidate structural mechanisms and research interfaces. Cross-repository conceptual alignment is not independent empirical corroboration.

The central research high-water mark is the formulation of interaction intelligence as a potentially independent object of learning and engineering. Its evidence high-water mark remains conceptual and specification-level. The purpose of the next research phase is to close this gap through reproducible experiments, not to obscure it through stronger language.

> Intelligence claims should grow through qualified evidence, just as interaction methods should grow through qualified experience.
