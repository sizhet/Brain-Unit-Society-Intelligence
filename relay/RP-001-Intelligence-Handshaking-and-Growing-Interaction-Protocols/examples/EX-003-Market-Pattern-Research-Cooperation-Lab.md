# EX-003 — Market-Pattern Research Cooperation Lab

## From Professional Intelligence Discovery to Qualified Executable Cooperation

**Research program:** Brain Unit Society Intelligence (BUSI)  
**Relay piece:** RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** 0.1.0  
**Evidence status:** EV0–EV1 — candidate architecture and experimental design; no executed experimental results.

![Structural contract and executable cooperation](../figures/Fig-006-Structural-Contract-and-Executable-Cooperation.png)

## 1. Purpose and scope

This laboratory integrates the six IHGIP specifications into a bounded cooperation problem involving three professional Brain Units (BUs). EX-001 isolates qualified interaction; EX-002 isolates negotiation and contract formation. EX-003 extends these foundations to contract interpretation, cooperation method generation, independent qualification, authorized execution, verification, and conditional retention of cooperation experience.

The domain reference is [Market Curve Pattern Match Algorithm 2027 (MCPMA-2027)](https://github.com/sizhet/Market-Curve-Pattern-Match-Algorithm-2027). The laboratory does not reproduce or validate that entire algorithm. Instead, a deterministic exact-window matcher provides a reproducible service substitute while preserving the architectural interfaces required by the three-phase market-pattern search. The research object is the cooperation structure, not trading performance.

The primary question is whether independently organized professional intelligence can become qualified collective power through generated interaction and cooperation structures. A secondary question concerns the cost of repeating that cooperation after relevant partner knowledge and methods have been retained.

## 2. Participants and responsibility boundaries

| Unit | Professional responsibility | Explicit boundary |
|---|---|---|
| BU-A | Market research coordination, frozen problem specification, caller-side mapping, report integration | Cannot manufacture specialist evidence or waive validation |
| BU-B | Pattern search, occurrence records, search-method provenance | Cannot certify statistical significance of its own output merely by finding matches |
| BU-C | Independent result checking, uncertainty and statistical validation | Cannot silently alter the search definition or tune on held-out data |

Each unit publishes its own capability profile. BU-A owns the default responsibility for mapping its research perspectives into the specialist interfaces, although a qualified adapter may execute that mapping elsewhere. BU-C must receive the frozen task and sufficient source data to verify the results independently; independence is a property of evidence production and responsibility, not merely a different unit identifier.

All three units use fixed base intelligence in the initial experiment. Changes in cooperation performance should therefore be attributable to interaction structures, retained knowledge, or method selection rather than changes in the underlying specialist algorithm.

## 3. Canonical task and deterministic fixtures

The research objective is to locate exact occurrences of a specified numeric template and produce a qualified report describing the occurrences and limitations. The canonical fixtures are synthetic, not market observations.

```json
{
  "task_id": "IHGIP-EX003-T001",
  "template": [0, 2, 1, 3, 1],
  "development": [0, 2, 1, 3, 1, 0, 0, 2, 1, 3, 1],
  "holdout": [0, 2, 1, 3, 1, 0, 1, 0, 1, 0],
  "negative": [0, 1, 0, 1, 0],
  "match_rule": "exact-window-equality",
  "index_convention": "zero-based-half-open",
  "expected_starts": {"development": [0, 6], "holdout": [0], "negative": []}
}
```

These expected results are analytical test oracles, not measured results. An occurrence starting at index 6 has interval [6, 11). Overlapping matches are allowed. Empty templates are invalid. Missing or nonnumeric values are rejected in this initial fixture rather than silently imputed.

The held-out fixture is reserved for evaluation after the method and task are frozen. Because the fixtures are published here, they are conformance fixtures, not genuinely unseen statistical test data. A subsequent empirical study must generate or acquire independent held-out series under a documented split policy.

## 4. Progressive handshaking and perspective mapping

| Profile level | Candidate disclosure |
|---|---|
| P0 | Identity, availability, interaction purpose |
| P1 | Search and validation capability types and interface references |
| P2 | Versioned capability claims, conditions, limitations, evidence references |
| P3 | Task-specific indexing, normalization, match semantics, uncertainty |
| P4 | Proposed cooperation roles, deliverables, dependencies and resource limits |
| P5 | Confirmed contract reference, commitments and verification conditions |

P0–P5 are disclosure granularities, not compulsory stages or trust levels. The caller requests only necessary authorized fields. A declared capability with no evidence remains declared, not qualified. P5 cannot be manufactured before the relevant contract and commitments exist.

BU-A may describe intervals using one-based inclusive coordinates, while BU-B uses zero-based half-open intervals. For a nonempty interval [s,e] in the former convention, the latter is [s-1,e). The inverse mapping is [a+1,b]. Qualification checks bounds, interval length, round-trip consistency, and the intended semantic meaning. Index translation does not establish equivalence between exact matching and approximate matching, or between raw values and normalized shapes.

The mapping record binds both interface versions, task scope, evidence, and validity conditions. An interface change invalidates only affected mappings and dependent artifacts, subject to dependency completeness.

## 5. Multi-perspective cooperation localization

The candidate group is localized using six perspectives from IHGIP-004.

| Perspective | Localization question | Candidate method |
|---|---|---|
| Identity | Which unit and interface are actually being addressed? | UTN-based identity and provenance |
| Capability | Can the unit perform the required professional function? | CCC and differential-tree localization |
| Relevance | Does the capability address this research problem? | Mountain-Echo calling and echo grouping |
| Complementarity | Which distinct responsibilities are covered by combining units? | Two-Ways CCC comparison |
| Feasibility | Are interfaces, evidence, resources and constraints compatible? | Scoring Tree with Uncertainty |
| Commitment | Are the necessary participants ready to undertake defined responsibilities? | Negotiation and commitment qualification |

The sequence is a candidate search method rather than a mandatory order. Low-cost exclusion is permitted only when the exclusion criterion is justified. An uncertain but potentially complementary validator should remain in a protected candidate frontier until relevant evidence is available or the search budget is exhausted.

The group is qualified as a composition, not simply as three individually capable units. For example, a qualified search service and a qualified validator may still be incompatible if their occurrence semantics differ. Commitment readiness does not constitute actual commitment.

## 6. Negotiation and commitment trace

The following is a proposed successful trace, conditional on valid identity, evidence, resource reservations, and authority.

| Step | Primitive | Intended structural result |
|---|---|---|
| 1 | GREET / INTRODUCE | Interaction contexts and participant identities |
| 2 | INQUIRE / DISCLOSE | Selective P1–P3 profiles and limitations |
| 3 | CALL / ECHO / VERIFY | Bounded capability probes and mapping evidence |
| 4 | PROPOSE | Revision 1 of cooperation responsibilities |
| 5 | COUNTER | Revision 2 with independent validation and a revised budget |
| 6 | ACCEPT | All necessary parties accept the same immutable revision |
| 7 | COMMIT | Scoped commitments with authority and validity evidence |
| 8 | CONTRACT / VERIFY | Candidate contract and independent qualification record |
| 9 | CALL / ECHO / VERIFY | Authorized execution and obligation-level verification |
| 10 | LEARN | Candidate reusable partner and cooperation method assets |

A proposal initially omitting independent validation must not become qualified merely because the search service accepts it. BU-C may counter with a requirement for frozen input, access to the occurrence records, and a separate validation budget. BU-A then requests acceptance of the revised proposal. Earlier acceptances do not automatically transfer to a new revision.

DECLINE, REVISE, and WITHDRAW remain available under the lifecycle and commitment rules. A correct outcome may be no agreement. The trace is not evidence that any actual BU has accepted or committed.

## 7. Candidate structural cooperation contract

```json
{
  "contract_id": "IHGIP-EX003-C001",
  "version": "0.1.0",
  "lineage": {"supersedes": null, "proposal_ref": "proposal-002@2"},
  "participants": ["BU-A", "BU-B", "BU-C"],
  "objective": "Produce a verified occurrence report for the frozen synthetic task",
  "perspective_refs": ["exact-window-equality", "zero-based-half-open"],
  "obligations": [
    {"id": "O1", "owner": "BU-A", "output": "frozen-request", "depends_on": []},
    {"id": "O2", "owner": "BU-B", "output": "occurrence-records", "depends_on": ["O1"]},
    {"id": "O3", "owner": "BU-C", "output": "validation-report", "depends_on": ["O1", "O2"]},
    {"id": "O4", "owner": "BU-A", "output": "integrated-report", "depends_on": ["O1", "O2", "O3"]}
  ],
  "resources": {"max_specialist_calls": 8, "external_side_effects": false},
  "verification": {"oracle": "independent-exact-window-check", "require_complete_coverage": true},
  "commitment_refs": [],
  "exception_policy": {"on_missing_validation": "suspend-report-completion", "on_budget_exhaustion": "stop-and-report-residual"},
  "learning_policy": {"retain": "authorized-versioned-method-evidence", "holdout_tuning": false},
  "qualification": {"status": "candidate", "evidence_refs": []},
  "authorization_refs": [],
  "lifecycle": "Draft"
}
```

This illustrative record deliberately contains no actual commitment, qualification or authorization evidence. It cannot authorize execution. The twelve logical contract components of SPEC-004 are represented here in compact form; production schemas should bind exact identifiers, versions, provenance, acceptance records, resource reservations, exception conditions, and signatures or equivalent authenticated evidence.

## 8. Obligation graph and contract-to-FIU transformation

```mermaid
flowchart TD
    O1[O1: BU-A freezes request] --> O2[O2: BU-B produces occurrences]
    O1 --> O3[O3: BU-C independently validates]
    O2 --> O3
    O1 --> O4[O4: BU-A integrates report]
    O2 --> O4
    O3 --> O4
```

The obligation graph expresses required responsibilities and dependencies, not an executable workflow. The SPEC-005 adapter generates a candidate Mother Cooperation FIU with child FIUs for coordination, search, validation, and integration. A candidate Calling Path binds each child to versioned inputs, outputs, dependencies, verification methods, resource bounds and authorization requirements.

The adapter must produce a coverage map from every obligation to one or more method nodes. A missing O3 verification node is an UNCOVERED_OBLIGATION or MISSING_VERIFICATION_PATH residual, not permission to skip validation. An index mismatch is an INCOMPATIBLE_INTERFACE residual. An exhausted call budget is a RESOURCE_CONFLICT. A changed interface may produce STALE_DEPENDENCY.

The method generator and qualifier remain separate intelligence functions in accordance with MET (Method Evolution and Transfer). Method qualification checks coverage, dependency order, mapping semantics, evidence, termination and budget feasibility. Execution requires a further authorization decision. An active contract does not automatically authorize every candidate method.

## 9. Professional search adapter and reference computation

The MCPMA-2027 service interface may expose three distinct phases: VIP event sequence search with adjacent-delta comparison, triggering-anchor framing with anchor-delta and geometric filtering, and fine matching with structural scoring. Each phase has its own method version, parameters and residuals. The laboratory must not claim that a substitute exact matcher implements those phases.

For deterministic conformance, use this minimal Python reference:

```python
def exact_occurrences(series, template):
    if not template:
        raise ValueError("empty template")
    if any(type(x) not in (int, float) for x in [*series, *template]):
        raise ValueError("nonnumeric input")
    n = len(template)
    return [i for i in range(len(series) - n + 1)
            if series[i:i+n] == template]


def independent_check(series, template, starts):
    # Integer fixtures only; reject duplicate or out-of-range records.
    if not template or any(type(i) is not int for i in starts):
        return False
    if len(starts) != len(set(starts)):
        return False
    n = len(template)
    expected = set()
    for i in range(max(0, len(series) - n + 1)):
        if all(series[i+j] == value for j, value in enumerate(template)):
            expected.add(i)
    return set(starts) == expected
```

The second routine uses a separate enumeration of all eligible windows, so it checks completeness as well as correctness of reported matches. This is an illustrative reference implementation, not an executed test suite or proof of production-grade independent verification. A real implementation must additionally define finite numeric values, precision, missing data, resource accounting and input immutability.

## 10. Execution, verification and failure handling

A candidate orchestration procedure is:

```text
freeze task and split policy
localize qualified candidate participants
negotiate immutable proposal revision
verify commitments and contract
compile candidate FIU and calling path
qualify obligation coverage, interfaces and resources
obtain bounded execution authorization
for each ready method node:
    recheck dependencies, authority and remaining budget
    execute with idempotency key
    record output, evidence, cost and residuals
    stop or suspend on blocking residual
verify every required obligation independently
integrate report with explicit limitations
propose authorized reusable intelligence assets
```

BU-C verifies the occurrence records against the frozen task, including omitted occurrences, invalid indices, duplicate records and mismatched method versions. BU-A integrates the report only after receiving the required verification evidence. A failed verification may produce a valid failure report but not a successful completion claim. Retries must respect the remaining resource budget. Duplicate messages must not duplicate execution or commitments.

For actual market data, BU-C would additionally require chronological development and evaluation splits, documented selection and tuning procedures, dependence-aware uncertainty estimates, and appropriate multiple-comparison controls. Occurrence frequency is not evidence of predictive value, causality or profitability. Insufficient sample size should produce an inconclusive result rather than a fabricated confidence score.

## 11. Growing partner and cooperation method intelligence

The episode yields two different outputs: the research report and cooperation evidence. Candidate retained objects include directional partner profiles, qualified index mappings, an obligation graph template, a cooperation FIU variant, and observed interaction costs and failures.

Each object records provenance, scope, version, dependencies, qualification status and authorization for retention. A reverse dependency index supports targeted invalidation. If BU-B changes its indexing convention, the affected mapping and downstream validation interfaces require requalification. Unaffected task semantics may be conditionally inherited under NCII, not presumed valid merely because they were previously successful.

MTE (Minimal Threshold Evolution) motivates a small candidate change, such as replacing one mapping adapter without regenerating the entire cooperation method. The variant must still satisfy all affected obligations and independent qualification gates. Shared protocol changes require mutual confirmation under SPEC-006; a local method cannot silently change public message semantics or expand authority.

## 12. Negative cases and recovery

| Perturbation | Required response |
|---|---|
| BU-B changes index convention | Invalidate dependent mapping; requalify before use |
| BU-B changes normalization semantics | Detect semantic mismatch; do not rely on index conversion |
| BU-C unavailable | Suspend completion or negotiate a qualified substitute |
| Missing occurrence | Reject verification; return completeness residual |
| Duplicate occurrence | Reject malformed output |
| Holdout used for tuning | Mark evidence contaminated; obtain new evaluation data |
| Insufficient sample size | Report statistical uncertainty or inconclusive evidence |
| Budget exhausted | Stop bounded execution and record unresolved obligations |
| Duplicate CALL | Deduplicate by execution identity and idempotency key |
| Unapproved shared protocol update | Reject deployment; retain compatible qualified version |

Rollback restores an eligible method configuration, not the past external world. Any surviving obligations, irreversible effects or revoked permissions require separate handling.

## 13. Comparative design and computational economy

| Configuration | Treatment |
|---|---|
| B0 | Optimized fixed API orchestration with equivalent validation |
| B1 | Qualified progressive interaction and contract generation, without persistent reuse |
| B2 | B1 plus persistent partner knowledge and qualified cooperation method reuse |
| B3 | B2 plus controlled interaction and cooperation method learning |

Use identical tasks, specialist implementations, authority constraints, verification standards and resource ceilings. B0 must be allowed competent caching and static configuration. Compare cold-start, repeated-task and changed-interface episodes separately. Randomize or counterbalance episode order where possible, isolate persistent state between treatments, and record all failures rather than only successful episodes.

Measure task correctness, obligation coverage, total interaction rounds, caller and responder costs, qualification overhead, execution cost, invalid calls, recovery cost and retained-method reuse. Record uncertainty and sample sizes. Compare total cost at matched correctness and safety constraints, not just fewer messages.

For a hypothetical repeated episode cost B = 15 units, setup F = 40, reuse cost R = 8 and maintenance U(N) = 2N, baseline cost is 15N and growing cooperation cost is 40 + 10N. They are equal at eight episodes; the latter is cheaper from episode nine, under these assumptions. This is an illustrative break-even calculation, not an empirical advantage. One-off tasks or rapidly changing interfaces may favor fixed orchestration.

## 14. Candidate conformance tests

| ID | Test | Expected result |
|---|---|---|
| C01 | Development fixture | Starts [0, 6] |
| C02 | Holdout fixture | Starts [0] |
| C03 | Negative fixture | Empty list |
| C04 | Empty template | Reject |
| C05 | Overlapping matches | Preserve all valid starts |
| C06 | One-based interval conversion | Correct round trip |
| C07 | Semantic mismatch | Block mapping qualification |
| C08 | Unverified capability claim | Remain declared |
| C09 | Missing complementary validator | Group not qualified |
| C10 | Stale proposal acceptance | Reject |
| C11 | Missing commitment authority | Block commitment |
| C12 | Draft contract | No execution permission |
| C13 | Missing O3 method node | Coverage residual |
| C14 | Dependency cycle | Reject unbounded path |
| C15 | Missing execution authorization | Block CALL |
| C16 | Duplicate execution key | No duplicate effect |
| C17 | Missing occurrence | Verification failure |
| C18 | Duplicate occurrence | Verification failure |
| C19 | Budget exhausted | Suspend or stop |
| C20 | Changed interface | Local invalidation |
| C21 | Holdout tuning | Contaminated evidence |
| C22 | Unauthorized shared update | Reject deployment |
| C23 | Valid retained mapping | Conditional reuse |
| C24 | Inconclusive statistical evidence | No predictive claim |

Acceptance requires all mandatory deterministic tests to pass, no unauthorized execution, complete obligation coverage for successful reports, and reproducible evidence records. Comparative superiority is a separate empirical question. None of these tests is reported as executed in this document.

## 15. Research interfaces and next steps

The lab integrates [SPEC-001](../specs/SPEC-001-Interaction-Primitives-and-Message-Envelope.md), [SPEC-002](../specs/SPEC-002-Progressive-Digital-Handshaking-Profile.md), [SPEC-003](../specs/SPEC-003-Interaction-Lifecycle-and-State-Transitions.md), [SPEC-004](../specs/SPEC-004-Negotiation-and-Cooperation-Contract.md), [SPEC-005](../specs/SPEC-005-Contract-to-FIU-and-Calling-Path-Adapter.md), and [SPEC-006](../specs/SPEC-006-Protocol-Learning-Qualification-and-Versioning.md). It provides a candidate integration test for H1–H7, with particular emphasis on H3 (cooperation localization), H4 (contract qualification), and H5 (partner reuse). H6 and H7 require repeated learning and compatibility experiments, developed further in [EX-004](EX-004-Growing-Protocol-and-Partner-Intelligence-Lab.md).

The immediate MVP should implement deterministic units, immutable task records, a versioned message dispatcher, an obligation-coverage checker, a bounded executor and an independent validator. Only after conformance should the lab introduce learned localization, genuine MCPMA-2027 phase implementations, alternative specialists, and statistical market research.

The candidate design leaves open multilateral negotiation, recursive FIU composition, dynamic partner substitution, calibrated uncertainty and cross-domain transfer. These are research residuals, not established capabilities.

> Collective power becomes operational when independently qualified professional intelligence is organized into qualified responsibilities, executable cooperation methods, and independently verifiable outcomes.
