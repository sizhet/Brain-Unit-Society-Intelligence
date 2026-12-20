# SPEC-004 — Negotiation and Cooperation Contract

**Intelligence Handshaking and Growing Interaction Protocols (IHGIP)**  
Parent: Brain Unit Society Intelligence (BUSI) / Relay Piece RP-001  
Author: Sizhe Tan | Research date: 2026-12-19 | Version: v0.1.0  
Status: Candidate engineering specification | Evidence: EV0–EV1

## 1. Purpose and scope

This specification defines candidate machine-readable negotiation, commitment and structural cooperation contract interfaces for independently growing Brain Units (BUs). It bridges qualified cooperation localization and the generation of executable cooperation methods. Its purpose is not to prescribe one negotiation algorithm, but to establish stable semantic responsibilities against which alternative algorithms can be qualified.

The contract is a technical coordination structure, not automatically a legally enforceable agreement. Neither a message claiming acceptance nor a generated contract establishes authority to spend resources, disclose protected information or execute external actions. Such authority must be independently established.

The terms MUST, SHOULD and MAY express proposed conformance requirements within this specification, not an adopted industry standard. All examples and tests are illustrative and unexecuted.

## 2. Engineering invariants

1. A proposal MUST be distinguishable from an agreement, commitment and contract.
2. Acceptance MUST bind an exact proposal revision and acceptance scope.
3. Acceptance MUST NOT implicitly create a commitment or execution authorization.
4. Commitments MUST identify an authorized principal, obligations, conditions and validity.
5. Contract qualification MUST check responsibility coverage, dependency consistency and verification feasibility.
6. Hard constraints MUST NOT be overridden by aggregate scores.
7. Revisions MUST preserve lineage and invalidate affected evidence and approvals.
8. Duplicate messages MUST NOT duplicate commitments or external effects.
9. Withdrawal MUST preserve the record of accrued obligations and unresolved consequences.
10. Learned negotiation methods MUST remain within authorized semantic and resource boundaries.

These invariants are stable responsibilities. Negotiation ordering, proposal generation, comparison algorithms and local search methods are replaceable implementations.

## 3. Five distinct intelligence objects

| Object | Principal content | Qualification boundary |
|---|---|---|
| Proposal | Candidate participants, objectives, obligations and constraints | Well-formed candidate only |
| Counterproposal | Revision of a referenced proposal | Explicit delta and base revision |
| Agreement | Compatible acceptances of a specific proposal | Required parties and acceptance scopes verified |
| Commitment | Principal-specific undertaking | Authority, capacity, conditions and validity verified |
| Structural Cooperation Contract | Organized obligations, dependencies, commitments and verification | Structural qualification and required confirmations |

A counterproposal is a candidate revision, not an amendment to an existing binding commitment. Agreement formation is a policy-governed aggregation of compatible acceptances. Silence does not count as acceptance. A commitment can be conditional, and an unsatisfied condition prevents its use as an active commitment. A contract may be generated before all commitments are collected, but it remains a draft until its qualification conditions are met.

Each object MUST have an immutable identity and revision reference, provenance, status and dependency references. Historical revisions remain auditable. Sensitive contents may be retained under restricted access or replaced with authorized references, subject to retention policy.

## 4. Negotiation as structural localization

A candidate cooperation structure is represented abstractly as X = (P, O, D, R, V, K), where P denotes participants and roles, O obligations, D dependencies, R resources, V verification criteria and K constraints.

A negotiation method searches for an acceptable structure rather than simply maximizing a scalar utility. Candidate structures can be compared through multi-perspective sequential differentiation: identity, capability, relevance, complementarity, feasibility and commitment readiness. These perspectives inherit the conceptual responsibilities of IHGIP-004. Commitment readiness is not an actual commitment.

A counterproposal MAY carry a typed delta affecting one or more components. For example, a specialist may propose a lower call budget with a narrower deliverable scope. The delta MUST identify the base revision and its intended semantic changes. An implementation MUST reject ambiguous patches and stale base revisions, or explicitly rebase and requalify them.

A negotiation residual is a typed unresolved difference between a candidate structure and participant requirements. Examples include `RESOURCE_CONFLICT`, `ROLE_UNASSIGNED`, `SEMANTIC_MISMATCH`, `VERIFICATION_GAP` and `AUTHORITY_GAP`. Residuals can drive subsequent proposals, but they do not themselves grant permission to change another party's requirements.

The search MAY preserve multiple branches, compare alternative role allocations or request further evidence. A rejected branch should not invalidate unrelated qualified knowledge. The implementation SHOULD bound rounds, elapsed time and computation; failure to reach agreement is a valid outcome.

## 5. Primitive bindings and message envelope

All inter-unit messages use the envelope in SPEC-001. The following table defines candidate payload responsibilities rather than additional public primitives.

| Primitive | Required semantic references | Result |
|---|---|---|
| PROPOSE | proposal identity, revision, candidate structure | Candidate proposal |
| COUNTER | base proposal revision, delta or replacement | New candidate revision |
| ACCEPT | exact revision, accepting principal, scope | Acceptance record |
| DECLINE | exact target, optional permitted reason | Rejection record |
| COMMIT | agreement reference, obligation IDs, conditions, authority | Candidate or qualified commitment |
| CONTRACT | agreement and commitment references, contract revision | Candidate contract |
| VERIFY | target revision, criterion, evidence | Verification record |
| REVISE | target revision, proposed change, affected scope | Candidate revision |
| WITHDRAW | target, scope, authority, effective conditions | Withdrawal record |
| LEARN | experience references, permitted learning scope | Candidate method asset |

The receiver MUST validate the envelope, principal identity, correlation, version and applicable authorization. The same message ID with identical canonical content is a duplicate; reuse with conflicting content is a conflict. Acknowledgment of delivery is not acceptance of a proposal.

## 6. Candidate proposal and agreement records

```json
{
  "proposal_id": "P-001",
  "revision": 1,
  "conversation_id": "conv-market-001",
  "proposer": "BU-A",
  "participants": ["BU-A", "BU-B", "BU-C"],
  "objective": "Evaluate a frozen market-pattern research request",
  "obligation_refs": ["O1", "O2", "O3", "O4"],
  "constraints": {"max_specialist_calls": 8, "holdout_tuning": false},
  "required_acceptors": ["BU-A", "BU-B", "BU-C"],
  "status": "candidate",
  "evidence_refs": [],
  "authorization_refs": []
}
```

A proposal's complete content, including referenced obligations, MUST be version-bound. The acceptance record MUST identify the accepted revision, principal, scope and authenticated evidence. An agreement record aggregates acceptance references and states the policy under which agreement is recognized. For the MVP, unanimous acceptance by all required participants is the default candidate policy; other policies require explicit governance qualification. Partial acceptance cannot be silently promoted to full agreement.

An acceptance must be checked for expiration, supersession and withdrawal before agreement formation. Concurrent proposals may coexist; agreement on one branch does not imply agreement on another. A semantic change to accepted terms requires renewed confirmation by affected parties and any additional parties required by policy.

## 7. Commitment qualification

A commitment record SHOULD contain commitment ID, revision, agreement reference, principal, obligation IDs, resource bounds, conditions, validity interval, authority references, evidence references and status. The following example intentionally remains unqualified.

```json
{
  "commitment_id": "CM-B-001",
  "revision": 1,
  "agreement_ref": "AG-001@1",
  "principal": "BU-B",
  "obligation_ids": ["O2"],
  "conditions": ["frozen-request-available", "compatible-interface"],
  "resource_bounds": {"max_calls": 4},
  "valid_until": "2026-12-20T00:00:00Z",
  "authority_refs": [],
  "evidence_refs": [],
  "status": "candidate"
}
```

Qualification checks include principal identity, delegated authority, capability evidence, capacity, agreement consistency, temporal validity and conflicts with existing commitments. A capacity reservation, where needed, MUST be made atomically or through an explicit reservation protocol to prevent double allocation. A promise of future capacity is not evidence that capacity is currently available.

Commitment validity MUST be reevaluated at relevant execution boundaries. Revocation or expiration triggers the contract's exception policy; it does not erase the historical undertaking. Technical commitment status is not a determination of legal liability.

## 8. Structural cooperation contract record

The proposed contract contains twelve logical components: identity and lineage; participants; shared objective; qualified perspectives; obligations; resources; verification; commitments; exception and revision rules; learning and inheritance policy; qualification; lifecycle. These may be embedded records or immutable references.

```json
{
  "contract_id": "EX002-C001",
  "revision": 1,
  "parent_ref": null,
  "participants": ["BU-A", "BU-B", "BU-C"],
  "objective": "Produce and independently validate pattern occurrence records",
  "perspective_refs": ["market-pattern-research"],
  "obligation_graph_ref": "OG-001@1",
  "resources": {"max_specialist_calls": 8},
  "verification_refs": ["V1", "V2", "V3", "V4"],
  "commitment_refs": [],
  "exception_policy": {"on_unresolved_failure": "suspend-and-review"},
  "learning_policy": {"retain_authorized_method_metadata": true, "retain_raw_data": false},
  "qualification": {"status": "unqualified", "evidence_refs": []},
  "lifecycle": "draft"
}
```

Empty commitment and evidence lists deliberately prevent this example from representing a qualified contract. A structural contract MUST NOT be activated solely because its JSON is valid. Qualification includes semantic and dependency checks, authenticated confirmations, resource feasibility and explicit treatment of uncertainty. Contract activation is distinct from authorization of any specific execution instance.

## 9. Obligation Graph as a secondary intelligence structure

Let G = (O, D), with obligation nodes O and typed dependency edges D. Each obligation identifies a responsible principal, required inputs, deliverable, acceptance criterion, verifier, constraints and applicable commitment. Dependencies may express precedence, data availability or verification requirements. They must not be conflated with a complete executable calling path.

| ID | Owner | Deliverable | Dependency | Verification |
|---|---|---|---|---|
| O1 | BU-A | Frozen research request | None | V1: scope and version check |
| O2 | BU-B | Occurrence records | O1 | V2: schema and matching criteria |
| O3 | BU-C | Independent validation report | O1, O2 | V3: frozen holdout and uncertainty checks |
| O4 | BU-A | Integrated research report | O2, O3 | V4: traceability and limitations |

For the acyclic MVP, dependency cycles MUST be rejected. Later extensions MAY represent bounded iterative dependencies with explicit termination, budgets and verification. Coverage requires every mandatory obligation to have a responsible principal, applicable commitment and verification criterion. Coverage alone does not establish executable feasibility.

A reverse dependency index SHOULD identify obligations and evidence affected by changes. For example, a change to O2's output schema can invalidate O3's input qualification and O4's integration assumptions while preserving unrelated evidence for O1. Conditional inheritance requires a documented dependency check, not mere similarity.

![Structural contract and executable cooperation](../figures/Fig-006-Structural-Contract-and-Executable-Cooperation.png)

*Figure reference reserved for the planned illustration. The obligation graph specifies what must be covered; SPEC-005 addresses how it can be executed.*

## 10. Lifecycle, revision and withdrawal

The contract-local lifecycle is Draft → Negotiating → Committed → Qualified → Active → Completed, with Suspended, Superseded and Cancelled outcomes. These are contract-local states, not replacements for the interaction milestones in SPEC-003. A completed contract requires the applicable completion policy and evidence; a closed conversation need not imply contract completion.

| Event | Guard | Effect |
|---|---|---|
| Record agreement | Required compatible acceptances | Agreement evidence retained |
| Record commitments | Qualified principal-specific undertakings | Committed when coverage policy satisfied |
| Qualify contract | Structural checks and confirmations | Qualified |
| Activate contract | Valid conditions and activation authority | Active; execution still separately gated |
| Revise | Authorized proposal and impact analysis | New candidate revision; old revision unchanged until effective |
| Suspend | Invalid dependency or authorized exception | Block affected future actions |
| Complete | Completion criteria verified | Completed |
| Withdraw or cancel | Applicable policy and authority | Record effective scope and outstanding obligations |

Revisions MUST use optimistic version checks or equivalent concurrency controls. An effective revision requires renewed approvals where affected, and explicit handling of running execution instances. Rollback means restoring an eligible earlier method or contract configuration under current authority; it cannot undo irreversible external effects. Compensation or reconciliation may be required.

## 11. Candidate processing procedure

```text
handle_negotiation(message, state, context):
    validate_envelope_and_principal(message)
    check_duplicate_or_conflict(message)
    check_target_revision_and_authority(message, state)
    candidate = apply_semantic_transition(message, state)
    residuals = check_constraints_and_dependencies(candidate)
    if hard_violation(residuals):
        return rejected(residuals)
    if missing_required_evidence(candidate):
        return deferred(candidate, residuals)
    atomically_record_transition_and_evidence(candidate)
    return applied(candidate, residuals)

qualify_contract(contract, context):
    check_exact_agreement_and_commitment_versions(contract)
    check_obligation_coverage_and_dependency_graph(contract)
    check_resources_verification_and_exception_policy(contract)
    check_required_confirmations_and_validity(contract)
    return qualification_record_or_typed_residuals()
```

The pseudocode is a responsibility sketch, not a runnable implementation. Rejected and deferred events SHOULD retain an appropriate audit record without creating unauthorized commitments. Durable event storage and transactional deduplication are required where retryable external effects exist; exactly-once external execution is not assumed.

## 12. Bottom-up cooperation example

BU-A coordinates a market-pattern research request, BU-B supplies pattern matching, and BU-C supplies independent statistical validation. BU-A first proposes the frozen scope and a maximum of eight specialist calls. BU-B counters with a four-call allocation and a requirement for a fixed input schema. BU-C requests a chronological holdout and prohibits tuning against it. BU-A integrates these changes into a new proposal revision. Each required participant accepts that exact revision and subsequently issues a separately qualified commitment.

The contract generator constructs the obligation graph in Section 9. If BU-C lacks sufficient evidence or capacity, the contract remains unqualified or the parties negotiate an alternative validator. BU-B cannot silently absorb the independent verification role when independence is a hard constraint. If a holdout is insufficient for statistical conclusions, the resulting report must preserve that limitation rather than claim successful predictive validation.

The example is about cooperation structure, not a reproduction or validation of MCPMA-2027. No market performance, predictive effectiveness or completed execution is claimed.

## 13. Computational economy and growing methods

Let B denote the per-episode cost of a baseline negotiation and R the per-episode cost of qualified reuse. Let F be preparation and qualification cost and U(N) maintenance and recovery cost over N episodes. Reuse is economical only when F + NR + U(N) < NB at comparable quality and constraint compliance. For illustrative units F=40, B=15, R=8 and U(N)=2N, equality occurs at N=8; savings begin at N=9. These are assumptions, not measurements.

Negotiation methods, commitment qualification methods and contract generation methods can grow independently. Candidate improvements include delta-based proposal revision, reusable obligation templates, learned perspective ordering and localized requalification. Each candidate must be compared with strong fixed-template and dynamic orchestration baselines. A reduction in negotiation rounds alone is insufficient if it shifts cost to verification or increases ambiguity.

MET (Method Evolution and Transfer) supplies the conceptual separation of method generation, execution and verification. MTE (Minimal Threshold Evolution) motivates controlled local variants; it is not a substitute for qualification. NCII motivates conditional inheritance and SISL motivates secondary responsibility structures. These are proposed research interfaces, not verified integrations.

## 14. Candidate conformance tests

| ID | Test | Expected outcome |
|---|---|---|
| T01 | Valid proposal | Candidate recorded |
| T02 | Counter with stale base | Conflict or explicit rebase |
| T03 | Partial acceptance | No full agreement |
| T04 | Accept wrong revision | Rejected |
| T05 | All required acceptances | Agreement recorded, no implicit commitment |
| T06 | Unauthorized commitment | Rejected |
| T07 | Missing commitment evidence | Deferred or unqualified |
| T08 | Expired commitment | No active reliance |
| T09 | Duplicate COMMIT | No duplicate reservation |
| T10 | Conflicting message ID | Conflict |
| T11 | Missing obligation owner | Contract unqualified |
| T12 | Missing verifier | Contract unqualified |
| T13 | Dependency cycle in MVP | Contract unqualified |
| T14 | Hard budget conflict | Reject or renegotiate |
| T15 | Missing required confirmation | No activation |
| T16 | Qualified contract without execution authorization | Execution blocked |
| T17 | Local schema revision | Affected evidence invalidated |
| T18 | Unrelated revision | Eligible evidence conditionally retained |
| T19 | Concurrent conflicting revisions | Conflict resolved explicitly |
| T20 | Withdrawal during execution | Apply exception policy; preserve accrued obligations |
| T21 | Failed verification | Failure recorded, no false completion |
| T22 | Learned method weakens authority checks | Qualification rejected |

Tests are proposed acceptance criteria, not passed results. Implementations should additionally test adversarial messages, information leakage, reservation races and recovery after partial failure.

## 15. Dependencies, open residuals and closing principle

Upstream: [SPEC-001](SPEC-001-Interaction-Primitives-and-Message-Envelope.md), [SPEC-002](SPEC-002-Progressive-Digital-Handshaking-Profile.md), [SPEC-003](SPEC-003-Interaction-Lifecycle-and-State-Transitions.md), and [IHGIP-005](../papers/IHGIP-005-Negotiation-Commitment-and-Structural-Contracts.md). Downstream: [SPEC-005](SPEC-005-Contract-to-FIU-and-Calling-Path-Adapter.md) and [SPEC-006](SPEC-006-Protocol-Learning-Qualification-and-Versioning.md). Links describe the planned repository structure and require release-time verification.

Open residuals include multi-party agreement policies, incentive conflicts, privacy-preserving negotiation, distributed reservation consistency, contract equivalence, verification independence and the contract-to-method transformation. Existing negotiation and contract-net approaches should be included in comparative research; no novelty priority or superiority is asserted here.

The central engineering principle is that a structural cooperation contract should be a generated, qualified and revisable intelligence structure. It defines shared obligations and constraints while leaving executable method generation to an independently qualified intelligence function. Stable semantics enable growing cooperation methods without granting autonomous expansion of authority.
