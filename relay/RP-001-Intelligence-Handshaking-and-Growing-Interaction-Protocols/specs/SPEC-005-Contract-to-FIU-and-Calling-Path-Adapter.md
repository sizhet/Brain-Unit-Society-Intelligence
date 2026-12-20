# SPEC-005 — Contract-to-FIU and Calling Path Adapter

## From Qualified Cooperation Contracts to Executable and Growing Cooperation Methods

**Research project:** Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Parent project:** Brain Unit Society Intelligence (BUSI)  
**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** v0.1.0  
**Status:** Candidate engineering specification; EV0–EV1; implementation and conformance testing pending.

## 1. Purpose and scope

This specification defines a candidate adapter between a qualified Structural Cooperation Contract and a candidate executable cooperation method represented by Flow Intelligence Units (FIUs) and Calling Paths. It operationalizes IHGIP-006 without treating contract formation as sufficient evidence of executable cooperation.

The adapter is an intelligence function rather than merely a serialization converter. It must identify obligations, locate appropriate professional intelligence, reconcile perspectives, construct candidate dependencies, expose unresolved residuals and submit methods for independent qualification. It may reuse previously qualified methods when their inheritance conditions remain satisfied.

The initial MVP uses finite directed acyclic obligation and execution graphs, deterministic specialist services, bounded resources and explicit authorization. Recursive FIUs, dynamic scheduling and learned method generation are extension opportunities, not mandatory MVP capabilities.

## 2. Engineering invariants

The terms MUST, SHOULD and MAY describe requirements of this proposed profile, not an adopted external standard.

1. A contract MUST identify its exact version and qualification evidence.
2. Every mandatory obligation MUST have an explicit method coverage relation.
3. Method generation MUST NOT imply qualification.
4. Qualification MUST NOT imply execution authorization.
5. Every external call MUST respect its authorized scope and resource limits.
6. Perspective mappings MUST be directional and version-bound.
7. Unresolved blocking residuals MUST prevent deployment.
8. Execution results MUST be distinguishable from verification evidence.
9. Method inheritance MUST be conditional on current dependencies and context.
10. Method revision MUST NOT silently revise contractual obligations.

## 3. Five independent intelligence structures

| Structure | Responsibility | Identity and evidence |
|---|---|---|
| Structural Cooperation Contract | What participants commit to accomplish | Contract ID, version, commitments and qualification |
| Cooperation Method | How obligations can be fulfilled | Method ID, version, coverage and qualification |
| Execution Instance | A particular authorized execution | Run ID, bound inputs, method version and event log |
| Verification Record | Whether specified obligations were fulfilled | Evidence references, verifier, criteria and residuals |
| Reusable Method Asset | Retained method intelligence | Lineage, applicability conditions, evidence and invalidation dependencies |

These structures have separate lifecycles. A method may serve several contracts if their semantic and operational constraints match. A contract may admit multiple competing methods. An execution failure does not automatically invalidate the contract or all methods associated with it.

![Candidate contract-to-method architecture](../figures/Fig-006-Structural-Contract-and-Executable-Cooperation.png)

*Figure reference reserved for the planned IHGIP illustration.*

## 4. Adapter input and output contract

```text
compile(contract_ref, context, method_registry, policy)
  -> CandidateMethodSet + TypedResidualSet + CompilationEvidence

qualify(candidate_ref, contract_ref, context, test_policy)
  -> QualificationRecord

authorize(qualified_method_ref, execution_context, authority)
  -> AuthorizationDecision
```

The compiler receives a version-bound contract conforming to SPEC-004, current capability profiles and mappings from SPEC-002, a method registry snapshot, a resource budget and applicable governance constraints. The context includes input schema versions, participant availability and relevant environmental assumptions.

The compiler returns zero or more candidates. An empty set with an explanatory residual is a valid outcome. A candidate is not executable merely because the compiler can express it. Qualification and authorization records are produced by separate responsibilities, even when a single implementation hosts all three functions.

## 5. Obligation Graph and coverage mapping

Let O be the mandatory obligations of a contract and N the nodes of a candidate method. Define a typed coverage relation R contained in O × N. Coverage is many-to-many: an obligation may require several nodes, and a node may contribute to several obligations.

A coverage record identifies the obligation, contributing nodes, required outputs, completion predicate, verification path and supporting evidence. A syntactic link alone is insufficient. Qualification must establish that the linked nodes can produce the required outputs under the specified conditions.

For every mandatory obligation, the verifier must find a complete coverage record. It must also check that contract dependencies are preserved by the method's execution dependencies. Independent obligations may execute concurrently when resource and governance constraints permit.

The MVP rejects unbounded dependency cycles. A later profile may admit bounded iterative structures with explicit termination conditions, progress evidence and resource accounting. A reverse dependency index SHOULD map contract obligations, interfaces, profiles and mappings to affected method nodes and qualification records.

## 6. FIU composition and Calling Path representation

A cooperation FIU represents a reusable method responsibility with declared inputs, outputs, preconditions, resource requirements, child FIUs, verification conditions and lineage. A Calling Path represents the actual or planned organization of calls among participating intelligence units. The FIU is not identical to the runtime call trace.

A Mother Cooperation FIU MAY contain coordination, specialist search and independent validation Child FIUs. Each child is independently replaceable only if the replacement preserves required semantics, dependencies, authority and aggregate resource constraints. The parent qualification must be reconsidered where affected.

A call node SHOULD identify its target capability, participant binding, source and target perspectives, mapping reference, input bindings, output schema, timeout, retry policy, resource bound and evidence destination. A target capability may remain abstract during generation but MUST be resolved before an authorized call is dispatched.

The public interaction semantics remain those of SPEC-001. Compiler operations such as `compile`, `qualify` and `authorize` are local service interfaces, not additional interaction primitives. Remote professional calls can use CALL and ECHO with the required envelope and authorization references.

## 7. Typed Contract-to-Method Residuals

| Code | Meaning | Candidate response |
|---|---|---|
| UNCOVERED_OBLIGATION | Mandatory responsibility lacks a method | Locate capability or generate method |
| UNRESOLVED_DEPENDENCY | Required input or ordering is missing | Repair dependency graph |
| INCOMPATIBLE_INTERFACE | Input/output semantics do not match | Qualify a directional mapping |
| RESOURCE_CONFLICT | Candidate exceeds resource constraints | Replan or renegotiate |
| MISSING_VERIFICATION_PATH | Required evidence cannot be obtained | Add independent verification |
| AUTHORIZATION_GAP | Required action lacks permission | Request explicit authorization or reject |
| EVIDENCE_GAP | Qualification evidence is insufficient | Probe, test or defer |
| STALE_DEPENDENCY | Referenced asset is no longer valid | Invalidate affected nodes and requalify |
| NONTERMINATING_PATH | No acceptable termination bound | Reject or construct bounded alternative |

These are candidate adapter-specific codes, subject to alignment with the common residual registry. A residual record MUST include scope, affected references, severity, evidence, suggested repair and blocking status. Unknown conditions must not be silently interpreted as satisfied conditions.

A residual may trigger a new method proposal, local perspective mapping, partner localization or contract renegotiation. The compiler must not change the contract merely to eliminate a residual. Changes to shared obligations follow SPEC-004.

## 8. Candidate adapter record

The following JSON is an illustrative candidate, not a qualified or authorized method. Empty evidence and authorization arrays deliberately prevent its use as an execution grant.

```json
{
  "method_id": "CM-MARKET-001",
  "version": "0.1.0",
  "contract_ref": "EX002-C001@1",
  "status": "candidate",
  "mother_fiu": "FIU-MARKET-COOP",
  "nodes": [
    {"id": "N1", "participant": "BU-A", "capability": "freeze-request", "depends_on": []},
    {"id": "N2", "participant": "BU-B", "capability": "pattern-occurrences", "depends_on": ["N1"]},
    {"id": "N3", "participant": "BU-C", "capability": "independent-validation", "depends_on": ["N1", "N2"]},
    {"id": "N4", "participant": "BU-A", "capability": "integrate-report", "depends_on": ["N2", "N3"]}
  ],
  "coverage": {"O1": ["N1"], "O2": ["N2"], "O3": ["N3"], "O4": ["N4"]},
  "mapping_refs": [],
  "verification_plan_ref": "VP-MARKET-001",
  "resource_limits": {"max_specialist_calls": 8},
  "qualification_refs": [],
  "authorization_refs": [],
  "residuals": ["EVIDENCE_GAP", "AUTHORIZATION_GAP"],
  "lineage": {"parent_method_ref": null}
}
```

The abbreviated node records omit concrete input/output schemas and mapping bindings. A production adapter must resolve these before qualification. The coverage map is a structural proposal, not evidence of fulfillment. References in this example are local illustrative identifiers rather than claims of registered assets.

## 9. Generation and qualification procedure

The compiler SHOULD first attempt qualified method retrieval, then local adaptation, and finally new method generation when reuse is insufficient. Retrieval must include applicability checks rather than similarity alone.

```python
def compile_and_qualify(contract, context, registry, budget):
    require_current_contract_qualification(contract, context)
    graph = build_obligation_graph(contract)
    candidates = retrieve_compatible_methods(graph, registry, context)
    candidates = bounded_extend(candidates, graph, context, budget)
    reports = []
    for method in candidates:
        residuals = check_coverage_dependencies_interfaces(method, graph)
        residuals += check_resources_and_verification(method, contract, context)
        if has_blocking_residual(residuals):
            reports.append(rejected_candidate(method, residuals))
            continue
        reports.append(independent_qualification(method, contract, context))
    return reports
```

The pseudocode is a non-executable reference outline. Its helper functions are responsibilities to implement, not available library functions. Qualification includes deterministic schema and graph checks, capability evidence checks, semantic mapping tests, resource feasibility and contract-specific acceptance tests. A generator's self-assessment alone is not sufficient evidence.

Candidate comparison may use a Scoring Tree with Uncertainty for soft preferences, including cost, latency, reliability and reuse potential. Hard obligations and authorization requirements cannot be compensated for by a high aggregate score. Incomparable or uncertain candidates may remain on a bounded candidate frontier.

## 10. Authorization, execution and recovery

An execution instance binds a qualified method version to an exact contract version, input snapshot, participant identities, authorization scope, budget and validity interval. Authorization must be checked again before consequential calls when permissions or context may have changed.

The scheduler dispatches ready nodes only when dependencies are satisfied. It records correlation IDs, input and output references, call outcomes, resource use and verification evidence. Retries must be bounded and respect idempotency. For a non-idempotent operation with uncertain outcome, the system must reconcile its state rather than blindly repeat the call.

On failure, the scheduler distinguishes transient failure, invalidated dependency, resource exhaustion, semantic mismatch and contract-level impossibility. It may suspend affected descendants, preserve valid completed outputs, propose a qualified replacement or request renegotiation. A rollback of method selection does not reverse external effects; compensation requires its own authority and verification.

Completion requires obligation-level verification against the contract. A verified failure is still a valid verification record. An incomplete run must retain unresolved obligations and recovery status rather than falsely report success.

## 11. Bottom-up example: market-pattern research cooperation

BU-A coordinates a frozen research request. BU-B supplies market-curve pattern occurrence records using an interface compatible with the MCPMA-2027 three-phase design: event sequence search, triggering-anchor framing and fine matching. BU-C independently evaluates the evidence and uncertainty. BU-A integrates the resulting report.

For deterministic conformance, a test double can match the template `[0,2,1,3,1]` against `[0,2,1,3,1,0,0,2,1,3,1]`, producing zero-based start indices `[0,6]`. This fixture is not the full MCPMA algorithm and establishes no financial prediction capability.

Suppose BU-B changes its occurrence interface from zero-based indices to one-based indices. The reverse dependency index identifies N2 output mappings and affected N3 and N4 bindings. N1's frozen research request may remain valid. A candidate adapter converts indices and tests boundary cases, including the first and final possible windows. Only affected qualification records need reconsideration if independence is established.

If BU-C is unavailable, the compiler may locate an alternative independent validator. It must not silently assign independent validation to BU-B where the contract requires separation. If no eligible validator is available, the appropriate output is an unresolved obligation and a suspended or renegotiated cooperation path.

The example uses synthetic data, bounded calls and no external financial actions. A real market evaluation additionally requires chronological holdouts, leakage controls and dependence-aware uncertainty assessment.

## 12. Growing cooperation method intelligence

A reusable method asset records its parent, changed nodes, evidence, applicability predicates, dependencies, cost observations and known failure cases. Retention is separate from execution success: one successful run may provide useful evidence but does not establish general validity.

MTE (Minimal Threshold Evolution) motivates controlled local method changes, such as replacing one Child FIU or improving one mapping. MET (Method Evolution and Transfer) provides the separation of method generation, execution and verification. These are distinct research concepts.

A candidate variant must be compared against its parent under matched conditions. Shared interface changes require affected participants' confirmation; local changes within existing authority may follow local qualification. The registry preserves prior versions and supports rollback of future selection. NCII-style conditional inheritance and SISL-style dependency structures are candidate mechanisms for limiting unnecessary requalification.

## 13. Computational economy and evaluation

For N comparable cooperation episodes, let B be baseline per-episode cost, F initial adapter preparation cost, R per-episode reuse cost and U(N) cumulative qualification, maintenance and recovery overhead. Reuse is economically favorable only when F + NR + U(N) < NB at matched quality and constraints.

For illustration, F=40, B=15, R=8 and U(N)=2N give equality at N=8 and savings from the ninth episode. These are hypothetical cost units, not measured results. A one-off task may favor a fixed API. Rapid interface changes may eliminate reuse benefits.

Compare optimized fixed orchestration, contract-driven compilation without reuse, qualified method reuse and controlled method learning. Keep base models, specialist algorithms, task inputs, verification and resource ceilings fixed. Report obligation coverage, verified success, total cost, recovery cost, wrong calls, qualification failures and unauthorized action attempts. Include failed runs and preparation costs rather than reporting only successful execution latency.

## 14. Candidate conformance tests

All tests below are proposed and unexecuted.

| ID | Fixture | Expected outcome |
|---|---|---|
| T01 | Valid finite obligation graph | Candidate coverage generated |
| T02 | Missing mandatory obligation | Blocking residual |
| T03 | Missing required dependency | Candidate rejected |
| T04 | Unbounded cycle | Candidate rejected |
| T05 | Incompatible index conventions | Mapping required |
| T06 | Valid directional mapping | Mapping accepted within scope |
| T07 | Reverse mapping assumed valid | Qualification withheld |
| T08 | Insufficient capability evidence | Deferred or rejected |
| T09 | Budget exceeded | Resource conflict |
| T10 | Missing independent verifier | Blocking residual |
| T11 | High score but hard constraint violated | Candidate rejected |
| T12 | Qualified method without authorization | No dispatch |
| T13 | Expired authorization | Suspend affected action |
| T14 | Duplicate idempotent call | No duplicate effect |
| T15 | Uncertain non-idempotent outcome | Reconcile before retry |
| T16 | Specialist unavailable | Qualified substitution or suspension |
| T17 | Interface version changes | Affected dependencies invalidated |
| T18 | Unrelated profile change | Conditional reuse after checks |
| T19 | Child FIU replacement | Affected parent checks repeated |
| T20 | Contract version superseded | Old execution binding reviewed |
| T21 | Failed result verification | Failure recorded, no false completion |
| T22 | Candidate learning update | No deployment before qualification |
| T23 | Rollback after external effect | No claim of automatic reversal |
| T24 | Synthetic occurrence fixture | Exact expected indices verified |

## 15. Dependencies, open residuals and closing principle

Primary dependencies: [SPEC-001](SPEC-001-Interaction-Primitives-and-Message-Envelope.md), [SPEC-002](SPEC-002-Progressive-Digital-Handshaking-Profile.md), [SPEC-003](SPEC-003-Interaction-Lifecycle-and-State-Transitions.md), [SPEC-004](SPEC-004-Negotiation-and-Cooperation-Contract.md), and [IHGIP-006](../papers/IHGIP-006-From-Structural-Contracts-to-Executable-Cooperation.md). The planned [SPEC-006](SPEC-006-Protocol-Learning-Qualification-and-Versioning.md) extends retention and version management.

Open residuals include automatic coverage proof for complex obligations, semantic equivalence across heterogeneous FIUs, multi-party resource allocation, bounded recursive cooperation, independent verification at scale and transfer of cooperation methods across contracts. The proposed adapter supports the IHGIP H4 and H6 research directions but does not establish their empirical validity. Comparative testing and cross-file consistency checks remain necessary.

**Closing principle:** A contract defines shared responsibilities. A cooperation method defines how those responsibilities may be fulfilled. Qualification establishes conditional fitness; authorization permits bounded action; verification supplies evidence for future learning. Keeping these intelligence responsibilities distinct enables cooperation methods to grow without silently weakening contractual or governance boundaries.
