# EX-001 — From Greeting to Qualified Interaction

## A Minimal Two-Brain-Unit Digital Handshaking Laboratory

**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** v0.1.0  
**Parent research:** Brain Unit Society Intelligence (BUSI)  
**Relay:** RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Status:** Proposed engineering example; EV0–EV1; not an executed experiment.

## 1. Purpose and scope

This laboratory isolates the transition from an initially unfamiliar professional intelligence unit to a qualified, callable partner. It asks whether the cost of mutual understanding can become a reusable intelligence asset rather than a recurring communication expense.

Two independently represented Brain Units (BUs) cooperate on a small numerical task. No large language model, autonomous planner, external service, or financial dataset is required for the initial implementation. A deterministic service and a deterministic caller are sufficient to test the protocol semantics. Later experiments may replace either implementation while preserving the interface and verification criteria.

The example stops at qualified interaction and conditional partner knowledge retention. Structural cooperation contracts, multi-party negotiation, organizational adaptation and autonomous protocol method learning are deliberately excluded. A successful call is not evidence of those higher capabilities.

![Progressive handshaking and disclosure](../figures/Fig-004-Progressive-Handshaking-and-Disclosure.png)

*Figure reference reserved for the IHGIP architecture illustration; not an experimental result.*

## 2. Laboratory participants and responsibility boundaries

| Unit | Role | Responsibility |
|---|---|---|
| BU-A | Research caller | Express the numerical problem, discover relevant capability, learn a directional mapping, verify the returned result and retain qualified partner knowledge. |
| BU-B | Numerical specialist | Publish permitted capability information, describe its interface and conditions, perform the authorized numerical operation, return typed evidence and residuals. |

A local test harness supplies an independent expected-result oracle. It is not a third cooperating BU and does not negotiate or execute the specialist's task.

BU-A owns the caller-side mapping responsibility. BU-B owns the truthfulness and validity of its published interface description. Both verify the interaction within their respective responsibilities. Mapping computation may later be delegated, but its responsibility must remain explicit.

Neither participant acquires new authority merely by receiving a capability profile. The harness grants a narrowly scoped permission to submit synthetic arrays to the specialist. Disclosure permission and execution permission are separate.

## 3. Deterministic task and canonical fixtures

BU-A asks for strict interior local maxima using one-based indices. BU-B exposes a zero-based strict-peak interface. A strict interior peak is an element greater than both immediate neighbors. Endpoints and equal-valued plateaus are excluded.

| Fixture | Input | BU-B expected indices | BU-A expected indices |
|---|---|---|---|
| F01 | [0, 3, 1, 4, 2] | [1, 3] | [2, 4] |
| F02 | [0, 2, 2, 0] | [] | [] |
| F03 | [3, 2, 1] | [] | [] |
| F04 | [0, 1, 0] | [1] | [2] |
| F05 | [1, 2] | [] | [] |
| F06 | [0, -1, 0, -1, 0] | [2] | [3] |

The fixtures are synthetic and their expected results follow directly from the stated definition. They are not measured results. The MVP accepts finite integer arrays only, with a configured maximum length. Missing values, floating-point tolerances, streaming data and plateau semantics require separate interface qualification.

## 4. Initial conditions and invariants

Initially BU-A has a trusted directory reference for BU-B but no qualified knowledge of its numerical interface. BU-B has a permitted disclosure policy and a versioned capability record. The harness provisions authenticated identities, a bounded interaction budget, an execution grant and a monotonic clock or deterministic logical time.

The following invariants apply throughout:

- A greeting does not establish capability qualification or trust in all future claims.
- A declared capability is not automatically a qualified capability.
- A valid mapping is directional and bound to the source and target semantics.
- Qualification does not confer execution authorization.
- A successful result qualifies only the tested scope and conditions.
- Historical evidence may be inherited only when its dependencies remain valid.
- An unknown or incompatible semantic difference must be recorded, not silently approximated.
- A retry must not duplicate a logical execution or exceed the resource budget.

## 5. Progressive disclosure plan

| Level | Requested information | Use in this example |
|---|---|---|
| P0 Greeting Profile | Identity, availability and purpose | Establish an interaction context. |
| P1 Basic Capability Profile | Numerical operation names and interface identifiers | Localize a relevant peak detection capability. |
| P2 Qualified Capability Profile | Interface version, semantics, conditions and evidence references | Evaluate the claimed capability and its applicable scope. |
| P3 Problem-Specific Profile | Index convention, endpoint policy, plateau policy and input constraints | Resolve the concrete task mapping. |
| P4 Cooperation Profile | Roles, dependencies and resources | Out of scope. |
| P5 Contract Profile | Confirmed commitments and contract reference | Out of scope. |

P0–P3 are disclosure granularities, not mandatory message counts or trust levels. A responder may provide P1 and P2 in one permitted response. A warm caller may reuse valid P2 information and request only a P3 delta. No disclosure level grants permission to inspect private implementation details.

## 6. Cold-start interaction trace

| Step | Primitive | Direction | Candidate output or effect |
|---|---|---|---|
| 1 | GREET | A → B | Interaction request and conversation identifier |
| 2 | INTRODUCE | B → A | P0 identity and availability profile |
| 3 | INQUIRE | A → B | P1 capability request for local maxima |
| 4 | DISCLOSE | B → A | Relevant capability and interface identifier |
| 5 | INQUIRE | A → B | P2/P3 semantic and evidence request |
| 6 | DISCLOSE | B → A | Permitted versioned interface description |
| 7 | local event | A | Candidate directional mapping and qualification record |
| 8 | CALL | A → B | Authorized bounded test request |
| 9 | ECHO | B → A | Typed result and execution evidence |
| 10 | VERIFY | A → B | Scoped verification outcome or residual |
| 11 | LEARN | A local | Candidate partner intelligence retention event |

The local event and local LEARN operation are not required network messages. A shared learning update would require the relevant disclosure and confirmation rules. The trace is illustrative; actual implementations may combine permitted messages without omitting semantic obligations.

The interaction milestone progresses from Unconnected to Introduced, Exploring and Qualified. A test call may occur within the qualified interaction scope without claiming a Contracted milestone. The result verification is recorded at execution-instance granularity. Closing the test conversation does not erase the retained partner relation.

## 7. Message envelope and profile records

An illustrative initial envelope follows SPEC-001:

```json
{
  "message_id": "ex001-msg-001",
  "conversation_id": "ex001-conv-001",
  "sender": "BU-A",
  "receiver": "BU-B",
  "primitive": "GREET",
  "protocol_version": "0.1.0",
  "perspective": "capability-discovery",
  "payload": {"purpose": "strict-interior-peak-detection"},
  "constraints": {"synthetic_data_only": true},
  "evidence_refs": [],
  "authorization_refs": []
}
```

The greeting carries no execution grant. Authentication is provided by the harness, not inferred from the sender string.

An illustrative P2/P3 disclosure payload is:

```json
{
  "profile_id": "BU-B-peak-profile",
  "profile_version": "1.0.0",
  "disclosure_levels": ["P2", "P3"],
  "capability_id": "strict-interior-peak",
  "interface_version": "1.0.0",
  "input": {"type": "integer-array", "max_length": 100},
  "output": {"type": "integer-index-array", "index_base": 0},
  "semantics": {"strict": true, "endpoints": false, "plateaus": false},
  "qualification_status": "declared",
  "evidence_refs": [],
  "validity": {"requires_current_version": true}
}
```

This is a declared record, despite its P2 disclosure granularity. Empty evidence references cannot establish qualified status. A real run must resolve evidence references or create scoped evidence through permitted conformance probes. The JSON examples are illustrative extensions to the parent specification, not a frozen schema.

## 8. Directional perspective mapping

The caller's perspective is one-based strict interior peak locations. The responder's perspective is zero-based strict interior peak locations. Their operation semantics agree except for the output representation.

The request mapping preserves the array and strict-peak definition. The response mapping transforms every returned index j into j + 1. The reverse transformation is a separate mapping and must not be inferred for unrelated interfaces.

```json
{
  "mapping_id": "A-to-B-strict-peak",
  "mapping_version": "1.0.0",
  "caller": "BU-A",
  "responder": "BU-B",
  "source_perspective": "strict-peak-one-based",
  "target_perspective": "strict-peak-zero-based",
  "request_transform": "identity",
  "response_transform": "index-plus-one",
  "dependencies": ["BU-B-peak-profile@1.0.0", "strict-interior-peak@1.0.0"],
  "conditions": ["strict", "no-endpoints", "no-plateaus", "finite-integers"],
  "status": "candidate",
  "evidence_refs": []
}
```

A mapping must be rejected if the responder includes endpoints or treats plateaus as peaks unless a separately qualified adapter can preserve the caller's semantics. Index conversion alone cannot repair a difference in the definition of a peak. This distinction is an elementary example of semantic residual localization.

## 9. Reference implementation sketch

The following Python-like code specifies deterministic numerical behavior. It is proposed reference code, not a report of an executed test suite.

```python
def strict_peaks_zero_based(xs):
    if len(xs) > 100 or any(type(x) is not int for x in xs):
        raise ValueError("unsupported input")
    return [i for i in range(1, len(xs)-1)
            if xs[i-1] < xs[i] > xs[i+1]]


def map_response(indices, n):
    if any(type(i) is not int or not 1 <= i < n-1 for i in indices):
        raise ValueError("invalid peak index")
    if indices != sorted(set(indices)):
        raise ValueError("duplicate or unordered index")
    return [i+1 for i in indices]
```

A separate oracle should compare the mapped result against the fixture's expected one-based output, not simply repeat the specialist's output or use the same mapping as its only check. For generated arrays, use an independently implemented reference predicate or exhaustive small-domain enumeration.

```text
establish_context()
resolve_permitted_profile()
localize_semantic_differences()
propose_directional_mapping()
check_mapping_conditions_and_evidence()
check_execution_grant_and_budget()
for each permitted fixture:
    invoke_with_idempotency_key()
    validate_echo_and_map_response()
    compare_with_independent_oracle()
record_verification_and_residuals()
retain_only_scoped_qualified_knowledge()
```

If qualification requires a probe, the probe must have its own authorization and bounded scope. Qualification for ordinary calls is recorded only after the required evidence is obtained.

## 10. Growing partner intelligence record

After successful scoped qualification, BU-A may retain a record linking the partner identity, capability profile, mapping, verification evidence and reuse conditions. A candidate record before execution is:

```json
{
  "partner_intelligence_id": "A-knows-B-peak",
  "owner": "BU-A",
  "partner": "BU-B",
  "capability_ref": "BU-B-peak-profile@1.0.0",
  "mapping_ref": "A-to-B-strict-peak@1.0.0",
  "qualification_status": "candidate",
  "verification_refs": [],
  "reuse_conditions": ["current-profile", "current-interface", "same-semantics", "valid-grant"],
  "residuals": [],
  "lineage": []
}
```

The runtime may promote the record to qualified only with actual scoped verification evidence. A record describes what A knows about B; it does not describe what B knows about A. Retention must respect disclosure and learning permissions. A profile reference should not be mistaken for an unrestricted right to store or redistribute the underlying information.

## 11. Warm interaction and local invalidation

On a repeated task, BU-A checks the retained profile version, mapping conditions, evidence validity, authorization and budget. If they remain applicable, it may skip repeated capability inquiries and issue the authorized CALL directly. This is a candidate fast path, not a bypass of verification.

If BU-B changes its index base from zero to one in interface version 2.0.0, the reverse dependency index identifies the response mapping and dependent partner record as affected. The old mapping is suspended. BU-A requests the relevant profile delta, proposes an identity response mapping and requalifies it before ordinary reuse.

If BU-B adds an unrelated mean-calculation capability, the peak mapping may remain qualified only when dependency checks establish that the peak interface and semantics are unchanged. An unclassified change must trigger conservative requalification. Version labels alone do not prove semantic compatibility.

## 12. Negative cases and recovery

| Case | Expected behavior |
|---|---|
| Unavailable responder | Record unavailability; do not infer capability failure. |
| Unauthenticated profile | Reject qualification; retain no trusted claim. |
| Missing evidence | Keep capability declared or candidate; request permitted evidence. |
| Plateau policy mismatch | Record semantic residual; do not apply index conversion as a repair. |
| Expired execution grant | Reject CALL even when mapping remains qualified. |
| Wrong result | Record failed verification and suspend affected reuse. |
| Duplicate CALL | Return recorded result or safe duplicate status without repeating logical execution. |
| Stale interface version | Invalidate dependent mapping and requalify. |
| Budget exhaustion | Stop safely and report unresolved residuals. |
| Unauthorized disclosure request | Decline without revealing protected information. |

Failure handling must preserve evidence and distinguish unavailable, rejected, unknown and invalid states. It must not convert a failed interaction into a successful qualification record.

## 13. Comparative experiment and computational economy

Compare three treatments under identical numerical tasks, input distributions, authorization rules and verification criteria:

- B0: optimized fixed direct API with an explicitly configured adapter; count setup and maintenance costs.
- B1: progressive handshaking and mapping qualification without persistent partner knowledge reuse.
- B2: the same qualified interaction with persistent partner knowledge and conditional reuse.

B0 is a strong baseline, particularly for stable known interfaces. B2 is not expected to win every workload. Use cold-start, repeated-task, interface-change and unrelated-change episodes. Randomize or counterbalance treatment order, isolate persistent state, and hold the specialist implementation fixed. Report task success, incorrect calls, messages, bytes, caller cost, responder cost, total cost, stale reuse incidents and recovery cost. Include failed attempts and setup costs.

Let B denote the cost per episode of repeated discovery and qualification, F the initial preparation cost, R the warm episode cost and U(N) the cumulative maintenance and recovery cost. The proposed reuse mechanism is economical relative to repeated discovery when:

`F + N*R + U(N) < N*B`.

For hypothetical units F=30, B=12, R=7 and U(N)=N, the inequality becomes N>7.5. The eighth episode is the first integer break-even improvement under these assumptions. This arithmetic is illustrative, not measured. A separate comparison against B0 must include its actual setup and adaptation costs. Cost savings are meaningful only with comparable correctness, authorization compliance and evidence quality.

## 14. Candidate conformance tests and acceptance criteria

| ID | Test | Expected outcome |
|---|---|---|
| T01 | Valid GREET | Introduced context; no execution authority inferred |
| T02 | P1 discovery | Relevant capability localized |
| T03 | P2 empty evidence | No automatic qualification |
| T04 | P3 matching semantics | Candidate mapping generated |
| T05 | F01 | [2, 4] after mapping |
| T06 | F02 | Empty result; plateau excluded |
| T07 | F03 | Empty result; endpoints excluded |
| T08 | F04–F06 | Exact fixture outputs |
| T09 | Invalid array type or size | Bounded rejection |
| T10 | Unauthorized CALL | No specialist execution |
| T11 | Duplicate CALL | No duplicate logical effect |
| T12 | Incorrect ECHO | Failed verification; no promotion |
| T13 | Warm valid reuse | No redundant inquiry required |
| T14 | Index-base change | Affected mapping invalidated |
| T15 | Unrelated capability change | Conditional inheritance after dependency check |
| T16 | Plateau mismatch | Typed semantic residual |
| T17 | Budget exhaustion | Safe termination |
| T18 | Reverse partner relation | No automatic reciprocal knowledge |

The MVP passes conformance only when all applicable tests are executed and their expected outcomes are observed, with versioned logs and reproducible fixtures. Comparative economy is a separate research outcome, not a conformance requirement. A negative economic result is admissible and should be retained. No tests have been executed for this document.

## 15. Research interfaces and next steps

This example operationalizes [IHGIP-003](../papers/IHGIP-003-Progressive-Handshaking-and-Intelligence-Disclosure.md), [SPEC-001](../specs/SPEC-001-Interaction-Primitives-and-Message-Envelope.md), [SPEC-002](../specs/SPEC-002-Progressive-Digital-Handshaking-Profile.md) and [SPEC-003](../specs/SPEC-003-Interaction-Lifecycle-and-State-Transitions.md). It primarily supports future tests of H1 (progressive interaction economy), H2 (caller-side mapping economy) and H5 (partner knowledge reuse). The deterministic task cannot establish general cooperation localization superiority or autonomous method learning.

DSMEI supplies the candidate cross-system perspective translation responsibility. SISL motivates a reverse dependency index as a secondary intelligence structure. NCII motivates conditional inheritance of unaffected evidence. MET distinguishes method generation, execution and verification. These are proposed integration interfaces, not demonstrated cross-framework implementations.

The next laboratory, [EX-002](EX-002-From-Mutual-Exploration-to-Cooperation-Contract.md), extends qualified interaction into negotiation, commitment and structural cooperation contract formation. That extension must preserve the qualification and authority boundaries established here.

**Engineering principle:** The responder publishes permitted capability knowledge; the caller learns how to use it; both verify the interaction. Repeated mutual understanding may become reusable intelligence only when its evidence, scope and dependencies remain valid.
