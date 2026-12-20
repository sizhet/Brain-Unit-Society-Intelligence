# SPEC-003 — Structural Cooperation Contract

## A Machine-Readable Contract Interface for Qualified and Growing Cooperation

**Project:** Brain Unit Society Intelligence (BUSI)  
**Version:** 0.1.0  
**Research date:** 2026-12-19  
**Status:** Candidate engineering specification; not implemented or validated

![Structural contracts and executable cooperation](../figures/Fig-006-Structural-Contracts-and-Executable-Cooperation.png)

## 1. Purpose and scope

This specification defines a candidate structural interface through which independently growing Brain Units can negotiate, record, qualify, revise and verify cooperation arrangements. It operationalizes BUSI-007 and BUSI-008 without requiring a particular model, transport, orchestration engine or storage system.

A Structural Cooperation Contract (SCC) is a versioned intelligence structure describing what participants have agreed to accomplish, who is responsible, under which conditions cooperation is permissible, and how outcomes are to be verified. It is not necessarily a legal contract, executable program, proof of capability or grant of authority.

The specification uses MUST, SHOULD and MAY to distinguish mandatory candidate conformance requirements, recommended practices and optional extensions. These requirements describe the proposed interface, not an existing certified implementation.

## 2. Separation of intelligence responsibilities

| Object | Responsibility | Does not establish by itself |
|---|---|---|
| Proposal | Candidate arrangement | Agreement |
| Agreement | Acceptance of identified terms | Commitment |
| Commitment | Explicit undertaking by a participant | Execution authority |
| SCC | Qualified organization of compatible undertakings | Executable method |
| Cooperation method | Operational realization of obligations | Permission to execute |
| Verification record | Evidence concerning execution and results | Universal method validity |

The central invariant is that acceptance, commitment, qualification and authorization are distinct events. An implementation MAY combine them in one transaction only if each event is explicitly represented and its independent preconditions are satisfied.

## 3. Contract participants and identity

Every contract MUST identify its participants using stable identifiers within a declared namespace. UTN (Universal Type and Name) is a candidate naming framework. Display names are insufficient for authority checks.

A participant record MUST distinguish the acting Brain Unit, its represented principal, its assigned role and its authorization reference. A participant MAY delegate a bounded obligation if the contract and governing policy permit delegation. Delegation MUST NOT silently enlarge the delegated authority or remove accountability.

Participants may be individual Brain Units, qualified composite FIUs or organizational units. Composite participants MUST expose a responsible interface and an accountable principal; their internal topology need not be disclosed unless required for qualification.

## 4. Negotiation interface

The negotiation interface builds on [SPEC-001](SPEC-001-Interaction-Primitives-and-Protocol-Lifecycle.md) and [SPEC-002](SPEC-002-Digital-Handshaking-and-Partner-Profile.md).

| Operation | Primitive | Required result |
|---|---|---|
| Submit proposal | PROPOSE | Immutable proposal revision |
| Modify terms | COUNTER | New revision with parent reference and delta |
| Accept terms | ACCEPT | Acceptance of exact revision and digest |
| Reject terms | DECLINE | Rejection record and optional residual |
| Undertake obligation | COMMIT | Scoped commitment record |
| Assemble contract | CONTRACT | Candidate SCC with referenced commitments |
| Qualify arrangement | VERIFY | Qualification record |
| Change arrangement | REVISE | Candidate successor revision |
| Exit arrangement | WITHDRAW | Withdrawal or termination request and disposition |

A counterproposal MUST NOT overwrite its predecessor. An acceptance MUST refer to the exact proposal revision. Acceptance of a superseded proposal MUST NOT be interpreted as acceptance of its successor. A commitment MUST identify the obligation, conditions, expiry and responsible participant.

Negotiation may be bilateral, multilateral, parallel or recursive. A multilateral agreement MUST specify the required acceptance and commitment set. Silence is not acceptance. Majority voting is sufficient only where an applicable, previously authorized governance rule explicitly permits it.

## 5. Contract structure

The following fields constitute the proposed minimum semantic structure. Implementations MAY use different serialization formats while preserving their meanings.

| Field | Meaning |
|---|---|
| contract_id, revision, parent_revision | Stable identity and lineage |
| participants | Identities, roles, principals and authority references |
| objective | Shared objective and explicit scope |
| perspectives | Qualified semantics, mappings and versions |
| obligations | Responsible parties, deliverables and dependencies |
| resources | Budgets, quotas, deadlines and reservation conditions |
| verification | Acceptance criteria, evidence requirements and verifiers |
| commitments | Explicit undertakings linked to obligations |
| exceptions | Failure, escalation, revision and exit policies |
| learning_policy | Permitted retention, reuse and inheritance |
| qualification | Evidence references and qualification disposition |
| lifecycle | Current state and validity interval |

The canonical terms MUST be immutable within a revision. Runtime status, evidence and execution progress SHOULD be stored in separately versioned records. A digest MUST cover canonical terms using a declared canonicalization and hashing scheme; signatures or authenticated acknowledgments MUST bind the digest and participant identity. A digest alone does not authenticate a participant.

## 6. Illustrative JSON instance

The following JSON is an illustrative data instance, not a complete JSON Schema. Empty evidence and commitment arrays deliberately prevent qualification. All identities, resource limits and dates are synthetic.

```json
{
  "contract_id": "SCC-MCPMA-001",
  "revision": 1,
  "parent_revision": null,
  "schema_version": "0.1.0",
  "state": "draft",
  "participants": [
    {"id": "BU-A", "role": "research-owner", "authority_ref": null},
    {"id": "BU-B", "role": "pattern-specialist", "authority_ref": null},
    {"id": "BU-C", "role": "validation-specialist", "authority_ref": null}
  ],
  "objective": {
    "type": "market-pattern-research",
    "description": "Evaluate candidate historical pattern occurrences",
    "exclusions": ["live-trading", "external-data-disclosure"]
  },
  "perspectives": [
    {"id": "VIP-event-sequence", "version": "0.1.0", "mapping_ref": null},
    {"id": "anchor-framing", "version": "0.1.0", "mapping_ref": null}
  ],
  "obligations": [
    {"id": "O1", "owner": "BU-A", "deliverable": "frozen-dataset-and-query", "depends_on": []},
    {"id": "O2", "owner": "BU-B", "deliverable": "candidate-occurrences", "depends_on": ["O1"]},
    {"id": "O3", "owner": "BU-C", "deliverable": "validation-report", "depends_on": ["O1", "O2"]}
  ],
  "resources": {"max_compute_units": 100, "reservation_ref": null},
  "verification": [
    {"obligation_id": "O2", "verifier": "BU-C", "criterion": "reproducible-occurrence-identifiers"},
    {"obligation_id": "O3", "verifier": "BU-A", "criterion": "documented-holdout-and-uncertainty"}
  ],
  "commitments": [],
  "exceptions": {"on_budget_exhaustion": "suspend-and-review", "on_mapping_change": "requalify-affected-obligations"},
  "learning_policy": {"retain_raw_data": false, "retain_qualified_method_metadata": true, "cross_partner_transfer": "requires-review"},
  "qualification": {"status": "unqualified", "evidence_refs": []},
  "authorization_refs": [],
  "terms_digest": null
}
```

The example MUST fail activation because authority, mappings, commitments, resource reservations and qualification evidence are missing. A production schema SHOULD enforce field types, identifiers, reference integrity, units and state-dependent requirements.

## 7. Obligation graph and responsibility coverage

Represent obligations as a typed directed graph G = (V, E). Each node identifies a deliverable, responsible participant, completion condition and evidence requirement. Edges express prerequisites, data dependencies, temporal constraints or verification relationships.

A qualification engine MUST check that every mandatory deliverable is covered by at least one obligation, each obligation has an accountable owner, and each dependency resolves. Cycles in prerequisite edges MUST be rejected unless explicitly represented as bounded iterative procedures with termination criteria. Verification dependencies may form a different graph and must not be confused with execution ordering.

Multiple owners require an explicit joint responsibility policy. Shared resources require aggregate budget checks rather than isolated per-obligation checks. Optional obligations MUST NOT be counted as mandatory coverage.

## 8. Qualification pipeline

A candidate SCC passes through independently inspectable checks:

1. Structural validation: schema, identifiers, revision and reference integrity.
2. Semantic validation: compatible objectives, deliverable types and Perspective Mappings.
3. Capability validation: qualified participant capabilities under the actual task conditions.
4. Commitment validation: exact terms, complete required undertakings and validity periods.
5. Feasibility validation: dependencies, aggregate resource constraints and deadlines.
6. Governance validation: authority, data permissions, conflicts and applicable policies.
7. Verification readiness: measurable criteria, evidence sources and responsible verifiers.

Each check returns PASS, FAIL or UNKNOWN, with evidence references and conditions. Mandatory UNKNOWN results MUST block qualification; they must not be silently converted to PASS. A scoring tree MAY rank candidates but MUST NOT compensate for a failed mandatory constraint. Two-Ways CCC and differential trees MAY assist comparison and residual localization; their outputs are not substitutes for evidence.

Qualification records MUST identify the contract digest, validator, policy version, input evidence versions and expiry conditions. A qualification result is scoped to the examined revision and context.

## 9. Lifecycle and transitions

| State | Entry condition | Permitted next states |
|---|---|---|
| Draft | Candidate terms assembled | Negotiating, Cancelled |
| Negotiating | Proposal exchange opened | Committed, Cancelled |
| Committed | Required commitments recorded | Qualified, Negotiating, Cancelled |
| Qualified | Mandatory checks pass | Active, Suspended, Superseded, Cancelled |
| Active | Qualified method and separate authorization available | Suspended, Completed, Terminated |
| Suspended | Execution paused or qualification invalidated | Active, Superseded, Terminated |
| Completed | Required outcomes verified | Terminal |
| Superseded | Authorized successor takes effect | Terminal |
| Cancelled / Terminated | Applicable exit policy satisfied | Terminal |

A contract MAY be formed without immediately becoming active. A failed qualification leaves the candidate unqualified and generates residuals. Reactivation from suspension requires renewed checks of affected conditions and current execution authorization. Terminal records remain available for permitted audit and learning; they cannot be silently reopened.

Contract state is distinct from individual obligation state. A contract may contain pending, running, satisfied, failed or waived obligations. Waiver requires explicit authority and cannot be inferred from a missing result.

## 10. Contract-to-method interface

The SCC defines what cooperation must achieve. A Cooperation Method defines how to achieve it. The adapter to [SPEC-004](SPEC-004-Growing-Protocol-and-Cooperation-Method-Interface.md) SHOULD expose the following conceptual interface:

```text
prepare_method(contract_revision, context, method_registry)
  -> candidate_method, obligation_coverage, residuals
qualify_method(candidate_method, contract_revision, evidence)
  -> method_qualification_record
activate_method(method_qualification_record, execution_authorization)
  -> execution_instance
verify_execution(execution_instance, contract_revision, evidence)
  -> obligation_results, outcome_record, learning_candidates
```

The adapter MUST preserve obligation identifiers, resource constraints, authorization scope and verification criteria. It MAY retrieve, adapt or generate a FIU or Calling Path. The MET (Method Evolution and Transfer) separation of generation, execution and verification applies. A method that cannot cover a mandatory obligation MUST NOT be activated merely because its aggregate score is high.

Contract-to-Method Residuals include missing capabilities, incompatible mappings, unresolved dependencies, infeasible resources and unavailable verification procedures. Each residual SHOULD identify its affected obligations, evidence, severity and candidate resolution. Unresolved mandatory residuals block activation.

## 11. Revision and incremental requalification

A revision creates a new immutable candidate with a parent reference and explicit delta. Changes to objectives, obligations, resource limits, authority, verification criteria or learning permissions require renewed approval from affected parties and any designated governance authority. A material change MUST NOT be deployed as an invisible patch.

A reverse dependency index MAY connect capability versions, mappings, commitments, obligations, methods and qualification records. When an upstream object changes, the system can identify affected downstream objects and invalidate only those whose assumptions no longer hold. Unaffected qualifications may be retained only when their dependency closure remains valid.

Concurrent revisions SHOULD use compare-and-swap against the active revision. Competing revisions require explicit reconciliation; last-write-wins is unsuitable for commitments. Activation of a successor MUST address outstanding obligations and prevent duplicate execution. Rollback means returning to a still-valid authorized arrangement or entering a safe suspended state; it does not undo irreversible external actions.

## 12. Exceptions, withdrawal and governance

Contracts MUST specify procedures for unavailable participants, resource exhaustion, incompatible outputs, disputed verification, expired commitments and policy changes. The default for unresolved mandatory constraints is suspension and review rather than autonomous expansion of authority.

Withdrawal may end future participation but does not automatically erase existing obligations or audit evidence. The applicable exit policy determines whether work is transferred, compensated, waived or terminated. External side effects require domain-specific recovery procedures.

Messages and partner profiles are untrusted inputs. Authentication, replay protection, scoped authorization, data minimization and audit logging are required for operational deployments. Neither an agent-generated contract nor an instruction embedded in its payload can override governing policy. Sensitive data and credentials SHOULD remain outside shared contract terms.

## 13. Growing cooperation intelligence

A completed or failed cooperation instance can produce learning candidates in addition to task outcomes. Examples include a better negotiation sequence, reusable obligation template, improved mapping, lower-cost verification method or more robust exception policy.

A learning candidate MUST record provenance, applicability conditions, counterevidence, permissions and the contract and method versions from which it was derived. NCII-inspired conditional inheritance MAY support reuse of partially applicable structures. Weak evidence MUST remain explicitly weak. MTE (Minimal Threshold Evolution) motivates bounded incremental experiments, not automatic acceptance of small changes.

A retained method asset MUST be independently qualified for its intended reuse scope. Cross-partner transfer requires renewed semantic, capability and permission checks. Contract templates may grow without granting future execution authority. The public protocol skeleton remains stable unless an authorized version transition is approved.

## 14. Computational economy

Contract formation incurs overhead. For N comparable cooperation instances, define a fixed preparation cost P, baseline per-instance cost B, contract-based per-instance cost R and total maintenance cost U(N). The proposed approach is economically favorable when P + N R + U(N) < N B, at matched task quality and governance requirements.

For illustration only, if P = 24, B = 15, R = 9 and U(N) = 2N in arbitrary cost units, strict savings begin at N = 7. These values are synthetic, not benchmark results. One-off tasks may be cheaper with a lightweight arrangement. Experiments MUST count negotiation, verification, retries, maintenance and recovery rather than only successful execution costs.

## 15. Bottom-up MVP: MCPMA-2027 cooperation

Use three fixed-capability Brain Units: BU-A owns a frozen research question and dataset; BU-B provides VIP sequence search, triggering-anchor framing and fine matching; BU-C performs independent statistical validation. No live trading is involved.

Begin with a deterministic proposal and counterproposal concerning dataset version, output format, budget and holdout criteria. Record acceptance of the final revision and explicit commitments. Assemble the SCC, qualify it, and generate a method whose nodes cover O1–O3. Activate only under a separately issued test authorization. Verify occurrence identifiers and the validation report. Then change BU-B's interface version and test targeted invalidation and requalification.

Compare against fixed API orchestration and standardized task exchange without persistent contracts. Hold base models, datasets, tools and budgets constant. Measure responsibility ambiguity, completion quality, total interaction cost, invalid activation attempts, recovery latency and qualified reuse. This experiment tests H06 and provides inputs to H08; it does not establish investment performance.

## 16. Candidate conformance tests

| ID | Test | Expected result |
|---|---|---|
| CT-01 | Accept superseded proposal | No acceptance of successor inferred |
| CT-02 | Missing required commitment | Qualification blocked |
| CT-03 | Commitment digest mismatch | Rejected |
| CT-04 | Unresolved participant identity | Qualification blocked |
| CT-05 | Missing obligation owner | Qualification blocked |
| CT-06 | Unbounded prerequisite cycle | Qualification blocked |
| CT-07 | Aggregate budget exceeded | Qualification blocked |
| CT-08 | Mandatory evidence UNKNOWN | Qualification blocked |
| CT-09 | Qualified contract without authorized method | Activation blocked |
| CT-10 | Method omits mandatory obligation | Activation blocked |
| CT-11 | Duplicate activation request | No duplicate side effect |
| CT-12 | Concurrent revision conflict | Explicit reconciliation required |
| CT-13 | Mapping version invalidated | Affected qualifications suspended |
| CT-14 | Unauthorized learning transfer | Transfer blocked |
| CT-15 | Withdrawal during execution | Exit policy and outstanding obligations evaluated |
| CT-16 | Fully qualified and authorized test arrangement | Execution permitted within scope |

These are proposed tests, not executed test results. Implementations should additionally test malformed input, replay, partial failures and adversarial proposals.

## 17. Research boundaries and relay responsibilities

This specification establishes the BUSI-level contract interface. RP-001 — Intelligence Handshaking and Growing Interaction Protocols is the primary research home for detailed negotiation message schemas, protocol state transitions and contract adapters. RP-004 is the proposed specialized home for multilateral negotiation, residual-driven contract generation and cooperation method learning. RP-006 addresses governance and authority evolution.

Open questions include minimal contract expressiveness, automated conflict resolution, economical verification, multi-party commitment semantics, recursive contracts, privacy-preserving evidence and the transferability of learned cooperation templates. No claim of completeness, novelty over existing contract protocols or production readiness is made without comparative research and validation.

## 18. Related research and closing principle

- [BUSI-007 — Negotiation, Commitment, and Structural Contracts](../papers/BUSI-007-Negotiation-Commitment-and-Structural-Contracts.md)
- [BUSI-008 — From Structural Contracts to Growing Cooperation](../papers/BUSI-008-From-Structural-Contracts-to-Growing-Cooperation.md)
- [BUSI-011 — Growing Organization Intelligence and Governance](../papers/BUSI-011-Growing-Organization-Intelligence-and-Governance.md)
- [SPEC-001 — Interaction Primitives and Protocol Lifecycle](SPEC-001-Interaction-Primitives-and-Protocol-Lifecycle.md)
- [SPEC-002 — Digital Handshaking and Partner Profile](SPEC-002-Digital-Handshaking-and-Partner-Profile.md)
- [SPEC-004 — Growing Protocol and Cooperation Method Interface](SPEC-004-Growing-Protocol-and-Cooperation-Method-Interface.md)

> A structural cooperation contract should make cooperation explicit enough to qualify, execute, verify and learn from, without confusing agreement with authority or learned intelligence with unrestricted permission.

The proposed SCC is a bridge between discovered collective power and qualified executable cooperation. Its value must ultimately be established through controlled implementation, comparative experiments and transparent evidence.
