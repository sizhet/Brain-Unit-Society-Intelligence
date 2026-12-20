# IHGIP — Testable Hypotheses

## From Qualified Interaction to Independently Growing Cooperation Intelligence

**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** v0.1.0  
**Parent:** Brain Unit Society Intelligence (BUSI)  
**Research relay:** RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Status:** Proposed experimental design; EV0–EV1; no experimental results claimed.

## 1. Purpose and research boundary

This document converts the candidate mechanisms of IHGIP into seven falsifiable research hypotheses. Its purpose is not to demonstrate that growing interaction intelligence necessarily outperforms conventional orchestration. It specifies how researchers can determine whether particular mechanisms contribute measurable value, under which conditions they do so, and where their costs or failure modes outweigh their benefits.

The central experimental question is whether intelligence can accumulate in relationships and interaction methods while the individual base intelligence of participating Brain Units remains fixed. The question concerns operationally identifiable assets: qualified partner records, directional mappings, reusable calling paths, structural contracts, and independently qualified protocol methods. A reduction in message count alone is not evidence of intelligence growth. The reduction must preserve the responsibilities, semantics, permissions and verification requirements of the interaction.

The hypothesis identifiers below are local to IHGIP. They must not be confused with the H01–H10 identifiers in the parent BUSI repository. Claim references refer to [CLAIMS-AND-EVIDENCE.md](CLAIMS-AND-EVIDENCE.md).

## 2. Common experimental contract

Each comparison should use the same professional algorithms, base model revisions, task distributions, input data, tools, authority boundaries and resource ceilings. Persistent assets are treatment variables, not hidden changes to base intelligence. Record all changes in a versioned experiment manifest. If stochastic models are used, record sampling parameters and use paired task instances with repeated independent runs.

The experimental unit is a cooperation episode or, for longitudinal learning, an independently initialized sequence of episodes. Repeated episodes within one sequence are dependent observations. Do not treat them as independent replications. Randomize treatment order where carryover is avoidable; otherwise initialize separate registries and use identical perturbation schedules.

Define correctness, obligation coverage, authorization compliance and semantic compatibility before comparing costs. A cheaper invalid result is not an improvement. Safety and authorization violations are disqualifying events, not tradeable cost penalties. Set numerical noninferiority margins, minimum meaningful improvements and sample sizes before confirmatory evaluation. Values in examples are illustrative, not universal thresholds.

## 3. H1 — Progressive disclosure economy (C02)

**Hypothesis.** Purpose-sensitive progressive disclosure reduces total interaction cost relative to complete upfront disclosure when only a limited portion of a large capability profile is relevant, without reducing qualified task success.

**Mechanism.** P0–P5 profiles permit selective disclosure, stopping when the next action has sufficient evidence. Offline preparation can reduce online discovery work. The levels describe disclosure granularity, not a mandatory sequence or an authorization hierarchy.

**Comparison.** Compare a compact optimized complete profile, progressive disclosure without persistent reuse, and progressive disclosure with offline indexing. Hold capability content, permissions and semantic evidence constant. Use both sparse and dense relevance workloads. Vary profile size, round-trip latency and the proportion of requested fields.

**Measures.** Total caller and responder processing, transmitted bytes, discovery rounds, latency, preparation and maintenance cost, unnecessary disclosure, and qualified success. Record whether omitted fields were actually necessary for later decisions.

**Support condition.** At matched quality and permissions, the progressive treatment yields a practically meaningful reduction in total cost in the preregistered sparse-relevance regime. Report the regime in which the effect holds.

**Falsification and boundary.** The prediction fails in its stated regime if sufficiently precise results show no meaningful savings or if necessary information is omitted. Small stable profiles and expensive network round trips may favor complete disclosure. Such cases delimit rather than automatically refute a conditional claim.

**Assets:** IHGIP-003, SPEC-002, EX-001 and EX-004.

## 4. H2 — Caller-side mapping economy (C03)

**Hypothesis.** Assigning default perspective-mapping responsibility to the caller reduces repeated responder translation work and, under reusable heterogeneous caller contexts, reduces total mapping cost without increasing semantic errors.

**Mechanism.** A caller learns a directional mapping from its own representation to the responder's qualified interface. Return mappings are separate objects. A one-based to zero-based index conversion is not evidence that two peak definitions are equivalent.

**Comparison.** Evaluate responder-side translation, caller-side translation and a shared adapter baseline. Include optimized caching in all eligible configurations. Cross the mapping placement with reuse enabled or disabled, so responsibility placement is not confounded with caching. Use index convention changes, interval boundaries and plateau semantics as fixtures.

**Measures.** Caller cost, responder cost, total mapping construction and maintenance cost, mapping errors, semantic residuals, requalification cost and task success. Record mapping direction, version and scope.

**Support condition.** Responder burden decreases and total cost improves at matched semantic correctness in the stated reuse regime. A decrease in responder cost accompanied by a larger caller cost supports burden redistribution only, not the stronger economy claim.

**Falsification and boundary.** A centralized adapter may be cheaper when many callers share the same representation. The prediction fails when the claimed total savings disappear under strong caching controls or when mapping reuse increases undetected semantic errors.

**Assets:** IHGIP-003, SPEC-002, EX-001 and EX-004; cross-research interface to DSMEI.

## 5. H3 — Multi-perspective cooperation localization (C04)

**Hypothesis.** Multi-perspective sequential localization can improve the cost-quality frontier of qualified partner and group selection compared with exhaustive joint evaluation or optimized single-perspective retrieval, when early filters are informative and uncertain complementary candidates remain protected.

**Mechanism.** Candidate perspectives are identity, capability, relevance, complementarity, feasibility and commitment readiness. The order may be learned or selected for the task. Commitment readiness is not a commitment. Differential trees, Mountain-Echo, Two-Ways CCC and scoring trees are candidate mechanisms, not required implementations.

**Comparison.** Use a small exhaustive feasible-group oracle, a strong single-perspective retrieval baseline, fixed sequential ordering and adaptive ordering. Hold the candidate pool and qualification rules constant. Include redundant specialists, rare complementary specialists, unavailable partners and uncertain profiles. Evaluate the oracle's cost separately from the cost of deployable methods.

**Measures.** Qualified-group recall, feasible-group precision, regret relative to the oracle, false exclusion of complementary candidates, number and cost of evaluations, recovery cost and final task quality. For larger pools without an exact oracle, report bounds or explicitly labeled approximate reference solutions.

**Support condition.** Sequential localization reduces evaluation cost at a predefined qualified-group recall and quality floor, or improves selection quality under a matched budget.

**Falsification and boundary.** Early exclusion may destroy the best feasible combination. Highly interacting perspectives can make joint evaluation preferable. The claim fails in the target regime if protected-frontier mechanisms cannot maintain recall or if recovery overhead eliminates the predicted advantage.

**Assets:** IHGIP-004, EX-002 and EX-003; SISL and DSMEI interfaces.

## 6. H4 — Structural contract effectiveness (C05)

**Hypothesis.** Explicit qualified cooperation contracts reduce responsibility ambiguity and execution deviations in multi-party tasks with nontrivial dependencies, compared with optimized task descriptions and ordinary workflow orchestration.

**Mechanism.** Separate proposal, counterproposal, agreement, commitment and contract. Represent responsibilities and dependencies in an Obligation Graph. Qualify the contract independently from the method that implements it. Execution requires separate authorization.

**Comparison.** Use equivalent professional tasks and verification criteria in a structured task-description baseline, a fixed workflow baseline and a generated-contract treatment. Match the amount of available task information. Include resource conflicts, stale acceptances, missing commitments and unavailable validators. In EX-003, preserve the four obligations from frozen request through independent validation and integrated reporting.

**Measures.** Missing or ambiguous responsibilities, uncovered obligations, unauthorized actions, dependency violations, negotiation rounds, contract generation cost, execution deviation and recovery cost. Measure end-to-end cost, not merely execution cost after contract formation.

**Support condition.** The treatment reduces material responsibility failures without weakening task quality or authorization compliance. Any claim of economic superiority additionally requires lower total cost or an explicitly justified quality-cost tradeoff.

**Falsification and boundary.** A simple fixed task may not justify contract overhead. A generated contract can introduce ambiguity or false confidence. If a strong workflow baseline matches the treatment's reliability with less cost, the economic claim is unsupported for that regime.

**Assets:** IHGIP-005 and IHGIP-006, SPEC-004 and SPEC-005, EX-002 and EX-003.

## 7. H5 — Growing partner intelligence reuse (C06)

**Hypothesis.** Persistent, qualified and conditionally reusable partner intelligence reduces repeated cooperation cost relative to equivalent interactions without persistent partner knowledge, while maintaining correctness under bounded partner changes.

**Mechanism.** A directional partner record retains capability knowledge, mappings, evidence, scope, validity and dependency references. Reverse dependency indexing supports local invalidation and requalification. Familiarity does not confer authority.

**Comparison.** Compare EX-004 E3 with E2, with a strong ordinary cache as an additional control. Match initial information, profile versions, contracts and professional algorithms. Introduce index changes, semantic changes, interface revisions and partner unavailability. Do not give the treatment privileged knowledge of perturbations.

**Measures.** Cold and warm interaction cost, qualified reuse rate, invalid reuse rate, requalification latency, maintenance cost, recovery success and total longitudinal cost. Report performance separately before and after perturbation.

**Support condition.** Reuse produces a positive net benefit over the declared horizon and meets the same quality and authorization constraints. Evidence of local recovery must identify which dependencies changed and which evidence remained valid.

**Falsification and boundary.** Rapidly changing capabilities may make persistent knowledge more expensive than rediscovery. A cache with equivalent dependency checks may perform equally well. If so, the incremental value of the richer partner representation is not established.

**Assets:** IHGIP-003 and IHGIP-007, SPEC-002 and SPEC-006, EX-001 and EX-004; NCII interface.

## 8. H6 — Qualified protocol method learning (C08)

**Hypothesis.** Residual-driven generation and independent qualification of interaction methods improve held-out cooperation efficiency relative to persistent partner intelligence with fixed interaction methods, at unchanged task quality and authority boundaries.

**Mechanism.** Interaction experience identifies repeated inquiries, redundant disclosure, failed mappings, negotiation ambiguity and failed calling paths. Candidate methods are generated, independently evaluated, authorized for bounded deployment and retained only on evidence. MET separates generation, execution and verification; MTE (Minimal Threshold Evolution) motivates bounded incremental variants.

**Comparison.** Compare EX-004 E4 with E3. Include a strong manually optimized or adaptive orchestration baseline. Separately ablate interaction-method learning and cooperation-method learning. Freeze candidate methods before held-out evaluation. Count rejected candidates, qualification work and rollback costs, not just successful deployments.

**Measures.** Total lifecycle cost, held-out task success, invalid calls, residual recurrence, candidate acceptance rate, adaptation time, regression rate and retained method usefulness. Record base-model fingerprints and method lineage.

**Support condition.** Held-out improvement exceeds the preregistered meaningful threshold after accounting for learning and maintenance costs. The effect must not depend on hidden base-model changes, test leakage or skipped verification.

**Falsification and boundary.** Learning may overfit repeated partners, generate unstable methods or consume more resources than it saves. Failure to improve held-out performance under an adequately powered design rejects the predicted advantage for the specified regime.

**Assets:** IHGIP-007, SPEC-006 and EX-004.

## 9. H7 — Interoperability and evolutionary freedom (C09)

**Hypothesis.** A stable public protocol skeleton combined with qualified shared extensions and learnable local methods permits useful specialization while preserving interoperability better than unconstrained local protocol evolution, and offers greater adaptation than a completely frozen protocol in changing environments.

**Mechanism.** Separate public semantics, jointly confirmed extensions and local methods. Maintain independent versions, explicit compatibility records and dependency-aware invalidation. Local optimization must not silently change shared meaning or expand authority.

**Comparison.** Compare frozen protocol, unrestricted local variants in an isolated simulator, and the three-scope architecture. Use the same candidate-generation budget. Test mixed versions, unknown extensions, partner replacement and rollback. The unrestricted treatment must never be allowed to perform unauthorized external actions.

**Measures.** Cross-version semantic conformance, interoperability success, adaptation benefit, coordination overhead, incompatible deployments, rollback success and residual recovery. Assess both specialization and interoperability; neither alone establishes the joint claim.

**Support condition.** The three-scope treatment maintains the predefined interoperability floor while obtaining meaningful adaptation gains over the frozen baseline and fewer incompatibilities than unrestricted variants.

**Falsification and boundary.** Governance overhead may prevent useful adaptation, or apparently local changes may alter shared semantics. Failure on either dimension defeats the joint prediction. Rollback cannot undo external effects or restore expired authority.

**Assets:** IHGIP-007 and IHGIP-008, SPEC-006, EX-004.

## 10. Integrated longitudinal experiment

Use the five cumulative configurations in EX-004, not the six configurations of the parent BUSI laboratory:

| Configuration | Added mechanism |
|---|---|
| E0 | Optimized fixed API / simple query |
| E1 | Standardized capability discovery and task interaction |
| E2 | Progressive handshaking and structural contracts |
| E3 | Persistent qualified partner intelligence |
| E4 | Qualified protocol method learning |

The proposed 100-episode schedule comprises cold start (1–20), repeated cooperation (21–40), perspective perturbation (41–60), capability perturbation (61–80), and frozen held-out evaluation (81–100). Repeat entire sequences with independent initializations. The schedule is a design choice, not a power calculation. Use separate factorial or matched ablation experiments for H1–H4 and H7; cumulative comparisons alone cannot isolate every mechanism.

## 11. Computational economy and analysis

For a sequence of N episodes, record total cost as setup plus discovery, mapping, negotiation, execution, verification, learning, maintenance and recovery. Avoid double counting shared work. Report tokens, CPU time, latency and transmitted bytes separately unless a documented conversion produces a defensible common cost unit.

An illustrative model is C_fixed(N) = 15N and C_growing(N) = 40 + (8 + 2)N. Equality occurs at N = 8; savings begin at episode 9. This is arithmetic, not observed evidence. If maintenance rises to seven units per episode, positive setup cost cannot be recovered under this model. Report sensitivity to workload horizon and perturbation frequency.

Estimate paired differences and uncertainty intervals at the independent sequence level. Report all runs, including failures, timeouts and rejected candidates. Use pilot variance estimates to determine confirmatory sample sizes. Prespecify primary outcomes and account for multiple confirmatory comparisons. Distinguish support, contradiction and inconclusive evidence; absence of statistical significance is not proof of equivalence.

## 12. Evidence registration and decision rules

Each hypothesis should have a preregistered experiment record. For example:

```json
{
  "experiment_id": "IHGIP-H5-EXP-001",
  "hypothesis_ref": "H5",
  "claim_refs": ["C06"],
  "treatment": "EX-004:E3",
  "baseline": "EX-004:E2",
  "primary_outcome": "total_sequence_cost",
  "quality_margin": null,
  "minimum_meaningful_effect": null,
  "independent_sequence_count": null,
  "implementation_revision": null,
  "status": "planned",
  "observed_results": null,
  "evidence_level": "EV1"
}
```

Null fields require resolution before confirmatory execution. Preserve negative evidence and superseded designs. Deterministic conformance may support EV2; controlled comparisons may support EV3; independent replication and transfer may support EV4; sustained operational evidence may support EV5. Promotion applies only to the tested claim and scope. C01 and C07 also require independent conformance evidence; C10 requires joint evidence and attribution beyond any single hypothesis.

## 13. Research interfaces and open residuals

Connect the experimental manifests to [CLAIMS-AND-EVIDENCE.md](CLAIMS-AND-EVIDENCE.md), [BASELINES-AND-RELATED-WORK.md](BASELINES-AND-RELATED-WORK.md), [MVP-VALIDATION-ROADMAP.md](MVP-VALIDATION-ROADMAP.md) and [OPEN-RESIDUALS-AND-RELAY.md](OPEN-RESIDUALS-AND-RELAY.md). Related assets include [EX-001](../examples/EX-001-From-Greeting-to-Qualified-Interaction.md), [EX-002](../examples/EX-002-From-Mutual-Exploration-to-Cooperation-Contract.md), [EX-003](../examples/EX-003-Market-Pattern-Research-Cooperation-Lab.md) and [EX-004](../examples/EX-004-Growing-Protocol-and-Partner-Intelligence-Lab.md).

Open questions include the adequacy of the primitive set, truthful disclosure, optimal perspective ordering, multi-party negotiation, contract-to-method residuals, cross-partner transfer, adversarial interaction and emergent protocol governance. Transfer to market research, geoscience or robotics requires domain-specific evidence rather than inheritance of empirical claims by analogy.

## 14. Closing research principle

> Growing intelligence is a testable research proposition only when the growth object, its baseline, its qualification conditions, its cost and its possible failure are independently identifiable.

IHGIP v0.1.0 provides candidate structures and experimental designs. It does not yet establish comparative superiority. The research objective is to discover where qualified interaction intelligence can grow, where it cannot, and how the resulting evidence can guide the next controlled method increment.
