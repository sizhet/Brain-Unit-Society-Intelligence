# SPEC-001 — Interaction Primitives and Message Envelope

**Intelligence Handshaking and Growing Interaction Protocols (IHGIP)**  
Parent research: Brain Unit Society Intelligence (BUSI), RP-001  
Version: 0.1.0 | Research date: 2026-12-19  
Status: Candidate engineering specification | Evidence: EV0–EV1

## 1. Purpose and scope

This specification defines a candidate semantic interface for interactions among independently growing Brain Units (BUs). It operationalizes the sixteen primitives proposed in IHGIP-002, without prescribing a particular transport, programming language, model architecture, or physical deployment topology. Its purpose is to make interactions capable of producing explicit, inspectable intelligence structures rather than merely exchanging messages.

The terms MUST, SHOULD and MAY express requirements of this proposed interface, not claims about an existing implementation or an adopted standard. Conformance to message syntax alone does not establish semantic correctness, authority, partner credibility, or successful cooperation.

![Interaction primitives and structure generation](../figures/Fig-003-Interaction-Primitives-and-Structure-Generation.png)

## 2. Design invariants

- A primitive has a stable public meaning; a local method may learn how to compose primitives without silently changing that meaning.
- A message is a request, assertion or evidence carrier, not proof of its own truth.
- Generated structures MUST remain distinguishable from qualified structures.
- Qualification MUST remain distinguishable from authorization.
- Acceptance MUST NOT imply commitment, and commitment MUST NOT imply permission to execute.
- Every consequential transition MUST identify its relevant context, version, evidence and authority.
- Unresolved residuals MUST remain visible rather than being silently converted into success.
- Reuse MUST be conditional on the continued validity of dependencies.

## 3. Primitive registry

The following registry is the proposed public vocabulary. The sixteen entries are candidates, not a demonstrated minimal or complete algebra.

| Family | Primitive | Principal input | Candidate output |
|---|---|---|---|
| Connection | GREET | Identity reference, intent | Interaction availability record |
| Connection | INTRODUCE | Scoped profile reference | Partner profile record |
| Exploration | INQUIRE | Question, perspective, scope | Scoped information request |
| Exploration | DISCLOSE | Requested scope, permitted data | Disclosure record |
| Intelligence calling | CALL | Method reference, inputs, constraints | Invocation request |
| Intelligence calling | ECHO | Invocation reference, response | Response and evidence record |
| Negotiation | PROPOSE | Candidate cooperation structure | Versioned proposal |
| Negotiation | COUNTER | Proposal reference, delta | Revised proposal |
| Negotiation | ACCEPT | Exact proposal version | Acceptance record |
| Negotiation | DECLINE | Target reference, reason code | Refusal record |
| Commitment | COMMIT | Accepted scope, authority, conditions | Scoped commitment |
| Commitment | CONTRACT | Commitments, obligations, constraints | Structural cooperation contract |
| Verification and adaptation | VERIFY | Target, criteria, evidence | Verification record |
| Verification and adaptation | REVISE | Target version, delta, justification | Candidate revision |
| Verification and adaptation | WITHDRAW | Target, scope, applicable conditions | Withdrawal record |
| Verification and adaptation | LEARN | Experience, residuals, candidate method | Candidate intelligence increment |

## 4. Primitive-specific semantic contracts

| Primitive | Preconditions | Transition and validation responsibility |
|---|---|---|
| GREET | Addressable recipient; permitted contact | Record availability or unknown status; do not infer capability or trust. |
| INTRODUCE | Permitted disclosure scope | Bind profile to source, version and provenance; retain unverified claims as claims. |
| INQUIRE | Defined question and perspective | Register request and scope; enforce rate and disclosure constraints. |
| DISCLOSE | Disclosure authority and applicable request or declared purpose | Release only permitted fields; record provenance, omissions and validity conditions. |
| CALL | Qualified interface, valid inputs and applicable execution authority | Register invocation; validate resource limits and idempotency before effects. |
| ECHO | Correlatable invocation or explicitly identified unsolicited context | Return result, failure or partial evidence; do not equate response with verification. |
| PROPOSE | Defined objective and candidate participants | Create a versioned candidate, not a binding agreement. |
| COUNTER | Existing proposal version | Record delta and parent; reject stale-base changes or explicitly rebase. |
| ACCEPT | Identified proposal version and authorized expression of agreement | Record acceptance of that version only; do not manufacture other parties' acceptance. |
| DECLINE | Identified request or proposal | Record refusal; preserve applicable existing obligations. |
| COMMIT | Accepted scope, verified authority, feasible conditions | Create commitment with expiry and conditions; unresolved prerequisites remain explicit. |
| CONTRACT | Required commitments and coherent obligation structure | Generate candidate contract; qualification and activation are separate gates. |
| VERIFY | Identified target, criteria and evidence | Record pass, fail, inconclusive or partial outcome with provenance. |
| REVISE | Identified base version and revision authority | Create candidate revision; assess affected dependencies and required renewed consent. |
| WITHDRAW | Identified target and applicable withdrawal conditions | Record requested or effective withdrawal separately; preserve audit and outstanding obligations. |
| LEARN | Permitted experience and explicit learning scope | Generate candidate intelligence increment; retention and deployment require independent qualification. |

These operations may be composed, repeated, branched or invoked recursively. No universal sequence is imposed. SPEC-003 defines the lifecycle and permissible state transitions in greater detail.

## 5. Unified transition interface

```text
transition(primitive, state, message, context)
  -> {next_state, outputs, evidence_refs, residuals, status}
```

The state is scoped to the relevant interaction, proposal, contract, invocation or method asset. The transition function SHOULD be deterministic given recorded inputs for deterministic operations. Model-generated proposals may be nondeterministic; their actual outputs and relevant model configuration SHOULD be recorded where permitted.

A rejected operation MUST NOT silently advance the target business state. Security audit records may still be appended. A pending operation is not a completed operation. A partial outcome MUST identify which outputs are usable and which remain unresolved.

## 6. Message envelope

The envelope separates stable routing and semantic metadata from primitive-specific payloads. The following is an illustrative GREET message, not evidence of a deployed protocol.

```json
{
  "message_id": "msg-001",
  "conversation_id": "conv-001",
  "sender": "BU-A",
  "receiver": "BU-B",
  "primitive": "GREET",
  "protocol_version": "0.1.0",
  "perspective": "capability-discovery",
  "payload": {"purpose": "potential-cooperation"},
  "constraints": {},
  "evidence_refs": [],
  "authorization_refs": []
}
```

An empty authorization array does not grant permission. This example assumes a separately established policy permitting a minimal greeting. The sender field is an asserted identifier until bound to authenticated transport or equivalent identity evidence.

| Field | Type | Requirement |
|---|---|---|
| message_id | nonempty string | Required; unique within authenticated sender namespace |
| conversation_id | nonempty string | Required; interaction correlation |
| sender, receiver | nonempty string | Required; resolvable participant identifiers |
| primitive | registry enum | Required; exact public primitive name |
| protocol_version | string | Required; supported semantic version |
| perspective | string | Required; registered or explicitly mapped perspective |
| payload | object | Required; primitive-specific schema |
| constraints | object | Required; empty object allowed where policy permits |
| evidence_refs | array of strings | Required; references may be empty but claims remain unqualified |
| authorization_refs | array of strings | Required; references must be independently validated when needed |
| in_reply_to | string | Conditional; required for a response to a specific message |
| target_ref, target_version | strings | Conditional; required for version-sensitive operations |
| idempotency_key | string | Conditional; required for effectful retries |
| expires_at | RFC 3339 timestamp | Optional; mandatory when applicable policy requires expiry |
| extensions | object | Optional; namespaced, versioned extensions |

Unknown critical extensions MUST cause rejection or explicit negotiation. Noncritical extensions MAY be ignored only when doing so preserves semantics and constraints. Transport authentication, integrity protection and confidentiality are deployment responsibilities; this envelope does not implement them.

## 7. Payload examples and version binding

A proposal and its acceptance MUST refer to the same immutable proposal version. For example, a PROPOSE payload may contain `proposal_id: prop-001`, `proposal_version: 1`, `objective_ref: obj-001` and `obligation_refs: [O1, O2]`. A subsequent COUNTER may create version 2 with `base_version: 1` and a typed delta. ACCEPT for version 1 MUST NOT be interpreted as acceptance of version 2.

A CALL payload SHOULD identify the method, method version, input references, expected output schema, resource budget and verification criteria. An ECHO SHOULD identify the invocation, result status, output references and evidence. A successful transport response is not sufficient evidence of task completion.

A LEARN payload SHOULD identify source experience, residual type, candidate method, parent version, qualification plan and proposed reuse conditions. LEARN does not activate a new method or modify the public registry.

## 8. Validation pipeline

```text
receive -> parse -> authenticate -> check version
        -> validate envelope and payload
        -> resolve references and dependencies
        -> check lifecycle and semantic preconditions
        -> check qualification and authorization
        -> deduplicate / reserve resources
        -> apply transition -> persist evidence -> respond
```

The precise order MAY vary where equivalent safeguards are maintained. Cheap rejection checks SHOULD precede expensive localization or model calls. Authorization MUST precede protected disclosure and external effects. Resource reservation and effect recording require an atomic or recoverable design appropriate to the deployment.

Suggested status values are `accepted`, `pending`, `partial`, `rejected`, `failed`, and `duplicate`. These are operation statuses, not primitive names or contract lifecycle states. A duplicate response SHOULD reference the original outcome. A rejected response SHOULD provide a safe, actionable reason without leaking protected information.

Suggested residual codes include `UNKNOWN_PRIMITIVE`, `UNSUPPORTED_VERSION`, `INVALID_PAYLOAD`, `UNRESOLVED_REFERENCE`, `SEMANTIC_MISMATCH`, `STALE_TARGET`, `MISSING_EVIDENCE`, `UNQUALIFIED_METHOD`, `AUTHORIZATION_REQUIRED`, `RESOURCE_LIMIT`, and `DEPENDENCY_INVALIDATED`. Residual records SHOULD carry scope, severity, evidence references and candidate recovery action.

## 9. Composition and growing interaction methods

A composite interaction method is a versioned structure containing primitive references, data dependencies, preconditions, branches, verification points and failure handling. For example, INQUIRE–DISCLOSE–VERIFY may become a reusable capability-checking method. Its qualification depends on the partner, perspective, profile version and evidence validity.

The public primitive registry is distinct from qualified shared extensions and learnable local methods. A local method MAY optimize profile selection, calling order or repeated inquiry. It MUST NOT bypass disclosure constraints, fabricate commitments, or reinterpret public semantics. A shared extension requires compatible semantics and confirmation by affected participants before use. MTE (Minimal Threshold Evolution) provides a candidate approach to small controlled method changes; MET (Method Evolution and Transfer) provides the separation of generation, execution and verification.

## 10. Offline preparation and online processing

Offline preparation MAY construct primitive dispatch tables, payload validators, perspective dictionaries, qualified adapters, profile indexes and reverse dependency indexes. Online processing selects the relevant structures, checks current validity and executes only the necessary interaction path.

A cached qualification SHOULD identify its dependency versions, evidence, expiry and scope. A change in a partner interface SHOULD invalidate affected mappings rather than indiscriminately discarding all partner knowledge. Unaffected mappings may be reused only if their independence is supported by the dependency record. This is a candidate secondary intelligence structure, not a demonstrated performance improvement.

## 11. Minimal reference pseudocode

```python
def handle(message, context, store):
    envelope = validate_envelope(message)
    principal = authenticate(context, envelope.sender)
    validate_version_and_payload(envelope)
    refs = resolve_references(envelope, store)
    check_preconditions(envelope, refs, context)
    check_authorization(principal, envelope, refs, context)
    key = scoped_idempotency_key(principal, envelope)
    with store.transaction():
        previous = store.lookup_outcome(key)
        if previous is not None:
            ensure_same_request(previous, envelope)
            return duplicate_of(previous)
        result = apply_candidate_transition(envelope, refs, context)
        validate_transition_result(result)
        store.record_transition_and_outbox(key, result)
    return result
```

This is interface-level pseudocode, not runnable software. External effects SHOULD be dispatched from a durable outbox or equivalent recovery mechanism, with downstream idempotency and reconciliation. A local transaction alone cannot guarantee exactly-once effects across independent systems. Implementations must also guard against concurrent changes to resolved references between validation and commit.

## 12. Conformance test plan

| Test | Scenario | Expected invariant |
|---|---|---|
| T01 | Valid GREET | Availability record only; no capability qualification |
| T02 | Unknown primitive | Reject without business-state mutation |
| T03 | Unsupported protocol version | Explicit incompatibility or negotiation |
| T04 | Spoofed sender | Reject protected interaction |
| T05 | Unauthorized DISCLOSE | No protected data released |
| T06 | CALL with unqualified method | No execution |
| T07 | Duplicate effectful CALL | No repeated effect under supported idempotency conditions |
| T08 | ACCEPT stale proposal | No acceptance of newer version |
| T09 | ACCEPT without COMMIT | No commitment created |
| T10 | CONTRACT with missing commitments | Candidate remains unqualified or rejected |
| T11 | VERIFY insufficient evidence | Inconclusive or fail, not pass |
| T12 | REVISE changes dependency | Affected qualification invalidated |
| T13 | WITHDRAW active obligation | Apply contract rules; do not erase history |
| T14 | LEARN unqualified candidate | No automatic deployment |
| T15 | Replay with changed payload | Reject conflicting idempotency key |
| T16 | Interrupted external dispatch | Reconcile pending effects without falsely reporting completion |
| T17 | Concurrent proposal revisions | Preserve version consistency and explicit conflicts |
| T18 | Unknown critical extension | Reject or negotiate before processing |

These tests are proposed, not executed. Deterministic conformance evidence would support EV2 only for the tested implementation and conditions. Comparative claims require separate controlled experiments.

## 13. Comparative validation and open residuals

Compare against a strong fixed API baseline and standardized capability discovery/task interaction. Measure total processing cost, message count, latency, invalid transitions, incorrect calls, recovery cost and task quality. Include one-off tasks, repeated tasks, stale profiles and incompatible versions. Do not count reduced messages as a benefit when necessary verification has been removed.

Open questions include primitive minimality, semantic completeness, multi-party agreement, recursive composition, cross-protocol translation, privacy-preserving evidence exchange, and autonomous extension qualification. Existing messaging and agent interaction standards are potential adapters and baselines; their current capabilities require independent literature and specification review.

## 14. Specification dependencies

- [IHGIP-002 — Interaction Primitives](../papers/IHGIP-002-Brain-Unit-Society-Interaction-Primitives.md)
- [SPEC-002 — Progressive Digital Handshaking Profile](SPEC-002-Progressive-Digital-Handshaking-Profile.md)
- [SPEC-003 — Interaction Lifecycle and State Transitions](SPEC-003-Interaction-Lifecycle-and-State-Transitions.md)
- [SPEC-004 — Negotiation and Cooperation Contract](SPEC-004-Negotiation-and-Cooperation-Contract.md)
- [SPEC-005 — Contract-to-FIU and Calling Path Adapter](SPEC-005-Contract-to-FIU-and-Calling-Path-Adapter.md)
- [SPEC-006 — Protocol Learning, Qualification and Versioning](SPEC-006-Protocol-Learning-Qualification-and-Versioning.md)

## 15. Closing engineering principle

Stable primitive semantics should enable independently growing interaction methods. A message is not merely a communication event: it may initiate a qualified transformation of an intelligence structure. The transformation, its evidence, its residuals and its authority must remain separately inspectable.

This specification is a research design at EV0–EV1. It does not claim implementation, interoperability certification, security certification or measured computational advantage. Planned links and figure references require repository-wide release verification.
