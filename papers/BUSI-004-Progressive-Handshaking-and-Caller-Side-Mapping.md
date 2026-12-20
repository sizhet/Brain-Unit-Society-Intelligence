# BUSI-004 — Progressive Handshaking and Caller-Side Mapping

*From Capability Disclosure to Qualified Cross-System Intelligence Interaction*

**Research series:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0  
**Research date:** 2026-12-19  
**Status:** Architecture proposal and testable research hypotheses

![Progressive handshaking and partner intelligence](../figures/Fig-004-Progressive-Handshaking-and-Partner-Intelligence.png)

## Abstract

A society of specialized Brain Units cannot depend exclusively on a universal prompt interface or on responders repeatedly interpreting unfamiliar callers. It requires mechanisms through which independently organized intelligence systems can discover each other's capabilities, establish qualified interaction perspectives, and progressively learn how to cooperate. This paper proposes Progressive Digital Handshaking and Caller-Side Perspective Mapping as complementary mechanisms for this purpose. Handshaking is treated as a selective, staged disclosure of identity, capability, evidence, problem-specific knowledge, cooperation conditions, and commitments. Perspective mapping is treated as a reusable intelligence object whose default responsibility belongs to the caller, while its physical computation may be distributed. The proposed architecture connects Dual-System Mountain-Echo Intelligence (DSMEI), multi-perspective sequential differentiation, and growing partner intelligence. It separates offline preparation from online localization, distinguishes declared capabilities from verified capabilities, and introduces qualification, invalidation, and controlled learning. The central hypothesis is that reusable, qualified mappings and progressive disclosure can reduce repeated translation and interaction costs without sacrificing task quality or interoperability. No empirical validation is claimed in this paper.

**Keywords:** Brain Unit Society Intelligence; digital handshaking; perspective mapping; Mountain-Echo; partner intelligence; progressive disclosure; method learning; computational economy.

## 1. From connectivity to mutual intelligibility

Two Brain Units may be connected without being able to cooperate effectively. A reachable endpoint does not establish that its owner understands a requested concept, supports a particular operation, possesses appropriate evidence, or is authorized to perform an action. Even units using the same natural language may organize their intelligence through different types, metrics, perspectives, and methods.

BUSI therefore distinguishes connectivity, discoverability, semantic compatibility, qualified callability, and cooperation readiness. These are related but non-equivalent properties. A unit may be discoverable but unsuitable; it may understand a request but lack resources; it may be technically capable but unauthorized.

The engineering problem is not simply to transmit a richer message. It is to establish a sufficiently qualified relationship between independently organized intelligence systems at an acceptable total cost.

## 2. The DSMEI inheritance

In DSMEI, a calling system localizes a problem through its own perspectives, translates relevant calling perspectives into those of a responding system, and receives echoes that can be evaluated and grouped. BUSI extends this bilateral mechanism into persistent relationships among specialized units.

A caller's localization perspective is not necessarily a responder's localization perspective. A market researcher may describe a desired pattern through event sequences, whereas a specialist organizes its search through VIP event types, anchor-relative geometry, and structural similarity. A translation must preserve the intended problem, not merely substitute vocabulary.

Digital handshaking exposes enough of the responder's organization to support this translation. Repeated qualified interactions can then produce reusable mapping methods and partner knowledge. Handshaking is thus a candidate infrastructure for growing intelligence rather than a one-time connection ritual.

## 3. Intelligence responsibility and deployment

The proposed default responsibility principle is:

> The Responder Publishes Its Qualified Capabilities; the Caller Learns How to Use Them; Both Sides Verify the Interaction.

The responder maintains accurate, scoped capability descriptions, interface contracts, evidence, limitations, and changes. The caller identifies its problem, discovers relevant capabilities, learns how to formulate an appropriate call, and evaluates whether the response addresses its objective. Both sides participate in semantic and operational qualification.

Caller-side responsibility does not require caller-local execution. Mapping computation may be delegated to a translation service, shared registry, responder-provided adapter, or jointly maintained method. Responsibility concerns who must ensure that the intended call is suitable; deployment concerns where computation occurs.

The default is not absolute. A responder with proprietary semantics may need to provide an adapter; a novice caller may need guided discovery; a widely reused translation may be cheaper to maintain centrally. The choice should be evaluated through total cost, correctness, disclosure constraints, and maintenance burden rather than ideological preference for decentralization.

## 4. Progressive Digital Handshaking

A handshake should expose only the information required for the next qualified decision. The following P0–P5 levels are candidate disclosure scopes, not mandatory sequential network messages or security clearance levels.

| Level | Profile | Principal contents | Decision enabled |
|---|---|---|---|
| P0 | Greeting Profile | Identity reference, availability, interaction intent | Whether to initiate contact |
| P1 | Basic Capability Profile | Capability types, interface references, supported perspectives | Whether further exploration is relevant |
| P2 | Qualified Capability Profile | Evidence, operating conditions, limitations, version | Whether a capability merits a qualified call |
| P3 | Problem-Specific Profile | Relevant methods, input semantics, localized knowledge and uncertainty | Whether the current problem can be mapped |
| P4 | Cooperation Profile | Candidate roles, dependencies, resource budgets, deliverables | Whether cooperation is feasible |
| P5 | Contract Profile | Confirmed commitments, contract reference, verification and revision conditions | Whether authorized execution may proceed |

A known partner may reuse current P1–P3 information and proceed directly to a task-specific inquiry. A one-off request may terminate at P2. A complex cooperation may revisit P3 after negotiation. P5 references an agreed contract; disclosure alone does not create commitment or authorization.

Progression depends on relevance, information need, permission, cost, and risk. A failed qualification can cause a narrower inquiry, a different partner search, or termination.

## 5. Profile as a structured intelligence object

A Digital Handshaking Profile is a versioned, scoped representation of what a Brain Unit can disclose about its interaction capabilities. It should not be confused with the unit's entire internal knowledge or model parameters.

An illustrative P2 profile is shown below. This is a conceptual record, not a normative JSON schema.

```json
{
  "profile_id": "profile:pattern-specialist:p2",
  "unit_id": "BU-B",
  "profile_version": "0.1.0",
  "disclosure_level": "P2",
  "capabilities": [
    {
      "capability_id": "cap:curve-pattern-search",
      "perspectives": ["vip-event-sequence", "anchor-delta"],
      "interface_ref": "interface:pattern-search:v1",
      "evidence_refs": [],
      "qualification_status": "declared",
      "conditions": ["supported-event-vocabulary", "compatible-time-series"],
      "limitations": ["no-guarantee-of-predictive-validity"]
    }
  ],
  "disclosure_policy_ref": "policy:public-capabilities",
  "validity": {"review_required_on_interface_change": true}
}
```

Stable names and type references support UTN-based organization. Evidence references must resolve to evidence of appropriate scope; an empty evidence list does not establish qualification. Authentication of the profile publisher does not prove the accuracy of its claims. Profiles may contain self-reported, independently tested, or historically observed capabilities, and these evidence classes should remain distinguishable.

## 6. Perspective mapping as an intelligence object

Let a caller's problem be represented under perspective p_A and let a candidate responder support perspective p_B. A mapping method M transforms the caller's representation x_A into a responder-compatible representation x_B, subject to context c:

`M(p_A, p_B, x_A, c) -> (x_B, residual, evidence, conditions)`

The residual records information lost, unresolved ambiguity, unsupported constraints, or uncertain correspondence. The output is a candidate representation, not proof of equivalence. Qualification may require an echo, a round-trip comparison, a domain-specific test, or an independent verifier.

A mapping object should retain source and target perspective identifiers, interface versions, applicability conditions, transformation method, residuals, evidence, resource estimates, and invalidation rules. Direction matters: a useful A-to-B mapping does not imply a valid inverse B-to-A mapping. Several caller perspectives may map into one responder perspective, or a single caller perspective may require a composition of responder perspectives.

The return path deserves separate treatment. The caller must interpret the responder's echo under its own objective. A syntactically valid response can still be irrelevant or misleading. Two-Ways CCC may provide candidate mechanisms for comparison and exclusion in both directions, without assuming that it guarantees semantic equivalence.

## 7. Multi-perspective sequential localization

A caller should not perform expensive semantic translation for every reachable unit. The SISL principle of multi-perspective sequential differentiation suggests a staged localization skeleton:

| Perspective | Candidate operation | Output |
|---|---|---|
| Identity | UTN and registry lookup | Identified candidate units |
| Capability | Type matching and differential-tree filtering | Capability-compatible candidates |
| Relevance | Perspective Calling and Mountain-Echo | Problem-relevant echoes |
| Complementarity | Two-Ways CCC and dependency comparison | Candidate combinations of capabilities |
| Feasibility | Scoring Trees, resource and constraint checks | Feasible cooperation candidates |
| Commitment | Negotiation and bilateral qualification | Confirmed cooperation conditions |

The ordering is a default, not a theorem. Cheap hard constraints may be checked earlier, and uncertain cases may require revisiting earlier perspectives. Differential trees may reduce candidate search costs when their partitions are appropriate; boundary effects and missed candidates require explicit evaluation. Scoring Trees should preserve uncertainty and distinguish hard constraints from soft preferences.

This skeleton links bilateral handshaking to the collective power localization developed in BUSI-006. The goal is not merely to find a capable responder but to find a qualified contribution to a particular problem.

## 8. Offline preparation and online interaction

The architecture separates work that can be prepared and reused from work that must occur in the current interaction.

**Offline:** maintain capability profiles, index perspectives, collect historical interaction evidence, generate candidate mappings, test adapters, and record version compatibility. Offline preparation can use deterministic rules, differential trees, learned models, or combinations thereof.

**Online:** identify the current objective, select relevant disclosure levels, retrieve candidate mappings, check validity and authorization, perform localized translation, call the responder, and evaluate echoes. When existing evidence is insufficient, perform a bounded clarification or probe.

**After interaction:** record outcomes, mapping residuals, failed calls, actual resource costs, and any changes in the partner's capabilities. Propose updates to the profile or mapping registry and qualify them before reuse.

Offline computation is not free. Its cost should be amortized over actual reuse, including maintenance and invalidation. For rare interactions, direct clarification may be cheaper than building a reusable mapping.

## 9. Candidate operational sequence

The following sequence uses the interaction primitives proposed in BUSI-003:

1. GREET and INTRODUCE establish contact and exchange minimal identity information.
2. INQUIRE and DISCLOSE expose only relevant capability and perspective descriptions.
3. The caller retrieves or constructs a candidate mapping, checking conditions and residuals.
4. CALL requests a bounded probe or qualified operation; ECHO returns a result with appropriate evidence and uncertainty.
5. VERIFY checks semantic suitability, task relevance, and operational constraints.
6. If qualification fails, REVISE the mapping, request clarification, or WITHDRAW from the interaction.
7. If cooperation is appropriate, PROPOSE, COUNTER, ACCEPT, COMMIT, and CONTRACT establish the necessary cooperation structure under BUSI-007.
8. LEARN proposes retention of qualified mapping and interaction experience.

ACCEPT is not automatically COMMIT; COMMIT is not automatically CONTRACT. A call requiring consequential execution must satisfy independent authorization and contract conditions. Repeated or reordered messages must not silently duplicate commitments or side effects.

## 10. Growing partner intelligence

Handshaking becomes more valuable when its results survive a single interaction. A caller may accumulate knowledge of which partner understands a perspective, which mapping works under which conditions, which response patterns require clarification, and which methods are economical.

This knowledge is directional and contextual. A's knowledge of B may differ from B's knowledge of A. Successful cooperation on one task provides limited evidence for another. NCII-style weak inheritance is a candidate mechanism for transferring partial evidence to related contexts, but inherited evidence must remain distinguishable from direct verification.

A partner knowledge record should include provenance, context, confidence or uncertainty, observation time, applicable versions, and contradictory evidence. A capability update, failed verification, or changed resource policy may invalidate part of the record without invalidating the entire relationship.

BUSI-005 develops this relationship-level learning responsibility in greater depth.

## 11. Computational economy

Consider N comparable interactions with a partner. Let B be the mean total cost of a baseline interaction, including both caller and responder work. Let P be the one-time cost of profile preparation and mapping qualification, R the mean cost of a reused qualified interaction, and U(N) the cumulative maintenance, invalidation, and recovery cost.

`C_baseline(N) = N * B`

`C_progressive(N) = P + N * R + U(N)`

The proposed architecture is economically favorable only when `N * (B - R) > P + U(N)` at comparable task quality, risk, and coverage. If maintenance is approximately N*u, the break-even condition is `N > P / (B - R - u)` when the denominator is positive.

For example, in hypothetical normalized cost units, B=12, R=7, P=30, and u=1 imply a strict break-even after eight interactions. This is an illustration, not measured evidence. If mappings are rarely reused or capabilities change rapidly, the proposed architecture may never break even.

Measure tokens, latency, compute, human review, failed calls, and maintenance separately before choosing a common cost weighting. Reducing responder translation while increasing caller work by a greater amount is not a system-level improvement.

## 12. Bottom-up example: market pattern research

BU-A seeks occurrences of a specified market curve pattern. BU-B specializes in the MCPMA-2027 three-phase search architecture. A describes its objective in terms of event ordering, approximate geometry, and a required evidence report.

At P1, B discloses pattern-search capability. At P2, B exposes supported VIP event types, anchor-framing conditions, and limitations. A discovers that its informal term for a sharp decline is ambiguous relative to B's event vocabulary. At P3, A constructs a candidate mapping to B's event sequence representation and explicitly retains uncertainty about the magnitude threshold.

A requests a small synthetic probe. B returns candidate matches and the interpretation used. A verifies event ordering and anchor constraints. If the probe reveals a mismatch, A revises its mapping rather than treating a plausible-looking result as qualified.

If a larger research task is feasible, the units negotiate P4 resource and deliverable conditions and establish a P5 contract reference. A third unit may independently evaluate statistical validity. Pattern similarity does not establish predictive value; that is a distinct verification responsibility.

On a later task, A retrieves the mapping and checks B's interface version. If compatible, it reuses the mapping; if the event vocabulary has changed, it requalifies only the affected portion where possible. The example illustrates the proposed workflow, not a completed market experiment.

## 13. Qualification, governance, and failure handling

Progressive disclosure is not unrestricted disclosure. Each exchange should respect identity authentication, authorization, data minimization, confidentiality, and purpose limitations. Profiles and echoes are untrusted inputs until appropriately checked. Instructions embedded in a partner's profile must not override the caller's governing policy.

| Failure mode | Candidate response |
|---|---|
| False capability claim | Require evidence or bounded independent probe |
| Stale profile or mapping | Invalidate affected records and requalify |
| Ambiguous perspective | Preserve residual and request clarification |
| Excessive disclosure | Enforce field-level policy and stop progression |
| Incompatible interface version | Select qualified adapter or decline call |
| Misleading echo | Compare against objective and independent evidence |
| Unauthorized commitment | Reject transition; require explicit authority |
| Excessive mapping cost | Use simpler baseline or alternative partner |

A confidence score cannot replace a hard permission boundary. Failed interactions should produce diagnostic evidence where permitted, not automatic negative judgments about the entire partner.

## 14. Method learning and controlled evolution

Mapping methods can be generated, executed, and verified as separate responsibilities, following MET (Method Evolution and Transfer). A successful mapping is a candidate for retention; repeated success under varied conditions may justify broader applicability. Failed mappings can reveal missing perspective distinctions or new qualification tests.

A controlled update cycle is: observe residuals, propose a localized change, test against retained and new cases, qualify under declared conditions, version the method, and monitor subsequent use. Rollback must remain available. MTE (Minimal Threshold Evolution) provides a research lens for incremental changes that satisfy explicit acceptance thresholds; it is not a synonym for MET.

The public interaction skeleton should remain stable enough for interoperability while local mapping and disclosure methods evolve. Changes affecting both partners require compatibility checks and, where appropriate, bilateral confirmation. BUSI-009 and RP-001 develop protocol learning beyond this foundational mapping responsibility.

## 15. Testable hypotheses and MVP validation

The principal hypotheses align with BUSI H02 (Progressive Interaction Economy), H03 (Caller-Side Mapping Economy), and H04 (Growing Partner Intelligence).

| Hypothesis | Comparison | Evidence sought | Counterexample or failure condition |
|---|---|---|---|
| Progressive disclosure improves economy | Full upfront disclosure vs selective P0–P5 | Lower total exchange and processing cost at matched quality | Extra rounds dominate savings |
| Caller-side mapping reduces repeated responder translation | Responder-led interpretation vs reusable caller-owned mapping | Lower responder and total cost | Burden merely shifts to caller |
| Persistent mappings improve repeated cooperation | Stateless vs versioned mapping reuse | Higher qualified reuse and lower repeated cost | Stale mappings reduce quality |
| Residual-aware verification improves reliability | Direct translation vs translation with residual checks | Fewer semantic mismatches and false qualifications | Verification cost outweighs benefit in low-risk tasks |

An MVP should use two independently organized units, a controlled set of perspective mismatches, known ground-truth correspondences, and repeated tasks. Keep underlying models, tools, task difficulty, and resource budgets comparable. Include unfamiliar partners, capability changes, one-off tasks, and adversarial or inaccurate profiles. Measure both directions of mapping and report failed or declined calls, not just successful ones.

Ablate progressive disclosure, mapping ownership, persistent reuse, and verification separately where practical. Compare against fixed API adapters, direct natural-language queries, and standardized capability discovery. Predefine quality thresholds and report uncertainty across repeated trials. Detailed experimental design belongs to EX-001, EX-003, and the validation roadmap.

## 16. Research boundaries and open residuals

The proposal does not establish that six disclosure levels are minimal or universally optimal. It does not prove that caller-side mapping is always cheaper, that perspective translation is lossless, or that partner learning necessarily produces stable cooperation. Open problems include multi-party profile exchange, mapping composition, privacy-preserving discovery, learned translation qualification, dynamic capability indexing, and cross-organization trust.

Existing API discovery, agent communication protocols, semantic interoperability research, and service negotiation provide important baselines. A systematic, source-verified comparison is reserved for the repository's related-work document; no priority or novelty claim over those fields is made here.

## 17. Research responsibility and relay interfaces

This paper fixes the BUSI-level architecture and its intelligence responsibility boundaries. [BUSI-003](BUSI-003-Brain-Unit-Society-Interaction-Primitives.md) supplies candidate primitives; [BUSI-005](BUSI-005-Growing-Partner-Intelligence.md) develops persistent relational intelligence; [BUSI-006](BUSI-006-From-Simple-Queries-to-Collective-Power.md) develops collective power localization; [SPEC-002](../specs/SPEC-002-Digital-Handshaking-and-Partner-Profile.md) supplies candidate engineering records and interfaces.

The specialized [RP-001 — IHGIP](../relay/RP-001-Intelligence-Handshaking-and-Growing-Interaction-Protocols/README.md) research package is intended to develop detailed disclosure algorithms, protocol state transitions, mapping adapters, compatibility testing, and protocol-learning experiments. These planned links may become active as repository assets are generated.

Related SI research homes include DSMEI for cross-system calling and perspective translation, SISL for multi-perspective localization and secondary intelligence structures, NCII for conditional inheritance, MET for method learning, and FIU for executable cooperation structures. BUSI integrates their responsibilities rather than replacing their original research scopes.

## Conclusion

Progressive Digital Handshaking provides a candidate mechanism for revealing the intelligence needed for a qualified interaction without requiring complete mutual disclosure. Caller-Side Perspective Mapping provides a complementary mechanism for learning how to use another independently organized intelligence system. Their combination may turn repeated interaction from recurring translation work into a source of reusable relational intelligence.

The central research opportunity is not merely better communication. It is the possibility that the ability to discover, understand, call, and cooperate with other intelligence units can itself grow, be qualified, and be inherited.

> From connecting intelligence units to learning how to use each other's intelligence.

This is a foundational step toward the collective power and growing cooperation investigated throughout BUSI. Its effectiveness remains an empirical question.
