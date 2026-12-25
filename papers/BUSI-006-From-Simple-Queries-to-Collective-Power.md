# BUSI-006 — From Simple Queries to Collective Power

*Multi-Perspective Cooperation Localization in Growing Societies of Intelligence*

**Research series:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0  
**Research date:** 2026-12-19  
**Status:** Research proposal and candidate architecture; empirical validation pending.

## Abstract

A query ordinarily requests an answer or an action from an already selected intelligence resource. In a society of specialized Brain Units, however, a query may also initiate the discovery of resources, the identification of complementary capabilities, and the construction of a qualified cooperation structure. This paper proposes Collective Power Localization as an intermediate intelligence responsibility between individual capability discovery and executable cooperation. It combines progressive handshaking, directional partner intelligence, cross-system Perspective Mapping, Mountain-Echo calling, multi-perspective sequential differentiation, Two-Ways CCC, and qualified scoring. The objective is not to maximize the number of participating units, but to discover a sufficiently capable, compatible, authorized and economically feasible coalition for a particular problem. The resulting coalition is a candidate cooperation structure, not a guarantee of successful execution. We propose a bottom-up architecture, an illustrative market-pattern research case, and falsifiable hypotheses concerning search quality, coordination cost and repeated cooperation. The broader hypothesis is that collective power can grow through improvements in the relationships and composition methods among intelligence units even when their underlying model parameters remain fixed.

**Keywords:** Collective Power, Brain Unit Society, Cooperation Localization, Mountain-Echo, Perspective Mapping, Differential Trees, Two-Ways CCC, Partner Intelligence, Method Learning.

## 1. From requesting an answer to discovering a cooperation opportunity

A conventional query assumes that a suitable recipient has already been identified. Its principal uncertainty concerns the answer. An open intelligence society introduces another uncertainty: which intelligence resources should participate, in which roles, and through which interfaces?

Consider a researcher asking whether a historical market pattern has predictive value. A pattern-search specialist may retrieve candidate occurrences, but may not be qualified to assess statistical significance. A statistical specialist may evaluate evidence but lack the domain-specific representation needed to identify occurrences. Neither capability alone necessarily satisfies the original objective.

The query can therefore be treated as a seed for a localization process. The process may discover a single sufficient unit, a complementary group, or no qualified solution at all. It should not presume that collaboration is always preferable to independent execution.

The central transition is:

> From asking an intelligence unit for an answer to discovering and qualifying the collective intelligence capable of addressing the problem.

This extends the interaction foundations in [BUSI-004](BUSI-004-Progressive-Handshaking-and-Caller-Side-Mapping.md) and [BUSI-005](BUSI-005-Growing-Partner-Intelligence.md).

## 2. Collective Power as a problem-conditioned capability

We define **Collective Power** as the potential capability of a qualified composition of intelligence units to address a specified objective under explicit constraints. It is relational and problem-conditioned, rather than an intrinsic scalar property of a population.

Six distinctions are useful:

| Category | Meaning |
|---|---|
| Available Intelligence | Resources that exist within the relevant environment. |
| Discoverable Intelligence | Resources that can be located through permitted discovery mechanisms. |
| Qualified Intelligence | Resources supported by sufficient task-relevant evidence. |
| Callable Intelligence | Qualified resources that can be invoked through compatible, authorized interfaces. |
| Composable Intelligence | Callable resources whose roles, outputs and dependencies can be combined. |
| Collective Power | The candidate problem-solving capability of a feasible composition. |

These categories are not irreversible stages. Availability can change, evidence can expire, and a previously composable group can become incompatible. A newly discovered unit may enter directly through a previously qualified profile.

Collective Power must also be distinguished from realized collective performance. The former is a conditional prediction; the latter is measured after execution and verification. A high predicted capability may fail because of hidden dependencies, correlated errors or coordination overhead.

## 3. A query as a structured calling seed

A simple natural-language query may be sufficient to begin interaction, but it is rarely a complete cooperation specification. A caller may progressively construct a seed containing the objective, required roles, input and output types, constraints, evidence requirements, uncertainty and permitted disclosure scope.

A candidate seed is:

```json
{
  "objective_id": "market-pattern-evaluation-001",
  "required_roles": ["pattern_retrieval", "statistical_validation"],
  "perspectives": ["event_sequence", "temporal_geometry", "uncertainty"],
  "constraints": {"max_compute_units": 100, "read_only": true},
  "verification": ["reproducible_occurrences", "held_out_evaluation"],
  "unresolved_requirements": ["appropriate_null_model"],
  "disclosure_scope": "task_metadata_only"
}
```

This is an illustrative representation, not a normative schema. Unresolved requirements should remain explicit rather than being silently filled by the caller. UTN-compatible names may support type alignment, but matching names do not establish semantic equivalence.

## 4. Multi-Perspective Cooperation Localization

![Figure 005 — Multi-Perspective Collective Power Localization](../figures/Fig-005-Multi-Perspective-Collective-Power-Localization.png)

*Figure 005. Candidate progressive localization architecture. The perspectives can be reordered, revisited or jointly evaluated when dependencies require it.*

Inspired by SISL multi-perspective sequential differentiation, we propose six localization perspectives.

| Perspective | Principal question | Candidate mechanism | Output |
|---|---|---|---|
| Identity | Who is this unit? | UTN, registry, provenance checks | Identified candidate |
| Capability | What can it do, and under which conditions? | Capability profiles, Differential Trees, CCC | Capability-qualified candidate |
| Relevance | Does its capability address this problem? | Mountain-Echo, Perspective Calling and Mapping | Task-relevant candidate |
| Complementarity | What does it add to other candidates? | Two-Ways CCC, dependency analysis | Candidate role composition |
| Feasibility | Can the composition operate within constraints? | Scoring Trees, resource and interface checks | Feasible candidate coalition |
| Commitment | Will authorized participants accept the proposed roles? | Negotiation, qualification and verification | Confirmed cooperation candidate |

The ordering is a default computational strategy, not a universal law. Cheap, reliable exclusions should generally precede expensive evaluations. However, a low-cost relevance probe may be preferable to exhaustive capability qualification. Some feasibility conditions may need to be checked at the outset. Complementarity may require joint evaluation rather than independent candidate filtering.

A failed mandatory constraint excludes a candidate from the current composition, not from the society. Uncertain evidence can trigger further exploration or an explicit unresolved state.

## 5. Mountain-Echo as distributed discovery

Mountain-Echo provides a candidate alternative to exhaustive pairwise querying. A calling seed is dispatched through appropriate perspectives; potentially relevant units return structured echoes; the caller groups and evaluates the echoes.

The three responsibilities are Calling, Echoing and Grouping. Calling identifies the relevant search space and disclosure scope. Echoing returns capability evidence, applicability conditions, cost estimates and unresolved residuals. Grouping organizes responses by role, similarity, complementarity or dependency.

A distributed registry or hierarchical index can support selective dispatch. A broadcast to every unit is neither required nor necessarily economical. Echoes are claims to be qualified, not proof of competence. Silence is not evidence of incapability: a unit may be unavailable, undiscoverable or outside the authorized search scope.

The DSMEI contribution is the cross-system interaction mechanism. BUSI adds the responsibility of organizing multiple qualified responses into a problem-conditioned cooperation candidate.

## 6. Caller-side mapping and progressive disclosure

The caller has default responsibility for learning how to express its requirements in the responder's qualified perspectives. The responder publishes its capabilities, interfaces and limitations; both parties verify the interaction. This allocation does not require that all mapping computation physically execute on the caller.

The P0–P5 profiles introduced in BUSI-004 support progressive localization: greeting, basic capability, qualified capability, problem-specific, cooperation and contract profiles. A caller can reuse valid earlier profiles and request only the information required to resolve the current uncertainty.

Mapping residuals must be retained. A statistical validator's notion of an event may differ from a pattern specialist's VIP event representation. A mapping that loses temporal boundaries or introduces selection bias is not qualified merely because both systems accept its syntax.

The system should distinguish semantic compatibility, interface compatibility, authorization and empirical reliability. Each requires different evidence. Selective disclosure also protects private information and avoids unnecessary exposure of internal methods.

## 7. Differential Trees and secondary intelligence structures

Capability discovery can be organized through candidate Differential Trees over role types, domain perspectives, input/output compatibility, resource conditions and evidence quality. Their purpose is to reduce expensive comparisons, not to impose a permanent partition on intelligence.

SISL warns that artificial partitions can distort boundary cases. A specialist near the boundary between two capability classes may be the most useful partner. Secondary indexes, cross-cell candidate links and offline collection of relevant boundary candidates may reduce such omissions. Their usefulness in capability spaces remains a hypothesis requiring evaluation.

A practical architecture separates offline preparation from online localization. Offline work may organize profiles, qualify reusable mappings and maintain indexes. Online work resolves the current objective, retrieves candidates, checks freshness and performs problem-specific comparisons. Maintenance cost must be included in the total cost model.

Hard pruning should be reserved for sufficiently reliable exclusion conditions. Approximate indexes should expose their recall limitations and support fallback search when no adequate composition is found.

## 8. Complementarity through Two-Ways CCC

Two-Ways CCC offers a candidate structural comparison mechanism for identifying shared and directional residual capabilities. At an abstract level, let C(A) and C(B) denote capability descriptions under a common qualified perspective. The shared component is C(A) intersect C(B); the directional residuals are C(A) minus C(B) and C(B) minus C(A).

This set notation is a simplified illustration, not a replacement for the SI CCC formalism. Real capability descriptions may be conditional, uncertain, hierarchical or non-comparable.

Shared capabilities can represent redundant work, useful independent verification, or necessary common ground. Directional residuals can reveal complementary contributions. Neither redundancy nor difference is automatically beneficial. A residual capability must be relevant to the objective, and a shared capability may be valuable when independent verification reduces correlated failure.

For a coalition S and a required role r, let q(r,S) represent the evidence-supported degree of role coverage. A marginal contribution can be represented as:

$$\Delta_r(u\mid S)=q(r,S\cup\{u\})-q(r,S).$$

The contribution of a unit depends on the existing coalition. Dependencies, conflicts and interface conversion costs must be evaluated alongside role coverage. Pairwise complementarity alone cannot establish multi-party feasibility.

## 9. Qualified scoring and coalition selection

A candidate coalition can be represented as a typed graph: nodes identify units and assigned roles; edges identify calls, data dependencies, mappings, verification relationships and resource commitments. A coalition is feasible only if its mandatory constraints are satisfied.

For feasible coalitions, an illustrative selection objective is:

$$J(S)=\widehat V(S)-\lambda\widehat C(S)-\mu\widehat R(S),$$

where V is predicted task value, C is total expected resource cost, and R is an explicitly defined risk or uncertainty penalty. The coefficients express the task owner's preferences and must be calibrated; the quantities must be normalized or expressed in compatible utility units.

A Scoring Tree may organize evidence for role coverage, quality, complementarity, interface compatibility, cost and uncertainty. Hard authorization and safety constraints must not be compensated for by high scores elsewhere. Missing evidence should not be treated as a favorable score. Correlated evidence should not be counted as independent support.

The optimization need not be exact. Greedy role coverage, beam search or constrained optimization can be compared as candidate methods. Complementarity and dependencies may invalidate greedy optimality assumptions. A bounded search should report its budget, unresolved residuals and the fact that the best discovered coalition may not be globally optimal.

## 10. Candidate localization procedure

```text
INPUT: calling seed, permitted discovery scope, resource budget
OUTPUT: qualified coalition candidate, evidence, unresolved residuals

1. Normalize objective and identify mandatory roles and constraints.
2. Retrieve reusable partner profiles and check validity.
3. Dispatch selective Mountain-Echo calls for unresolved roles.
4. Qualify identity, capability and task relevance.
5. Generate candidate role compositions using complementarity.
6. Check mappings, dependencies, permissions and resource feasibility.
7. Rank feasible compositions with uncertainty-aware scoring.
8. Probe unresolved high-value uncertainties within the budget.
9. Request participant confirmation of proposed roles and conditions.
10. Return a candidate cooperation structure or an explicit failure state.
```

Steps can be repeated, reordered or skipped when valid evidence is available. A budget exhaustion outcome must be distinguishable from a demonstrated absence of feasible candidates. The procedure should retain rejected candidates and reasons when permitted, so that later searches can reuse relevant evidence without treating old exclusions as permanent facts.

Participant confirmation at step 9 is not equivalent to a fully negotiated contract. The subsequent negotiation, commitment and contract responsibilities belong to BUSI-007.

## 11. Bottom-up example: market-pattern research cooperation

Consider the MCPMA-2027 research scenario. BU-A owns the question, BU-B specializes in pattern retrieval, and BU-C specializes in statistical validation. A candidate BU-D offers general time-series analysis but lacks qualified support for the required event representation.

BU-A calls for occurrence retrieval and evaluation of predictive evidence. BU-B echoes its three-phase method: VIP event-sequence search, triggering-anchor framing and fine matching. BU-C echoes its ability to design held-out evaluation and uncertainty estimates. BU-D is not selected for the initial composition because its mapping remains unresolved; it may be retained as a fallback candidate.

The following costs are synthetic compute units for illustration only:

| Composition | Retrieval | Validation | Mapping and coordination | Total | Qualification |
|---|---:|---:|---:|---:|---|
| A+B | 35 | 0 | 8 | 43 | Missing independent validation role |
| A+C | 0 | 24 | 7 | 31 | Missing qualified retrieval role |
| A+B+C | 35 | 24 | 14 | 73 | Candidate feasible under budget 100 |
| A+B+C+D | 35 | 24 | 39 | 98 | Additional role benefit unestablished |

The three-unit composition is a reasonable candidate, not an empirical optimum. BU-C must receive occurrence definitions, selection criteria, time boundaries and sufficient provenance to assess leakage and multiple testing. BU-A must not interpret pattern similarity as evidence of profitability. If BU-C cannot verify the data lineage, the coalition must revise its proposed method or report the unresolved evidence gap.

The example demonstrates role composition and qualification, not an investment strategy or a validated market result. Detailed experimental design belongs to EX-002.

## 12. Computational economy and break-even conditions

Let C_base denote the expected end-to-end cost per task for a baseline method at comparable quality. Let C_setup denote the incremental cost of establishing profiles, mappings and reusable cooperation structures, C_run the expected per-task cost after setup, and C_maint(N) the cumulative maintenance and requalification cost over N tasks.

The proposed method is economically preferable when:

$$C_{setup}+NC_{run}+C_{maint}(N)<NC_{base}.$$

If maintenance averages m per task and C_base exceeds C_run+m, the illustrative break-even condition is:

$$N>\frac{C_{setup}}{C_{base}-C_{run}-m}.$$

For example, with setup cost 120, baseline cost 90, reusable run cost 65 and maintenance cost 5 per task, equality occurs at six tasks; strict savings begin at seven. These values are synthetic. If task distributions shift, partner capabilities change or quality deteriorates, the calculation must be revised.

The comparison must include failed calls, discovery, disclosure, mapping, negotiation, execution, verification, index maintenance and recovery. Moving cost from responder to caller is not a society-level saving unless the total decreases or another explicit objective improves.

## 13. From localization experience to method learning

A localization episode can produce more than a coalition. It can produce evidence about useful calling perspectives, effective dispatch paths, reliable mappings, complementary roles and unsuccessful compositions.

Three learning objects should remain distinguishable:

- Partner intelligence: what a particular unit can do under specified conditions.
- Localization method intelligence: how to discover and qualify appropriate compositions.
- Cooperation method intelligence: how an established composition executes a shared objective.

MET separates method generation, execution and verification. A newly proposed localization shortcut should therefore be evaluated before promotion to a reusable method. MTE (Minimal Threshold Evolution) provides a research direction for controlled incremental changes, not an automatic guarantee of improvement. NCII motivates conditional inheritance of qualified evidence across related partners or tasks; transferred evidence must retain provenance and applicability conditions.

The collective power search method itself can become a growing intelligence object. Its improvement should be measured on unseen tasks and changed partner populations, not merely repeated success on the same examples.

## 14. Testable hypotheses and validation design

The principal hypothesis corresponds to BUSI H05, Multi-Perspective Collective Power Localization. Supporting sub-hypotheses are proposed here without introducing competing repository-wide identifiers.

| Candidate hypothesis | Comparison | Measurements and failure conditions |
|---|---|---|
| Selective calling reduces discovery cost | Exhaustive permitted discovery | Total cost and qualified-candidate recall; fails if savings require unacceptable recall loss |
| Sequential differentiation improves search economy | Joint evaluation and fixed-order search | Feasible coalition recall, cost and latency; fails if early pruning systematically loses suitable coalitions |
| Complementarity-aware selection improves role coverage | Independent top-k capability ranking | Mandatory role coverage and verified task quality; fails if coordination outweighs benefit |
| Reusable partner mappings improve repeated localization | Fresh mapping each episode | Total cost, mapping errors and recovery after profile changes; fails if stale reuse offsets gains |

A small deterministic laboratory should first establish known feasible coalitions and ground-truth constraints. Larger experiments can vary the number of units, specialization, overlap, interface mismatch, evidence quality and partner availability. Baselines should include a single sufficiently capable unit, fixed orchestration, exhaustive discovery, and capability-only selection.

Keep base models, tool access, task sets and resource budgets comparable. Record unsuccessful episodes as well as successes. Report uncertainty across tasks and random seeds. Separate predicted coalition quality from verified execution quality. For small instances, exact enumeration can provide a reference optimum; larger instances should report bounded or approximate comparisons.

The repository-wide E0–E5 experiment in EX-003 evaluates broader society growth. This paper's ablations isolate the localization mechanism rather than attributing all society-level gains to it.

## 15. Limits, governance and open residuals

Collective Power Localization does not establish that distributed intelligence is always superior. One-off tasks, tightly coupled operations or sufficiently capable individual units may favor simpler methods. Coordination can amplify error, produce false consensus or create bottlenecks around a dominant caller.

Capability claims may be misleading or stale. Discovery must respect permissions and disclosure boundaries. A unit's technical capability does not imply authority to perform an action. Independent verification may be ineffective when units share the same underlying failure modes. A coalition can also become infeasible after commitment because resources or interfaces change.

Open research includes dynamic role discovery, multi-party complementarity beyond pairwise CCC, uncertainty-aware pruning, cross-partition recall, decentralized coalition formation, adversarial echoes, fair resource allocation and the transfer of localization methods across domains. The system must support refusal, withdrawal, fallback and explicit inability to find a qualified coalition.

## 16. Research responsibilities and outlook

| Research home | Responsibility in this architecture |
|---|---|
| SISL | Multi-perspective differentiation and secondary structures |
| DSMEI | Cross-system calling, echoing and perspective translation |
| BUSI-004/005 | Handshaking, mapping and directional partner knowledge |
| BUSI-007/008 | Negotiation, contracts and executable cooperation |
| MET/FIU | Method qualification and executable flow structures |
| NCII/EFI | Conditional inheritance and open-ended growth |
| RP-001 — IHGIP | Detailed interaction protocol semantics and engineering |
| RP-005 | Specialized Collective Power Localization algorithms and experiments |

This paper fixes the core BUSI research responsibility; it does not specify a complete production discovery system. Related-work verification and detailed comparisons with coalition formation, service discovery, task allocation and multi-agent planning belong to [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md). No claim of historical priority or empirical superiority is made here.

## Conclusion

A simple query can become a seed for discovering, qualifying and composing intelligence resources. The proposed architecture treats collective power as a conditional capability of a feasible cooperation structure, rather than the sum of individual intelligence capacities. Multi-perspective localization, selective calling, qualified mappings and complementarity-aware composition provide candidate mechanisms for making this process computationally tractable.

The deeper research opportunity is to learn how to discover collective power more effectively over time. If verified, such learning would establish a route toward society-level intelligence growth without requiring every participating unit to increase its individual model capacity.

> Collective power is not merely the intelligence that a society possesses. It is the intelligence that the society can discover, qualify, compose and mobilize for a particular problem.

The next paper, [BUSI-007 — Negotiation, Commitment, and Structural Contracts](BUSI-007-Negotiation-Commitment-and-Structural-Contracts.md), examines how a localized cooperation candidate can become a mutually confirmed structural agreement.
