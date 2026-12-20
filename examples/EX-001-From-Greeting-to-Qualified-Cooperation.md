# EX-001 — From Greeting to Qualified Cooperation

*A Bottom-Up Laboratory for Brain Unit Society Intelligence (BUSI)*

- Version: v0.1.0
- Research date: 2026-12-19
- Status: proposed deterministic MVP; not executed
- Scope: two Brain Units, one bounded task, explicit qualification and authorization

![From greeting to structural contract](../figures/Fig-003-From-Greeting-to-Structural-Contract.png)

## 1. Objective

This example tests whether independently organized intelligence units can progress from initial contact to qualified cooperation using explicit interaction structures. It deliberately avoids dependence on autonomous language generation, model training, or emergent social behavior. A deterministic implementation is sufficient to test the proposed interfaces before introducing learned methods.

The primary research question is whether interaction can generate reusable intelligence structures rather than merely transport requests and responses. A secondary question is whether those structures reduce the cost of subsequent cooperation without weakening correctness or authorization.

The example connects [SPEC-001](../specs/SPEC-001-Interaction-Primitives-and-Protocol-Lifecycle.md), [SPEC-002](../specs/SPEC-002-Digital-Handshaking-and-Partner-Profile.md), [SPEC-003](../specs/SPEC-003-Structural-Cooperation-Contract.md), and [SPEC-004](../specs/SPEC-004-Growing-Protocol-and-Cooperation-Method-Interface.md). It is a laboratory design, not a claim that these specifications have been implemented.

## 2. Laboratory actors and fixture

BU-A is a research coordinator. It owns a small numerical sequence, specifies a problem, evaluates deliverables, and controls execution authorization. BU-B is a numerical analysis specialist. It publishes a versioned capability for detecting strict local maxima in a finite sequence.

Both units may be ordinary deterministic programs. Their capability descriptions, vocabulary, methods, and policies are independently maintained. A test harness provides a message transport, an append-only event log, a clock, a registry, and an authorization service. The harness may serve both units in the MVP without implying that BUSI requires centralized deployment.

Use the following synthetic fixture:

```json
{
  "dataset_id": "fixture-001",
  "values": [1, 4, 2, 5, 3, 3, 1],
  "index_base": 0,
  "boundary_policy": "exclude_endpoints",
  "plateau_policy": "exclude_equal_neighbors",
  "expected_peak_indices": [1, 3]
}
```

The expected answer is held by the test harness, not supplied to BU-B during execution. No external data, network access, financial decisions, or real-world side effects are required.

## 3. Initial intelligence assets

| Asset | BU-A | BU-B |
|---|---|---|
| Identity | BU-A | BU-B |
| Local vocabulary | turning-point-high | strict-local-maximum |
| Capability | task definition and result verification | strict local maximum detection |
| Method | reference predicate | single-pass peak scan |
| Initial partner knowledge | empty | empty |
| Execution authority | bounded fixture approval | none until granted |

BU-B's method accepts a finite numeric array and returns zero-based interior indices i satisfying x[i] > x[i-1] and x[i] > x[i+1]. It rejects malformed input. BU-A independently evaluates the same predicate using a reference implementation. Independence here means separate implementation and responsibility, not statistical independence of evidence.

## 4. Interaction envelope

All messages carry an identity, conversation identifier, sender, receiver, primitive, protocol version, payload, constraints, evidence references, and authorization references. A representative fixture message is:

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

The harness must reject unknown senders, unsupported versions, and invalid message shapes. Repeated message IDs with identical content are idempotent; conflicting content under the same ID is rejected. The envelope is illustrative and does not constitute a complete JSON Schema.

## 5. Phase A — Greeting and progressive handshaking

BU-A sends GREET to establish interaction availability. BU-B returns GREET acknowledging availability. INTRODUCE establishes identities and basic capability references. INQUIRE and DISCLOSE then obtain only the information relevant to the current problem.

| Profile | Information required in this run | Result |
|---|---|---|
| P0 | identity, availability, purpose | contact established |
| P1 | capability identifier and interface version | candidate capability discovered |
| P2 | method conditions and fixture evidence | capability qualified within a narrow scope |
| P3 | indexing, boundary and plateau semantics | problem-specific mapping established |
| P4 | roles, resources, deliverables | candidate cooperation arrangement |
| P5 | confirmed commitment and contract reference | contract profile after formation |

These are disclosure granularities, not mandatory message counts or security clearance levels. P5 cannot be asserted before the corresponding commitments and contract exist. Cached profiles may be reused only if their scope, dependencies, freshness, and disclosure permissions remain valid.

## 6. Phase B — Caller-side perspective mapping

BU-A is responsible for determining whether its turning-point-high concept can be mapped to BU-B's strict-local-maximum capability. The responder supplies semantics and conditions, but the caller retains responsibility for deciding whether they meet the task requirements.

```json
{
  "mapping_id": "map-A-B-001",
  "caller": "BU-A",
  "responder": "BU-B",
  "source_perspective": "turning-point-high",
  "target_perspective": "strict-local-maximum",
  "target_capability_version": "1.0.0",
  "conditions": {
    "index_base": 0,
    "boundary_policy": "exclude_endpoints",
    "plateau_policy": "exclude_equal_neighbors"
  },
  "residuals": [],
  "qualification_status": "candidate"
}
```

An empty residual list means no residual has yet been recorded, not that equivalence has been proved. Qualification requires checking the definitions and running bounded semantic probes. Suggested probes include a single peak, a monotone sequence, a plateau, an empty sequence, and a two-element sequence. The expected results are respectively [1] for [1,3,1], and empty lists for the other four cases (use [1,2,3], [1,3,3,1], [], [1,2]).

A failed probe prevents qualification. A mapping in the reverse direction is a separate object and is not implied by the forward mapping.

## 7. Phase C — Collective power localization

Apply the six candidate localization perspectives as inexpensive checks, not as a mandatory heavyweight search algorithm.

| Perspective | Check |
|---|---|
| Identity | Is BU-B the registered unit? |
| Capability | Does its published method support strict maxima? |
| Relevance | Does that method address BU-A's requested task? |
| Complementarity | Can BU-B produce the result while BU-A independently verifies it? |
| Feasibility | Are input, compute budget, and interface compatible? |
| Commitment | Are both units willing and authorized to assume their proposed roles? |

CALL/ECHO may be used for a bounded, authorized qualification probe. A probe is not authorization to execute the later cooperation task. In this two-unit laboratory, a registry lookup and explicit predicates suffice. Mountain-Echo grouping, differential trees, and scoring trees become useful candidates when the number of partners or perspectives increases; their benefit is not established by this example.

## 8. Phase D — Negotiation and commitment

BU-A proposes the fixture task, expected deliverable, verification criteria, and a maximum of one production execution. BU-B counters if any requested semantics or resource conditions are unsupported. For the nominal path, BU-B accepts the proposal after checking feasibility.

ACCEPT records agreement with a particular proposal version. Each party then sends COMMIT for its own obligations, referencing that exact version. Acceptance is not commitment, and commitment is not execution authorization. A changed proposal invalidates commitments to the previous version unless explicitly reconfirmed.

The negotiation fixture should also support a negative branch in which BU-A requests plateau detection and BU-B only supports strict maxima. The parties must either agree to revised semantics with explicit consent or terminate without forming a qualified contract. Silent substitution is forbidden.

## 9. Phase E — Structural cooperation contract

The CONTRACT primitive creates a versioned cooperation structure from the confirmed commitments. The following is a compact illustrative draft, intentionally not an active contract:

```json
{
  "contract_id": "contract-001",
  "version": "1",
  "participants": ["BU-A", "BU-B"],
  "objective": "Return all strict interior local maxima of fixture-001",
  "mapping_refs": ["map-A-B-001"],
  "obligations": [
    {"id": "O1", "owner": "BU-A", "deliverable": "authorized fixture", "depends_on": []},
    {"id": "O2", "owner": "BU-B", "deliverable": "peak indices", "depends_on": ["O1"]},
    {"id": "O3", "owner": "BU-A", "deliverable": "verification record", "depends_on": ["O2"]}
  ],
  "resources": {"max_production_executions": 1},
  "verification": {"criterion": "exact match to independent reference predicate"},
  "commitment_refs": [],
  "exception_policy": "suspend on mismatch or dependency invalidation",
  "learning_policy": "retain qualified metadata only; no raw fixture sharing beyond scope",
  "qualification_status": "candidate",
  "lifecycle": "draft"
}
```

The actual run populates commitment references from the event log. Qualification checks identity, semantic mapping, obligation coverage, dependencies, resources, verification criteria, and governance. The contract remains inactive until the required checks and independent execution authorization succeed. It is a technical cooperation structure, not automatically a legal agreement.

## 10. Phase F — Contract-to-method conversion

The obligation graph O1 → O2 → O3 provides a secondary intelligence structure between the contract and its executable method. Retrieve a candidate cooperation method from a local library or generate a deterministic calling path:

```text
FIU-001 (candidate)
  N1: validate fixture and authorization       [O1]
  N2: call BU-B strict-local-maximum v1.0.0    [O2]
  N3: independently verify result             [O3]
  N4: record outcome and candidate learning evidence
```

Method qualification checks that every obligation has a corresponding node, every dependency is respected, the versioned mapping remains valid, and no node exceeds its authorization. N4 is permitted only within the learning policy. Missing coverage becomes a Contract-to-Method Residual rather than being silently ignored.

Following MET (Method Evolution and Transfer), generation, execution, and verification remain distinct responsibilities. The FIU is an illustrative Flow Intelligence Unit, not an implemented runtime.

## 11. Phase G — Execution and verification

After a scoped authorization is issued for the exact contract and method versions, BU-A releases the fixture and invokes BU-B once. The expected nominal output is:

```json
{"dataset_id":"fixture-001","peak_indices":[1,3],"index_base":0}
```

BU-A computes the independent reference result, checks exact equality, checks that the execution count is within budget, and records the result with evidence references. The harness must distinguish a predicted nominal output from an observed output; the JSON above is a prediction, not an execution record.

On success, the cooperation instance may be marked verified and the contract completed. On mismatch, preserve the failure evidence, suspend further execution, and request authorized remediation. Do not automatically retry beyond the agreed budget.

## 12. Illustrative event trace

| Step | Actor | Primitive or service | Generated structure |
|---|---|---|---|
| 1 | A/B | GREET | contact record |
| 2 | A/B | INTRODUCE | basic partner profile |
| 3 | A/B | INQUIRE / DISCLOSE | capability evidence |
| 4 | A/B | CALL / ECHO | authorized probe evidence |
| 5 | A | VERIFY | qualified mapping record |
| 6 | A/B | PROPOSE / COUNTER / ACCEPT | versioned agreement |
| 7 | A/B | COMMIT | participant commitments |
| 8 | A/B | CONTRACT | candidate contract |
| 9 | harness | qualify | contract and method qualification |
| 10 | authority | authorize | scoped execution grant |
| 11 | A/B | CALL / ECHO | production result |
| 12 | A | VERIFY | verification record |
| 13 | A/B | LEARN | candidate intelligence increments |

The table is a logical trace; individual steps may contain several messages. The method-service operations are not additional public interaction primitives. COUNTER is optional on the nominal path.

## 13. Phase H — Growing partner and cooperation intelligence

A successful run may produce two separate outputs: the task result and candidate intelligence increments. BU-A can retain a qualified directional mapping, observed capability conditions, and a reusable cooperation calling path. BU-B can retain permitted knowledge of BU-A's interface requirements. Neither unit automatically inherits the other's private state or authority.

Each retained asset records provenance, applicable conditions, dependency versions, verification evidence, and expiry or invalidation rules. Candidate learning assets must be qualified before reuse. One successful fixture is weak evidence for broader generalization.

NCII motivates conditional inheritance; MTE (Minimal Threshold Evolution) motivates small, independently testable changes. Neither requires changing the base intelligence model. A second fixture [2,5,1,4,0] with expected indices [1,3] tests reuse under the same semantics. A third fixture with a changed plateau requirement tests whether the system correctly refuses inappropriate inheritance.

## 14. Deterministic implementation sketch

```python
def strict_peaks(values):
    return [i for i in range(1, len(values)-1)
            if values[i-1] < values[i] > values[i+1]]

# Pseudocode: services and guards require implementation.
def cooperate(task, registry, policy, store):
    profile = discover_and_disclose(task, registry, policy)
    mapping = retrieve_or_propose_mapping(task, profile, store)
    require(qualify_mapping(mapping, profile, policy))
    agreement = negotiate(task, profile, mapping)
    commitments = collect_commitments(agreement)
    contract = build_contract(agreement, commitments)
    require(qualify_contract(contract, policy))
    method = retrieve_or_generate_method(contract, store)
    require(qualify_method(method, contract, policy))
    grant = authorize(contract, method, policy)
    result = execute_once(method, task, grant)
    evidence = verify_independently(task, result, contract)
    if not evidence.passed:
        suspend(contract, evidence)
        return evidence
    candidates = propose_learning_assets(evidence, mapping, method)
    retain_only_qualified(candidates, policy, store)
    return evidence
```

The sketch is intentionally not standalone executable software. The implementation must supply state persistence, input validation, authorization enforcement, replay protection, error handling, and the independent reference verifier.

## 15. Conformance and negative tests

| ID | Test | Required outcome |
|---|---|---|
| T01 | valid greeting and introduction | contact and identity recorded |
| T02 | unknown sender or unsupported version | reject before state change |
| T03 | declared but unverified capability | remains candidate |
| T04 | incompatible plateau semantics | mapping not qualified |
| T05 | ACCEPT without COMMIT | no committed contract |
| T06 | commitment to stale proposal | reject or renegotiate |
| T07 | missing obligation coverage | method qualification fails |
| T08 | qualified contract without execution grant | execution blocked |
| T09 | nominal authorized fixture | exact result [1,3] |
| T10 | deliberately wrong result | verification fails; no successful method retention |
| T11 | repeated production message | no duplicate execution |
| T12 | changed capability version | dependent mapping and method rechecked |
| T13 | valid second fixture | qualified assets reused where permitted |
| T14 | unauthorized learning disclosure | retention or disclosure blocked |

All tests are proposed. Passing them would demonstrate bounded interface conformance, not general social intelligence or open-ended learning.

## 16. Computational economy experiment

Compare three conditions with identical deterministic peak detection, fixtures, task-quality criteria, and authorization requirements:

- B0: fixed direct API with preconfigured semantics and verification.
- B1: explicit handshaking, mapping, negotiation, contract, and method qualification on every task.
- B2: the same qualified lifecycle with permitted reuse of partner and method assets.

Measure message count, serialized bytes, CPU time, verification time, storage and maintenance cost, task success, unauthorized actions, and recovery after capability changes. Include setup and qualification probes in total cost. The fixed API is a strong baseline for a stable two-unit task; BUSI may add overhead without benefit in this setting.

For a simple illustrative model, let P be additional initial preparation cost, B the recurring cost without reuse, R the recurring cost with reuse, and u the average maintenance cost per task. Reuse breaks even only when B > R + u and N > P/(B-R-u). For P=24, B=9, R=4, u=1 in arbitrary cost units, strict savings begin at N=7. These numbers are synthetic and must not be reported as measured performance.

Record one-off and repeated-task results separately. A version perturbation should be included to measure whether selective invalidation is cheaper than rebuilding all partner knowledge. A reduction in message count alone is insufficient if it increases total computation or lowers quality.

## 17. Acceptance criteria and research boundary

The first implementation milestone is achieved when the nominal trace and all negative tests can be reproduced from a clean fixture, with no unauthorized production execution and with complete evidence records. The second milestone is demonstrated reuse of qualified assets on compatible tasks and rejection of reuse on incompatible tasks. The third is a measured comparison against the fixed API baseline, including overhead and failure recovery.

This laboratory primarily supports the investigation of H02 (Progressive Interaction Economy), H03 (Caller-Side Mapping Economy), H04 (Growing Partner Intelligence), and H06 (Structural Contract Qualification). H03 requires additional comparison against responder-side or shared mapping before any economic advantage can be claimed. H07 and H08 require subsequent method-generation and qualification experiments beyond deterministic reuse.

The example does not establish that the sixteen interaction primitives are minimal or complete, that a society of intelligence will emerge, or that BUSI outperforms existing agent protocols. It establishes a concrete proposed starting point for falsifiable engineering work.

## 18. Next research relay

[EX-002 — Market Pattern Research Cooperation Lab](EX-002-Market-Pattern-Research-Cooperation-Lab.md) extends this bounded example to three professional Brain Units and a more demanding domain problem. [EX-003 — Growing Brain Unit Society Lab](EX-003-Growing-Brain-Unit-Society-Lab.md) introduces cumulative learning treatments and organization adaptation.

RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP) owns deeper protocol state-machine, adapter, and conformance research. The present example remains the small parent-level integration fixture.

> Start with deterministic intelligence units. Qualify their interaction and cooperation structures. Then introduce learning one independently testable increment at a time.

