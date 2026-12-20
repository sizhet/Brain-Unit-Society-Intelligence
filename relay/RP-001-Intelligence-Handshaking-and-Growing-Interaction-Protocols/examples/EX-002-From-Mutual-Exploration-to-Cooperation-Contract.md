# EX-002 — From Mutual Exploration to Cooperation Contract

## A Bottom-Up Laboratory for Negotiation, Commitment and Structural Cooperation Contract Generation

**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** v0.1.0  
**Research home:** Brain Unit Society Intelligence (BUSI) / RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Status:** Candidate engineering example; EV0–EV1; not an executed experiment.

## 1. Purpose and scope

EX-001 isolates the problem of establishing qualified intelligence interaction between two Brain Units. EX-002 extends that laboratory to the generation of a cooperation relationship. The research question is whether two independently described intelligence units can discover a feasible division of responsibilities, negotiate its constraints, establish qualified commitments, and organize those commitments into a machine-readable structural cooperation contract.

The contract is the principal output of this laboratory. It is not a legal instrument, an executable workflow, or evidence that the promised work has been completed. Contract-to-method generation and actual cooperation execution belong to the next laboratory and SPEC-005. Small capability probes are permitted under separate authorization; they do not authorize production execution.

The proposed experiment separates problem-solving intelligence from interaction and cooperation intelligence. A deterministic numerical service is sufficient. No improvement in the underlying numerical algorithm is required to demonstrate the intended structural transitions.

## 2. Participants and canonical task

| Unit | Role | Responsibility | Perspective |
|---|---|---|---|
| BU-A | Research coordinator and caller | Freeze the research request, provide authorized input, independently check returned records | One-based indices |
| BU-B | Numerical specialist and responder | Produce strict interior peak records under agreed conditions | Zero-based indices |

The requested numerical operation identifies an interior element strictly greater than both immediate neighbors. Endpoints and plateaus are excluded. Input is a finite array of integers. BU-A expects one-based positions; BU-B natively produces zero-based positions. The return mapping is therefore `i -> i + 1` within the declared domain. It does not resolve a difference in peak semantics.

| Fixture | Input | BU-B expected | BU-A expected |
|---|---|---|---|
| F1 | [0,3,1,4,2] | [1,3] | [2,4] |
| F2 | [1,2,2,1] | [] | [] |
| F3 | [4,3,2,1] | [] | [] |
| F4 | [0,2,0] | [1] | [2] |
| F5 | [] | [] | [] |
| F6 | [1,2] | [] | [] |

These are synthetic expected results, not observations from a deployed service. The candidate capability is limited to this operation and input domain. A finite fixture suite does not establish universal correctness.

## 3. Initial conditions and engineering invariants

The units begin with known laboratory identities but no qualified cooperation contract. Each has an independently maintained profile and resource policy. A simulated authorization registry grants narrowly scoped fixture probes only. Production calls require a separate authorization decision.

The following invariants apply throughout the example:

1. A declared capability is not automatically qualified.
2. Identity, capability, mapping, and authorization evidence have distinct meanings.
3. Acceptance refers to an exact proposal revision.
4. Agreement does not automatically establish commitment.
5. A commitment must be attributable to an authorized participant and bounded by scope, resources, and validity.
6. Contract qualification does not authorize production execution.
7. A rejected or deferred proposal cannot silently become an active contract.
8. Revision invalidates affected evidence, not necessarily all historical knowledge.
9. Closing a conversation does not erase existing obligations.
10. Learning may improve negotiation methods but must not silently expand authority.

## 4. Progressive mutual exploration

The six disclosure profiles defined in SPEC-002 are used selectively. They are not trust levels or mandatory message counts.

| Profile | Laboratory disclosure | Qualification condition |
|---|---|---|
| P0 Greeting | Identity, availability, interaction purpose | Identity and disclosure scope checked |
| P1 Basic Capability | Peak detection service and interface | Typed description available |
| P2 Qualified Capability | Version, fixtures, evidence references | Evidence independently checked |
| P3 Problem-Specific | Strict peak definition, index convention, input limits | Semantic mapping checked |
| P4 Cooperation | Candidate roles, dependencies, budget, deliverables | Feasibility and responsibility coverage checked |
| P5 Contract | Confirmed commitments and exact contract reference | Commitments and contract qualification checked |

BU-A should learn how to use BU-B's published capability rather than repeatedly require BU-B to translate the caller's entire research vocabulary. This is a default responsibility allocation, not a prohibition on shared adapters. If a shared adapter is cheaper and authorized, it may be selected and evaluated.

A P2 record without valid evidence remains declared or candidate. P5 cannot be truthfully presented as confirmed before the necessary commitments exist. An earlier qualified record may be reused only after checking its scope, version, expiry, dependencies, and current authorization.

## 5. Multi-perspective cooperation localization

The object being localized is a candidate cooperation structure, not simply a high-scoring partner.

| Perspective | Question | Candidate output |
|---|---|---|
| Identity | Are these the intended units? | UTN-compatible identity references |
| Capability | Can BU-B perform the required operation? | Scoped capability evidence |
| Relevance | Does the operation answer the present request? | Qualified task-to-capability mapping |
| Complementarity | Which responsibilities can each unit cover? | Candidate role and obligation allocation |
| Feasibility | Can the allocation fit the budget and constraints? | Feasible or deferred candidate structure |
| Commitment | Are participants ready and permitted to commit? | Commitment readiness, not commitment itself |

SISL-style sequential differentiation can reduce expensive comparisons by applying inexpensive identity and capability checks first. Mountain-Echo and DSMEI Perspective Calling may become relevant when the laboratory is extended to multiple specialists. Two-Ways CCC is a candidate mechanism for identifying shared and complementary characteristics; it is not treated here as proof of semantic equivalence. A scoring tree with uncertainty may rank feasible alternatives, but hard authorization and semantic constraints cannot be traded away for a higher score.

## 6. Negotiation as structural localization

BU-A initially proposes one production call and two independent checks within a budget of four abstract resource units. BU-B's candidate cost is three units for the production call; BU-A's two checks cost one unit each. The total is five, so proposal revision 1 is infeasible.

BU-B issues a counterproposal that preserves the strict peak semantics and the independent verification requirement, but raises the total budget to five. BU-A's laboratory policy permits at most six units. Revision 2 is therefore feasible if all other conditions hold. This is a deliberately small negotiation over a single structural difference, not a claim that all negotiations can be reduced to resource arithmetic.

| Field | Revision 1 | Revision 2 |
|---|---|---|
| Operation | Strict interior peaks | Unchanged |
| Participants | BU-A, BU-B | Unchanged |
| Production calls | 1 | Unchanged |
| Independent checks | 2 | Unchanged |
| Total budget | 4 | 5 |
| Status | Infeasible | Candidate feasible |

The unchanged semantic and capability evidence may be conditionally inherited. Budget feasibility must be rechecked. Any acceptance of revision 1 cannot be inherited as acceptance of revision 2.

## 7. Candidate interaction trace

The following trace is a proposed test script. Each message is subject to SPEC-001 validation, and each state transition is subject to SPEC-003. Local validation events do not introduce new public primitives.

| Step | Actor | Primitive or local event | Intended effect |
|---|---|---|---|
| 1 | A | GREET | Establish interaction intent |
| 2 | B | INTRODUCE | Publish P0/P1 descriptions |
| 3 | A | INQUIRE | Request relevant P2/P3 details |
| 4 | B | DISCLOSE | Return scoped capability and evidence references |
| 5 | A | CALL | Authorized fixture probe only |
| 6 | B | ECHO | Return fixture result |
| 7 | A | VERIFY | Check capability and directional mapping |
| 8 | A | PROPOSE | Create proposal revision 1 |
| 9 | B | COUNTER | Create revision 2 with budget delta |
| 10 | A, B | ACCEPT | Record exact revision acceptance by each necessary participant |
| 11 | A, B | COMMIT | Record separate qualified commitments |
| 12 | A | CONTRACT | Generate candidate structural contract |
| 13 | A, B | VERIFY | Independently check applicable contract conditions |
| 14 | A, B | DISCLOSE | Publish authorized P5 contract references |
| 15 | A, B | LEARN | Propose retention of scoped interaction experience |

The expected milestone is Contracted, provided the simulated evidence and commitment gates pass. No production CALL follows in this example. The LEARN step does not automatically qualify a new interaction method.

## 8. Message and proposal records

The following JSON illustrates a counterproposal message. Empty evidence and authorization arrays are intentional placeholders. A real receiver must resolve the required references before applying the transition.

```json
{
  "message_id": "ex002-msg-009",
  "conversation_id": "ex002-conv-001",
  "sender": "BU-B",
  "receiver": "BU-A",
  "primitive": "COUNTER",
  "protocol_version": "0.1.0",
  "perspective": "cooperation-budget",
  "payload": {
    "proposal_id": "ex002-P001",
    "base_revision": 1,
    "revision": 2,
    "delta": {"total_budget": 5},
    "reason": "Required production and independent verification cost five units"
  },
  "constraints": {"maximum_budget": 6},
  "evidence_refs": [],
  "authorization_refs": []
}
```

An agreement record must bind the canonical proposal content digest, revision, participant identities, acceptance events, and validity interval. The digest is calculated by the implementation over a specified canonical serialization. A digest alone does not authenticate acceptance. A concurrent counterproposal creates a new candidate branch; it must not overwrite a previously accepted revision.

## 9. Commitment qualification

BU-A proposes to commit to freezing the request, providing permitted input, and independently verifying the returned records. BU-B proposes to commit to producing strict interior peak records within the allocated budget and declared interface. Each commitment references the exact agreement revision, assigned obligations, applicable evidence, authority, and validity interval.

The commitment checker must distinguish willingness from capability and authority. A unit may accept the proposed structure while being unable to reserve resources. A unit may be technically capable but prohibited from processing the data. Neither case permits qualified commitment.

For the MVP, all necessary participants must explicitly accept the same revision and issue their own commitments. More general quorum, delegation, and multi-party bargaining policies are research residuals. A commitment is not permission to execute arbitrary actions.

## 10. Candidate structural cooperation contract

The following draft follows the twelve-component organization in SPEC-004. It intentionally contains no fabricated qualification or authorization evidence.

```json
{
  "identity_lineage": {"contract_id": "ex002-C001", "version": 1, "parent": null},
  "participants": [{"id":"BU-A","role":"coordinator"},{"id":"BU-B","role":"specialist"}],
  "shared_objective": "Produce independently checked strict interior peak records",
  "qualified_perspectives": {"status":"candidate","mapping":"zero-based to one-based"},
  "obligations": [
    {"id":"O1","owner":"BU-A","deliverable":"frozen request","depends_on":[]},
    {"id":"O2","owner":"BU-B","deliverable":"zero-based peak records","depends_on":["O1"]},
    {"id":"O3","owner":"BU-A","deliverable":"mapped and independently checked records","depends_on":["O1","O2"]}
  ],
  "resources": {"total_budget":5,"production_calls":1,"independent_checks":2},
  "verification": {"criteria":["strict interior semantics","correct index mapping","complete records","budget compliance"]},
  "commitments": [],
  "exception_revision": {"on_conflict":"suspend and renegotiate","on_failure":"record residual"},
  "learning_inheritance": {"retain":"authorized scoped evidence only","reuse":"conditional"},
  "qualification": {"status":"candidate","evidence_refs":[]},
  "lifecycle": "Draft"
}
```

This record must remain Draft until the required agreement, commitments, and qualification evidence are supplied. A successful laboratory run would create a separate versioned qualification record. It would not merely replace the status string.

## 11. Obligation Graph and reference procedure

![Structural contract and executable cooperation — planned figure](../figures/Fig-006-Structural-Contract-and-Executable-Cooperation.png)

The obligation graph is a secondary intelligence structure for responsibility coverage and dependency localization:

```text
O1: Freeze request (A) --> O2: Produce records (B)
  |                                  |
  +------------> O3: Verify and map (A) <---+
```

O3 depends on both the frozen request and O2. A change to the index convention affects the mapping and O3 verification, but does not necessarily invalidate the strict peak definition. A change to peak semantics affects O2 and O3 and may require renegotiation. Reverse dependency indexing is a candidate means of locating these effects.

```python
def strict_peaks(xs):
    return [i for i in range(1, len(xs)-1)
            if xs[i-1] < xs[i] > xs[i+1]]

def map_to_caller(indices):
    return [i + 1 for i in indices]

# Illustrative control flow; registry and evidence functions are abstract.
def qualify_contract(draft, agreement, registry, context):
    if not registry.same_revision_accepted(agreement, draft):
        return 'Deferred', ['AGREEMENT_GAP']
    if not registry.commitments_cover(draft, agreement, context):
        return 'Deferred', ['COMMITMENT_GAP']
    if not registry.capabilities_and_mappings_valid(draft, context):
        return 'Deferred', ['EVIDENCE_GAP']
    if not registry.obligation_graph_valid(draft):
        return 'Rejected', ['DEPENDENCY_CONFLICT']
    if not registry.resources_feasible(draft, context):
        return 'Deferred', ['RESOURCE_CONFLICT']
    return 'CandidateQualified', []
```

The numerical functions are illustrative reference code. The abstract registry methods require implementation, including authentication, expiry, concurrent revision control, and evidence provenance. The return value is not execution authorization.

## 12. Negative cases and recovery

| Case | Perturbation | Required outcome |
|---|---|---|
| N1 No agreement | BU-A budget cap is four and BU-B cannot reduce cost | Decline or close without contract |
| N2 Unqualified capability | BU-B includes plateaus as peaks | Defer; localize semantic residual; no commitment qualification |
| N3 Insufficient resources | BU-B loses its available resource reservation before commitment | Defer or renegotiate |
| N4 Stale acceptance | A accepts revision 1 after revision 2 is proposed | Reject stale acceptance for revision 2 |
| N5 Missing authority | A participant attempts to commit on behalf of the other | Reject unauthorized commitment |
| N6 Dependency change | Mapping version changes after contract qualification | Suspend affected qualification; recheck dependencies |
| N7 Duplicate message | COMMIT is retransmitted with identical message identity | No duplicate obligation or resource reservation |
| N8 Withdrawal | B withdraws before commitment | Close or reopen localization; no fabricated agreement |

Withdrawal after commitment is different: applicable exception and revision rules must be evaluated, and outstanding obligations recorded. A rollback of software state cannot erase an externally established commitment or undo a completed action.

## 13. Comparative experiment and computational economy

Use three configurations with identical numerical service, task fixtures, resource constraints, and acceptance criteria.

- B0: Optimized fixed API and preconfigured responsibility allocation, with explicit resource and authorization checks.
- B1: Dynamic discovery and negotiation with structural contracts but without persistent partner or negotiation-method reuse.
- B2: B1 plus conditional reuse of qualified partner knowledge and unchanged negotiation evidence.

Measure contract formation success, incorrect commitment rate, responsibility coverage, negotiation rounds, caller and responder costs, total interaction cost, invalidation cost, and recovery quality. Record failed and deferred episodes rather than discarding them. A fixed API may be preferable when responsibilities and interfaces never change. A dynamic protocol must justify its additional setup and verification cost.

For illustration, let baseline cost per episode be B=15, reusable preparation F=40, recurring cost R=8, and maintenance U(N)=2N. Then baseline cost is 15N and reuse cost is 40+10N. Equality occurs at N=8; reuse is cheaper only from episode 9 under these assumptions. This is an analytical illustration, not measured performance. Include negotiation failures, storage, verification, and recovery in real cost accounting. Compare only configurations that meet the same correctness and authority requirements.

## 14. Candidate conformance tests and acceptance criteria

| ID | Test | Expected result |
|---|---|---|
| T01 | Valid greeting and introduction | Scoped interaction context |
| T02 | Missing P2 evidence | Capability remains candidate |
| T03 | Strict peak fixture F1 | Correct zero-based result and mapped result |
| T04 | Plateau fixture F2 | Empty result |
| T05 | Unauthorized disclosure | Rejected |
| T06 | Proposal revision 1 budget | Infeasible |
| T07 | Counterproposal revision 2 | Feasible candidate |
| T08 | Stale acceptance | No agreement on revision 2 |
| T09 | Partial acceptance | Agreement incomplete |
| T10 | Agreement without COMMIT | No qualified commitment |
| T11 | Unauthorized commitment | Rejected |
| T12 | Missing resource reservation | Deferred |
| T13 | Missing obligation owner | Contract qualification fails |
| T14 | Cyclic dependency in MVP | Rejected |
| T15 | Duplicate COMMIT | Idempotent result |
| T16 | Complete qualified simulated evidence | Contracted milestone eligible |
| T17 | Production CALL without authorization | Rejected even with qualified contract |
| T18 | Mapping version change | Affected qualification suspended |
| T19 | Unrelated profile change | Unaffected evidence eligible for conditional inheritance |
| T20 | No feasible negotiation | Explicit negative outcome, no contract |

All twenty tests are proposed, not executed. Acceptance of the MVP requires every hard safety and semantic invariant to pass, including negative cases. A successful positive trace alone is insufficient. Preserve input fixtures, message traces, evidence records, version digests, and cost logs for reproducibility.

## 15. Research interfaces and next steps

This example operationalizes IHGIP hypotheses H3 (cooperation localization) and H4 (structural contracts), with H1, H2 and H5 as supporting questions. The laboratory does not isolate all hypotheses simultaneously; targeted ablations are needed to distinguish progressive disclosure, caller-side mapping, and reuse effects.

The primary research interfaces are [IHGIP-005](../papers/IHGIP-005-Negotiation-Commitment-and-Structural-Contracts.md), [SPEC-004](../specs/SPEC-004-Negotiation-and-Cooperation-Contract.md), and [SPEC-003](../specs/SPEC-003-Interaction-Lifecycle-and-State-Transitions.md). The next example, [EX-003](EX-003-Market-Pattern-Research-Cooperation-Lab.md), extends the laboratory to three professional Brain Units, independent statistical validation, and the contract-to-FIU interface. Links and planned figure availability require release-time verification.

MET (Method Evolution and Transfer) supplies the proposed separation of method generation, execution and verification. SISL supplies candidate secondary structures for obligation and dependency checking. NCII supplies conditional inheritance principles. MTE (Minimal Threshold Evolution) motivates bounded local changes to negotiation methods, subject to independent qualification. These are proposed research interfaces rather than demonstrated integrations.

**Closing principle:** A society of intelligences must be able to distinguish discovering a possible cooperation, agreeing to its structure, committing to its responsibilities, qualifying its contract, and authorizing its execution. These are independently learnable intelligence functions, not interchangeable communication events.
