# BUSI — Claims and Testable Hypotheses

*From Architectural Proposals to Falsifiable Evidence of Growing Intelligence Societies*

- Repository: Brain Unit Society Intelligence (BUSI)
- Research date: 2026-12-19
- Version: v0.1.0
- Status: Candidate research claims and prospective experimental designs; no empirical validation claimed.

![BUSI overview](../figures/Fig-001-BUSI-Overview.png)

## 1. Purpose and evidence boundary

BUSI investigates whether independently growing intelligence units can improve their collective capabilities through learning relationships, interaction protocols, cooperation methods, organizational structures and governance procedures. The central question is whether structural method learning can produce measurable collective improvements even when individual base intelligence remains fixed.

Architectural plausibility is not empirical evidence. A coherent architecture, a worked example, a simulation and a replicated experiment support different kinds of conclusions. This register separates the proposed mechanisms from their predicted effects. Neither historical analogy nor successful execution of one illustrative workflow establishes a general evolutionary law.

The unit of analysis may be a directed relationship, a method, a cooperation episode, an organization or an entire society. Results must identify which unit improved and under which conditions. Improvements at one level must not automatically be attributed to another.

## 2. Claim registry

| Claim ID | Candidate structural claim | Linked hypothesis | Primary paper |
|---|---|---|---|
| C01 | Distributed professional intelligence can be mobilized as collective capability. | H01 | BUSI-001, 006 |
| C02 | Progressive disclosure can avoid unnecessary interaction. | H02 | BUSI-004 |
| C03 | Caller-side mapping can redistribute and reduce repeated translation work. | H03 | BUSI-004 |
| C04 | Directional partner knowledge can become a persistent learning asset. | H04 | BUSI-005 |
| C05 | Multi-perspective localization can identify qualified complementary partners. | H05 | BUSI-006 |
| C06 | Structural contracts can make cooperation obligations explicit and verifiable. | H06 | BUSI-007 |
| C07 | Local interaction methods can evolve within a stable public protocol skeleton. | H07 | BUSI-009 |
| C08 | Cooperation methods can be generated, qualified and reused independently of contracts. | H08 | BUSI-008 |
| C09 | Cooperative execution can produce qualified and inheritable intelligence increments. | H09 | BUSI-010 |
| C10 | Organization and governance methods can be independently learned within authorized boundaries. | H10 | BUSI-011, 012 |

All ten claims currently have proposal status. The register does not assert novelty relative to every existing multi-agent, distributed computing or organizational learning system. Related-work verification belongs in [BASELINES-AND-RELATED-WORK.md](BASELINES-AND-RELATED-WORK.md).

## 3. Evidence classification

| Level | Meaning |
|---|---|
| EV0 | Conceptual proposal or historical analogy |
| EV1 | Explicit specification, analytical derivation or worked example |
| EV2 | Executed deterministic conformance test with retained logs |
| EV3 | Controlled comparative experiment on declared workloads |
| EV4 | Independent replication and held-out transfer evaluation |
| EV5 | Sustained operational evidence under declared environmental changes |

These labels are an administrative convention, not a universal evidence hierarchy. An EV5 observation without a valid comparison cannot establish causality. An analytical proof can establish a narrowly defined invariant without an operational trial. All H01–H10 remain EV0–EV1 design-stage hypotheses; no EV2–EV5 results are reported here.

## 4. H01 — Distributed Intelligence Scaling

**Prediction.** Under heterogeneous tasks requiring complementary capabilities, qualified composition of fixed specialist units can improve task coverage or quality at matched resource budgets compared with a fixed orchestration baseline.

**Mechanism.** Capability discovery, perspective mapping, collective power localization and qualified composition expose useful capabilities that would otherwise remain inaccessible to the task owner.

**Experiment.** Compare a strong fixed workflow, a centralized planner with access to the same tools, and BUSI-based dynamic composition. Use identical underlying specialists, task distributions, data access and authorization. Vary specialization, task diversity and communication cost. Do not compare an enriched BUSI toolset against an artificially restricted baseline.

**Measures.** Qualified completion rate, coverage of required capabilities, quality, latency and total resource cost. Report quality-cost frontiers rather than a single aggregate score.

**Falsification.** The predicted advantage is unsupported if qualified composition fails to improve coverage or quality at matched cost in the declared heterogeneous regime, or if coordination overhead removes the benefit. Homogeneous one-off tasks are an expected boundary case, not evidence of universal inferiority.

**Research home.** BUSI-001, BUSI-006; RP-005 and RP-010.

## 5. H02 — Progressive Interaction Economy

**Prediction.** Selective P0–P5 disclosure reduces total interaction cost relative to full-profile disclosure while maintaining task qualification and required evidence coverage.

**Mechanism.** Progressive handshaking stops when sufficient information has been obtained, reuses valid profile fragments and avoids unrelated disclosure.

**Experiment.** Compare full-profile exchange, a strong cached capability-discovery baseline and progressive handshaking. Vary profile size, task relevance, repeat frequency and change rate. Hold access policies and minimum qualification requirements constant.

**Measures.** Bytes, tokens, calls, round trips, wall-clock time, unnecessary disclosure, qualification errors and downstream rework. Include offline profile preparation and cache maintenance.

**Falsification.** No economic advantage is established if extra rounds, maintenance or missed information offset the saved disclosure cost. A reduction in transmitted data accompanied by unacceptable qualification loss is not a success.

**Research home.** BUSI-004; SPEC-002; RP-001.

## 6. H03 — Caller-Side Mapping Economy

**Prediction.** Persistent caller-owned perspective mappings reduce repeated responder translation burden and can reduce total mapping cost when interactions recur under sufficiently stable semantics.

**Mechanism.** The caller learns how to express its requests in the responder's qualified perspective rather than repeatedly asking the responder to infer the caller's intent.

**Experiment.** Compare responder-side mapping, caller-side mapping and a shared adapter. Permit equivalent caching and mapping quality in each condition. Vary caller count, responder count, mapping reuse and semantic drift. Separate responsibility for maintaining the mapping from its physical execution location.

**Measures.** Caller cost, responder cost, shared infrastructure cost, mapping accuracy, semantic residuals and invalidation cost. Report cost distribution as well as total cost.

**Falsification.** A transfer of work from responder to caller is not itself a collective efficiency gain. The total-cost claim fails in regimes where the caller-side approach is consistently more expensive at matched quality. Shared or responder-side adapters may be preferable for high-fan-out common translations.

**Research home.** BUSI-004; SPEC-002; RP-001 and RP-004.

## 7. H04 — Growing Partner Intelligence

**Prediction.** Directional, evidence-qualified partner knowledge improves repeated partner selection and calling efficiency relative to stateless interaction or ordinary profile caching.

**Mechanism.** The caller retains conditional knowledge of partner capabilities, perspectives, mappings, observed reliability and reusable calling methods. A reverse dependency index permits selective invalidation when a partner changes.

**Experiment.** Compare stateless calls, cached profiles and growing partner profiles. Perturb one interface version or capability while leaving unrelated capabilities unchanged. Include misleading declarations, expired evidence and partner replacement.

**Measures.** Wrong-call rate, mapping reuse, partner selection accuracy, recovery time, stale-knowledge failures, storage and qualification cost. Measure directional relationships separately: A's knowledge of B is not B's knowledge of A.

**Falsification.** The hypothesis is unsupported if persistent partner intelligence does not outperform a strong cache at matched quality and total cost, or if stale knowledge causes unacceptable failures. Familiarity must not be treated as authorization or proof of trustworthiness.

**Research home.** BUSI-005; SPEC-002; RP-004.

## 8. H05 — Multi-Perspective Collective Power Localization

**Prediction.** Multi-perspective localization improves the discovery of qualified complementary partner combinations under heterogeneous capabilities and constraints.

**Mechanism.** Identity, capability, relevance, complementarity, feasibility and commitment perspectives progressively reduce candidate space. Mountain-Echo calling, differential structures, Two-Ways CCC and scoring trees are candidate mechanisms, not mandatory implementations.

**Experiment.** Compare exhaustive qualified search on small instances, capability-only retrieval, joint multi-criteria ranking and sequential multi-perspective localization. Include candidates near partition boundaries and combinations whose individual scores are weak but joint coverage is strong. Test SISL-style boundary compensation separately.

**Measures.** Recall of feasible combinations, precision of qualification, objective regret relative to exhaustive search, search cost, false exclusions and missed complementarities.

**Falsification.** The claimed benefit is unsupported if sequential localization systematically excludes valuable feasible combinations or cannot improve the quality-cost frontier over strong alternatives. The best perspective order may be task dependent.

**Research home.** BUSI-006; RP-005.

## 9. H06 — Structural Contract Qualification

**Prediction.** Explicit, machine-readable cooperation contracts reduce obligation ambiguity and execution deviation for multi-party tasks with meaningful dependencies.

**Mechanism.** Separate proposal, agreement, commitment, contract qualification and execution authorization. An Obligation Graph links responsibilities, deliverables, constraints, dependencies and verification criteria.

**Experiment.** Compare informal task assignment, a strong typed workflow with explicit responsibilities, and generated structural contracts with obligation coverage checks. Introduce incompatible commitments, missing verification responsibilities and resource conflicts.

**Measures.** Uncovered obligations, contradictory commitments, execution deviations, unauthorized activations, contract formation cost and rework. Use independent verification rather than participant self-report alone.

**Falsification.** The predicted benefit fails if contract qualification cannot reduce ambiguity or deviation at acceptable cost. Any unauthorized activation is a conformance failure, even if task quality improves. Technical contracts do not automatically create legal obligations.

**Research home.** BUSI-007; SPEC-003; RP-006.

## 10. H07 — Growing Interaction Protocol Intelligence

**Prediction.** Qualified local interaction method learning reduces long-run interaction cost without degrading shared semantics, interoperability or governance compliance.

**Mechanism.** A stable public protocol skeleton supports independently learnable local methods and explicitly agreed shared extensions. Interaction residuals generate candidates that are qualified, versioned, deployed under authorization and retained or rolled back.

**Experiment.** Compare a fixed protocol, manually optimized reusable interaction templates and a learning protocol-method registry. Introduce repeated tasks, unfamiliar partners and protocol version changes. Test compatibility against peers that do not adopt the extension.

**Measures.** Total interaction cost, semantic equivalence, compatibility failures, learning cost, rollback success and held-out transfer quality.

**Falsification.** Lower message counts alone are insufficient. The claim fails if gains disappear after qualification and maintenance costs, or if learning violates shared semantics, consent or authorization. A local method must not unilaterally redefine public protocol meaning.

**Research home.** BUSI-009; SPEC-004; RP-001.

## 11. H08 — Cooperation Method Learning

**Prediction.** Residual-driven retrieval, adaptation and generation of cooperation methods can reduce repeated contract-to-execution effort while preserving obligation coverage and outcome quality.

**Mechanism.** MET (Method Evolution and Transfer) separates method generation, execution and verification. FIU (Flow Intelligence Unit) provides candidate executable structures and method lineage. Contract-to-Method Residual identifies uncovered or incompatible obligations.

**Experiment.** Compare fixed workflows, reusable manually authored templates and qualified adaptive method generation. Vary contract requirements incrementally and introduce missing capabilities or changed dependencies. Keep execution permissions and domain algorithms fixed.

**Measures.** Method preparation cost, obligation coverage, execution success, adaptation cost, regression rate, reusable method yield and verification cost.

**Falsification.** The claim is unsupported if adaptive methods cannot outperform template reuse in the declared regime or if they introduce uncovered obligations or unacceptable regressions. Successful contract formation is not evidence of successful method execution.

**Research home.** BUSI-008; SPEC-003, SPEC-004; RP-006.

## 12. H09 — Collective Intelligence Production and Inheritance

**Prediction.** Qualified retention and conditional inheritance of collective intelligence increments improve held-out cooperation performance with fixed individual base intelligence.

**Mechanism.** Cooperative episodes yield both task outcomes and learning evidence. Partner, interaction, cooperation, organization and governance increments may be separately qualified and retained. NCII supplies candidate principles for partial, conditional and weak-evidence inheritance; weak evidence must not be promoted to verified capability without further qualification.

**Experiment.** Compare no retention, ordinary episodic memory, structured method retention and conditional cross-organization inheritance. Freeze learning before held-out evaluation. Test transfer to a new partner combination and a changed task distribution. Track provenance and remove disallowed information from inherited assets.

**Measures.** Held-out quality, total cost including learning, reuse success, negative transfer, retained asset yield, qualification cost and recovery after invalidation.

**Falsification.** The hypothesis is unsupported if retained increments fail to improve held-out performance at matched resources or produce unacceptable negative transfer. Memorizing test answers is not collective learning evidence.

**Research home.** BUSI-010; RP-009.

## 13. H10 — Growing Organization Intelligence

**Prediction.** Qualified organizational adaptation improves recovery and sustained performance under changing capabilities, availability and resource constraints compared with fixed organization and strong conventional scheduling baselines.

**Mechanism.** Role assignment, dependency restructuring, resource allocation and governance methods are explicit learnable structures. Local operational methods can evolve within existing authority; shared procedures require appropriate approval; governing authority cannot self-expand.

**Experiment.** Compare fixed organization, conventional dynamic scheduling or failover, and BUSI organization method learning. Perturb specialist availability, workload, interface versions and resource bottlenecks. Keep governing policies and authorization budgets fixed. Include conflicting goals and misleading performance signals.

**Measures.** Recovery time, qualified throughput, role coverage, coordination overhead, governance violations, concentration of critical dependencies and rollback effectiveness.

**Falsification.** The claim fails in the declared regime if adaptive organization does not improve recovery or performance at matched cost, or if improvements depend on unauthorized authority expansion. An organization that optimizes a proxy while degrading actual task outcomes is not a successful result.

**Research home.** BUSI-011, BUSI-012; RP-007, RP-008 and RP-010.

## 14. Integrated experimental matrix

The parent laboratory is [EX-003](../examples/EX-003-Growing-Brain-Unit-Society-Lab.md). Its cumulative treatments are distinct from the specialized RP-001 experiment identifiers.

| Treatment | Added mechanism | Principal contrasts |
|---|---|---|
| E0 | Simple Query / Fixed API | Strong reference workflow |
| E1 | Qualified Handshaking | H02, H03; E1 versus E0 |
| E2 | Persistent Partner Intelligence | H04; E2 versus E1 |
| E3 | Structural Cooperation Contracts | H06; E3 versus E2 |
| E4 | Growing Interaction and Cooperation Methods | H07, H08; E4 versus E3 |
| E5 | Collective Learning and Organization Adaptation | H09, H10; E5 versus E4 |

H01 and H05 require dedicated composition and localization comparisons; the cumulative ladder alone does not identify their causal effects. Likewise E4 and E5 combine multiple mechanisms. Factorial or targeted ablation experiments must separate those mechanisms before assigning causal credit. Use EX-001 for deterministic conformance and EX-002 for cross-domain professional cooperation before attempting the full laboratory.

## 15. Measurement and computational economy

Define a cost ledger for each treatment:

`C_total = C_setup + C_discovery + C_mapping + C_negotiation + C_execution + C_verification + C_learning + C_maintenance + C_recovery`

All terms must use a common cost unit or be reported as a vector. Do not add seconds directly to tokens or monetary units. Report both cumulative cost and marginal cost per qualified completion. Include failed episodes, offline preparation, validation and rollback. If a treatment completes no qualified tasks, its cost per qualified completion is undefined rather than zero.

A simple illustrative reuse model is `C_fixed(N) = N*b` and `C_learning(N) = p + N*(r+u)`, where p is preparation cost, b is baseline episode cost, r is reuse episode cost and u is maintenance cost. A break-even point exists only when `b > r+u`; strict savings require `N > p/(b-r-u)`. This is a conditional analytical result, not measured BUSI performance. Nonstationary costs require an episode-specific ledger.

## 16. Experimental integrity and decision rules

Before evaluation, register the task distribution, baseline implementations, resource ceilings, primary endpoints, minimum practically important effect, quality non-inferiority margin and stopping rules. Choose numerical thresholds and sample sizes from domain requirements and pilot variance, not from observed treatment advantages. The proposed 120-episode schedule in EX-003 is a design seed, not a power calculation.

Use matched task instances and paired comparisons where feasible. Randomize treatment order or use isolated replicas to prevent learned state from contaminating controls. For sequential learning, account for episode dependence using independent runs or cluster-level uncertainty estimates. Report effect sizes, uncertainty intervals, failures and missing data. Address multiple comparisons when testing many endpoints. A statistically inconclusive result is not proof of equivalence or falsification.

For each hypothesis distinguish supported within scope, contradicted within scope, inconclusive and not tested. Require quality and governance gates before claiming economic superiority. Preserve negative results and document any post hoc changes as exploratory. No claim may be upgraded merely because a diagram, specification or demonstration was completed.

## 17. Evidence record and controlled revision

Each experiment should produce a machine-readable record. The following is illustrative and intentionally contains no invented measurements.

```json
{
  "hypothesis_id": "H04",
  "experiment_id": "EXP-H04-001",
  "protocol_version": "0.1.0",
  "status": "planned",
  "evidence_level": "EV1",
  "baseline_ids": ["stateless", "cached-profile"],
  "treatment_id": "growing-partner-profile",
  "dataset_ref": null,
  "implementation_commit": null,
  "preregistered_endpoints": [],
  "resource_budget": null,
  "results": null,
  "qualification_decision": "not-tested",
  "limitations": ["No execution evidence available"]
}
```

Retain raw logs, configuration hashes, random seeds, versioned methods, qualification records and analysis scripts subject to privacy and access restrictions. Record evidence dependencies so that invalidated methods or datasets trigger targeted re-evaluation. MTE (Minimal Threshold Evolution) supports small controlled changes; it is distinct from MET. Neither principle waives verification or authorization.

## 18. Research responsibility and open boundaries

The parent BUSI register owns H01–H10. RP-001 specializes interaction protocol experiments; RP-004 partner learning; RP-005 collective power localization; RP-006 contracts and cooperation methods; RP-007 organization learning; RP-008 governance; RP-009 collective inheritance; RP-010 integrated laboratory design. The initial release includes RP-001, RP-002 (Bidirectional Mountain-Echo and Growing Mutual Intelligence, BME-GMI) and RP-003 (Cross-Language Concept Co-Creation and Growing Bilingual Lexicon, CLCC-GBL). RP-004–010 remain future research directions.

BME-GMI provides complementary research hypotheses for BUSI:H03, BUSI:H04 and BUSI:H09; CLCC-GBL provides an illustrative four-unit society and candidate test designs relevant to BUSI:H03, BUSI:H04, BUSI:H06 and BUSI:H09. These are research links, not changes to primary responsibility or positive test results. Parent identifiers H01–H10 are scoped to BUSI; IHGIP:H1–H7, BME-GMI:BME-H01–H05 and CLCC-GBL:H01–H08 identify separate local hypothesis registers. They are not interchangeable.

Related files: [Guiding Principles](GUIDING-PRINCIPLES.md), [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md), [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), and [Reference Architecture](../papers/BUSI-012-BUSI-Reference-Architecture-and-Research-Outlook.md). Relative references are intended for the assembled repository and require release-time verification.

The broader evolutionary hypothesis remains open: digital intelligence societies may develop increasingly capable interaction and organization structures, but neither their inevitability nor their superiority over centralized systems follows from these proposals. The research objective is to identify the conditions under which qualified collective growth is possible, the mechanisms responsible for it, and the boundaries at which it fails.

> A growing intelligence society should be evaluated not only by what it can do together today, but by what qualified intelligence it can produce, retain and use tomorrow — and by the evidence that distinguishes genuine growth from additional cost or uncontrolled change.
