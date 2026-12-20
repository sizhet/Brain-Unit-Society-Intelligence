# IHGIP-002 — Brain Unit Society Interaction Primitives

## From Communicative Acts to Composable Intelligence-Structure Transformations

**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** 0.1.0  
**Research home:** BUSI / RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Status:** Candidate research architecture; EV0–EV1. No completed comparative experiments are reported.

![Interaction primitives and structure generation](../figures/Fig-003-Interaction-Primitives-and-Structure-Generation.png)

## Abstract

Brain Unit Society Intelligence (BUSI) proposes that intelligence can grow not only within individual units but also within their relationships, interaction methods, cooperation methods, and organizations. This paper investigates the operational vocabulary required to support that proposition. It defines sixteen candidate interaction primitives in six functional families, distinguishing communication from the generation, transformation, qualification, and retirement of intelligence structures. A primitive is treated as a conditional state transformation with typed inputs, observable outputs, evidence requirements, and authority boundaries. The vocabulary supports progressive handshaking, directional perspective mapping, cooperation localization, negotiation, structural contracts, verification, and controlled learning. The paper introduces composition rules, failure semantics, a deterministic engineering example, and comparative research questions. The vocabulary is a proposed shared semantic skeleton rather than a proven minimal or complete protocol standard. Its purpose is to provide a stable starting point for independently growing interaction methods.

**Keywords:** Interaction Primitives; Brain Unit Society Intelligence; Digital Handshaking; Structural Contracts; Perspective Mapping; Method Learning; Protocol Evolution.

## 1. Research problem

A communication system can transmit a request and a response without representing the intelligence created through that exchange. For example, a caller may discover that a responder supports a particular method, that its input convention differs from the caller's convention, and that its results are reliable only within a restricted domain. If these discoveries remain embedded in a transient conversation, future interactions may repeat the same work.

The research problem is therefore not simply to increase the expressive richness of messages. It is to make the consequences of interaction explicit enough to be inspected, qualified, reused, and improved. A useful interaction may create a partner profile, a directional mapping, a shared problem description, a candidate agreement, an obligation, a verification record, or a reusable method. These are different objects with different lifecycles.

The central proposition is that an interaction primitive should identify both what is communicated and what intelligence structure may be generated or transformed. This does not imply that every message produces useful intelligence. Repetition, ambiguity, deception, incompatible semantics, and failed negotiation can produce no valid increment. The protocol must represent such outcomes rather than treating successful message delivery as successful learning.

## 2. Operational model

Let a primitive operation be represented by the conditional transition:

```text
T_p(S, m, c) -> (S', O, E, R, status)
```

Here `p` identifies a primitive, `S` is the relevant prior state, `m` is a typed message, and `c` is the interaction context. The result includes updated state `S'`, candidate output structures `O`, evidence `E`, unresolved residuals `R`, and an explicit status. Context includes participant identities, protocol versions, permissions, resource limits, and applicable semantic conventions.

The transition is not necessarily deterministic: a learned method may propose alternative interpretations or mappings. Deterministic checks can nevertheless enforce schema validity, authorization, version compatibility, and state invariants. Candidate outputs remain distinguishable from qualified outputs. A failed transition must not silently create a commitment or authorize execution.

Each primitive has a semantic contract specifying its purpose, admissible inputs, preconditions, permitted effects, output types, evidence requirements, and failure handling. The implementation may use an API, an agent message, a local function, or a distributed service. The primitive's meaning should not depend on a particular transport.

## 3. Candidate vocabulary

| Family | Primitive | Principal candidate output |
|---|---|---|
| Connection | GREET | Interaction availability record |
| Connection | INTRODUCE | Partner profile |
| Exploration | INQUIRE | Scoped information request |
| Exploration | DISCLOSE | Authorized information or capability disclosure |
| Intelligence calling | CALL | Qualified invocation request |
| Intelligence calling | ECHO | Response and evidence record |
| Negotiation | PROPOSE | Candidate cooperation proposal |
| Negotiation | COUNTER | Revised candidate proposal |
| Negotiation | ACCEPT | Acceptance record for a specific proposal |
| Negotiation | DECLINE | Rejection or refusal record |
| Commitment | COMMIT | Explicit scoped commitment |
| Commitment | CONTRACT | Structural cooperation contract |
| Verification and adaptation | VERIFY | Verification record |
| Verification and adaptation | REVISE | Versioned change proposal or authorized revision |
| Verification and adaptation | WITHDRAW | Withdrawal or termination record |
| Verification and adaptation | LEARN | Candidate or qualified intelligence increment |

These sixteen primitives are candidate semantic operations, not a claim about the smallest possible vocabulary. Some implementations may combine operations in one message or split them into several messages. Semantic distinctions must remain recoverable even when transport messages are compressed.

## 4. Connection primitives

### GREET

**Input:** participant reference, interaction intent, supported protocol versions, and optional correlation identifier. **Preconditions:** a reachable communication endpoint and applicable connection policy. **Output:** an availability record, rejection, or unknown availability status. **Effect:** establishes a candidate interaction context, not trust, identity proof, or permission to invoke capabilities.

A greeting can be omitted when a valid session already exists. Reusing an expired availability record may be cheaper but incorrect; freshness requirements should depend on the cost of a failed invocation. Authentication belongs to the applicable security mechanism, not to the greeting alone.

### INTRODUCE

**Input:** an authorized identity and capability profile with provenance and version. **Preconditions:** disclosure policy permits the selected information. **Output:** a declared partner profile with a recorded source and validity conditions. **Effect:** enables subsequent exploration and qualification.

An introduction is a statement about a participant, not proof that its capabilities work. Evidence-backed qualification is separate. The receiver may retain the profile only within its permitted scope. A new version may invalidate dependent mappings without invalidating unrelated knowledge.

## 5. Exploration primitives

### INQUIRE

**Input:** a scoped question, target perspective, requested disclosure granularity, and relevant constraints. **Preconditions:** a permissible inquiry and sufficient context to identify its subject. **Output:** an outstanding information request. **Effect:** narrows the uncertainty to be resolved.

The caller should avoid asking the responder to reconstruct unnecessary context. Under the default caller-side mapping responsibility, the caller learns how to formulate a request in the responder's qualified perspective. This responsibility does not require the mapping computation to run physically on the caller.

### DISCLOSE

**Input:** a response to an inquiry or a permitted proactive disclosure, with scope, provenance, version, and uncertainty. **Preconditions:** authorization to reveal the information. **Output:** a disclosure record and potentially a candidate partner-knowledge increment. **Effect:** updates what the receiver may know, not what the receiver may execute.

Progressive disclosure follows the P0–P5 profile vocabulary: Greeting, Basic Capability, Qualified Capability, Problem-Specific, Cooperation, and Contract Profile. These are disclosure granularities rather than mandatory sequential stages or security classifications. The receiver must distinguish an unknown value from a negative answer and a withheld value from a missing capability.

## 6. Intelligence calling primitives

### CALL

**Input:** a capability reference, mapped request, context, budget, expected result schema, and applicable authorization. **Preconditions:** capability and mapping qualification appropriate to the task, plus permission for the intended effects. **Output:** an invocation record with a correlation identifier. **Effect:** requests a defined computation or service.

A call can be exploratory and read-only, or it can be an authorized execution operation. The protocol must distinguish those cases. A caller cannot infer execution authority from a partner's capability profile. In a Mountain-Echo interaction, multiple qualified calls may explore candidate partners or perspectives without committing to cooperation.

### ECHO

**Input:** invocation reference, result or refusal, evidence, uncertainty, and residuals. **Preconditions:** a valid correlation to a call and applicable response policy. **Output:** a response record that can be compared, grouped, or verified. **Effect:** supplies candidate evidence for the caller's localization or execution process.

An echo is not automatically a verified answer. Multiple echoes can be correlated, contradictory, or dependent on a shared source. Grouping must preserve relevant dependence and provenance. An empty result, timeout, refusal, and invalid result have different meanings and should not be collapsed into one negative observation.

## 7. Negotiation primitives

### PROPOSE

**Input:** a shared objective, candidate roles, responsibilities, resource assumptions, deliverables, and verification conditions. **Preconditions:** sufficient context to identify the proposed cooperation. **Output:** an immutable proposal version. **Effect:** opens a candidate cooperation path without binding participants.

### COUNTER

**Input:** a referenced proposal version, changed terms, reasons, and unresolved conditions. **Preconditions:** the referenced proposal exists and the participant is permitted to negotiate. **Output:** a new candidate proposal linked to its predecessor. **Effect:** makes negotiation residuals explicit rather than overwriting the original proposal.

### ACCEPT

**Input:** an exact proposal version, participant identity, and acceptance scope. **Preconditions:** the proposal is available, current for the intended negotiation, and understood sufficiently for acceptance. **Output:** an acceptance record. **Effect:** indicates agreement with specified terms. Acceptance alone is neither an execution authorization nor an explicit commitment.

### DECLINE

**Input:** a proposal, inquiry, or invocation reference and an optional reason or alternative. **Preconditions:** a valid reference or identifiable interaction context. **Output:** a refusal record. **Effect:** closes or redirects the referenced candidate path without inventing agreement.

Declining is a legitimate protocol outcome. It may expose useful residuals, such as incompatible capabilities or insufficient resources. It must not automatically lower a partner's trust score: refusal can be the correct behavior under a safety or authorization constraint.

## 8. Commitment primitives

### COMMIT

**Input:** an accepted proposal reference, specific obligation, responsible participant, validity period, and authorization evidence. **Preconditions:** the participant has authority to undertake the obligation, and its scope and conditions are explicit. **Output:** a scoped commitment record. **Effect:** records an undertaking within the defined cooperation system.

The commitment is not necessarily a legally enforceable promise. Its technical meaning depends on the applicable governance and contractual environment. A participant may accept a proposal in principle while declining to commit resources. The system must preserve that distinction.

### CONTRACT

**Input:** proposal and commitment references, participants, objective, obligations, resources, verification criteria, exception rules, learning policy, and lifecycle conditions. **Preconditions:** required commitments are present and consistent, with the necessary qualification and authorization for the intended contract state. **Output:** a versioned structural cooperation contract. **Effect:** fixes the agreed cooperation structure.

A draft contract may be assembled before all commitments exist, but it must remain explicitly draft. Contract activation requires the relevant gates. A structural contract states what must be accomplished; it does not automatically supply a qualified executable method. The contract-to-method residual remains a separate engineering problem addressed in IHGIP-006.

## 9. Verification and adaptation primitives

### VERIFY

**Input:** a target structure or execution result, criteria, evidence, and verifier identity. **Preconditions:** criteria and evidence are available and the verifier has the required role. **Output:** pass, fail, inconclusive, or partial verification with reasons. **Effect:** updates qualification status only within the scope of the evidence.

Verification should preserve negative evidence. A pass against a schema is not a pass against task quality, and a successful test is not unrestricted deployment authorization.

### REVISE

**Input:** a target version, proposed delta, rationale, dependency impact, and qualification plan. **Preconditions:** the target is identifiable and the proposer may request a change. **Output:** a revision candidate or an explicitly authorized new version. **Effect:** changes only the approved scope. Shared contract or protocol changes require applicable participant confirmation; a local method change may remain local.

### WITHDRAW

**Input:** a target interaction, proposal, commitment, or contract reference, reason, and applicable exit conditions. **Preconditions:** the withdrawal is permitted or an exception process is invoked. **Output:** a withdrawal, suspension, or termination record. **Effect:** prevents further unauthorized activity and initiates required cleanup or compensation.

Withdrawal does not erase historical obligations, completed external effects, or audit records. Recovery and compensation may be required where rollback is impossible.

### LEARN

**Input:** interaction experience, verification evidence, residuals, candidate delta, and intended reuse scope. **Preconditions:** permission to retain and process the experience. **Output:** a candidate intelligence increment, or a qualified retained increment after the required checks. **Effect:** updates partner knowledge, interaction methods, or cooperation methods within their validity boundaries.

LEARN does not imply automatic model retraining, protocol replacement, or authority expansion. The candidate may be rejected, retained for investigation, or deployed after separate authorization. Method generation, execution, and verification remain distinguishable, consistent with MET (Method Evolution and Transfer).

## 10. Composition and lifecycle

A useful composition is a partial order of operations, not a compulsory dialogue script:

```text
GREET -> INTRODUCE -> (INQUIRE -> DISCLOSE)*
      -> (CALL -> ECHO)* -> PROPOSE -> (COUNTER)*
      -> ACCEPT -> COMMIT -> CONTRACT
      -> [method generation, qualification and authorization]
      -> (CALL -> ECHO -> VERIFY)* -> LEARN
```

DECLINE, REVISE, and WITHDRAW provide branches and recovery paths. The bracketed adapter activities are not additional interaction primitives. They belong to the method lifecycle. A previously qualified partner profile may permit a fast path; an incompatible version may require renewed exploration. Independent inquiries may run in parallel, but commitment and contract activation must respect dependencies.

Composition requires compatible input and output types, consistent versions, satisfied preconditions, and explicit authority. Repeated messages must be deduplicated where appropriate. A repeated COMMIT with the same idempotency key must not create a second obligation. A conflicting reuse of that key must be rejected. Timeouts leave uncertain state until reconciliation; they are not evidence that a remote operation never occurred.

For multilateral cooperation, acceptance and commitment are participant-specific. A majority of responses cannot substitute for a required participant's authorization. A contract may represent conditional obligations and dependencies, but its activation rules must remain inspectable.

## 11. Minimal engineering representation

The following illustrative envelope expresses a scoped inquiry. It is not an implemented wire standard.

```json
{
  "message_id": "msg-002",
  "conversation_id": "conv-001",
  "sender": "BU-A",
  "receiver": "BU-B",
  "primitive": "INQUIRE",
  "protocol_version": "0.1.0",
  "perspective": "capability-discovery",
  "payload": {
    "capability": "peak-detection",
    "requested_profile": "P2"
  },
  "constraints": {"purpose": "research-cooperation"},
  "evidence_refs": [],
  "authorization_refs": []
}
```

Empty evidence and authorization arrays do not establish qualification or permission. A deployment must validate the envelope against its actual security and disclosure policy. The envelope separates correlation, semantic operation, perspective, payload, constraints, and supporting references. SPEC-001 will develop the normative candidate schema and error semantics; SPEC-003 will develop the lifecycle transitions.

## 12. Bottom-up example: two professional units

BU-A coordinates a numerical research task. BU-B offers a peak-detection method. A sends GREET and receives an availability response. INTRODUCE supplies B's declared capability profile. A uses INQUIRE to ask whether endpoints count as peaks and whether indices are zero-based. B uses DISCLOSE to provide its conventions and a versioned test reference.

A constructs a directional mapping from its one-based index convention to B's zero-based convention. A read-only CALL on `[0, 2, 0]` returns an ECHO containing index `1`. A maps the response to index `2` in its own convention and verifies the expected result. This single test supports only the tested case; it does not establish general correctness.

A then PROPOSEs a bounded cooperation task with a frozen input set, a result schema, and an explicit verification rule. B COUNTERs with a smaller resource budget. A ACCEPTs the revised version. Each authorized participant COMMITs to its own obligation. CONTRACT assembles the cooperation structure. A qualified method adapter creates an execution plan, and authorized CALL operations produce results for VERIFY.

LEARN may retain the index mapping and the successful interaction method, with the responder version and test evidence attached. If B later changes its convention, the dependent mapping becomes stale and requires requalification. Unrelated partner knowledge can remain valid. This example illustrates the proposed semantics; it is not an executed conformance test.

## 13. Learning and evolution of the vocabulary

Three scopes should be separated: a stable public primitive skeleton, qualified shared extensions, and learnable local interaction methods. A local method can learn to reuse a profile, combine compatible inquiries, or select a cheaper calling path without redefining ACCEPT or COMMIT. A shared extension may introduce a new typed structure or composition pattern after compatibility and qualification checks. A change to public primitive semantics requires explicit versioning and migration.

The research opportunity is to discover recurring interaction patterns and factor them into reusable methods. A candidate composite operation should declare its expansion into primitive effects, its preconditions, and its failure semantics. Compression must not conceal required commitments or verification gates. If a composite cannot preserve the relevant semantics, it should not be treated as equivalent to its proposed expansion.

MTE (Minimal Threshold Evolution) offers a candidate incremental evolution perspective: small qualified changes can be retained without requiring wholesale protocol replacement. This is distinct from MET. Neither concept establishes that every incremental change is beneficial. Negative evidence, rollback, and retirement remain essential.

## 14. Comparative research and falsification

Existing speech-act approaches, agent communication languages, Contract Net mechanisms, service APIs, and agent interoperability protocols provide important comparison families. Their exact specifications and current capabilities require formal literature and standards verification. This paper does not claim that the proposed vocabulary is unprecedented or that existing systems cannot support learning.

A fair evaluation should compare an optimized fixed API workflow, a standards-based interaction workflow, the candidate primitive vocabulary without persistent learning, and the same vocabulary with qualified reuse. Hold task quality, base models, tools, authorization, and resource constraints constant. Measure total cost, interaction rounds, ambiguity, invalid transitions, duplicate obligations, successful reuse, and recovery after partner changes.

The proposal may fail if primitive decomposition adds excessive overhead, if existing workflows already preserve the same useful structures at lower cost, or if learned compression causes semantic errors. Test primitive adequacy by constructing tasks that cannot be expressed without hidden effects or additional operations. Test redundancy by attempting to remove a primitive while preserving its semantic distinctions. These are empirical and analytical questions, not settled results.

IHGIP H1–H7 remain the specialized hypothesis coordinates. This paper principally supports the design of H1, H3, H4, H6, and H7 tests; H2 and H5 are relevant to mapping and reuse. No hypothesis is promoted beyond EV0–EV1 by the illustrative examples.

## 15. Open residuals and conclusion

Open residuals include minimality and completeness of the vocabulary, cross-protocol translation, asynchronous and recursive composition, multi-party negotiation, evidence dependence, authorization conflicts, partial failure, and controlled emergence of new protocol methods. A particularly important question is whether a learned interaction method can preserve the public semantic skeleton while achieving a measurable improvement in total cooperation cost.

The sixteen primitives provide a candidate operational bridge between communication and intelligence-structure generation. Their value depends on explicit effects, reliable qualification, composability, and evidence-driven reuse. The objective is not to impose human conversational rituals on machines, but to identify useful computational responsibilities that human social protocols help reveal.

> Stable shared semantics should enable independently growing interaction intelligence.

## Related research assets

- [IHGIP abstract](../ABSTRACT.md)
- [IHGIP-001 — Social Protocol ABC](IHGIP-001-From-Social-Protocol-ABC-to-Intelligence-Interaction.md)
- [IHGIP-003 — Progressive Handshaking](IHGIP-003-Progressive-Handshaking-and-Intelligence-Disclosure.md)
- [SPEC-001 — Interaction Primitives and Message Envelope](../specs/SPEC-001-Interaction-Primitives-and-Message-Envelope.md)
- [SPEC-003 — Interaction Lifecycle and State Transitions](../specs/SPEC-003-Interaction-Lifecycle-and-State-Transitions.md)
- [BUSI glossary](../../../GLOSSARY.md)

Planned figures and forward references are subject to final repository reconciliation. The paper is a research proposal, not a certified protocol or an implemented standard.
