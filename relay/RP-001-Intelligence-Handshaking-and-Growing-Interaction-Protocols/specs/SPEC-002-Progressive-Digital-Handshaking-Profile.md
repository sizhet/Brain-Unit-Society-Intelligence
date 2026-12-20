# SPEC-002 — Progressive Digital Handshaking Profile

## From Capability Disclosure to Qualified and Growing Partner Intelligence

**Research project:** Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Parent project:** Brain Unit Society Intelligence (BUSI)  
**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** v0.1.0  
**Status:** Candidate engineering specification; EV0–EV1; not implemented or experimentally validated.

![Progressive Handshaking and Disclosure](../figures/Fig-004-Progressive-Handshaking-and-Disclosure.png)

*Figure reference reserved for the planned release asset.*

## 1. Purpose and scope

This specification defines a candidate digital handshaking interface through which independently evolving Brain Units (BUs) can discover, understand, qualify and selectively reuse knowledge of one another. It complements SPEC-001 rather than introducing additional public interaction primitives. Its primary research basis is IHGIP-003, with cooperation localization developed in IHGIP-004.

A handshake is not merely a connectivity test. It can produce reusable intelligence about the capabilities, perspectives, interfaces, limitations and cooperation conditions of another unit. The engineering objective is to obtain enough qualified knowledge for the next legitimate interaction without repeatedly transferring or reconstructing the entire intelligence of the responder.

The specification covers profile granularity, typed records, directional perspective mapping, selective disclosure, evidence, authorization, dependency tracking, reuse and conformance tests. It does not define a transport standard, a universal trust mechanism, or a legally binding contract.

The terms MUST, SHOULD and MAY express proposed conformance requirements for an implementation of this candidate specification, not claims of an established industry standard.

## 2. Design invariants

1. A capability declaration MUST NOT be treated as verified capability solely because it is published.
2. Identity, capability, relevance, authorization and commitment MUST remain distinguishable.
3. The caller SHOULD learn how to use the responder's qualified capabilities; this responsibility does not prescribe where mapping computation physically executes.
4. Disclosure MUST respect purpose, audience, permissions and resource constraints.
5. Reuse MUST be conditional on applicable context, evidence, versions and validity.
6. Missing information MUST remain unknown rather than silently becoming false or true.
7. A profile MUST NOT itself confer execution authority or create a commitment.
8. Shared semantics SHOULD remain stable while local handshaking methods evolve through qualification.

These invariants preserve independent growth without requiring every unit to adopt the same internal representation.

## 3. Three distinct intelligence objects

| Object | Principal owner | Responsibility |
|---|---|---|
| Published Capability Profile | Responder | Describe capabilities, interfaces, conditions and evidence references |
| Caller-Side Perspective Mapping | Caller or delegated mapping service | Translate a particular calling perspective into a responder-compatible perspective |
| Growing Partner Intelligence | Observing unit | Retain directional, contextual and evidence-qualified knowledge of a partner |

A published profile is a source of claims. A mapping is a candidate operational method. Partner intelligence is a learned relationship asset. Their identifiers, versions and qualification records MUST remain independently addressable.

Knowledge held by A about B is not automatically knowledge held by B about A. A responder may assist translation, and a shared adapter may reduce total cost, but responsibility for checking the suitability of a call cannot disappear merely because translation is delegated.

## 4. Progressive disclosure profiles: P0–P5

| Level | Profile | Minimum semantic content | Typical next decision |
|---|---|---|---|
| P0 | Greeting Profile | Identity reference, interaction availability, purpose | Whether to continue interaction |
| P1 | Basic Capability Profile | Capability types, interface references, supported perspectives | Whether to investigate a capability |
| P2 | Qualified Capability Profile | Evidence, applicability conditions, versions, qualification status | Whether a capability can enter qualified localization |
| P3 | Problem-Specific Profile | Relevant methods, semantic conventions, uncertainty, task constraints | Whether a specific calling method is suitable |
| P4 | Cooperation Profile | Candidate roles, dependencies, deliverables, resource constraints | Whether to negotiate cooperation |
| P5 | Contract Profile | Confirmed commitment references, contract version, verification and revision conditions | Whether contract-specific processing can proceed |

P0–P5 are disclosure granularity categories, not security classifications or mandatory sequential states. A valid cached P2 may support a direct P3 request. A narrowly scoped P3 response may reveal less total information than a broad P1 response. P5 references confirmed structures produced under SPEC-004; it cannot manufacture them.

A response MAY combine authorized fields from several levels. Every field retains its own provenance and validity. Higher granularity MUST NOT imply higher trust or broader permissions.

## 5. Candidate profile record

The following JSON illustrates a declared capability, not an authenticated or qualified one. Null validity and empty evidence references deliberately prevent automatic qualification.

```json
{
  "profile_id": "profile-B-pattern-001",
  "profile_version": "0.1.0",
  "protocol_version": "0.1.0",
  "subject_id": "BU-B",
  "issuer_id": "BU-B",
  "level": "P2",
  "purpose": "market-pattern-research",
  "capabilities": [
    {
      "capability_id": "pattern-search",
      "type_ref": "utn:example:pattern-search",
      "interface_ref": "interface:pattern-search:v1",
      "perspective_refs": ["vip-sequence", "anchor-framing", "fine-matching"],
      "conditions": {"input_kind": "ordered-numeric-series"},
      "limitations": ["no statistical significance claim"],
      "evidence_refs": [],
      "qualification_status": "declared"
    }
  ],
  "validity": {"issued_at": null, "expires_at": null},
  "authorization_refs": [],
  "dependency_refs": ["interface:pattern-search:v1"],
  "supersedes": null
}
```

The example UTN reference is illustrative, not a registered Universal Type and Name identifier. A production profile MUST bind issuer identity, canonical content and version to an authenticated provenance mechanism. A receiver MUST distinguish evidence that was merely referenced from evidence actually retrieved and checked.

Required record fields are profile_id, profile_version, protocol_version, subject_id, issuer_id, level, purpose and validity. Capability entries MUST identify their type, interface and qualification state. Evidence and authorization references MUST be present where required by the intended use; an empty list never supplies positive evidence or permission.

An implementation SHOULD support field-level disclosure and avoid returning unrelated capability entries. A projected profile MUST preserve a reference to its source version and identify the disclosed subset without exposing withheld values.

## 6. Message exchange and selective disclosure

Use the SPEC-001 envelope with GREET, INTRODUCE, INQUIRE, DISCLOSE and VERIFY as appropriate. CALL and ECHO may be used for authorized capability probes. A probe that consumes resources or creates effects requires its own authorization.

```json
{
  "message_id": "msg-profile-request-001",
  "conversation_id": "conv-001",
  "sender": "BU-A",
  "receiver": "BU-B",
  "primitive": "INQUIRE",
  "protocol_version": "0.1.0",
  "perspective": "capability-discovery",
  "payload": {
    "requested_level": "P3",
    "capability_id": "pattern-search",
    "requested_fields": ["index_convention", "normalization", "limitations"],
    "known_profile_version": "0.1.0",
    "purpose": "market-pattern-research"
  },
  "constraints": {"max_response_bytes": 4096},
  "evidence_refs": [],
  "authorization_refs": []
}
```

The example is a request, not permission to disclose. The responder checks the authenticated caller, purpose and field policy before returning a DISCLOSE response. It may return a permitted subset, request clarification, or decline. An implementation MUST NOT leak protected values through residual messages or differences in error behavior where those differences reveal confidential information.

The caller selects the next disclosure request according to the expected reduction of decision uncertainty, retrieval and processing costs, and disclosure risk. Hard policy constraints take precedence over any score. The process stops when the next action is sufficiently qualified, no permitted useful request remains, or the budget is exhausted. Exhaustion produces an unresolved state, not a fabricated qualification.

## 7. Directional perspective mapping

Define the candidate mapping interface:

```text
map(source_perspective, target_perspective, input, context)
  -> mapped_input, residual, evidence_refs, conditions
```

A mapping record MUST identify source and target semantics, their versions, applicable context, transformation method, residual types and qualification evidence. It SHOULD identify information loss, uncertainty, and the inverse or return mapping when one is required. Reverse mapping is a separate qualification problem.

For example, a caller may express an occurrence as a closed interval using one-based indices, while a responder returns a zero-based half-open interval. A verified index conversion can resolve this difference. It cannot resolve a distinct disagreement over what constitutes a peak or plateau. Such semantic residuals require separate clarification or a qualified domain method.

Two-Ways CCC may support candidate comparison and complementary residual localization. It is not, by itself, proof of semantic equivalence. Differential trees may organize candidate mappings and dispatch inexpensive known cases before expensive translation methods. ANN or Transformer-based mapping proposals remain subject to the same qualification requirements as deterministic adapters.

## 8. Growing partner intelligence record

```json
{
  "partner_record_id": "partner-A-to-B-001",
  "observer_id": "BU-A",
  "partner_id": "BU-B",
  "record_version": "0.1.0",
  "profile_refs": ["profile-B-pattern-001@0.1.0"],
  "mapping_refs": [],
  "interaction_evidence_refs": [],
  "cooperation_method_refs": [],
  "context": {"purpose": "market-pattern-research"},
  "qualification_status": "candidate",
  "uncertainty": {"state": "unassessed"},
  "dependency_refs": ["interface:pattern-search:v1"],
  "validity": {"expires_at": null}
}
```

The record is directional and initially unqualified. Observed interaction success may support an operational claim under the observed conditions; it does not establish universal capability, future availability or authority. Failed interactions, contradictory evidence and unresolved residuals SHOULD be retained subject to privacy and retention policy.

The record can grow descriptively, operationally and cooperatively: first by learning what a partner declares, then how to call it correctly, and finally how to compose its capabilities with other units. These are learning responsibilities, not mandatory maturity levels.

## 9. Qualification, validity and conditional inheritance

Candidate status vocabulary: declared, candidate, qualified, stale, invalidated and retired. Qualification MUST be scoped to a claim or mapping and its intended use. A profile containing one qualified capability and one unverified capability MUST NOT be treated as wholly qualified.

A qualification decision records the verifier, method, evidence, conditions, dependency versions, decision time and review or expiration policy. A trusted clock and explicit policy are required for time-based reuse. Unknown expiry does not mean indefinite validity.

Maintain a reverse dependency index linking each source profile, interface, evidence object and mapping version to derived partner knowledge and cooperation methods. When a dependency changes, locate affected records, mark them stale or invalidated as appropriate, and propagate the effect through the dependency graph. Cycles require visited-set or fixed-point handling. If the affected region cannot be determined reliably, suspend reuse conservatively.

NCII-style conditional inheritance is a candidate means of retaining unaffected knowledge. For example, an index convention change may invalidate the index adapter without invalidating a separately evidenced capability to search a numeric series. A change in peak semantics may require broader requalification. Similarity of versions alone is insufficient evidence of compatibility.

## 10. Offline preparation and online execution

Offline preparation SHOULD construct authorized profile projections, capability indexes, evidence references, reusable mapping candidates and dependency indexes. It may also estimate disclosure costs and organize candidates by perspective. Preparation costs and maintenance costs MUST be included in comparative evaluation.

Online execution performs purpose-specific discovery, selective disclosure, evidence checks, mapping qualification and reuse decisions. Post-interaction processing records observations, residuals and candidate improvements. Local learning MUST NOT automatically modify public protocol semantics or shared adapters; SPEC-006 governs qualification and versioning of such changes.

A candidate implementation may use the following pseudocode:

```text
handshake(caller, responder, task, budget):
    knowledge = load_directional_partner_record(caller, responder)
    knowledge = check_dependencies_and_validity(knowledge)
    while budget.allows_next_step():
        decision = qualify_next_action(knowledge, task)
        if decision.is_qualified:
            return decision  # not execution authorization
        request = select_permitted_information_request(knowledge, task)
        if request is None:
            break
        response = exchange_using_SPEC_001(request)
        budget.account(response.total_cost)
        knowledge = merge_with_provenance(knowledge, response)
        knowledge = assess_claims_and_mapping_residuals(knowledge)
    return unresolved(knowledge.residuals)
```

The pseudocode abstracts transport, authentication and policy enforcement. It is not executable reference software. A real implementation must also bound retries, concurrent updates, response size and failure recovery.

## 11. Bottom-up example: market-pattern cooperation

BU-A coordinates a research request. BU-B offers VIP sequence search, anchor framing and fine matching inspired by MCPMA-2027. BU-C provides independent statistical validation. A discovers B and C using P0/P1, requests relevant evidence at P2, and resolves task-specific conventions at P3. A learns a qualified mapping to B's occurrence representation, while C independently checks whether the resulting evidence is sufficient for its validation responsibility.

At P4 the participants expose only the role and resource information needed to negotiate. P5 becomes available after confirmed commitments and a versioned contract exist. The contract-to-method transformation and execution authorization remain separate responsibilities under SPEC-005.

In a repeated episode, A may reuse the verified mapping and capability evidence if their dependencies remain valid. If B changes its index convention, A must suspend the affected mapping and requalify it. If C is unavailable, the system must not silently substitute B's own validation for an independent verification requirement.

This is a synthetic engineering scenario, not evidence of market predictability or an implemented MCPMA system.

## 12. Computational economy and evaluation

Let B denote the total per-episode cost of a strong baseline, F the initial preparation cost, R the repeated interaction cost after preparation, and U(N) the cumulative maintenance and recovery cost across N episodes.

```text
C_baseline(N) = N * B
C_progressive(N) = F + N * R + U(N)
```

For illustrative units F=30, B=12, R=7 and U(N)=N, the progressive approach becomes strictly cheaper when N exceeds 7.5, hence from the eighth episode. This is arithmetic under assumptions, not a measured result. One-off interactions, unstable capabilities or expensive qualification may reverse the comparison.

Measure caller cost, responder cost and total system cost separately so that moving translation work does not masquerade as savings. Compare against optimized caching and standardized capability discovery, not merely an inefficient repeated full-profile baseline. Match task quality, authorization compliance, resource budgets and verification requirements.

Primary hypotheses are IHGIP H1 (progressive disclosure economy), H2 (caller-side mapping economy) and H5 (partner intelligence reuse). H3 and H7 provide related localization and interoperability questions. No hypothesis is established by this specification.

## 13. Candidate conformance tests

| ID | Scenario | Expected result |
|---|---|---|
| HS-01 | Valid P0 introduction | Candidate identity reference, no implicit trust |
| HS-02 | P2 claim with no evidence | Declared, not qualified |
| HS-03 | Valid cached P2 and targeted P3 request | Skip redundant disclosure |
| HS-04 | Unauthorized field request | No protected disclosure |
| HS-05 | Unknown profile version | Resolve compatibility or stop |
| HS-06 | Expired qualification | Suspend affected reuse |
| HS-07 | Directional mapping reused in reverse | Require separate qualification |
| HS-08 | Index convention changes | Invalidate dependent mapping |
| HS-09 | Unrelated capability changes | Retain independently qualified unaffected knowledge |
| HS-10 | Semantic plateau disagreement | Explicit unresolved residual |
| HS-11 | Budget exhausted | Return unresolved state |
| HS-12 | P5 requested without confirmed contract | No fabricated commitment |
| HS-13 | Duplicate disclosure message | Idempotent processing |
| HS-14 | Conflicting evidence | Preserve conflict and reassess |
| HS-15 | Partner unavailable | Reassess readiness, not historical capability alone |
| HS-16 | Unauthorized probe | Do not execute |
| HS-17 | Profile revision during qualification | Reject stale binding or retry against current version |
| HS-18 | Cross-purpose reuse | Require applicable permission and qualification |

These are proposed acceptance criteria. No tests have been executed. Test fixtures SHOULD include positive, negative, boundary and adversarial cases, with independent expected outcomes and reproducible logs.

## 14. Dependencies and open residuals

- [SPEC-001 — Interaction Primitives and Message Envelope](SPEC-001-Interaction-Primitives-and-Message-Envelope.md): transport-independent message semantics.
- [SPEC-003 — Interaction Lifecycle and State Transitions](SPEC-003-Interaction-Lifecycle-and-State-Transitions.md): lifecycle guards and recovery.
- [SPEC-004 — Negotiation and Cooperation Contract](SPEC-004-Negotiation-and-Cooperation-Contract.md): P4/P5 semantics.
- [SPEC-005 — Contract-to-FIU and Calling Path Adapter](SPEC-005-Contract-to-FIU-and-Calling-Path-Adapter.md): qualified cooperation execution.
- [SPEC-006 — Protocol Learning, Qualification and Versioning](SPEC-006-Protocol-Learning-Qualification-and-Versioning.md): controlled method growth.

Research interfaces include DSMEI perspective translation, SISL multi-perspective sequential differentiation, NCII conditional inheritance, MET (Method Evolution and Transfer), and MTE (Minimal Threshold Evolution). MET and MTE are distinct research concepts. Cross-system mapping, profile credibility, evidence revocation, disclosure optimization, privacy-preserving partner memory and multi-party handshaking remain open residuals. Interoperability with existing agent protocols requires a separate, version-specific adapter and comparative evaluation; no compatibility is asserted here.

## 15. Closing engineering principle

The responder publishes qualified capabilities within its disclosure authority; the caller learns how to use them; both sides verify the interaction within their respective responsibilities. Progressive digital handshaking should transform repeated mutual understanding from a recurring communication burden into a conditionally reusable intelligence asset.

The proposed architecture deliberately separates profile publication, directional mapping and partner intelligence so that each can evolve independently. Its comparative advantage remains an empirical question. The next engineering step is deterministic conformance testing followed by controlled repeated-interaction experiments with fixed individual base intelligence and strong baselines.
