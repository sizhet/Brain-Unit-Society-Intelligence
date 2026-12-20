# SPEC-003 — Interaction Lifecycle and State Transitions

**Intelligence Handshaking and Growing Interaction Protocols (IHGIP)**  
Parent research: Brain Unit Society Intelligence (BUSI)  
Author: Sizhe Tan  
Research date: 2026-12-19  
Version: v0.1.0  
Status: Candidate engineering specification; EV0–EV1

## 1. Purpose and scope

This specification defines a logical lifecycle for interaction among independently growing Brain Units (BUs). It connects the primitive semantics of [SPEC-001](SPEC-001-Interaction-Primitives-and-Message-Envelope.md) and the disclosure profiles of [SPEC-002](SPEC-002-Progressive-Digital-Handshaking-Profile.md) to negotiation, commitment, contract formation, executable cooperation, verification and learning.

The lifecycle is a state organization skeleton rather than a mandatory workflow. An implementation may use a finite-state machine, event-sourced aggregate, typed graph or distributed orchestration service, provided that the observable transition semantics and safety invariants are preserved. The state names describe qualified milestones, not elapsed time, message counts or degrees of trust.

The capitalized MUST, SHOULD and MAY terms below express proposed conformance requirements within this research specification. They do not imply adoption as an external standard or completed implementation.

## 2. Engineering invariants

1. Message reception MUST NOT itself establish semantic acceptance.
2. A declared capability MUST NOT be treated as qualified without relevant evidence.
3. ACCEPT, COMMIT and execution authorization MUST remain distinct.
4. A contract MUST NOT be treated as an executable method merely because its structure is complete.
5. A transition MUST identify its target, applicable version, preconditions and resulting evidence or residual.
6. Reuse MUST preserve context, validity, dependencies and authorization constraints.
7. Local learning MUST NOT silently change shared primitive semantics or another participant's obligations.
8. Recovery MUST NOT erase historical commitments, execution effects or verification records.
9. Unknown or conflicting evidence MUST NOT be silently converted into a positive qualification decision.
10. Resource limits, withdrawal conditions and governance policies MUST remain enforceable throughout the lifecycle.

These invariants are independent of the number of messages required to reach a milestone. A short interaction is desirable only if it preserves the necessary semantics and evidence.

## 3. Canonical lifecycle milestones

| State | Meaning | Minimum entry evidence |
|---|---|---|
| Unconnected | No established interaction context | Local discovery intent, if any |
| Introduced | A usable interaction context exists | Identity binding and permitted interaction scope |
| Exploring | Relevant capabilities or problem perspectives are being examined | Scoped inquiry or equivalent exploration record |
| Qualified | A candidate interaction or cooperation scope is qualified | Applicable capability, mapping and constraint evidence |
| Negotiating | A versioned candidate cooperation proposal is under consideration | Proposal and identified participants |
| Committed | Required scoped commitments have been established | Valid commitment records for the selected agreement |
| Contracted | A structural cooperation contract is formed and qualified | Contract version, obligations, dependencies and commitment coverage |
| Executing | A qualified and authorized method instance is active | Method qualification, authorization and execution identifier |
| Verified | A terminal execution outcome has been assessed against criteria | Verification record including failures or unresolved residuals |
| Closed | The interaction instance has been explicitly concluded | Closure reason and disposition of outstanding obligations |

Verified does not mean successful. Verification can report satisfied, failed, partial or indeterminate obligations. Closed does not mean all obligations were fulfilled; cancellation, breach or unresolved obligations must remain visible.

Suspended, disputed and recovering are orthogonal operational conditions rather than additional mandatory milestones. An implementation may expose them as substates. A closed instance is not silently reopened; a successor instance references its lineage.

## 4. State organization and granularity

A single conversation-wide state is insufficient for concurrent cooperation. Maintain independently identified state records for the interaction instance, partner relation, proposal, commitment, contract and execution instance. A conversation may contain multiple proposals and executions, each with its own revision and evidence. The lifecycle milestone is a projection for a particular scope, not a substitute for these underlying records.

For example, BU-A may have a qualified relationship with BU-B for peak detection while simultaneously exploring a new normalization capability. A contract may remain active while a candidate amendment is negotiated. An execution may be suspended without invalidating every partner capability.

P0–P5 are disclosure profile granularities, not lifecycle states. A P2 profile may be reused during negotiation, and a P5 profile does not itself establish a new commitment. Implementations MUST keep profile level, evidence status, lifecycle milestone and authority distinct.

## 5. Primitive-to-transition registry

| Primitive | Typical source scope | Candidate effect | Required guard |
|---|---|---|---|
| GREET | Unconnected or existing context | Establish availability context | Identity and communication policy |
| INTRODUCE | Unconnected / Introduced | Establish or update introduction | Permitted disclosure and identity binding |
| INQUIRE | Introduced or later | Enter or continue exploration | Scoped request and budget |
| DISCLOSE | Exploring or later | Add capability or problem evidence | Disclosure authorization and provenance |
| CALL | Qualified or later | Create a scoped invocation | Qualified interface and invocation authority |
| ECHO | Pending invocation | Record response and residual | Correlation and response validation |
| PROPOSE | Qualified or permitted exploration | Create negotiation candidate | Identified scope, participants and version |
| COUNTER | Negotiating | Create successor proposal | Target revision and change authority |
| ACCEPT | Negotiating | Record agreement to exact proposal | Valid proposal and participant authority |
| DECLINE | Pending request or proposal | Reject scoped candidate | Target correlation |
| COMMIT | Accepted proposal | Record scoped commitment | Capacity, authority, terms and validity |
| CONTRACT | Committed | Form candidate contract; qualify before Contracted | Required commitments and obligation coverage |
| VERIFY | Any verifiable target | Record assessment; advance only if milestone guard holds | Criteria, evidence and verifier authority |
| REVISE | Any revisable target | Create candidate successor and requalification work | Revision authority and dependency analysis |
| WITHDRAW | Any withdrawable target | Record withdrawal and affected obligations | Applicable withdrawal rules |
| LEARN | Evidence-bearing context | Propose learning asset | Learning permission, provenance and qualification policy |

No new public primitive is introduced by this specification. Execution start, authorization checks, timeout processing and closure may be local service events, or be represented through an agreed protocol adapter. They are not automatically additional wire primitives. CALL may invoke a read-only qualified service before a cooperation contract exists, provided its own authority and scope are satisfied; it must not bypass contract requirements for contracted work.

## 6. Unified transition contract

The proposed transition function is:

```text
transition(state, message_or_local_event, context)
  -> (new_state, generated_objects, evidence, residuals, status)
```

The context includes policy version, participant identity, resource budget, dependency versions, qualification records and authorization references. Status is one of applied, rejected, deferred, duplicate or conflict. A rejected transition preserves the prior business state while allowing an audit record. A deferred transition records unresolved prerequisites and does not imply acceptance.

A transition record SHOULD include an event identifier, target identifier, expected revision, previous and resulting milestone, evidence references, residual codes, policy version and timestamp. State-changing events MUST be attributable to an authenticated actor or authorized local service.

## 7. Candidate state record

```json
{
  "interaction_id": "int-001",
  "conversation_id": "conv-001",
  "participants": ["BU-A", "BU-B"],
  "scope": "market-pattern-occurrence-research",
  "milestone": "Exploring",
  "revision": 3,
  "operational_condition": "normal",
  "profile_refs": ["profile-B-v1"],
  "mapping_refs": [],
  "proposal_refs": [],
  "commitment_refs": [],
  "contract_refs": [],
  "execution_refs": [],
  "evidence_refs": [],
  "authorization_refs": [],
  "pending_residuals": ["MISSING_EVIDENCE"],
  "protocol_version": "0.1.0"
}
```

This illustrative record is not evidence of a qualified interaction. Empty evidence and authorization arrays cannot establish permission for protected actions. Identifiers are placeholders. An implementation must resolve them against authoritative records and validate their scope and validity.

## 8. Flexible paths, fast paths and recursion

The canonical progression is Unconnected → Introduced → Exploring → Qualified → Negotiating → Committed → Contracted → Executing → Verified → Closed. This describes one complete cooperation path, not a mandatory sequence of network exchanges.

A returning caller MAY reuse an introduction, qualified capability and directional mapping to enter a qualified interaction directly. A previously agreed contract MAY be instantiated again only when its reuse terms, commitments, authorization and current method qualification permit it. A simple information query MAY finish without negotiation or contract formation. A failed mapping MAY return the affected scope to exploration while retaining unrelated qualified knowledge.

Fast paths MUST satisfy the same semantic guards as the expanded path. Skipping a message is not equivalent to skipping an obligation. Implementations SHOULD retain the evidence explaining why a milestone was inherited rather than recomputed.

Recursive cooperation may create child interaction instances for specialized tasks. Each child MUST carry a parent reference, bounded delegated authority, resource allocation and result obligations. A parent cannot infer child success from mere completion; it must assess the returned evidence. Recursive depth and total resource consumption must be bounded.

## 9. Revision, withdrawal and recovery

A counterproposal creates a new proposal revision. Acceptance and commitment bind to exact terms, not merely a conversation identifier. A material revision MUST trigger requalification of affected commitments and obligations. An amendment cannot silently replace an active contract.

Withdrawal of a proposal is different from withdrawal of an established commitment. The latter requires evaluation of the agreed exception and termination rules, including outstanding work and compensation where applicable. A withdrawal request is not necessarily an authorized cancellation.

Recovery distinguishes reversible local state changes from external effects. A software rollback cannot undo an already delivered result or external transaction. Where compensation is possible, it requires an explicit qualified and authorized method. Otherwise the residual and accountability record remain open.

Suggested residuals include STALE_TARGET, MISSING_EVIDENCE, SEMANTIC_MISMATCH, UNQUALIFIED_METHOD, DEPENDENCY_INVALIDATED and RESOURCE_LIMIT, consistent with SPEC-001. Additional candidate lifecycle residuals are COMMITMENT_CONFLICT, TRANSITION_NOT_PERMITTED and RECOVERY_REQUIRED. These extensions require registry reconciliation before release.

## 10. Conditional inheritance and local invalidation

Maintain a reverse dependency index from profile, mapping, proposal, contract, method, evidence and policy versions to dependent qualification records. When a dependency changes, localize the affected subgraph rather than resetting the entire conversation.

For example, a change from zero-based to one-based occurrence indices invalidates mappings and verification rules that depend on index conventions. It need not invalidate the responder's unrelated availability record. A revoked authorization, however, must block affected future actions immediately according to the applicable policy.

A successor record can inherit evidence only if the relevant semantic conditions, context and validity interval still hold. Weak evidence may guide candidate discovery but must not be promoted to strong qualification by inheritance alone. This is a candidate application of NCII conditional inheritance and SISL secondary intelligence structures.

## 11. Reference processing procedure

```text
process(event):
    authenticate_actor(event)
    validate_envelope_and_version(event)
    begin_atomic_local_transaction()
    if duplicate_with_same_digest(event):
        return recorded_outcome(event)
    if identifier_reused_with_different_digest(event):
        return conflict
    state = load_target(event.target)
    check_expected_revision(state, event)
    resolve_dependencies_and_evidence(event, state)
    evaluate_semantic_preconditions(event, state)
    evaluate_qualification_and_authority_separately(event)
    enforce_resource_and_policy_constraints(event)
    result = compute_candidate_transition(state, event)
    validate_resulting_invariants(result)
    persist_state_evidence_and_outbox_atomically(result)
    commit_local_transaction()
    return result
```

This pseudocode describes local atomicity, not distributed exactly-once execution. External calls should use stable idempotency keys where supported, durable intent records, reconciliation and explicit unknown-outcome handling. Concurrent revisions should use compare-and-set or equivalent conflict detection. Multi-party commitments require explicit participant confirmation; local transaction success is not global agreement.

## 12. Bottom-up market-pattern cooperation example

BU-A coordinates research, BU-B supplies pattern occurrence records, and BU-C independently validates the evidence. The example is a protocol design exercise, not a completed market algorithm experiment.

| Step | Event | Expected result |
|---|---|---|
| 1 | GREET / INTRODUCE | Scoped introduction |
| 2 | INQUIRE / DISCLOSE | Relevant capability and interface records |
| 3 | VERIFY mapping and capability | Qualified scope if evidence suffices |
| 4 | PROPOSE / COUNTER / ACCEPT | Versioned agreement on deliverables |
| 5 | COMMIT by required participants | Scoped commitment coverage |
| 6 | CONTRACT and qualification | Contracted milestone |
| 7 | Local method generation, qualification and authorization | Eligible execution instance |
| 8 | CALL / ECHO | Occurrence records and validation results |
| 9 | VERIFY | Explicit outcome and unresolved residuals |
| 10 | LEARN and local closure | Candidate reusable assets and closed instance |

The obligation graph includes freezing the research request, producing occurrence records, independent validation and report integration. If BU-C becomes unavailable before execution, the affected validation obligation is not silently removed. The system localizes an alternative, revises the contract if required and requalifies the method. If no authorized alternative exists, it suspends or closes with an explicit incomplete outcome.

## 13. Computational economy and lifecycle learning

A lifecycle method may learn which qualified states can be inherited, which evidence can be prepared offline and which interactions can be compressed into composite methods. The stable state semantics remain unchanged unless a shared revision is explicitly qualified and accepted.

For N comparable interactions, let B denote baseline cost per interaction, F initial preparation cost, R recurring cost after reuse, and U(N) maintenance and recovery cost. Reuse is economical only if F + NR + U(N) < NB at comparable quality and authority compliance. For illustrative values F=30, B=12, R=7 and U(N)=N, the break-even threshold is N>7.5. These are hypothetical units, not measured results.

Record unnecessary transitions, repeated inquiries, false qualification, invalid fast paths, recovery work and missed obligations as learning residuals. Candidate improvements should be evaluated against a strong cached fixed-workflow baseline as well as the E0–E4 IHGIP treatments. Measure total cost across participants, not merely the caller's message count.

## 14. Candidate conformance tests

| ID | Test condition | Expected result |
|---|---|---|
| T01 | Valid introduction | Introduced with identity evidence |
| T02 | Unverified capability claim | No qualified milestone |
| T03 | Valid scoped qualification | Qualified |
| T04 | ACCEPT without COMMIT | Agreement only |
| T05 | COMMIT without authority | Rejected |
| T06 | Missing required participant commitment | Contracted blocked |
| T07 | Qualified contract but no method | Executing blocked |
| T08 | Qualified method but no execution authority | Executing blocked |
| T09 | Duplicate event with identical digest | Prior outcome; no duplicate effect |
| T10 | Reused identifier with different payload | Conflict |
| T11 | Concurrent counterproposals | Explicit version conflict or branches |
| T12 | Stale mapping on fast path | Requalification required |
| T13 | Valid historical evidence reuse | Guarded milestone inheritance |
| T14 | Unrelated profile change | Unaffected qualification retained |
| T15 | Revoked authorization | Affected future actions blocked |
| T16 | Failed verification | Verified with failure, not success |
| T17 | Unauthorized withdrawal of commitment | Rejected or disputed |
| T18 | Unknown external execution outcome | Recovery and reconciliation |
| T19 | Child exceeds delegated budget | Child action blocked |
| T20 | Learning proposes incompatible shared semantics | No unilateral deployment |
| T21 | Closure with outstanding obligation | Explicit unresolved disposition |
| T22 | Replay against obsolete contract revision | Rejected or deferred |

These tests are proposed, not executed. Deterministic fixtures should establish expected state, generated records, residuals and absence of unauthorized side effects. Distributed tests should additionally inject duplicate delivery, network partition, delayed responses and partial failure.

## 15. Dependencies, open residuals and closing principle

- [SPEC-001](SPEC-001-Interaction-Primitives-and-Message-Envelope.md): public primitive and message semantics.
- [SPEC-002](SPEC-002-Progressive-Digital-Handshaking-Profile.md): profile qualification and directional partner knowledge.
- [SPEC-004](SPEC-004-Negotiation-and-Cooperation-Contract.md): commitment and contract semantics.
- [SPEC-005](SPEC-005-Contract-to-FIU-and-Calling-Path-Adapter.md): method generation and execution adapter.
- [SPEC-006](SPEC-006-Protocol-Learning-Qualification-and-Versioning.md): qualified learning and version evolution.

Related research interfaces include MET (Method Evolution and Transfer), FIU composition, DSMEI perspective interaction, SISL secondary structures, NCII conditional inheritance and MTE (Minimal Threshold Evolution). MTE and MET are distinct research concepts.

Open residuals include distributed agreement semantics, concurrent multi-party negotiation, lifecycle projection consistency, bounded recursive cooperation, evidence expiration, recovery of external effects and the empirical cost of qualification. The proposed architecture is EV0–EV1; neither conformance nor comparative advantage has been established. Forward references are planned repository paths and require release-time link checking.

![Candidate interaction lifecycle from greeting to contract](../figures/Fig-002-From-Greeting-to-Contract.png)

*Figure reference: planned illustration; the full lifecycle additionally includes method qualification, authorization, execution, verification and closure.*

**Stable state semantics should support flexible, independently growing interaction methods without weakening qualification, commitment or authority boundaries.**
