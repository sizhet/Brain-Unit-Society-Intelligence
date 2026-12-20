# BUSI-003 — Brain Unit Society Interaction Primitives

## From Elementary Social Acts to Composable Intelligence Structures

**Research series:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0  
**Research date:** 2026-12-19  
**Status:** Candidate architecture and testable research proposal

## Abstract

A society of Brain Units requires more than message transport and task invocation. Its members must discover one another, establish relevant perspectives, assess complementary capabilities, negotiate cooperation, make bounded commitments, verify outcomes, and learn from their interactions. This paper proposes sixteen candidate interaction primitives as an explicit vocabulary for these responsibilities. Each primitive is treated as a typed operation over intelligence structures rather than merely a conversational label. The resulting structures include partner profiles, perspective mappings, proposals, commitments, cooperation contracts, verification records, and reusable interaction methods. A stable public vocabulary may support independently growing local methods without requiring every participant to share an internal implementation. The proposal connects Dual-System Mountain-Echo Intelligence (DSMEI), Structural Intelligence (SI), Method Evolution and Transfer (MET), and Flow Intelligence Units (FIU) to a bottom-up model of social intelligence. Minimality, completeness, interoperability, computational economy, and learning benefits remain open empirical questions.

**Keywords:** Brain Unit Society, interaction primitives, digital handshaking, perspective calling, structural contracts, partner intelligence, protocol learning, collective intelligence.

## 1. Motivation: From Messages to Structural Operations

A message can carry a question, an answer, a capability declaration, a proposal, or an agreement. Transporting these messages does not by itself establish what the receiver may infer, which responsibilities have changed, or whether a cooperation method has become qualified.

In conventional software, much of this meaning is supplied by developers through APIs, workflow definitions, authorization rules, and application-specific state machines. These mechanisms are valuable foundations. BUSI asks whether some of the intelligence involved in choosing, composing, and improving interaction methods can become an explicit learning responsibility of the participating units.

A Brain Unit (BU) is used here as an architectural abstraction for a bounded intelligence-bearing participant with identifiable capabilities, interfaces, constraints, and learning responsibilities. It need not be an LLM, a human-like agent, or an independently deployed process. A deterministic service can participate if its relevant interfaces and constraints are represented adequately.

The central proposal is:

> An interaction primitive should identify not only what is communicated, but also what intelligence structure may be created, changed, qualified, or retired through the interaction.

This is a candidate design principle, not a claim that existing communication protocols lack semantics or that these operations are historically unprecedented.

## 2. The Candidate Primitive Vocabulary

![From greeting to structural contract](../figures/Fig-003-From-Greeting-to-Structural-Contract.png)

*Figure 3. Candidate progression from elementary social interaction to structured cooperation. The progression is conditional and may be shortened, repeated, or abandoned.*

The proposed vocabulary contains sixteen operations in six families. The grouping is by primary responsibility, not by an obligatory execution order.

| Family | Primitive | Primary responsibility | Candidate structural output |
|---|---|---|---|
| Connection | GREET | Establish interaction intent and availability | Session context |
| Connection | INTRODUCE | Declare identity and relevant capabilities | Partner profile assertion |
| Exploration | INQUIRE | Request clarification or relevant knowledge | Inquiry and unresolved perspective |
| Exploration | DISCLOSE | Provide permitted information | Scoped evidence or profile increment |
| Intelligence calling | CALL | Invoke a qualified capability under a perspective | Invocation record |
| Intelligence calling | ECHO | Return a response, evidence, or inability to respond | Correlated response record |
| Negotiation | PROPOSE | Offer a candidate cooperation arrangement | Versioned proposal |
| Negotiation | COUNTER | Offer a modified arrangement | Linked counterproposal |
| Negotiation | ACCEPT | Express acceptance of a specified proposal | Acceptance record |
| Negotiation | DECLINE | Reject a proposal or request | Rejection and optional reason |
| Commitment | COMMIT | Establish a bounded authorized undertaking | Commitment record |
| Commitment | CONTRACT | Materialize an agreed cooperation structure | Versioned cooperation contract |
| Verification and adaptation | VERIFY | Evaluate a claim, artifact, or result against criteria | Verification record |
| Verification and adaptation | REVISE | Propose or apply an authorized structural change | New version and change lineage |
| Verification and adaptation | WITHDRAW | End or revoke participation within applicable rules | Withdrawal or termination record |
| Verification and adaptation | LEARN | Propose, qualify, or retain an intelligence increment | Learning record or qualified method |

The vocabulary is deliberately provisional. A primitive may be implemented as multiple messages, a local operation, or a coordinated transaction. Conversely, one transport message may encode several primitive operations when their individual effects remain identifiable.

## 3. Primitive Semantics and Preconditions

### 3.1 Connection: GREET and INTRODUCE

GREET establishes a potential interaction context. It can carry a purpose, supported protocol versions, and a request for availability. It does not establish trust, identity verification, or permission to access resources.

INTRODUCE supplies an identity assertion and a capability description. The receiver records provenance, scope, version, and verification status. A declared capability is not necessarily a demonstrated capability. Identity authentication and authorization remain separate responsibilities.

These operations may be skipped when a valid session and current partner profile already exist. Reuse must be conditional on freshness and scope.

### 3.2 Exploration: INQUIRE and DISCLOSE

INQUIRE identifies an information gap, preferably with a relevant perspective and a reason for the request. DISCLOSE supplies a permitted response, possibly including evidence, limitations, or an explicit refusal to disclose further information.

An inquiry creates no entitlement to an answer. Disclosure is governed by the responder's policy, data minimization, and the applicable interaction context. Unknown information must remain distinguishable from negative evidence.

These operations support progressive digital handshaking. They allow a caller to acquire only the information needed to localize a cooperation opportunity instead of requesting a complete internal representation of another unit.

### 3.3 Intelligence calling: CALL and ECHO

CALL invokes a capability through a specified perspective, interface, and authorized resource envelope. Its preconditions include a compatible interface, sufficient qualification for the task, and permission for the requested action.

ECHO returns a correlated result, partial result, counterevidence, uncertainty, or failure. In a Mountain-Echo interpretation, the response may help localize relevant nodes or groups rather than immediately solve the entire problem.

CALL and ECHO form a candidate cross-system interaction pair derived from DSMEI. A caller may issue multiple calls, aggregate qualified echoes, and refine its perspective. An echo is evidence to be evaluated, not automatically a verified result.

### 3.4 Negotiation: PROPOSE, COUNTER, ACCEPT, and DECLINE

A proposal identifies an objective, participants, candidate responsibilities, deliverables, constraints, and verification conditions. COUNTER references a particular proposal version and specifies changes. ACCEPT references an exact version and records the accepting party and scope. DECLINE records rejection without requiring disclosure of private reasoning.

A proposal can expire or be superseded. Acceptance of an obsolete version must not silently establish agreement on a newer version. Multi-party agreement requires the relevant participants to accept compatible terms under a declared agreement rule.

Acceptance alone does not authorize execution or establish a legal obligation. It is an explicit record of agreement at the protocol level.

### 3.5 Commitment: COMMIT and CONTRACT

COMMIT establishes an undertaking by an authorized participant, bounded by resources, duration, conditions, and applicable policy. CONTRACT assembles the compatible commitments and agreed terms into a versioned cooperation structure.

These primitives have distinct effects. COMMIT creates a commitment record; CONTRACT creates or finalizes the cooperation structure that references the required commitments. A contract must not be marked active until the required confirmations and authorization checks succeed.

The contract is an engineering artifact. It is not automatically a legally enforceable contract and cannot expand a participant's authority beyond the permissions actually granted.

### 3.6 Verification and adaptation: VERIFY, REVISE, WITHDRAW, and LEARN

VERIFY evaluates a specified object against declared criteria and produces evidence, a verdict, uncertainty, and any unresolved residuals. The verification method itself must be appropriate to the claim.

REVISE preserves the relationship between old and new versions. Material changes to commitments or public protocol semantics require the applicable approvals. WITHDRAW records a participant's departure or revocation, including any outstanding obligations and safe termination steps.

LEARN represents the explicit handling of an intelligence increment. It can record an observation, propose a candidate method, request validation, or retain a qualified method. These stages must be distinguished. An observation does not become a trusted method merely because a LEARN operation has been issued.

## 4. A Structural State Model

Let the interaction state at a given time be represented as:

$$S=(I,P,M,Q,K,C,V,L,G)$$

where $I$ denotes session and identity context, $P$ partner profiles, $M$ perspective mappings, $Q$ proposals, $K$ commitments, $C$ contracts, $V$ verification records, $L$ learning assets, and $G$ governance constraints.

For a primitive $a$ with payload $x$, the candidate transition is:

$$T_a(S,x) \rightarrow (S',r,e)$$

Here $r$ is the outcome and $e$ is a traceable evidence record. The transition is permitted only when its preconditions and governance checks hold. A rejected transition must not create the prohibited business-state effect, although an audit record may be retained.

The model is a conceptual interface, not a claim that distributed state is globally synchronous. Participants may maintain different local views. Shared commitments and contract versions require an explicit reconciliation or agreement mechanism. Message duplication, delay, reordering, and partial failure must be handled by the implementation.

Each primitive contract should specify inputs, preconditions, permitted effects, output types, failure semantics, authorization requirements, correlation identifiers, and replay behavior. SPEC-001 will elaborate these responsibilities.

## 5. Message Envelope and Universal Naming

The primitive vocabulary can be carried over existing communication infrastructure. A candidate envelope is illustrated below; it is not a finalized schema or wire standard.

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

A production design would additionally specify correlation and causation references, timestamps or logical ordering, expiration, schema identifiers, integrity protection, and appropriate authentication. Empty authorization references in this greeting example do not authorize subsequent privileged actions.

Universal Type and Name (UTN) provides a research direction for identifying primitive types, capability types, perspective types, and structure types consistently across heterogeneous units. Shared names facilitate discovery but do not prove semantic equivalence. Mappings must retain scope, evidence, and compatibility conditions.

## 6. Composition and the Interaction Lifecycle

A candidate successful cooperation path is:

```mermaid
flowchart TD
 A[GREET / INTRODUCE] --> B[INQUIRE / DISCLOSE]
 B --> C[CALL / ECHO: capability probing]
 C --> D[PROPOSE / COUNTER]
 D --> E{Agreement qualified?}
 E -->|No| F[DECLINE or revise proposal]
 F --> D
 E -->|Yes| G[ACCEPT / COMMIT]
 G --> H[CONTRACT]
 H --> I[Qualified method execution: CALL / ECHO]
 I --> J[VERIFY]
 J --> K[LEARN: candidate experience]
 J -->|Residual| L[REVISE or WITHDRAW]
 L --> D
```

This is a representative path rather than a mandatory linear state machine. Simple authorized calls may require no negotiation. Existing qualified contracts may be reused. Failed exploration may terminate without a proposal. Parallel exploration and nested cooperation are possible when dependencies and resource limits are explicit.

A practical lifecycle distinguishes session state, proposal state, commitment state, contract state, and execution state. Combining them into one global status can hide partial failures. For example, an active session may contain a declined proposal and a separate active contract.

The composition problem is itself a method-learning problem: which sequence of primitives is sufficient for a given task, partner, risk level, and resource budget?

## 7. Progressive Localization and Caller-Side Intelligence

The primitives support six candidate localization perspectives: identity, capability, relevance, complementarity, feasibility, and commitment. These are not necessarily six separate network exchanges. A single qualified profile may resolve several perspectives, while a difficult case may require repeated probes.

The default responsibility of the caller is to learn how to use a responder's qualified interfaces. The responder publishes relevant capabilities and constraints; both parties verify the interaction. This does not require all mapping computation to run physically on the caller. A shared service or delegated mapping method may be more economical.

SISL supplies a research basis for multi-perspective sequential differentiation. Differential Trees may narrow candidates; Mountain-Echo may retrieve relevant evidence; Two-Ways CCC may help compare complementary capabilities; Scoring Trees may organize feasibility evidence and uncertainty. None of these mechanisms is a prerequisite for implementing the elementary vocabulary.

BUSI-004 develops progressive handshaking and caller-side mapping. BUSI-006 develops collective power localization.

## 8. From Primitive Effects to Growing Intelligence

Three distinct learning loops can be organized over the vocabulary.

| Loop | Experience source | Candidate retained intelligence |
|---|---|---|
| Interaction intelligence | Greetings, disclosures, probes, echoes | Partner-specific mapping and calling methods |
| Cooperation intelligence | Proposals, commitments, execution, verification | Qualified cooperation methods and FIU structures |
| Protocol method learning | Repeated interaction traces and residuals | Improved sequences, adapters, and local protocol extensions |

The loops may reinforce one another, but they must not be conflated. Knowing a partner better does not necessarily improve the underlying problem-solving method. A successful task does not necessarily validate the protocol that produced it.

MET separates method generation, execution, and verification. FIU provides a candidate representation for reusable executable cooperation structures. NCII provides a research direction for conditional inheritance of evidence and intelligence increments. Minimal Threshold Evolution (MTE) motivates controlled small changes rather than unqualified protocol proliferation.

A stable public protocol skeleton can coexist with independently growing local interaction methods. Local optimization must preserve public semantics and required checks. Changes that affect other participants require explicit compatibility qualification and agreement, with versioning and rollback.

## 9. Bottom-Up Example: Two Brain Units

Consider BU-A, a research problem owner, and BU-B, a pattern-matching specialist. The following is an illustrative trace, not an executed experiment.

| Step | Operation | Structural effect |
|---|---|---|
| 1 | A GREET B | Open a research interaction context |
| 2 | B INTRODUCE A | Declare supported pattern-search interface |
| 3 | A INQUIRE B | Ask about event sequence and anchor constraints |
| 4 | B DISCLOSE A | Return scoped capability evidence and limitations |
| 5 | A CALL B; B ECHO A | Run an authorized synthetic capability probe |
| 6 | A PROPOSE B | Offer a bounded pattern-search task |
| 7 | B COUNTER A | Request a narrower input range and compute budget |
| 8 | A and B ACCEPT | Record agreement on the same proposal version |
| 9 | A and B COMMIT | Record authorized undertakings |
| 10 | CONTRACT | Assemble and confirm the cooperation structure |
| 11 | CALL / ECHO | Execute the qualified task and return evidence |
| 12 | VERIFY | Check output against predetermined criteria |
| 13 | LEARN | Propose reuse of the qualified mapping and method |

If B cannot support the requested anchor representation, it may DECLINE or propose an alternative. If verification fails, the parties may REVISE the method without silently changing the contract. If the agreed budget is exhausted, execution stops or a new authorization is obtained.

On a later task, A may reuse B's current qualified profile and omit redundant introduction and exploration. The reuse decision must be invalidated when the interface version or relevant capability changes.

## 10. Computational Economy

The richer vocabulary introduces overhead. It is justified only when its benefits exceed the cost of representing, exchanging, checking, and retaining additional structures under the relevant quality constraints.

For $N$ comparable tasks, let $C_b$ be the mean baseline end-to-end cost per task, $C_s$ the mean structured-interaction cost per task after initialization, and $C_0$ the additional setup and qualification cost. A simplified break-even condition is:

$$N(C_b-C_s)>C_0.$$

This assumes stable comparable task distributions and costs. Real experiments must also account for profile maintenance, invalidation, negotiation failures, verification, storage, security, and protocol-learning overhead. If $C_b\leq C_s$, repetition alone does not establish an economic advantage under this simplified model.

The goal is not to maximize the number of primitive operations. It is to find sufficient qualified interaction methods at an appropriate total cost. One-off low-risk tasks may be better served by a direct API call.

## 11. Governance, Failure, and Recovery

A social protocol must accommodate refusal and disagreement as first-class outcomes. It must not assume benevolent participants, accurate self-descriptions, or reliable networks.

| Failure mode | Candidate control |
|---|---|
| False capability declaration | Provenance, scoped probing, independent verification |
| Unauthorized disclosure or invocation | Access control, least privilege, explicit consent where required |
| Duplicate or reordered messages | Correlation, idempotency keys, version checks |
| Conflicting commitments | Resource reservation and conflict detection |
| Partial contract activation | Explicit confirmation rule and safe abort or compensation |
| Stale partner knowledge | Expiration, version invalidation, requalification |
| Malicious instructions embedded in payloads | Treat external content as data; enforce local authority boundaries |
| Unqualified learned shortcut | Regression tests, approval gates, rollback |

Rollback is not always possible for external effects. Irreversible operations require appropriate authorization before execution and explicit compensation or recovery planning. A protocol message must never be treated as a substitute for actual permission.

## 12. Relationship to Existing Research

Speech act theory, agent communication languages such as FIPA ACL, Contract Net, distributed workflow and transaction protocols, capability discovery, and contemporary agent interoperability approaches provide important comparison points. Several proposed primitives have recognizable analogues in these traditions.

The BUSI research emphasis is the integration of typed interaction effects with growing partner knowledge, perspective localization, cooperation method learning, and collective intelligence inheritance. Whether this integration offers measurable advantages over existing approaches remains an empirical question.

MCP and A2A are candidate interoperability baselines for tool/resource access and agent interaction respectively. This paper does not assert their current feature boundaries or claim that they lack particular mechanisms. Detailed source-verified comparisons belong in `../research/BASELINES-AND-RELATED-WORK.md` and the specialized IHGIP relay.

## 13. Testable Hypotheses and MVP Qualification

| Hypothesis | Measurement | Possible falsifying outcome |
|---|---|---|
| Typed primitive effects improve interaction traceability | Correct reconstruction of state and responsibilities | No improvement over a structured baseline |
| Progressive exploration reduces unnecessary exchange | Total messages, tokens, latency, and cost at matched quality | Extra handshaking dominates savings |
| Explicit commitments and contracts reduce execution ambiguity | Responsibility errors and unauthorized deviations | No reduction or greater coordination failures |
| Qualified composition reuse improves repeated cooperation | Reuse rate, total cost, recovery after partner change | Stale methods increase errors or costs |
| Stable semantics with local learning preserve interoperability | Cross-version conformance and task success | Learned extensions degrade compatibility |

The MVP should begin with two deterministic or tightly constrained BUs and synthetic tasks. Test individual primitive effects before evaluating full interaction paths. Include negative tests for missing authorization, stale versions, rejected proposals, duplicate messages, and failed verification.

Then compare direct query/fixed API, qualified handshaking, persistent partner intelligence, structural contracts, and learned interaction methods under controlled task distributions. Hold base capabilities and resource budgets constant where feasible. Report quality, total cost, failure rates, and uncertainty rather than only successful traces.

EX-001 provides the minimal cooperation laboratory; EX-003 extends the evaluation to repeated cooperation and organization adaptation. No benchmark results are claimed in this paper.

## 14. Open Residuals and Specialized Relay

The sixteen primitives are not proven minimal, complete, mutually independent, or universally applicable. Open questions include whether acceptance and commitment can be safely combined in restricted domains, whether ECHO needs separate partial-response and failure subtypes, how multi-party agreement should be represented, and whether LEARN belongs in a public protocol or primarily in a local learning interface.

Other residuals include recursive composition, semantic mapping across incompatible ontologies, asynchronous negotiation, privacy-preserving capability discovery, distributed consistency, adversarial interaction, and the emergence of new protocol expressions.

The primary specialized research home is `../relay/RP-001-Intelligence-Handshaking-and-Growing-Interaction-Protocols/`. Its IHGIP-002 paper and SPEC-001 are intended to develop detailed primitive semantics, message envelopes, composition rules, and conformance tests. The BUSI core retains the vocabulary and its society-level responsibilities; the relay develops deeper protocol engineering without duplicating the core argument.

## 15. Research Position and Conclusion

The proposed primitive vocabulary is an architectural seed. Its purpose is to make interaction intelligence explicit enough to inspect, compose, validate, reuse, and improve. It does not require all Brain Units to share a model, internal representation, or physical deployment architecture.

A growing society of intelligence may need to learn not only better answers, but also better ways to discover partners, ask questions, interpret responses, negotiate responsibilities, and cooperate. Typed interaction primitives offer one candidate foundation for that research direction.

> From exchanging messages to generating qualified intelligence structures; from executing fixed protocols to learning better interaction methods.

The next step is to establish progressive digital handshaking and caller-side perspective mapping as concrete mechanisms for growing partner intelligence.

## Related Repository Documents

- [BUSI-001 — Intelligence Society Evolution Hypothesis](BUSI-001-Intelligence-Society-Evolution-Hypothesis.md)
- [BUSI-002 — From Social Protocol ABC to Intelligence Interaction](BUSI-002-From-Social-Protocol-ABC-to-Intelligence-Interaction.md)
- [BUSI-004 — Progressive Handshaking and Caller-Side Mapping](BUSI-004-Progressive-Handshaking-and-Caller-Side-Mapping.md)
- [BUSI-007 — Negotiation, Commitment, and Structural Contracts](BUSI-007-Negotiation-Commitment-and-Structural-Contracts.md)
- [BUSI-009 — Growing Interaction Protocol Intelligence](BUSI-009-Growing-Interaction-Protocol-Intelligence.md)
- [SPEC-001 — Interaction Primitives and Protocol Lifecycle](../specs/SPEC-001-Interaction-Primitives-and-Protocol-Lifecycle.md)
- [Research Relay Index](../relay/README.md)

*Repository references identify planned assets in the v0.1.0 research blueprint; some may not yet exist during staged generation.*
