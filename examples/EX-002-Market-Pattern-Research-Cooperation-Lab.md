# EX-002 — Market Pattern Research Cooperation Lab

## From Professional Intelligence Specialization to Qualified Collective Research Intelligence

**Project:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0  
**Research date:** 2026-12-19  
**Status:** Proposed laboratory design; not an executed experiment.

## 1. Purpose and scope

This laboratory connects BUSI to Market Curve Pattern Match Algorithm 2027 (MCPMA-2027). Its purpose is to investigate whether independently maintained specialist intelligence units can discover, qualify, organize, execute and learn cooperation methods without requiring a common monolithic implementation.

The market-pattern algorithm is a domain workload, not the principal object of this experiment. BUSI owns the interaction, cooperation and collective-learning questions; MCPMA-2027 owns the pattern-search semantics and algorithmic qualification. A successful BUSI run does not establish that a market pattern is profitable or predictive.

![Collective power localization](../figures/Fig-005-Multi-Perspective-Collective-Power-Localization.png)

## 2. Three independently maintained Brain Units

| Unit | Primary responsibility | Outputs | Explicit boundary |
|---|---|---|---|
| BU-A: Market Research Coordinator | Define research question, locate partners, negotiate scope, organize workflow | Research request, mappings, contract, research report | Cannot declare statistical validity without evidence |
| BU-B: Pattern Matching Specialist | Search and compare curve patterns | Candidate occurrences, anchors, scores, diagnostics | Cannot infer predictive significance from similarity alone |
| BU-C: Statistical Validation Specialist | Evaluate evidence, uncertainty and out-of-sample behavior | Validation report, uncertainty estimates, limitations | Cannot silently change the search definition or evaluation population |

Each unit has its own capability registry, method versions, resource budget and authorization boundary. BU-A coordinates this experiment but is not assumed to be a permanent central controller. BU-B and BU-C can decline requests, disclose limitations, propose alternatives or withdraw according to the contract.

## 3. Domain workload: the MCPMA-2027 three-phase interface

The proposed adapter exposes three distinct stages:

1. **Event Sequence Search:** search VIP event sequences using adjacent-event differences; record dynamic filler decisions and candidate provenance.
2. **Triggering-Anchor Framing:** frame each candidate using trigger anchors and anchor-relative differences; apply half-magnitude and boundary checks where the selected method supports them.
3. **Fine Matching:** compare corresponding VIP events and produce a structural similarity score with component-level diagnostics.

Adjacent-delta and anchor-delta semantics must remain distinct. A phase-one match is not automatically a phase-two qualified frame or a phase-three accepted occurrence. The adapter must preserve rejected candidates and reasons where permitted by the evidence policy.

See the [MCPMA-2027 research repository](https://github.com/sizhet/Market-Curve-Pattern-Match-Algorithm-2027). The fixture below is a deliberately simplified interface exercise, not a reference implementation of that algorithm.

## 4. Deterministic laboratory fixture

Start with synthetic curves, avoiding market-data licensing, network dependencies and stochastic model behavior. Use zero-based sample indices and a declared event vocabulary. The following fixture tests cooperation and evidence handling rather than predictive validity.

```json
{
  "fixture_id": "BUSI-EX002-F01",
  "template": [0, 2, 1, 3, 1],
  "curves": {
    "development": [0, 2, 1, 3, 1, 0, 0, 2, 1, 3, 1],
    "holdout": [0, 2, 1, 3, 1, 0, 1, 0, 1, 0],
    "negative": [0, 1, 0, 1, 0]
  },
  "window_length": 5,
  "index_base": 0,
  "fixture_match_rule": "exact_window_equality",
  "expected_occurrences": {
    "development": [0, 6],
    "holdout": [0],
    "negative": []
  }
}
```

The exact-window matcher is a deterministic test double. It does not implement VIP sequence search, anchor framing or fine matching. The full adapter should later replace it without changing the BUSI cooperation contract's public obligations. Expected fixture outputs must be available to the test harness, not to the specialist as an answer lookup.

The holdout here is only an interface fixture. Its tiny sample size and constructed matches do not permit statistical inference. In a real experiment, holdout data must be separated before method selection and protected against leakage.

## 5. Progressive digital handshaking

BU-A begins with GREET and INTRODUCE, requesting only capabilities relevant to the research problem. BU-B discloses its supported event vocabulary, normalization assumptions, method versions and output schema. BU-C discloses supported validation methods, minimum sample requirements and data-separation requirements.

| Level | Required disclosure in this lab |
|---|---|
| P0 | Identity, availability and research intent |
| P1 | Search or validation capabilities and interface identifiers |
| P2 | Evidence of capability, version and applicability conditions |
| P3 | Problem-specific event semantics, index conventions and validation assumptions |
| P4 | Proposed roles, resources, deliverables and dependencies |
| P5 | Confirmed commitments and qualified contract references |

Levels are selected as needed. A cached P2 record can be reused if its evidence, authorization, scope and version remain valid. Disclosure does not establish authority to execute or access restricted data.

## 6. Caller-side perspective mapping

BU-A maintains directional mappings to BU-B and BU-C. BU-B's occurrence representation must be translated into BU-C's validation representation through a qualified mapping, whether deployed at the caller, a shared adapter or another authorized location.

```json
{
  "mapping_id": "MAP-A-B-001",
  "owner": "BU-A",
  "source_perspective": "research.pattern_request.v1",
  "target_perspective": "matcher.window_request.v1",
  "transformations": [
    {"source": "pattern", "target": "template"},
    {"source": "index_base", "target": "index_base", "required_value": 0}
  ],
  "conditions": ["fixture-only", "fixed-length-window"],
  "residuals": ["VIP semantics not implemented by fixture adapter"],
  "qualification_status": "candidate",
  "evidence_refs": []
}
```

A separate mapping connects the matcher's occurrence identifiers, curve identifiers, index intervals and method provenance to the validation specialist. Mapping qualification checks boundary conventions, units, missing values and version compatibility. Reverse translation is independently qualified; it is not implied by successful forward mapping.

## 7. Multi-perspective collective power localization

BU-A applies six candidate localization perspectives. Identity confirms the units and their registered interfaces. Capability identifies the methods they claim to support. Relevance tests applicability to the selected research question. Complementarity distinguishes search expertise from independent statistical evaluation. Feasibility checks data access, cost, deadlines and sample requirements. Commitment confirms willingness and responsibility.

Differential Trees and SISL secondary structures may accelerate candidate localization when the registry grows. Mountain-Echo provides a candidate Calling–Echoing–Grouping mechanism. Two-Ways CCC may identify common and directional residual capabilities, while a Scoring Tree with Uncertainty may rank feasible teams. None of these mechanisms is necessary for the first deterministic fixture; each should be introduced as a separate experimental increment.

A high capability score cannot override an unmet authorization or feasibility constraint. The first MVP can use deterministic filtering with explicit rejection reasons.

## 8. Negotiation and commitment

The coordinator proposes a search scope, a fixed development/holdout split, a matching method version, a validation plan and a budget. BU-B confirms the supported search semantics. BU-C may counter with a requirement for frozen method selection and an explicit declaration of insufficient sample size.

The parties then ACCEPT a particular proposal version and COMMIT to their own obligations. Acceptance does not itself create an execution grant. If BU-C cannot support the requested inference, the contract must narrow its objective to fixture verification or remain unqualified. A failed negotiation is a valid laboratory outcome.

## 9. Candidate structural cooperation contract

![Structural contracts and executable cooperation](../figures/Fig-006-Structural-Contracts-and-Executable-Cooperation.png)

```json
{
  "contract_id": "EX002-C001",
  "version": "0.1.0",
  "participants": ["BU-A", "BU-B", "BU-C"],
  "objective": "Verify specialist cooperation on deterministic pattern fixtures",
  "method_scope": "exact-window-fixture-v1",
  "obligations": [
    {"id": "O1", "owner": "BU-A", "deliverable": "frozen-request"},
    {"id": "O2", "owner": "BU-B", "deliverable": "occurrence-records", "depends_on": ["O1"]},
    {"id": "O3", "owner": "BU-C", "deliverable": "validation-report", "depends_on": ["O2"]},
    {"id": "O4", "owner": "BU-A", "deliverable": "integrated-report", "depends_on": ["O3"]}
  ],
  "constraints": {
    "data_scope": "synthetic-fixtures-only",
    "holdout_method_changes": false,
    "external_side_effects": false,
    "max_specialist_calls": 8
  },
  "verification": {
    "criteria": ["exact fixture occurrence agreement", "complete provenance", "no unsupported predictive claim"],
    "independent_verifier": "test-harness"
  },
  "commitment_refs": [],
  "authorization_refs": [],
  "learning_policy": "retain qualified mappings and methods; no automatic authority inheritance",
  "exception_policy": "suspend affected obligations and requalify before resumption",
  "status": "draft"
}
```

This is an illustrative instance, not a complete JSON Schema or an active contract. Empty commitment and authorization references deliberately prevent activation. The harness must supply verified records through the interfaces in SPEC-003 before execution.

## 10. Contract-to-method conversion

Construct an Obligation Graph with O1 → O2 → O3 → O4. Map each obligation to a method node and record its coverage evidence. A candidate FIU contains request freezing, search execution, output normalization, validation and report assembly. The normalization node is an implementation dependency, not an additional negotiated deliverable.

Contract-to-Method Residuals include unsupported event semantics, missing uncertainty fields, incompatible index conventions and absent verification evidence. Unresolved mandatory residuals block qualification. Optional residuals may be recorded with an explicitly narrowed scope.

The MET (Method Evolution and Transfer) separation of method generation, execution and verification is maintained. The contract establishes what must be achieved; the FIU describes how; the verification record establishes what was actually observed.

## 11. Execution and independent verification

The following Python-like pseudocode is an implementation guide, not a runnable implementation of the BUSI interfaces.

```python
request = freeze_request(fixture, method_version="exact-window-fixture-v1")
contract = negotiate_and_commit(request, participants=[A, B, C])
require(qualify_contract(contract))
method = compile_obligation_graph(contract)
require(qualify_method(method, contract))
grant = authorize(method, contract)
require(valid_grant(grant))
records = B.search(request, grant=grant)
normalized = apply_qualified_mapping(records, target=C.input_schema)
report = C.validate(normalized, request.validation_plan, grant=grant)
result = A.integrate(records, report)
verification = harness.verify(result, expected_fixture_outputs)
if verification.passed:
    propose_learning_increment(verification, method, contract)
```

A standalone exact-window test double can be implemented as follows:

```python
def exact_occurrences(curve, template):
    if not template:
        raise ValueError("empty template")
    n = len(template)
    return [i for i in range(len(curve) - n + 1)
            if curve[i:i+n] == template]
```

The expected results are development `[0, 6]`, holdout `[0]`, negative `[]`. The validation specialist must distinguish deterministic correctness from statistical evidence. No p-value, confidence interval or trading-performance claim is required for this fixture.

## 12. Extension to real market research

After interface conformance, substitute versioned MCPMA-2027 search methods and a licensed or public dataset with documented provenance. Define instruments, sampling frequency, corporate-action treatment, missing-data policy, normalization, event vocabulary and pattern-selection rules before evaluation.

Separate chronological development, validation and final holdout periods. Where labels use future horizons, purge overlapping information across splits and apply an appropriate embargo. Freeze thresholds before final holdout evaluation. Record all tested patterns and parameter configurations to address selection bias and multiple comparisons. For dependent observations, use a justified dependence-aware uncertainty method rather than treating every occurrence as independent.

BU-C should report sample size, effect definition, uncertainty, dependence assumptions, sensitivity and failure cases. If the study concerns subsequent returns, define the horizon and comparator in advance. Pattern similarity alone does not establish causality, predictive power or an executable trading strategy. Any later strategy evaluation requires separate transaction-cost, liquidity and risk assumptions.

## 13. Growing partner and cooperation intelligence

A verified run produces two distinct outputs: a domain research result and cooperation evidence. The latter can support candidate improvements to partner profiles, perspective mappings, negotiation templates, contract-to-method adapters and FIU structures.

For example, BU-A may learn that BU-C requires a frozen evaluation plan before accepting a validation task. A reusable contract template can make that requirement explicit in later negotiations. BU-B may learn to expose occurrence provenance in a format that reduces translation overhead. Shared semantic changes require the affected parties' qualification and agreement.

NCII-inspired conditional inheritance can preserve unaffected knowledge when a specialist changes its method version. MTE (Minimal Threshold Evolution) suggests introducing the smallest independently testable improvement rather than replacing the entire workflow. Neither inheritance nor familiarity automatically grants authority or proves continued validity.

## 14. Controlled perturbations and recovery

| Perturbation | Expected behavior |
|---|---|
| BU-B changes index convention | Invalidate affected mappings; block incompatible validation |
| BU-B changes normalization method | Requalify relevant capability and occurrence comparisons |
| BU-C becomes unavailable | Suspend validation or negotiate a qualified replacement |
| BU-C reports insufficient sample | Retain limitation; do not invent statistical significance |
| Holdout data appears in tuning input | Reject the affected evaluation and record leakage |
| Specialist exceeds budget | Stop or seek authorized contract revision |
| Duplicate message arrives | Deduplicate without creating duplicate obligations |
| Unapproved method update arrives | Reject activation; retain prior qualified version if valid |

Use reverse dependency records to identify affected artifacts. Preserve unaffected partner knowledge only when its applicability remains established. Recovery must be measured, not assumed to be cheaper than full reconstruction.

## 15. Comparative experimental design

| Treatment | Cooperation architecture |
|---|---|
| B0 | Fixed direct API workflow with explicit validation and equivalent safety checks |
| B1 | BUSI qualified handshaking, mappings and structural contract; no cross-run reuse |
| B2 | B1 plus persistent partner profiles and qualified method reuse |
| B3 | B2 plus controlled interaction and cooperation method learning |

Keep domain methods, data, base intelligence, resource limits and verification requirements equivalent. B0 is a strong baseline, not an intentionally deficient implementation. Evaluate stable repeated tasks, changed interfaces and changed task requirements separately. Randomize run order where feasible, isolate cached state between treatments, and record cold-start and warm-start costs. The broader E0–E5 society experiment belongs to EX-003.

Metrics include fixture correctness, provenance completeness, unauthorized actions, total compute and communication cost, negotiation rounds, invalid calls, time to recover after perturbation, qualified reuse rate and false retention rate. For real data, also record domain evaluation quality under the same statistical protocol. Report distributions and uncertainty across repeated runs rather than only the best case.

## 16. Computational economy

Let F be initial profile, mapping and contract preparation cost; R be per-run cost after qualified reuse; U(N) be cumulative maintenance and requalification cost; and B be the comparable per-run fixed-workflow cost. BUSI is cheaper over N runs only if F + NR + U(N) < NB at matched quality and governance requirements.

For illustration, F = 40, R = 8, B = 15 and U(N) = 2N in abstract cost units yield a break-even equality at N = 8 and a strict advantage only for N > 8. These values are hypothetical. Real measurements must include both caller and responder costs, validation, storage, maintenance and failed attempts. A fixed workflow may remain superior for stable one-off tasks.

## 17. Acceptance and negative tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Known synthetic occurrences | Exact expected index lists |
| T02 | Negative curve | No occurrences |
| T03 | Empty template | Explicit rejection |
| T04 | Missing commitment | Contract cannot activate |
| T05 | Missing execution grant | No specialist execution |
| T06 | Incompatible mapping | Block downstream call |
| T07 | Missing occurrence provenance | Verification fails |
| T08 | Insufficient sample | No unsupported inference |
| T09 | Holdout leakage | Evaluation rejected |
| T10 | Unavailable verifier | No verified completion |
| T11 | Version perturbation | Affected dependencies invalidated |
| T12 | Duplicate message | No duplicate commitment |
| T13 | Failed learning qualification | Candidate not retained as qualified |
| T14 | Budget exceeded | Suspend or renegotiate |
| T15 | Unauthorized shared extension | Reject deployment |
| T16 | Repeated qualified workflow | Record reuse and full cost without assuming improvement |

All tests are proposed. No conformance results are claimed in this document.

## 18. Research responsibilities and next steps

This laboratory contributes to H03 (caller-side mapping economy), H04 (growing partner intelligence), H05 (collective power localization), H06 (structural contract qualification), H08 (cooperation method learning) and H09 (collective intelligence production and inheritance). A null result, increased overhead or failed recovery is legitimate evidence against the corresponding comparative hypothesis under the tested conditions.

Implement the deterministic fixture first; then introduce the actual domain adapter, persistent partner intelligence, controlled method learning and finally real-data validation. RP-001 owns specialized interaction protocol engineering; RP-005 and RP-006 are future research homes for collective power localization and cooperation method learning. Domain algorithm changes belong in MCPMA-2027.

Related repository assets:

- [EX-001 — From Greeting to Qualified Cooperation](EX-001-From-Greeting-to-Qualified-Cooperation.md)
- [EX-003 — Growing Brain Unit Society Lab](EX-003-Growing-Brain-Unit-Society-Lab.md)
- [SPEC-001 — Interaction Primitives and Protocol Lifecycle](../specs/SPEC-001-Interaction-Primitives-and-Protocol-Lifecycle.md)
- [SPEC-002 — Digital Handshaking and Partner Profile](../specs/SPEC-002-Digital-Handshaking-and-Partner-Profile.md)
- [SPEC-003 — Structural Cooperation Contract](../specs/SPEC-003-Structural-Cooperation-Contract.md)
- [SPEC-004 — Growing Protocol and Cooperation Method Interface](../specs/SPEC-004-Growing-Protocol-and-Cooperation-Method-Interface.md)
- [BUSI-006 — From Simple Queries to Collective Power](../papers/BUSI-006-From-Simple-Queries-to-Collective-Power.md)
- [BUSI-010 — From Collective Intelligence to Collective Learning](../papers/BUSI-010-From-Collective-Intelligence-to-Collective-Learning.md)

**Research proposition:** A specialist intelligence society may improve its collective research capability by learning how to connect, qualify and reuse its existing professional intelligence, even when the underlying specialist algorithms remain fixed.

The proposition remains to be tested. The fixture, interfaces, cost model and experimental plan are proposed assets; figure and cross-document links are intended for the assembled repository.
