# IHGIP-004 — Multi-Perspective Cooperation Localization

## From Partner Discovery to Qualified Collective Power

**Research program:** Brain Unit Society Intelligence (BUSI)  
**Research relay:** RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Version:** v0.1.0  
**Research date:** 2026-12-19  
**Status:** Candidate architecture and analytical design (EV0–EV1)

## Abstract

Discovering a capable intelligence unit does not establish that it can cooperate effectively with another unit. Cooperation depends on identity, capability, relevance, complementarity, feasibility and commitment, each of which introduces distinct evidence requirements and unresolved residuals. This paper proposes multi-perspective cooperation localization as a progressive computation over candidate cooperation structures rather than a single ranking of individual partners. It combines progressive handshaking, directional perspective mapping, sequential differentiation, Mountain-Echo calling, Two-Ways CCC and uncertainty-aware scoring within a stable but extensible localization skeleton. The proposed computation separates offline intelligence preparation from online selective evaluation, and separates candidate discovery from qualification, authorization and execution. A market-pattern research example illustrates the localization of a three-unit cooperation structure. The research objective is to determine whether such organization can improve qualified cooperation discovery and total computational economy under controlled conditions. No comparative experimental result is claimed.

**Keywords:** cooperation localization, collective power, perspective calling, sequential differentiation, partner intelligence, structural contracts, uncertainty, method learning.

![Multi-Perspective Cooperation Localization](../figures/Fig-005-Multi-Perspective-Cooperation-Localization.png)

*Figure 1. Candidate architecture; the figure is a planned companion asset.*

## 1. The localization problem

A society of intelligence units may contain many independently developed professional capabilities. Their existence does not imply that a caller knows which capabilities are relevant, how to invoke them, or whether several units can jointly satisfy a particular objective. A directory of agents is therefore only a starting point.

Conventional discovery mechanisms can locate endpoints, advertised services or available resources. A scheduler can assign known tasks to known workers. These mechanisms remain valuable baselines. The additional research question is how a system can discover and progressively qualify cooperation structures when the appropriate division of work, semantic interfaces and partner combination are themselves partly unknown.

The distinction matters because the strongest individual specialist may not belong to the strongest feasible team. A less capable specialist may provide a compatible output, independent verification or a complementary method that substantially improves the collective result. Conversely, two individually strong specialists may share a failure mode or require incompatible input representations.

Cooperation localization is therefore defined here as the progressive reduction and transformation of a candidate space of cooperation structures under explicit evidence, resource and governance constraints. It may produce a qualified candidate, several alternatives, a request for further evidence, or a justified conclusion that no suitable structure has yet been found.

## 2. The cooperation structure as a search object

Let a task be represented by a typed objective, required deliverables, constraints, verification criteria and context. Let a candidate cooperation structure be represented as:

```text
K = (U, Roles, Links, Mappings, Obligations, Resources, Evidence, Residuals)
```

Here U denotes participating units. Roles identify candidate responsibilities; Links identify information and execution dependencies; Mappings identify semantic adapters; Obligations describe candidate deliverables and verification responsibilities. Resources capture cost, capacity and time limits. Evidence and Residuals preserve what is supported and what remains unresolved.

At localization time these objects are provisional. A candidate obligation is not a commitment, and a candidate mapping is not a qualified adapter. A structure can be modified without replacing every participating unit. This enables search over structural deltas: replacing a validator, changing a mapping, splitting a role or revising a dependency.

A useful distinction is between a unit candidate and a cooperation candidate. The first is a potential participant; the second is a possible organization of participants and their responsibilities. The second has properties that cannot generally be inferred from a list of individual scores.

The proposed progression is available capability, discoverable capability, qualified capability, callable capability, composable capability and qualified collective power. These are candidate distinctions, not mandatory states of a universal linear machine.

## 3. Six localization perspectives

The shared BUSI vocabulary defines six complementary perspectives. Each asks a different question and generates a different type of intermediate evidence.

| Perspective | Question | Candidate output | Example exclusion or residual |
|---|---|---|---|
| Identity | Which unit is being considered? | Resolved identity and provenance | Ambiguous identity or unverified issuer |
| Capability | What can it do under stated conditions? | Capability qualification record | Unsupported capability claim |
| Relevance | Does its capability address this objective? | Task-to-capability mapping | Semantic mismatch or incomplete coverage |
| Complementarity | What does it add to the cooperation structure? | Coverage and interaction delta | Redundant contribution or correlated failure |
| Feasibility | Can the structure operate within constraints? | Resource and dependency assessment | Incompatible interface, budget or timing |
| Commitment | Will authorized parties accept defined responsibilities? | Negotiation and commitment readiness record | Refusal, missing authority or unresolved terms |

Identity may use UTN (Universal Type and Name) together with issuer and version information. Capability may use differential-tree localization and CCC-based comparison. Relevance may use Mountain-Echo calling. Complementarity may use Two-Ways CCC and explicit dependency analysis. Feasibility may use scoring trees with uncertainty. Commitment may use negotiation and qualification primitives.

These associations are candidate engineering choices, not exclusive assignments of algorithms to perspectives. A perspective is an intelligence responsibility; its implementation can evolve independently.

## 4. Multi-perspective sequential differentiation

A joint evaluation of every possible team against every perspective may be expensive. Sequential differentiation proposes to organize the search so that inexpensive and informative comparisons reduce the candidate space before costly evaluations.

For a candidate set C and perspective p, define a differentiation operation D_p(C, context) that returns retained candidates, deferred candidates, excluded candidates, evidence and residuals. Deferred candidates are not silently discarded. They remain available for re-evaluation if constraints change or evidence becomes available.

The stable skeleton defines the responsibilities of the six perspectives and the meaning of their outputs. A local method chooses the ordering, thresholds, indexes and comparison algorithms. A common initial ordering is identity, capability, relevance, complementarity, feasibility and commitment. However, a known resource constraint may justify an earlier feasibility check, while a trusted cached identity record may allow identity resolution to be reused.

Sequential evaluation is not guaranteed to preserve the best joint solution. Complementarity can emerge only after combining candidates; premature individual pruning can remove a useful participant. The design therefore retains a protected frontier of uncertain candidates, permits backtracking and periodically compares sequential results with joint evaluation on small instances.

This is a direct research interface with the SISL idea of multi-perspective sequential differentiation: the primary cooperation objective is supported by independently organized secondary localization structures. The transfer is conceptual and requires domain-specific qualification.

## 5. Perspective calling and Mountain-Echo

A caller should express not only a task description but also the perspective under which responses are sought. For example, a request for a pattern-matching method differs from a request for an independent statistical validation method, even if both refer to the same market curve.

A calling driver may contain the objective, perspective identifier, required output type, eligibility constraints, budget, evidence requirements and stopping policy. A responder can return an echo describing a candidate capability, supported conditions, evidence references, uncertainty and a refusal or residual where appropriate.

Grouping echoes by compatible roles, evidence or method families can reduce repeated comparisons. Group-level exclusion is permissible only when its justification applies to the members under consideration. A representative echo is not sufficient evidence that every member of a group is qualified.

The DSMEI interface supplies the research direction of cross-system perspective translation. The caller bears default responsibility for learning how to use the responder's published perspective. This does not prescribe physical placement: an adapter may run at the caller, responder or shared infrastructure when justified by economics, permissions and maintenance.

Directional mapping must preserve residuals. A successful translation of a request does not prove that the returned evidence can be interpreted correctly in the opposite direction. A separate return mapping may be necessary.

## 6. Complementarity and Two-Ways CCC

Complementarity concerns the additional contribution of a participant to a candidate cooperation structure. A comparison between required responsibilities and available capabilities can identify supported overlap, missing coverage and additional capabilities. A reverse comparison can reveal unnecessary work, assumptions or incompatibilities that are not visible in the first direction.

Two-Ways CCC is proposed as a structural comparison interface for these tasks. This paper does not redefine the canonical SI meaning of CCC or assert that a particular implementation computes semantic equivalence.

For a task with obligations O and candidate team K, define a coverage relation cover(K, o) with evidence and conditions for each obligation o. The residual set contains obligations not yet adequately covered. A proposed participant may reduce that residual set, introduce new dependencies, or both.

A simple illustrative marginal score is:

```text
Delta(u | K) = benefit(K + u) - benefit(K)
               - additional coordination cost
               - additional risk penalty
```

The benefit function must be specified for the task. It may include coverage, independence of verification, quality or latency. The score is not necessarily additive or monotone. Adding a participant may reduce total value, and a pair of participants may have value that neither has alone.

Overlap is not always waste. Independent verification, redundancy for recovery and alternative methods can be intentionally retained. Apparent independence must itself be evaluated: two validators using the same training data, implementation or assumptions may share errors.

## 7. Feasibility and scoring trees with uncertainty

A candidate structure should satisfy hard constraints before a soft score is used to choose among alternatives. Authorization, required obligations, interface compatibility and non-negotiable resource limits are examples of hard constraints. A high predicted quality score cannot compensate for their violation.

For candidates that remain eligible, a scoring tree can organize quality, resource economy, latency, reliability, complementarity and recoverability. Each leaf should identify its metric, evidence source, uncertainty, applicable context and version. Internal nodes specify aggregation rules. Missing evidence is represented explicitly rather than silently converted to a favorable score.

For illustration, if normalized leaf estimates are represented by intervals [l_i, u_i] and nonnegative weights sum to one, a weighted sum has the conservative interval [sum(w_i l_i), sum(w_i u_i)] provided the leaf bounds are valid. This interval is not a statistical confidence interval unless the underlying evidence supports that interpretation. Correlated errors and uncertain weights require separate treatment.

When two candidate intervals overlap, the system may collect more evidence, retain both candidates or apply a documented decision rule. A robust preference based on non-overlapping bounds is one possible policy, not a universal requirement.

Learnable weights and perspective ordering are candidate method-learning objects. Their training and qualification must be separated from held-out evaluation. Governance constraints cannot be relaxed merely because a learned score favors a candidate.

## 8. Offline preparation and online localization

Offline preparation can organize capability registries, typed perspective dictionaries, differential trees, qualified mapping assets, historical cooperation evidence and reverse dependency indexes. These structures can be reused across tasks when their validity conditions hold.

Online localization begins with a task-specific objective and retrieves a relevant subset of candidates. It selects perspectives, issues scoped calls, evaluates echoes, composes candidate structures and requests further evidence only when useful. Negotiation follows when a sufficiently promising structure has been localized.

After execution, verified experience can update partner intelligence, localization methods and cooperation methods. A profile change should invalidate affected dependencies rather than every historical asset indiscriminately. Unaffected assets remain reusable only when the dependency analysis is adequate.

The proposed separation is motivated by computational economy, not by a claim that offline computation is free. Preparation, storage, refresh, verification and recovery all belong in the total cost accounting.

## 9. Candidate localization procedure

```text
localize(task, registry, policy, budget):
    frontier = retrieve_candidates(task, registry)
    deferred = []
    evidence = []
    for perspective in choose_order(task, policy):
        if budget.exhausted():
            return incomplete(frontier, deferred, evidence)
        frontier, waiting, excluded, records = differentiate(
            frontier, perspective, task, budget)
        deferred.extend(waiting)
        evidence.extend(records)
        if perspective == complementarity:
            frontier = compose_and_compare(frontier, task, budget)
        if not frontier:
            frontier = reconsider_eligible(deferred, task, budget)
        if not frontier:
            return unresolved(evidence)
    return qualified_candidates_or_residuals(frontier, evidence)
```

This pseudocode is a conceptual interface, not an executable implementation. Composition may be invoked earlier or repeatedly. Every differentiation operation should record why a candidate was retained, deferred or excluded. Budget exhaustion must not be represented as proof that no suitable cooperation exists.

A successful localization output is an input to negotiation, not permission to execute. Commitment records, structural contracts, method generation, qualification and authorization remain separate responsibilities, developed in IHGIP-005 and IHGIP-006.

## 10. Bottom-up example: market-pattern research cooperation

Consider a synthetic research task inspired by MCPMA-2027. BU-A coordinates a market-pattern research question; BU-B provides pattern matching; BU-C provides independent statistical and result validation. An optional BU-D provides an alternative matching service. The objective is to identify candidate pattern occurrences and produce a qualified validation report, not to recommend trades or establish predictive performance.

Identity localization resolves the participants and their interface versions. Capability localization identifies BU-B's advertised VIP event sequence search, triggering-anchor framing and fine matching, and BU-C's advertised validation methods. Relevance localization determines whether their supported data and output representations match the research question.

Complementarity localization identifies that matching alone does not satisfy the independent validation obligation. BU-C may fill this residual, subject to independence and method qualification. BU-D may be retained as an alternative when BU-B is unavailable or its mapping is incompatible.

Feasibility localization checks chronological data partitions, index conventions, compute budget, output schema and availability. A mapping from inclusive to half-open intervals is an example of a small but consequential semantic adapter. Commitment localization requests explicit agreement on deliverables, responsibilities and resource limits.

A candidate structure contains four obligations: BU-A freezes the research request; BU-B produces occurrence records; BU-C validates those records against the agreed criteria; BU-A integrates the results. The corresponding dependency graph is provisional until commitments and a qualified contract are established.

If BU-C cannot provide adequate validation, the system must preserve that residual. It may report matching results as unvalidated, request an alternative validator or stop according to the agreed policy. It must not relabel an incomplete cooperation as verified.

## 11. Computational economy and search trade-offs

Let n_j denote the number of candidates evaluated at perspective j, and c_j the average evaluation cost. A simplified sequential localization cost is:

```text
C_seq = F + sum(n_j * c_j) + C_compose + C_recover + C_maintain
```

F is preparation cost attributable to the workload. Composition, recovery and maintenance are explicitly included. A joint baseline should account for its own indexes, caching and optimization rather than be assumed to perform exhaustive enumeration.

For an illustrative calculation, suppose 100 candidates face a cheap test costing one unit and a costly test costing ten units. If the cheap test retains 20 candidates, sequential evaluation costs 100 + 200 = 300 units, versus 1,100 units when both tests are applied to all candidates. This excludes preparation, composition and recovery. The saving is meaningful only if the cheap test does not eliminate necessary candidates and both methods meet the same quality requirements.

In real cooperation search, candidate counts can increase during composition. A team search may be combinatorial even after individual filtering. The research should compare beam search, bounded composition, joint optimization and learned ordering under matched resource budgets. No complexity improvement is asserted without assumptions about the candidate structure and pruning behavior.

## 12. Learning the localization method

The localization process itself produces evidence: useful and redundant calls, incorrect exclusions, mapping failures, unresolved obligations, negotiation failures and successful compositions. These records support three distinct learning objects: partner intelligence, localization method intelligence and cooperation method intelligence.

A candidate method update might reorder perspectives, introduce a specialized filter, reuse a qualified mapping or retain a previously successful team template. The update should be evaluated against the current method using matched tasks and constraints. It should be retained only after qualification and appropriate authorization.

MET separates method generation, execution and verification. MTE (Minimal Threshold Evolution) motivates investigating small, controlled changes with measurable effects rather than unqualified wholesale replacement. NCII motivates conditional inheritance of evidence; FIU provides a candidate interface for reusable execution structures. These connections are research interfaces, not evidence that the combined architecture is already implemented.

The stable public localization skeleton should remain interpretable while local methods evolve. A change to shared perspective semantics requires explicit compatibility evaluation and agreement, rather than unilateral deployment.

## 13. Comparative validation and falsification

The primary IHGIP hypothesis is H3: multi-perspective sequential localization may improve qualified partner and cooperation-structure selection under matched constraints. H1, H2 and H5 provide supporting hypotheses concerning disclosure economy, mapping responsibility and partner intelligence reuse. H3 is related to BUSI H05 but retains its own relay-specific identifier.

Compare an optimized fixed API or workflow baseline, dynamic capability discovery with scheduling, joint multi-perspective evaluation, sequential differentiation without reuse, and sequential differentiation with qualified reuse and controlled method learning. The baselines must receive equivalent task information and access to permitted tools.

Measure qualified obligation coverage, task success, false exclusions, false qualifications, candidate recall on small enumerable instances, total cost, interaction rounds, latency, recovery cost and uncertainty calibration where meaningful. Include one-off tasks, repeated tasks, stale profiles, unavailable specialists, incompatible mappings, correlated failures and adversarial capability claims.

Hold base models and tool capabilities fixed when isolating interaction intelligence. Separate development and held-out tasks. Report failed and incomplete runs, not only successful cooperation. An ablation should remove each perspective or reuse mechanism where doing so is safe in a sandbox; mandatory authorization checks must remain enforced.

The hypothesis is weakened or rejected for a tested setting if sequential localization loses necessary cooperation structures, fails to improve quality or economy relative to a strong baseline, or introduces unacceptable coordination or verification costs. Negative results can identify where joint evaluation or simpler fixed workflows are preferable.

## 14. Open residuals and research interfaces

Open questions include how to choose perspective ordering, how to estimate the value of additional evidence, how to preserve complementary candidates during pruning, how to represent correlated failures, and how to transfer qualified localization methods across domains. Multi-party negotiation and recursively composed organizations introduce further complexity.

The IHGIP research residuals OR-003 (multi-party and staged negotiation) and OR-006 (local method learning and transfer) are particularly relevant. Parent BUSI OR-005 and OR-006 address multi-perspective ordering and complementarity. These identifiers belong to different research namespaces.

Related work should compare service discovery, contract-net approaches, multi-agent task allocation, coalition formation, constraint optimization, learned coordination and existing agent interaction standards. Formal literature verification and comparative experiments remain outstanding. No novelty priority is claimed.

## 15. Conclusion

Cooperation localization is proposed as an intelligence function that progressively discovers, differentiates, composes and qualifies candidate cooperation structures. The six perspectives provide a shared semantic skeleton; independently growing localization methods determine how that skeleton is used in specific contexts. The central research opportunity is to make the discovery of collective power itself a learnable intelligence object, while retaining explicit evidence, uncertainty, computational cost and governance boundaries.

> Collective power is not merely the sum of available intelligence. It depends on the ability to localize, qualify and compose complementary intelligence under shared constraints.

## Related research assets

- [IHGIP-003 — Progressive Handshaking and Intelligence Disclosure](IHGIP-003-Progressive-Handshaking-and-Intelligence-Disclosure.md)
- [IHGIP-005 — Negotiation, Commitment and Structural Contracts](IHGIP-005-Negotiation-Commitment-and-Structural-Contracts.md)
- [IHGIP-006 — From Structural Contracts to Executable Cooperation](IHGIP-006-From-Structural-Contracts-to-Executable-Cooperation.md)
- [EX-003 — Market Pattern Research Cooperation Lab](../examples/EX-003-Market-Pattern-Research-Cooperation-Lab.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [BUSI Research Map](../../../RESEARCH-MAP.md)

*Release note: planned companion links require final repository verification. All examples and numerical calculations are illustrative; no completed implementation or comparative experiment is reported.*
