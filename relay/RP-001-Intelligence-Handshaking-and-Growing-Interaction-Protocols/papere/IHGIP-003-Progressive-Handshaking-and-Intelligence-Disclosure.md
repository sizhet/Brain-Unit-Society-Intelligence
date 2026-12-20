# IHGIP-003 — Progressive Handshaking and Intelligence Disclosure

## From Offline Capability Preparation to Online Selective Disclosure and Growing Partner Intelligence

**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** 0.1.0  
**Parent research:** Brain Unit Society Intelligence (BUSI)  
**Research relay:** RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Evidence status:** EV0–EV1 — conceptual proposal and analytical engineering design

## Abstract

Independent Brain Units cannot be expected to possess identical professional vocabularies, capability representations, execution interfaces, or qualification criteria. A simple query may therefore conceal substantial costs of mutual understanding. This paper proposes progressive digital handshaking as a structured mechanism for discovering and selectively disclosing the intelligence needed for qualified interaction. Six candidate disclosure profiles, P0–P5, organize the progression from identity and availability to confirmed cooperation commitments. The profiles are neither mandatory sequential messages nor security clearance levels. They are semantic views that can be prepared offline, selectively retrieved online, and reused subject to evidence, authorization, context, and version constraints. Caller-side perspective mapping is proposed as a default responsibility rather than a mandatory deployment location. The resulting directional partner intelligence may grow independently of the underlying professional intelligence of either participant. We formulate a cost model, an invalidation mechanism, a minimal engineering workflow, and falsifiable hypotheses. The proposed benefits remain conditional and require controlled comparison with optimized discovery, caching, and adapter baselines.

**Keywords:** progressive handshaking; intelligence disclosure; partner intelligence; perspective mapping; structural intelligence; Mountain-Echo; method learning; computational economy.

![Progressive handshaking and disclosure](../figures/Fig-004-Progressive-Handshaking-and-Disclosure.png)

*Figure 4. Planned illustration of the six disclosure profiles, offline preparation, online selection, and qualified reuse.*

## 1. The problem of mutual understanding

Connectivity does not imply that one Brain Unit knows how to use another. A network endpoint can be reachable while its professional capability is irrelevant, its output semantics are incompatible, or its execution conditions are unsatisfied. In a heterogeneous intelligence society, these mismatches may recur even when each unit is individually competent.

A caller may repeatedly describe its problem in its own language and ask the responder to infer the intended perspective. The responder may repeatedly translate, clarify, and reject unsuitable requests. Such a design hides the cost of interaction within apparently successful calls. It also leaves little reusable evidence about why particular interactions succeeded or failed.

The proposed alternative treats mutual understanding as an explicit intelligence production responsibility. The responder publishes qualified descriptions of what it can do. The caller learns how to use those capabilities. Both sides verify the interaction. This principle does not require that all semantic work occur on the caller's machine; it requires that responsibility for a valid invocation be explicit.

Progressive handshaking should not become a bureaucratic prerequisite for every operation. An already qualified, authorized, version-compatible invocation may reuse prior knowledge and bypass discovery. The research question is whether selective preparation and reuse can improve the economics and reliability of heterogeneous cooperation.

## 2. Three distinct intelligence objects

| Object | Primary responsibility | Typical contents |
|---|---|---|
| Published Capability Profile | Responder or delegated publisher | Capability claims, interface versions, evidence, conditions |
| Caller-Side Perspective Mapping | Caller or qualified mapping service | Directional translation, applicability, residuals, validation |
| Growing Partner Intelligence | A particular observer or authorized shared repository | Qualified knowledge, interaction experience, reusable mappings and methods |

A published profile is not equivalent to a verified capability. A mapping is not equivalent to a proof of semantic equivalence. Partner intelligence is not equivalent to trust, authority, or an unrestricted copy of another unit's internal state.

Partner intelligence is directional: A's knowledge of B may differ substantially from B's knowledge of A. Its usefulness depends on the task family, evidence, version, and conditions under which it was acquired. A successful interaction can strengthen a specific mapping without establishing global competence.

## 3. Six progressive disclosure profiles

| Profile | Canonical name | Semantic responsibility | Example |
|---|---|---|---|
| P0 | Greeting Profile | Identity, availability, interaction intent | A service is reachable and accepts discovery requests |
| P1 | Basic Capability Profile | Capability types, interfaces, supported perspectives | A numerical specialist supports peak detection |
| P2 | Qualified Capability Profile | Evidence, conditions, versions and limitations | A tested method supports finite sampled sequences |
| P3 | Problem-Specific Profile | Relevant methods, semantics and uncertainty for a particular task | Index origin, plateau policy, missing-value handling |
| P4 | Cooperation Profile | Roles, dependencies, resources and candidate deliverables | A specialist can produce occurrence records within a budget |
| P5 | Contract Profile | Confirmed commitments, contract references, verification and revision conditions | A versioned commitment references a qualified contract |

P0–P5 are profile categories, not a maturity scale. A unit may retrieve P2 without exchanging P0 in the same conversation if identity and authorization are already established. P3 may be assembled from several P2 records. P4 may involve several partners. P5 must reference actual commitment and contract records; a draft or an acceptance message alone is insufficient.

A higher profile does not imply unrestricted access to lower-level records or internal implementation details. Every disclosure is scoped by its own authorization policy. A P5 profile may expose only a contract reference and the obligations relevant to the recipient.

## 4. Offline preparation and online selection

Offline preparation can organize relatively stable knowledge before a particular request arrives. Candidate assets include capability descriptors, UTN (Universal Type and Name) identifiers, perspective dictionaries, interface schemas, qualified examples, known counterexamples, version dependencies, and reusable mappings. The responder need not reveal proprietary algorithms to publish a usable interface and its limitations.

Differential trees may organize capabilities by type, perspective, and discriminating conditions. A secondary structure may index evidence, dependencies, or exceptions. These structures are candidate accelerators, not required implementations. A simple indexed registry is an appropriate initial baseline.

Online selection begins with the caller's task and its unresolved questions. It retrieves only the profile fields necessary to decide the next action. A broad discovery request may need P0 and P1; a specialized invocation may require P2 and P3; a multi-party cooperation proposal may require P4. P5 becomes relevant only when actual commitments and contracts exist.

The online process should distinguish missing information from negative evidence. An undisclosed capability is not necessarily absent. A refusal to disclose may reflect confidentiality, cost, or policy rather than incompetence. Search procedures must preserve these distinctions.

Offline work is not free. Preparation, indexing, validation, storage, and updates must be included in the total cost comparison. Moving computation offline improves latency only when the cost and reuse conditions justify it.

## 5. A selective disclosure decision model

Let q denote the current task, K the caller's existing partner knowledge, and D the set of permitted candidate disclosure fields. For a candidate subset d of D, define a provisional decision objective:

```text
choose d to maximize:
  expected reduction in decision uncertainty
  - weighted retrieval and processing cost
  - weighted disclosure risk
subject to:
  authorization, purpose, freshness, and minimum evidence requirements
```

This is a design objective, not a validated scoring algorithm. The uncertainty reduction may be estimated using prior outcomes, a scoring tree, or deterministic qualification rules. Hard authorization constraints must not be traded against predicted utility. A cheap disclosure that violates policy is not a valid option.

The stopping rule is decision-oriented: stop when the next action is sufficiently qualified, when no permitted disclosure can resolve the remaining uncertainty, or when the interaction budget is exhausted. An unresolved decision must remain unresolved rather than being converted into a confident guess.

A practical MVP can use fixed required fields and explicit missing-field requests. Learnable field ordering and adaptive stopping should be evaluated only after this deterministic baseline is established.

## 6. Caller-side perspective mapping

A directional mapping may be represented as:

```text
M(p_A, p_B, x_A, c) -> (x_B, residual, evidence, conditions)
```

Here p_A and p_B are the caller and responder perspectives, x_A is the caller's representation, x_B is the translated representation, and c contains task context. The residual records unresolved differences. Evidence and conditions describe the mapping's qualification scope.

The return mapping is a separate object. A translation of an input does not establish that the output can be interpreted correctly in the caller's perspective. Two-Ways CCC may help identify shared and differing structural content, but it does not by itself prove semantic equivalence or preserve every relevant distinction.

For example, a caller may represent a peak by a one-based event index while a responder uses zero-based sample indices. A deterministic offset can resolve that difference. If the caller's peak definition includes plateaus and the responder's excludes them, a simple offset is insufficient. The semantic residual must be exposed, resolved by an appropriate method, or used to reject the invocation.

Caller-side responsibility can be implemented through a local adapter, a responder-provided adapter, a shared mapping service, or a learned translation component. Compare these alternatives using total cost, correctness, maintenance, and failure recovery rather than assuming one physical placement is always optimal.

## 7. Profile representation and qualification

The following JSON illustrates a candidate P2 record. It is deliberately a declared, unverified record rather than fabricated qualification evidence.

```json
{
  "profile_id": "BU-B-P2-001",
  "profile_type": "P2",
  "subject_id": "BU-B",
  "profile_version": "0.1.0",
  "capability_id": "peak-detection",
  "interface_version": "1.0.0",
  "perspectives": ["sample-index", "local-maximum"],
  "conditions": ["finite-numeric-sequence"],
  "limitations": ["plateau-policy-must-be-specified"],
  "qualification_status": "unverified",
  "evidence_refs": [],
  "authorization_refs": [],
  "dependency_refs": ["peak-interface@1.0.0"]
}
```

The P2 category identifies the intended semantic role of the record, not proof that qualification has occurred. A consumer must check qualification status, evidence provenance, applicable conditions, freshness, and authorization. Empty evidence and authorization references cannot be interpreted as approval.

A production representation should distinguish issuer, subject, recipient scope, issuance time, expiry, revocation status, and integrity protection. The detailed schema belongs to SPEC-002. The example above is not a normative wire format or an implemented security protocol.

## 8. Growing partner intelligence and selective inheritance

After a verified interaction, the caller may retain a qualified increment: a useful capability reference, a mapping, a known limitation, a successful calling path, or evidence that a particular cooperation method is unsuitable.

The increment should record its source, applicable task family, dependency versions, qualification conditions, and permitted reuse scope. Retention itself requires authorization where data or contractual restrictions apply. Raw conversation history is not automatically a reusable intelligence asset.

Node CCC Intelligence Inheritance (NCII) provides a research direction for conditional and partial inheritance. A mapping qualified for one version may seed a candidate mapping for a nearby version, but similarity is weak evidence rather than automatic qualification. A local change can preserve unaffected knowledge while invalidating the affected branch.

This selective inheritance may be economically important. Relearning an entire partner relationship after a small interface change wastes prior intelligence; blindly reusing it risks systematic errors. The proposed compromise is dependency-aware local requalification.

## 9. Versioning, invalidation and recovery

A reverse dependency index can connect profile fields and interface versions to mappings, calling methods, and active cooperation records. When a dependency changes, the system identifies affected assets and marks them for requalification.

A candidate lifecycle is declared, candidate, qualified, stale, invalidated, and retired. These states concern the qualification of a particular asset under stated conditions. They do not describe the general intelligence or moral trustworthiness of its owner.

Consider an index convention change. A version update invalidates mappings that depend on the old convention, but need not invalidate unrelated statistical methods. An active contract may require suspension, renegotiation, or a qualified adapter depending on its revision rules. A profile update cannot unilaterally alter an existing commitment.

Revocation and authorization changes require particular care: a previously valid cached profile does not grant continuing access after permission has been withdrawn. A disconnected caller may need to fail closed for consequential actions when freshness cannot be established.

## 10. Computational economy

For N comparable interactions, let B be the average cost of a strong non-growing baseline, F the initial preparation cost, R the average recurring cost of the proposed approach, and U(N) the cumulative learning, maintenance, verification, and recovery overhead.

$$
C_b(N)=NB,\qquad C_g(N)=F+NR+U(N).
$$

The proposed method is cheaper only when F + NR + U(N) < NB at comparable task quality and constraints. If U(N)=Nu, a positive recurring advantage requires B > R+u. The break-even point is N=F/(B-R-u).

For illustrative values F=30, B=12, R=7, and u=1, equality occurs at N=7.5. The growing approach is cheaper from the eighth integer interaction onward. These are invented cost units for analytical illustration, not measurements.

The baseline must include ordinary caching and optimized adapters where appropriate. Otherwise the comparison may merely rediscover the benefit of caching. Measure caller and responder costs separately as well as jointly. A reduction in responder translation cost that is outweighed by caller overhead is not a system-level economic advantage.

Under high partner turnover, rapidly changing interfaces, or one-off tasks, preparation and invalidation may dominate. Negative results are meaningful evidence about the applicability boundary.

## 11. Bottom-up example: numerical research cooperation

Brain Unit A coordinates a numerical research task. Brain Unit B offers peak detection. A retrieves P1 to identify the service and P2 to examine the supported sequence conditions. A then requests P3 fields for index origin, plateau treatment, and missing-value policy.

A constructs a candidate directional mapping, tests it on a small deterministic fixture, and records the residual concerning plateaus. If the residual cannot be resolved, A either narrows the task to strict peaks with explicit agreement or selects another service. It does not silently redefine the research question.

For repeated qualified calls, A reuses the mapping while checking its dependencies. If a larger cooperation task requires deliverables and resource commitments, P4 describes the candidate roles and constraints. Negotiation, commitment, and contract formation then follow their own rules; P5 references the resulting records only after the required confirmations.

A successful execution produces a result and verification evidence. The verified mapping may be retained as a scoped partner intelligence increment. A later interface change triggers local requalification.

This example requires no autonomous model training. A deterministic registry, two adapters, a small fixture suite, and a versioned evidence store are sufficient to test the initial architecture.

## 12. Security, governance and disclosure boundaries

A capability claim may be mistaken, stale, exaggerated, or malicious. Treat external profile content as data, not executable instructions. Validate schemas and evidence references, restrict tool access, and separate discovery from execution authorization.

Apply purpose limitation and data minimization. A caller need not disclose its complete problem, private dataset, or internal reasoning to discover whether a partner supports a particular operation. A responder may provide a limited capability description or decline a request. Repeated disclosure requests should not circumvent access controls.

Profile integrity does not establish factual truth. Authentication identifies an issuer; qualification evaluates a claim under specified conditions; authorization permits an action. These are distinct responsibilities. Contract formation and learning must not expand authority without explicit approval.

Shared partner intelligence can introduce concentration and propagation risks. A common registry may reduce duplicate work but can also spread stale or incorrect claims. Provenance, local verification, revocation, and bounded inheritance are therefore essential design requirements.

## 13. Testable hypotheses and experimental design

This paper primarily supports IHGIP H1 (progressive disclosure economy), H2 (caller-side mapping economy), and H5 (partner intelligence reuse), with dependencies on H3 and H7. These identifiers are local to IHGIP and must not be confused with BUSI H01–H10.

Compare an optimized fixed API with cached adapters, standardized discovery and task interaction, progressive disclosure without persistent partner learning, and progressive disclosure with qualified reuse. Include an ablation that changes mapping responsibility while holding the mapping algorithm constant. The full EX-004 treatment sequence additionally evaluates structural contracts and qualified protocol method learning.

Hold base models, tools, task distribution, permissions, and verification standards constant. Use repeated task families and held-out variants. Introduce controlled perturbations in interface version, semantic convention, partner availability, and evidence freshness. Record preparation cost, online latency, total computation, disclosure volume, incorrect calls, unresolved residuals, verified task success, and recovery cost.

H1 is weakened if selective disclosure does not improve total cost or reliability relative to strong discovery baselines. H2 is weakened if caller-side responsibility merely shifts or increases costs. H5 is weakened if retained knowledge produces no net benefit after maintenance or causes unacceptable stale-mapping failures. Predefine quality tolerances and report uncertainty across independent trials.

## 14. Open residuals and cross-research interfaces

Important unresolved questions include adaptive disclosure ordering, semantic equivalence testing, evidence credibility, privacy-preserving capability discovery, multi-party disclosure, mapping transfer, and the economics of dependency-aware invalidation.

DSMEI supplies the cross-system Mountain-Echo and perspective translation research interface. SISL supplies candidate secondary structures and multi-perspective sequential differentiation. MET (Method Evolution and Transfer) separates method generation, execution, and verification. MTE (Minimal Threshold Evolution) motivates controlled incremental changes, not unrestricted protocol mutation. NCII supplies conditional inheritance questions. These are conceptual interfaces; integration is not claimed to have been implemented.

Within IHGIP, this paper supplies the disclosure and partner-knowledge foundation for cooperation localization in IHGIP-004, negotiation in IHGIP-005, and protocol learning in IHGIP-007. SPEC-002 will formalize the candidate profile interface. EX-001 and EX-004 provide planned validation entry points.

## 15. Conclusion

Progressive handshaking is proposed as a means of converting repeated mutual-understanding work into explicit, qualified, and reusable intelligence assets. Its purpose is not to maximize disclosure or impose a universal negotiation sequence. Its purpose is to make the information needed for a particular interaction available at an appropriate cost, scope, and level of qualification.

> Offline intelligence preparation, online selective disclosure, and growing partner intelligence reuse.

The central research opportunity is to separate the growth of professional intelligence from the growth of knowledge about how to interact with it. Whether this separation yields reliable computational advantages remains an empirical question. Stable shared semantics, selective inheritance, and explicit residuals provide a candidate engineering foundation for investigating that question.

## Related repository assets

- [IHGIP abstract](../ABSTRACT.md)
- [IHGIP-002 — Interaction Primitives](IHGIP-002-Brain-Unit-Society-Interaction-Primitives.md)
- [IHGIP-004 — Cooperation Localization](IHGIP-004-Multi-Perspective-Cooperation-Localization.md)
- [SPEC-002 — Progressive Digital Handshaking Profile](../specs/SPEC-002-Progressive-Digital-Handshaking-Profile.md)
- [EX-004 — Growing Protocol and Partner Intelligence Lab](../examples/EX-004-Growing-Protocol-and-Partner-Intelligence-Lab.md)

**Research note:** This document is a candidate research architecture. The figure and future repository links are planned assets. No comparative experiments, deployed implementation, formal protocol conformance, or literature-priority claims are asserted.
