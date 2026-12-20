# SPEC-001 — Interaction Primitives and Protocol Lifecycle

## Brain Unit Society Intelligence (BUSI)

**Subtitle:** A Candidate Engineering Specification for Qualified and Growing Intelligence Interaction  
**Version:** 0.1.0  
**Research date:** 2026-12-19  
**Status:** Draft research specification; not an implemented or validated standard.

![From greeting to structural contract](../figures/Fig-003-From-Greeting-to-Structural-Contract.png)

## 1. Purpose and scope

This specification defines a common semantic skeleton for interaction among independently growing Brain Units (BUs). It specifies candidate interaction primitives, message envelopes, state transitions, qualification gates, failure handling, and learning interfaces. It is intended to support deterministic MVP implementations before introducing learned dispatch, perspective translation, or autonomous protocol adaptation.

The central proposition is that interaction primitives may generate intelligence structures rather than merely transport messages. A greeting may establish an interaction opportunity; an introduction may establish a declared partner profile; a proposal may establish a candidate cooperation arrangement. None of these outputs is automatically qualified merely because a message has been received.

The specification is transport-neutral. Existing agent messaging, service discovery, authentication, and task execution infrastructure may be used through adapters. It does not claim to replace such infrastructure or to establish compatibility with any particular external standard.

## 2. Normative conventions and boundaries

Within this candidate specification, MUST indicates a required conformance condition, SHOULD indicates a recommended default that may be overridden with a documented reason, and MAY indicates an optional capability. These terms describe the proposed interface, not an existing deployed standard.

A conforming implementation MUST distinguish message delivery, semantic acceptance, evidence qualification, commitment, and execution authorization. An authenticated identity is not evidence of competence. A capability declaration is not a verified capability. Agreement is not commitment; commitment is not execution authorization.

The protocol MUST NOT grant additional permissions merely because a BU learns a more efficient interaction method. All learning and adaptation remain subject to applicable authority, consent, resource limits, and governance policy.

## 3. Logical objects

| Object | Responsibility |
|---|---|
| Brain Unit | Independently identifiable intelligence participant |
| Interaction Session | Scoped record of related exchanges |
| Message | Immutable communication event |
| Partner Profile | Declared or qualified description of a participant |
| Perspective Mapping | Directional, conditional translation between perspectives |
| Calling Request | Scoped request for intelligence or evidence |
| Echo Record | Response, residual, evidence, and uncertainty |
| Proposal | Candidate cooperation arrangement |
| Commitment | Explicit undertaking by an authorized participant |
| Structural Contract | Versioned organization of cooperation obligations |
| Verification Record | Evidence and verdict for a specified claim or outcome |
| Learning Candidate | Proposed reusable intelligence increment |

Every persistent object MUST have a stable identifier, version or revision, provenance, scope, and lifecycle status. Objects that depend on evidence SHOULD retain evidence references and validity conditions. UTN (Universal Type and Name) is a candidate mechanism for consistent object identification across systems.

## 4. Candidate primitive registry

The following sixteen primitives are organized into six functional families. The set is a research proposal; minimality, completeness, and independence remain open questions.

| Family | Primitive | Preconditions | Candidate output |
|---|---|---|---|
| Connection | GREET | Valid communication endpoint and permitted contact | Interaction opportunity |
| Connection | INTRODUCE | Identifiable sender and permitted disclosure | Declared partner profile |
| Exploration | INQUIRE | Scoped question and disclosure policy | Information request |
| Exploration | DISCLOSE | Authorized disclosure and relevant request or purpose | Profile or evidence fragment |
| Intelligence calling | CALL | Qualified or explicitly exploratory request, resource bounds | Calling request |
| Intelligence calling | ECHO | Correlated CALL and permitted response | Echo record |
| Negotiation | PROPOSE | Identified participants and candidate objective | Proposal |
| Negotiation | COUNTER | Referenced active proposal | Revised candidate proposal |
| Negotiation | ACCEPT | Exact proposal revision and authorized assent | Agreement record |
| Negotiation | DECLINE | Referenced request or proposal | Refusal and optional reason |
| Commitment | COMMIT | Agreed terms and authority to undertake obligation | Commitment record |
| Commitment | CONTRACT | Compatible commitments and required qualification | Structural contract candidate |
| Verification and adaptation | VERIFY | Identified claim, criteria, and evidence access | Verification record |
| Verification and adaptation | REVISE | Referenced object and revision authority | Candidate successor revision |
| Verification and adaptation | WITHDRAW | Identified undertaking or participation and applicable exit rules | Withdrawal or termination request |
| Verification and adaptation | LEARN | Authorized evidence and learning scope | Learning candidate |

### 4.1 Primitive semantics

GREET MUST NOT imply consent to further disclosure. INTRODUCE and DISCLOSE MUST distinguish self-declared information from independently verified information. INQUIRE MAY return a refusal, a partial response, or a request for clarification.

CALL MUST specify the intended outcome, relevant perspective, resource constraints, and expected response form. ECHO SHOULD identify the originating CALL, applicable conditions, evidence, and unresolved residuals. An echo may be negative or inconclusive. Silence MUST NOT be interpreted as agreement or proof of absence.

PROPOSE and COUNTER create candidate arrangements without imposing obligations. ACCEPT refers to a specific immutable proposal revision. A counterproposal supersedes an earlier candidate only according to explicit negotiation rules. COMMIT creates a distinct commitment record, including scope, authority, and expiry. CONTRACT organizes compatible commitments; it does not itself execute a task.

VERIFY MUST identify the object revision, criteria, evidence, and verdict. REVISE MUST preserve provenance and identify affected dependencies. WITHDRAW MUST respect existing obligations and authorized exit procedures; it cannot erase completed actions or historical evidence. LEARN creates a candidate learning asset, not an automatically deployed method.

## 5. Message envelope

The following JSON is an illustrative instance, not a complete JSON Schema or a claim of implemented interoperability.

```json
{
  "message_id": "msg-001",
  "conversation_id": "conv-001",
  "sender": "BU-A",
  "receiver": "BU-B",
  "primitive": "GREET",
  "protocol_version": "0.1.0",
  "timestamp": "2026-12-19T12:00:00Z",
  "correlation_id": null,
  "idempotency_key": "BU-A:conv-001:001",
  "perspective": "capability-discovery",
  "payload": {"purpose": "potential-cooperation"},
  "constraints": {},
  "evidence_refs": [],
  "authorization_refs": []
}
```

| Field | Requirement | Interpretation |
|---|---|---|
| message_id | Required | Unique immutable event identifier |
| conversation_id | Required | Session correlation scope |
| sender, receiver | Required | Participant identifiers; authentication is external |
| primitive | Required | Registered semantic operation |
| protocol_version | Required | Version used to interpret message |
| timestamp | Required | Claimed creation time; not proof of ordering |
| correlation_id | Conditional | Required for responses to prior messages |
| idempotency_key | Conditional | Required for retriable state-changing operations |
| perspective | Conditional | Required when interpretation depends on a perspective |
| payload | Required | Primitive-specific structured content |
| constraints | Required | Explicit constraints or empty object |
| evidence_refs | Required | Evidence references or empty array |
| authorization_refs | Required | Authority references or empty array |

Empty authorization references do not establish authority. A receiver MUST resolve applicable authorization independently. Unknown critical fields or unsupported semantic versions MUST cause explicit rejection or negotiation, not silent reinterpretation.

A production adapter SHOULD provide authenticated transport, replay protection, integrity verification, and durable correlation. Message timestamps alone MUST NOT determine causal order. State-changing messages SHOULD include expected object revisions to detect concurrent changes.

## 6. Protocol lifecycle

The lifecycle is a logical cooperation state model, not a mandatory sequence for every query. A session may contain multiple calls, proposals, and contracts, each with its own object state. Session state is a derived summary, not a substitute for object-level state.

| State | Typical entering event | Required gate |
|---|---|---|
| Unconnected | Session initialization | Contact policy |
| Introduced | INTRODUCE | Identity and disclosure checks |
| Exploring | INQUIRE, DISCLOSE, exploratory CALL/ECHO | Scoped exploration |
| Qualified | VERIFY | Relevant capability and mapping evidence |
| Negotiating | PROPOSE, COUNTER | Candidate arrangement and participants |
| Committed | COMMIT | Explicit authorized commitments |
| Contracted | CONTRACT plus qualification | Compatible obligations and contract validation |
| Executing | External authorized method activation | Method qualification and execution authorization |
| Verified | VERIFY | Outcome and process criteria evaluated |
| Closed | Completion or authorized termination | Outstanding obligations resolved or recorded |

DECLINE, WITHDRAW, timeout, and failure may terminate an interaction or return it to an earlier valid state. REVISE may reopen negotiation or invalidate a qualification. LEARN may occur at multiple states when evidence and permissions permit. It does not imply a lifecycle transition by itself.

A simple query may end after CALL/ECHO without forming a contract. A repeated qualified interaction may reuse an existing profile and mapping without repeating introductions. A contract involving consequential actions MUST still satisfy current authorization and qualification requirements.

## 7. State transition invariants

1. No commitment is inferred from GREET, INTRODUCE, DISCLOSE, ECHO, or silence.
2. ACCEPT MUST reference an exact proposal revision and MUST NOT implicitly create COMMIT.
3. CONTRACT MUST reference compatible, valid commitments and applicable approval conditions.
4. Contract formation MUST NOT automatically trigger execution.
5. Execution MUST be gated by qualified method, current authority, and resource constraints.
6. A failed or inconclusive verification MUST NOT be recorded as success.
7. A revision MUST NOT silently modify an accepted obligation or active contract.
8. A learning candidate MUST NOT modify shared protocol semantics without required approval.
9. Expired, revoked, or contradicted evidence MUST trigger appropriate requalification.
10. Historical records MUST preserve the distinction between observed events and inferred intelligence.

## 8. Progressive handshaking interface

| Level | Profile scope |
|---|---|
| P0 | Greeting, availability, purpose |
| P1 | Basic capability and interface declarations |
| P2 | Qualified capability evidence and validity conditions |
| P3 | Problem-specific perspectives, methods, and residuals |
| P4 | Cooperation roles, dependencies, and resource conditions |
| P5 | Contract references, commitments, and verification conditions |

These levels are disclosure scopes, not security classifications or mandatory steps. A caller SHOULD request only the information needed for the current task. Reusable profiles SHOULD be checked for version, expiry, and scope before reuse. Detailed profile structures are delegated to SPEC-002.

## 9. Perspective calling and partner intelligence

The default responsibility for learning how to call another BU belongs to the caller. The responder publishes qualified capabilities and relevant perspectives subject to disclosure policy. Both participants verify the interaction. Mapping computation may be deployed on either side or in a shared adapter when justified by total cost and authority constraints.

A candidate mapping interface is:

```text
map(source_perspective, target_perspective, input, context)
  -> mapped_input, residual, evidence, validity_conditions
```

Mappings are directional and conditional. A reverse mapping is a separate qualification problem. Two-Ways CCC may assist comparison but MUST NOT be treated as automatic proof of semantic equivalence.

An interaction SHOULD preserve useful mapping residuals and evidence for subsequent Partner Intelligence Learning, subject to retention permissions.

## 10. Negotiation and contract interface

A proposal SHOULD contain a shared objective, participant roles, candidate deliverables, resource limits, verification criteria, expiry, and unresolved issues. A commitment MUST identify its undertaking participant, accepted proposal revision, obligations, authority, and validity conditions.

A structural contract MUST identify its participants, compatible commitments, responsibilities, constraints, verification rules, exception procedures, and revision policy. A contract in this specification is a technical cooperation structure; it is not automatically a legally binding agreement.

SPEC-003 defines the detailed contract interface. SPEC-004 defines the method-generation and execution adapter. The contract-to-method residual MUST remain explicit whenever a contract cannot be fully covered by an existing executable method.

## 11. Verification and qualification

Candidate verdicts are `qualified`, `conditionally_qualified`, `rejected`, and `inconclusive`. A verdict MUST be scoped to a specific claim, object revision, criteria, and evidence set. Conditional qualification MUST include enforceable conditions. A confidence score MAY supplement a verdict but MUST NOT override missing authority or a hard constraint.

Verification SHOULD be separable from generation and execution, following MET (Method Evolution and Transfer). Independent verification is especially valuable when incentives conflict or when errors propagate across multiple BUs.

## 12. Failure handling and concurrency

| Failure | Required behavior |
|---|---|
| Malformed envelope | Reject without applying semantic state changes |
| Unsupported version | Negotiate a compatible version or reject |
| Unauthorized request | Deny without disclosing protected information |
| Duplicate state-changing message | Return prior outcome or safely deduplicate |
| Stale object revision | Reject conflicting update and request reconciliation |
| Timeout or missing echo | Record unknown outcome; retry only within policy |
| Incompatible commitments | Keep contract unqualified; reopen negotiation |
| Verification failure | Stop affected progression and record residual |
| Partial execution failure | Apply authorized compensation or escalation |
| Revoked capability | Invalidate affected qualification and re-evaluate dependencies |

Transport retries MUST NOT create duplicate commitments or duplicate external effects. Implementations SHOULD use durable event records and explicit expected revisions. Exactly-once external effects are not assumed; where external operations cannot be safely deduplicated, uncertain outcomes require reconciliation before retry.

Rollback of a protocol version or method does not necessarily reverse physical or external effects. Compensation and human escalation MUST be supported where appropriate.

## 13. Growing interaction protocol interface

![Growing interaction protocol intelligence](../figures/Fig-007-Growing-Interaction-Protocol-Intelligence.png)

The public semantic skeleton SHOULD remain stable while local interaction methods learn to select, order, compress, and reuse qualified primitives. Shared extensions require explicit agreement and compatibility qualification. Local methods MUST preserve public semantics, required evidence, and authorization gates.

A learning candidate SHOULD include parent method references, observed residuals, proposed delta, applicability conditions, expected benefits, verification plan, compatibility requirements, and rollback target.

MTE (Minimal Threshold Evolution) is a candidate principle for controlled incremental evolution. NCII provides a research direction for conditional inheritance of qualified intelligence. Neither principle removes the need for empirical qualification. SPEC-004 and RP-001 IHGIP provide the detailed learning and versioning interfaces.

## 14. Illustrative interaction trace

Consider BU-A, a market-pattern research coordinator, and BU-B, a pattern-matching specialist. The example is synthetic and does not imply investment effectiveness.

| Step | Primitive | Result |
|---|---|---|
| 1 | GREET | Contact opportunity |
| 2 | INTRODUCE | BU-B declares pattern-search capability |
| 3 | INQUIRE / DISCLOSE | VIP sequence and anchor-framing interface disclosed |
| 4 | VERIFY | Interface qualified for a synthetic dataset |
| 5 | CALL / ECHO | Sample pattern occurrences and residuals returned |
| 6 | PROPOSE / COUNTER | Candidate research workload and limits refined |
| 7 | ACCEPT | Exact proposal revision agreed |
| 8 | COMMIT | Each participant records its authorized obligations |
| 9 | CONTRACT / VERIFY | Cooperation contract formed and qualified |
| 10 | External method activation | Qualified FIU executes under separate authority |
| 11 | VERIFY | Results and process evaluated |
| 12 | LEARN | Candidate reusable calling method recorded |

A later session MAY reuse the qualified interface and mapping. If BU-B changes its VIP encoding, the affected mapping MUST be requalified before reuse. A third BU may provide independent statistical verification without being granted authority to alter the research contract.

## 15. MVP conformance tests

| Test | Expected result |
|---|---|
| T01 Valid greeting | Opportunity created; no commitment |
| T02 Unauthorized disclosure | Denied; protected payload not released |
| T03 Correlated call and echo | Response linked to correct request |
| T04 Accept without commit | Agreement recorded; no obligation activated |
| T05 Commit replay | No duplicate obligation |
| T06 Incompatible contract | Qualification rejected |
| T07 Contract without execution authority | Execution blocked |
| T08 Stale mapping | Requalification required |
| T09 Failed verification | Failure or inconclusive verdict retained |
| T10 Unauthorized protocol revision | Shared semantics unchanged |
| T11 Concurrent conflicting revisions | Conflict detected and reconciled |
| T12 Qualified local method reuse | Equivalent required semantics preserved |

A minimal implementation SHOULD use deterministic handlers, an append-only event log, a versioned object registry, and explicit policy checks. The tests above are proposed acceptance tests; no passing results are asserted.

## 16. Evaluation and research boundaries

Evaluate the protocol against fixed API calls and standardized capability-discovery/task interaction baselines. Hold base models, tasks, tools, and resource budgets constant where possible. Measure task quality, total interaction cost, message rounds, failed calls, unauthorized transition attempts, recovery cost, and qualified method reuse. Include one-off and repeated interactions, stale profiles, and capability perturbations.

Protocol overhead may exceed benefits for simple tasks. A lower message count is not sufficient evidence of improvement if semantic accuracy, verification quality, or governance degrades. The BUSI E0–E5 experiment and specialized IHGIP experiments SHOULD isolate these effects through ablations.

## 17. Related specifications and research homes

- [BUSI-003 — Interaction Primitives](../papers/BUSI-003-Brain-Unit-Society-Interaction-Primitives.md)
- [BUSI-004 — Progressive Handshaking](../papers/BUSI-004-Progressive-Handshaking-and-Caller-Side-Mapping.md)
- [BUSI-009 — Growing Interaction Protocol Intelligence](../papers/BUSI-009-Growing-Interaction-Protocol-Intelligence.md)
- [SPEC-002 — Digital Handshaking and Partner Profile](SPEC-002-Digital-Handshaking-and-Partner-Profile.md)
- [SPEC-003 — Structural Cooperation Contract](SPEC-003-Structural-Cooperation-Contract.md)
- [SPEC-004 — Growing Protocol and Cooperation Method Interface](SPEC-004-Growing-Protocol-and-Cooperation-Method-Interface.md)
- [RP-001 — Intelligence Handshaking and Growing Interaction Protocols](../relay/RP-001-Intelligence-Handshaking-and-Growing-Interaction-Protocols/README.md)

The parent BUSI specification establishes the common semantic interface. RP-001 is the primary research home for detailed primitive schemas, lifecycle transition tables, protocol adapters, and compatibility experiments. Relative links target the planned repository layout and require verification during release assembly.

## 18. Open residuals

Primitive minimality, formal compositional semantics, distributed agreement under partial failure, multi-party negotiation, cross-version compatibility, evidence portability, and autonomous protocol discovery remain open research problems. The current draft deliberately does not prescribe a consensus algorithm, authentication provider, or universal trust score.

The engineering objective is not to force every interaction through a long protocol. It is to make the necessary intelligence structures explicit, reusable, verifiable, and capable of qualified growth.

> Stable public semantics, qualified structural transitions, and learnable local interaction methods form the candidate foundation of a growing intelligence society.
