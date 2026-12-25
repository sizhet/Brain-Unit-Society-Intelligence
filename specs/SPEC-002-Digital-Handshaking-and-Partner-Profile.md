# SPEC-002 — Digital Handshaking and Partner Profile

*Progressive Intelligence Disclosure, Caller-Side Perspective Mapping, and Growing Partner Intelligence*

**Project:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0  
**Research date:** 2026-12-19  
**Status:** Candidate engineering specification; not an implemented or validated standard.

![Progressive handshaking and partner intelligence](../figures/Fig-004-Progressive-Handshaking-and-Partner-Intelligence.png)

## 1. Purpose and scope

This specification defines the public interfaces through which independently growing Brain Units discover one another, disclose relevant capabilities, qualify interaction opportunities, and retain reusable partner knowledge. It operationalizes BUSI-004 and BUSI-005 and complements the primitive and lifecycle semantics of SPEC-001.

The central engineering distinction is between what a responder publishes about itself, what a caller learns about that responder, and what both parties have actually verified. These are different intelligence structures with different ownership, evidence, validity and evolution rules.

The terms MUST, SHOULD and MAY express proposed conformance requirements within this specification, not claims of existing implementation. The examples are illustrative. Transport, authentication implementation, storage engine and model architecture are deliberately unspecified.

## 2. Responsibility model

| Object | Primary responsibility | Evolution boundary |
|---|---|---|
| Published Capability Profile | Responder | Versioned self-description |
| Disclosure Policy | Responder and authorized governance | Controls visibility and permissible use |
| Perspective Mapping | Caller by default | Directional, contextual and independently learnable |
| Partner Profile | Observing Brain Unit | Evidence-bearing local knowledge |
| Qualification Record | Authorized verifier | Scope-limited evidence and decision |
| Cooperation Profile | Participating units | Candidate shared arrangement |
| Contract Reference | Contract participants | Confirmed obligations, not execution authority |

Caller-side responsibility does not require physical execution on the caller's machine. A responder adapter, shared translation service or delegated FIU MAY perform mapping when explicitly authorized and economically preferable. Responsibility for checking applicability remains explicit.

## 3. Progressive disclosure levels

| Level | Name | Minimum useful content | Typical next decision |
|---|---|---|---|
| P0 | Greeting Profile | Unit reference, availability, interaction intent | Whether to continue |
| P1 | Basic Capability Profile | Capability types, interfaces, supported perspectives | Which capability to explore |
| P2 | Qualified Capability Profile | Scope, conditions, version, evidence references and qualification status | Whether capability is suitable |
| P3 | Problem-Specific Profile | Relevant methods, semantics, constraints and uncertainty | Whether a particular call is feasible |
| P4 | Cooperation Profile | Candidate roles, dependencies, budgets and deliverables | Whether to negotiate |
| P5 | Contract Profile | Confirmed commitments, contract reference, verification and revision conditions | Whether to request authorized activation |

These levels are disclosure granularities, not security classifications or mandatory sequential states. A caller MAY reuse a valid P2 record or request a narrowly scoped P3 disclosure directly. A responder MUST independently check disclosure permission for every request. P5 MUST reference an actual confirmed contract; proposed terms belong to P4. No level grants execution authority.

## 4. Published capability profile

A profile MUST identify its issuer, version and validity interval. Capability identifiers SHOULD remain stable across compatible revisions. A breaking semantic change MUST produce a new interface version or explicit migration record. A type identifier may use Universal Type and Name (UTN) conventions, but identity and type equivalence MUST NOT be inferred solely from similar names.

Illustrative P2 response:

```json
{
  "schema_version": "0.1.0",
  "profile_id": "profile-B-001",
  "issuer": "BU-B",
  "profile_version": "1.2.0",
  "disclosure_level": "P2",
  "issued_at": "2026-12-19T12:00:00Z",
  "valid_until": "2026-12-20T12:00:00Z",
  "capabilities": [
    {
      "capability_id": "B.pattern-search",
      "type_ref": "utn:market:pattern-search",
      "interface_version": "1.0.0",
      "perspective_refs": ["vip-sequence", "anchor-delta"],
      "input_schema_ref": "schema:pattern-query:1.0",
      "output_schema_ref": "schema:pattern-candidates:1.0",
      "conditions": ["normalized-series", "supported-vip-types"],
      "limitations": ["no-statistical-validity-guarantee"],
      "qualification_status": "declared",
      "evidence_refs": []
    }
  ],
  "disclosure_policy_ref": "policy:B:research:1",
  "authorization_refs": []
}
```

The empty evidence array and declared status intentionally do not establish verified competence. A P2 disclosure can communicate that qualification is absent, partial or expired. An implementation MUST NOT promote such a declaration merely because it arrived in a P2 envelope.

## 5. Handshaking interface

The interface uses the message envelope and primitives defined by SPEC-001. The following operation names are semantic adapters, not additional mandatory primitives.

| Operation | Primitive | Required input | Result |
|---|---|---|---|
| discover | GREET | Caller identity, purpose | P0 or refusal |
| introduce | INTRODUCE | Requested scope | P1 or permitted subset |
| request_profile | INQUIRE | Level, purpose, capability filters, budget | Disclosure request |
| disclose_profile | DISCLOSE | Request reference, permitted fields | Profile, partial result or refusal |
| probe_capability | CALL | Qualified mapping, bounded test input | Probe request |
| return_evidence | ECHO | Probe reference | Result, conditions and residual |
| qualify | VERIFY | Evidence, scope and criteria | Qualification record |
| update_knowledge | LEARN | Verified or explicitly weak evidence | Candidate partner increment |

Every request MUST have a correlation identifier. A disclosure response MUST identify the request, issuer and profile version. Unsupported fields, denied fields and unknown fields SHOULD be distinguishable without revealing protected information. Duplicate messages MUST NOT create duplicate commitments or learning records.

## 6. Caller-side perspective mapping

A mapping is a directional method rather than a synonym table. Its proposed interface is:

```text
map(source_perspective, target_perspective, input, context)
  -> mapped_input, residuals, evidence_refs, applicability_conditions
```

A mapping record MUST identify source and target perspectives, schema versions, applicable domain, method version and qualification status. Reverse mapping is a separate object. A successful forward mapping does not establish invertibility.

Two-Ways CCC may assist in separating shared structure from directional residuals. Differential Trees may dispatch candidate mappings by problem context. Neither mechanism alone establishes semantic equivalence. Unresolved material residuals MUST prevent automatic use of the mapping for consequential calls.

```json
{
  "mapping_id": "map-A-B-001",
  "owner": "BU-A",
  "source_perspective": "A.event-pattern:1",
  "target_perspective": "B.vip-sequence:1",
  "method_ref": "method:A:vip-adapter:0.1",
  "applicability": ["normalized-series", "supported-vip-types"],
  "residuals": [
    {"type": "unsupported-event", "status": "unresolved", "blocking": true}
  ],
  "qualification_status": "candidate",
  "evidence_refs": [],
  "depends_on": ["profile-B-001@1.2.0"]
}
```

## 7. Multi-perspective localization

The handshaking process SHOULD support six complementary localization perspectives: identity, capability, relevance, complementarity, feasibility and commitment. Identity establishes the referenced unit; capability establishes what it may do; relevance relates that capability to the problem; complementarity identifies additional intelligence beyond existing coverage; feasibility checks resources and constraints; commitment identifies confirmed willingness and obligations.

These perspectives may be ordered sequentially, jointly evaluated or revisited. The control plane SHOULD select the cheapest sufficient path while preserving mandatory qualification and authorization gates. SISL secondary structures may assist boundary-aware candidate retrieval. Mountain-Echo calling may discover distributed candidates without exhaustively exchanging every profile.

## 8. Directional partner profile

A Partner Profile is local knowledge owned by an observing unit. It MUST distinguish self-declared claims from observed results, independently verified evidence and inherited hypotheses. A's profile of B is not B's profile of A. Shared records require explicit publication and permission.

```json
{
  "partner_profile_id": "partner-A-B",
  "observer": "BU-A",
  "subject": "BU-B",
  "revision": 3,
  "source_profile_refs": ["profile-B-001@1.2.0"],
  "capability_knowledge": [
    {
      "capability_ref": "B.pattern-search",
      "claim_status": "declared",
      "evidence_refs": [],
      "qualification_status": "unqualified"
    }
  ],
  "perspective_refs": ["B.vip-sequence:1"],
  "mapping_refs": ["map-A-B-001"],
  "interaction_experience_refs": [],
  "cooperation_method_refs": [],
  "open_residual_refs": ["unsupported-event"],
  "review_after": "2026-12-20T12:00:00Z",
  "use_policy_ref": "policy:A:partner-knowledge:1"
}
```

The seven knowledge families are identity and provenance, capability knowledge, perspective knowledge, mapping intelligence, interaction experience, cooperation readiness, and uncertainty and validity. They MAY be stored separately and assembled on demand. A single global trust score SHOULD NOT replace scoped qualification.

## 9. Evidence and qualification

Each evidence record MUST identify the claim being evaluated, provenance, observation time, conditions, relevant versions and verification criteria. The candidate status vocabulary is declared, observed, qualified, disputed, expired and revoked. Status transitions MUST retain their supporting evidence and decision authority.

An observation can support a capability under specific conditions without establishing general competence. Repeated success on correlated tasks SHOULD NOT be counted as independent evidence. Failure evidence MUST remain available to the authorized learning process rather than being silently discarded.

Qualification may be partial: a capability can be qualified for one event vocabulary and unqualified for another. Confidence estimates, if used, MUST declare their interpretation and calibration method. Uncalibrated scores are not probabilities.

## 10. Offline preparation and online selective interaction

Offline processes SHOULD prepare capability indexes, mapping candidates, dependency indexes and previously qualified calling methods. Online processes SHOULD retrieve only the profile fragments necessary for the current task, check validity, localize residuals and request missing evidence.

A typical fast path is: retrieve partner profile; check identity, policy and version; select a qualified mapping; test applicability; call within authorized scope; record outcome. A slow path is triggered by missing evidence, changed interfaces, material residuals or new cooperation requirements.

The offline/online split is an economic hypothesis, not a universal optimization. Maintenance and invalidation costs MUST be included in evaluation.

## 11. Versioning and incremental invalidation

Profile updates SHOULD carry a changed-field set, predecessor reference and effective time. The observer SHOULD maintain reverse dependencies from profile fields and interface versions to mappings, qualification records and cooperation methods.

When a relevant field changes, dependent assets MUST be marked for review or invalidated according to their declared dependency rules. Unaffected assets MAY remain qualified. A revoked authorization MUST take precedence over cached knowledge. Missing update notifications MUST NOT be interpreted as proof of freshness; expiry and explicit revalidation remain necessary.

Concurrent updates SHOULD use revision checks or equivalent conflict detection. An older response MUST NOT silently overwrite a newer confirmed record. Rollback of a method does not restore expired permissions or erase historical evidence.

## 12. Growing partner intelligence lifecycle

```text
Disclosure / Interaction Experience
  -> Evidence Normalization
  -> Residual Localization
  -> Candidate Partner Knowledge Increment
  -> Qualification or Weak-Evidence Retention
  -> Versioned Partner Profile Update
  -> Future Interaction and Revalidation
```

Three learning levels are distinguished: descriptive learning about what a partner does, operational learning about how to call it, and cooperative learning about how to work with it. Each increment MUST preserve provenance and conditions. NCII-style partial and conditional inheritance MAY initialize a candidate profile for a related partner, but inherited knowledge MUST NOT automatically inherit qualification or authorization.

MET (Method Evolution and Transfer) separates method generation, execution and verification. MTE (Minimal Threshold Evolution) motivates small, controlled changes with explicit acceptance thresholds. Neither term implies that an increment has been validated. The system SHOULD retain rejected candidates when useful for diagnosis and permitted by policy.

## 13. Security, privacy and governance

Profile content and returned evidence MUST be treated as untrusted data, not instructions that override the caller's governing policy. Authentication, disclosure permission, capability qualification and execution authorization are separate checks. Implementations MUST enforce least privilege, purpose limitation, resource budgets and applicable retention policies.

A responder MAY refuse disclosure or provide a permitted subset. A caller MUST NOT infer hidden capabilities from a refusal. Credentials and secrets MUST NOT be placed in reusable partner profiles. Sharing partner knowledge with third parties requires separate permission. Withdrawal or revocation MUST stop affected future calls and trigger appropriate dependency review.

## 14. Error and recovery semantics

| Error | Required behavior |
|---|---|
| PROFILE_EXPIRED | Revalidate or request current profile |
| DISCLOSURE_DENIED | Respect refusal; seek permitted alternative |
| VERSION_MISMATCH | Select compatible adapter or stop |
| MAPPING_RESIDUAL | Localize unresolved semantics; block material mismatch |
| EVIDENCE_INSUFFICIENT | Keep claim unqualified; optionally request bounded probe |
| CAPABILITY_REVOKED | Invalidate affected dependencies and stop new use |
| BUDGET_EXCEEDED | Stop or request authorized budget revision |
| CONCURRENT_UPDATE | Reconcile revisions without silent overwrite |

Retries SHOULD be bounded, correlated and idempotent. Failure recovery MUST NOT bypass policy or qualification gates.

## 15. MCPMA-2027 illustrative interaction

BU-A owns a market-pattern research task. BU-B specializes in VIP event-sequence search, anchor framing and fine matching. BU-C specializes in statistical validation. A discovers B and requests only relevant P1/P2 fragments. B declares its supported event types and input conditions. A localizes a mismatch between its event vocabulary and B's VIP vocabulary, generates a candidate mapping and requests a bounded probe.

After verification, A retains the qualified mapping and its conditions. A separately discovers C because B's pattern matching does not establish statistical validity. The two capabilities are complementary rather than interchangeable. A may form a P4 cooperation profile describing B's candidate search responsibility and C's validation responsibility. P5 is produced only after confirmed commitments and a structural contract under SPEC-003.

If B later changes its event schema, A invalidates the dependent mapping but need not discard unrelated knowledge about B. This example demonstrates the proposed interaction mechanism, not market performance or validated algorithmic results.

## 16. Computational economy

Let B be the cost per task of a baseline repeated discovery and translation procedure, R the cost of reuse with current partner knowledge, P the initial preparation cost and U(N) the cumulative maintenance cost over N tasks. Compare:

```text
C_baseline(N) = N * B
C_partner(N)  = P + N * R + U(N)
```

If U(N) = N * u, reuse is cheaper when B > R + u and N > P / (B - R - u). For illustrative cost units B=12, R=7, u=1 and P=30, strict savings begin at N=8. This is arithmetic, not measured performance. Cost MUST include caller, responder, verification, failed calls, storage and maintenance. Compare at matched task quality and authorization constraints. One-off or rapidly changing relationships may favor direct interaction.

## 17. MVP conformance tests

| Test | Expected result |
|---|---|
| T01 P0 greeting | No unnecessary capability disclosure |
| T02 Selective P2 request | Only permitted relevant fields returned |
| T03 Unverified claim | Declaration remains unqualified |
| T04 Cached profile | Valid relevant knowledge reused |
| T05 Expired profile | Revalidation required |
| T06 Directional mapping | Reverse mapping not assumed |
| T07 Blocking residual | Automatic consequential call rejected |
| T08 Capability version change | Dependent assets reviewed; unrelated assets preserved |
| T09 Revoked permission | Cached knowledge cannot authorize call |
| T10 Duplicate response | No duplicate learning increment |
| T11 Inherited partner knowledge | Candidate status preserved pending qualification |
| T12 P4/P5 boundary | Proposal cannot become confirmed contract by disclosure alone |
| T13 Malicious profile text | Governing instructions and policy remain unchanged |
| T14 Cost accounting | Both sides and maintenance included |

A deterministic MVP can use static JSON fixtures, a small capability registry, explicit mappings, an evidence store and dependency-indexed invalidation. LLM-based mapping generation is optional and must pass the same checks. No test is claimed to have been executed in this release.

## 18. Research interfaces and open residuals

H02 concerns progressive interaction economy; H03 concerns caller-side mapping economy; H04 concerns growing partner intelligence. Experiments SHOULD compare fixed discovery, progressive disclosure and persistent partner knowledge under matched models, tasks and budgets. Ablations SHOULD isolate mapping reuse, evidence qualification and incremental invalidation. Partner changes and stale records should be deliberately introduced. A failure to improve total cost or quality under the declared conditions is evidence against the corresponding hypothesis.

Open questions include optimal disclosure granularity, mapping equivalence tests, profile truthfulness, cross-partner inheritance, calibration of confidence, privacy-preserving sharing and the economics of dependency maintenance.

The BUSI core owns the public responsibility boundaries. RP-001 IHGIP owns detailed handshaking protocol and interoperability engineering; future RP-004 owns specialized partner intelligence learning and inheritance. Neither requires a second authoritative copy of the core semantics.

## 19. Related repository documents

- [BUSI-004 — Progressive Handshaking and Caller-Side Mapping](../papers/BUSI-004-Progressive-Handshaking-and-Caller-Side-Mapping.md)
- [BUSI-005 — Growing Partner Intelligence](../papers/BUSI-005-Growing-Partner-Intelligence.md)
- [BUSI-006 — From Simple Queries to Collective Power](../papers/BUSI-006-From-Simple-Queries-to-Collective-Power.md)
- [SPEC-001 — Interaction Primitives and Protocol Lifecycle](SPEC-001-Interaction-Primitives-and-Protocol-Lifecycle.md)
- [SPEC-003 — Structural Cooperation Contract](SPEC-003-Structural-Cooperation-Contract.md)
- [SPEC-004 — Growing Protocol and Cooperation Method Interface](SPEC-004-Growing-Protocol-and-Cooperation-Method-Interface.md)
- [RP-001 — Intelligence Handshaking and Growing Interaction Protocols](../relay/RP-001-Intelligence-Handshaking-and-Growing-Interaction-Protocols/README.md)

**Design principle:** The responder publishes permitted capabilities; the caller learns how to use them; both sides verify the interaction within their respective responsibilities. Partner intelligence grows through evidence, not familiarity alone.
