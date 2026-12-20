# EX-004 — Growing Protocol and Partner Intelligence Lab

**Subtitle:** Repeated Cooperation, Qualified Reuse, and Residual-Driven Interaction Method Learning with Fixed Individual Base Intelligence

**Research project:** Intelligence Handshaking and Growing Interaction Protocols (IHGIP), RP-001 of Brain Unit Society Intelligence (BUSI)  
**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** v0.1.0  
**Status:** Candidate laboratory design; EV0–EV1; no completed comparative experiments

## 1. Purpose and scope

This laboratory investigates whether a society of Brain Units can improve its interaction and cooperation capabilities without updating the individual base intelligence of its participants. It extends EX-001 through EX-003 from single interaction and cooperation episodes to a longitudinal experiment. The professional task remains market-pattern research, but the primary research object is the intelligence accumulated between participants rather than the predictive power of a market algorithm.

Three candidate learning objects are distinguished: directional partner intelligence, interaction protocol methods, and cooperation methods. Their contributions must not be inferred from a single aggregate success score. Persistent partner records may reduce repeated discovery; learned interaction methods may improve the order and granularity of disclosure; cooperation methods may improve the organization of qualified responsibilities. These mechanisms can also introduce maintenance costs, stale assumptions, and interference. The experiment is designed to expose both benefits and failures.

![Growing interaction protocol learning](../figures/Fig-007-Growing-Interaction-Protocol-Learning.png)

## 2. Participants and fixed-base controls

| Unit | Professional responsibility | Fixed base capability |
|---|---|---|
| BU-A | Research coordination and integration | Request construction, mapping and report assembly |
| BU-B | Pattern matching | Deterministic occurrence search |
| BU-C | Independent validation | Reference enumeration and evidence checking |
| BU-D | Alternative specialist | Same task capability through a different interface |

BU-D is an optional perturbation participant, not an additional source of intelligence available exclusively to the learning treatment. Every experimental arm receives the same participants, professional algorithms, input fixtures, resource ceilings and authorization rules. If LLMs are introduced in a later experiment, freeze model versions, sampling settings, tool access and context budgets; record stochastic seeds where supported. Learning changes explicit records and candidate methods, not model weights or hidden prompts that alter professional capability.

Use a separate experiment controller to assign conditions, inject disturbances, collect traces and evaluate outcomes. The controller is not a cooperating participant and must not disclose held-out answers to the learners. Reset all persistent records between independent replicates. Within a replicate, preserve only the state allowed by the assigned treatment.

## 3. Canonical task and fixtures

Use the deterministic exact-window adapter from EX-003 before connecting the full MCPMA-2027 three-phase algorithm. The target is `[0,2,1,3,1]`. The development sequence `[0,2,1,3,1,0,0,2,1,3,1]` has zero-based starts `[0,6]`; the holdout fixture `[0,2,1,3,1,0,1,0,1,0]` has start `[0]`; the negative fixture `[0,1,0,1,0]` has none. These public fixtures are conformance examples, not secret evaluation data.

Generate additional reproducible integer sequences with planted patterns, overlapping occurrences, repeated values, empty inputs and patterns longer than the series. Derive expected outputs through independent enumeration. Freeze the evaluation generator and seeds before comparing arms. For the empty pattern, reject the request explicitly rather than choosing an ambiguous matching convention. Record the input digest, pattern version, index convention and interval semantics with every result.

The task contract contains four obligations: O1 freeze the request; O2 produce occurrence records; O3 independently verify correctness and completeness; O4 integrate the report. No treatment may omit O3 to reduce cost. Statistical significance and market prediction are outside the deterministic laboratory's claims.

## 4. Five cumulative experimental configurations

| Arm | Treatment | Persistent learning allowed |
|---|---|---|
| E0 | Optimized fixed API / simple query | Ordinary fixed interface configuration |
| E1 | Standardized capability discovery and task interaction | No learned partner or method records |
| E2 | Progressive handshaking and structural contracts | Episode-local profiles and contracts |
| E3 | E2 plus persistent partner intelligence | Qualified directional mappings and partner records |
| E4 | E3 plus qualified protocol method learning | Versioned local methods and mutually confirmed shared extensions |

These labels are local to IHGIP and must not be confused with the parent BUSI laboratory's E0–E5 treatments. E0 must be a strong baseline, with efficient fixed dispatch, ordinary caching and equivalent independent validation. E1 can use standardized capability discovery and structured task messages without adopting the proposed progressive disclosure policy. E2 adds P0–P5 selective disclosure and explicit contract generation, so its contrast with E1 is a bundled effect. E3 isolates persistent partner reuse relative to E2. E4 tests residual-driven method adaptation relative to E3.

To separate the bundled effects, add matched ablations: progressive disclosure without generated contracts; contracts with fixed disclosure; E4 with interaction-method learning only; E4 with cooperation-method learning only. The latter two arms distinguish changes to how units communicate from changes to how obligations are fulfilled. Shared extension learning is optional and should be tested separately from local method selection. Do not interpret cumulative contrasts as proof of a single mechanism when multiple mechanisms change together.

## 5. Longitudinal episode schedule

The following 100-episode schedule is a candidate engineering workload, not a statistically justified sample size.

| Episodes | Phase | Controlled condition |
|---|---|---|
| 1–20 | Cold start and familiarization | Stable participants, varied task fixtures |
| 21–40 | Repeated cooperation | Stable semantics and recurring request families |
| 41–60 | Perspective perturbation | Index convention and interface version changes |
| 61–80 | Capability and availability perturbation | BU-B temporarily unavailable; BU-D available |
| 81–100 | Held-out evaluation | Frozen candidate method versions; unseen fixtures and task order |

Use identical exogenous perturbations across arms. Randomize task order within phases using recorded seeds. Repeat the complete schedule independently; episode observations within a replicate are correlated and should not be treated as independent samples. Include an additional stable-interface workload where the optimized fixed API may outperform adaptive interaction. During held-out evaluation, allow required safety checks and invalidation, but prohibit fitting new method parameters to evaluation outcomes. A separate online adaptation study may permit updates under a predeclared policy.

## 6. Progressive handshaking and directional partner intelligence

P0 identifies the participant and interaction availability. P1 discloses basic capabilities. P2 supplies capability evidence and conditions. P3 resolves task-specific semantics. P4 describes cooperation roles and resources. P5 references confirmed commitments and the qualified contract. These are disclosure granularities, not mandatory consecutive messages or authorization levels. P5 must not be fabricated before contract formation.

BU-A owns the responsibility for mapping its one-based result perspective to BU-B's zero-based interface, although a shared adapter may perform the computation. Mapping in the reverse direction is a distinct qualified operation. For a zero-based half-open interval `[s,e)`, the corresponding one-based inclusive interval is `[s+1,e]` when nonempty. Empty intervals require an explicit representation. A change in normalization or matching semantics cannot be repaired merely by shifting indices.

A candidate persistent record is:

```json
{
  "record_id": "partner-A-to-B-001",
  "observer_id": "BU-A",
  "partner_id": "BU-B",
  "record_version": "0.1.0",
  "profile_refs": ["profile-B-pattern-001@0.1.0"],
  "mapping_refs": ["mapping-A-B-index-001@0.1.0"],
  "interaction_evidence_refs": [],
  "cooperation_method_refs": [],
  "context": {"purpose": "market-pattern-research"},
  "qualification_status": "candidate",
  "uncertainty": {"state": "unassessed"},
  "dependency_refs": ["interface:pattern-search:v1"],
  "validity": {"expires_at": null}
}
```

The empty evidence list deliberately prevents this illustrative record from being treated as qualified. Null expiry is unknown validity, not perpetual permission. A partner record is directional and contextual; BU-A's knowledge of BU-B does not establish reciprocal knowledge or authority.

## 7. Residual-driven protocol method learning

Each episode produces both a task outcome and cooperation evidence. Record message identifiers, profile fields requested, mapping attempts, contract revisions, qualification decisions, authorization references, execution outcomes, cost counters and typed residuals. Store only necessary information and respect disclosure and retention policies.

| Observed residual | Candidate learning response |
|---|---|
| Repeated inquiry | Reuse a valid profile projection |
| Redundant disclosure | Request only missing task-specific fields |
| Semantic mismatch | Generate or repair a directional mapping |
| Stale dependency | Invalidate affected records and requalify locally |
| Repeated negotiation ambiguity | Propose a clearer responsibility template |
| Missing verification path | Generate an explicit independent validation step |
| Failed calling path | Propose an alternative qualified composition |

The learning controller may propose a candidate after repeated residuals, but repetition is not evidence of fitness. Candidate generation, independent qualification, authorized deployment, execution verification and conditional retention are distinct operations. A failed candidate remains useful negative evidence and must not silently become the default method.

## 8. Stable skeleton and learnable extensions

The public skeleton retains the semantics of the sixteen interaction primitives in SPEC-001 and the lifecycle guards of SPEC-003. A local method may choose the order of inquiries, select profile projections, or reuse a qualified mapping. It may not reinterpret ACCEPT as COMMIT, suppress required verification, or expand authority. A change affecting another participant's interpretation must be classified as a shared extension and receive mutual confirmation and compatibility qualification before deployment.

![Stable skeleton and learnable extensions](../figures/Fig-008-Stable-Protocol-Skeleton-and-Learnable-Extensions.png)

A candidate method record:

```json
{
  "method_id": "interaction-selective-profile-002",
  "method_version": "0.2.0",
  "parent_ref": "interaction-selective-profile-002@0.1.0",
  "scope": "local",
  "protocol_version": "0.1.0",
  "trigger": "repeated-inquiry",
  "preconditions": ["valid-profile", "qualified-mapping", "authorized-purpose"],
  "operations": ["check-dependencies", "request-missing-fields", "verify"],
  "qualification_status": "candidate",
  "evidence_refs": [],
  "authorization_refs": [],
  "rollback_ref": "interaction-selective-profile-002@0.1.0"
}
```

This is an illustrative local record, not a deployed extension. Registry operations must follow SPEC-006. Rollback requires rechecking the earlier version's dependencies and authority; it cannot reverse external effects or erase commitments.

## 9. Reference learning and qualification procedure

```python
# Reference pseudocode: services are interfaces, not implemented functions.
for episode in assigned_schedule:
    context = controller.freeze_context(episode)
    state = registry.load_allowed_state(arm, context)
    state = invalidate_changed_dependencies(state, context)
    path = select_interaction_method(arm, state, context)
    result, trace = run_bounded_cooperation(path, context)
    evidence = independent_verify(result, trace, context)
    controller.record(result, trace, evidence)
    if arm in ('E3', 'E4') and context.retention_allowed:
        retain_qualified_partner_records(state, evidence)
    if arm == 'E4' and context.learning_allowed:
        residuals = localize_residuals(trace, evidence)
        candidate = propose_bounded_variant(path, residuals)
        if candidate is not None:
            report = qualify_against_frozen_training_tests(candidate)
            if report.passed and compatibility_confirmed(candidate):
                if deployment_authorized(candidate, context):
                    registry.stage(candidate, report)
    # Staged candidates activate only under a bounded deployment policy.
```

Qualification checks semantic preservation, obligation coverage, permissions, resource ceilings, termination, compatibility, and regression fixtures. Staging is not activation. Use a bounded trial deployment, compare against the incumbent, and retain only after the prescribed evidence and quality gates are met. If a safety or correctness regression occurs, suspend the candidate and record the residual. Do not optimize against held-out outcomes.

## 10. Conditional inheritance and perturbation recovery

A reverse dependency index links profile versions to mapping records, interaction methods, contract qualifications and FIU compositions. When BU-B changes its output index convention, invalidate only records whose assumptions depend on that convention. The independent enumeration method and unchanged request semantics may remain qualified if their evidence and validity conditions still hold. A new interface version alone is not proof of either compatibility or incompatibility; inspect the relevant contract.

When BU-B becomes unavailable, localize BU-D using identity, capability, relevance, complementarity, feasibility and commitment perspectives. A similar capability does not imply equivalent semantics or an inherited commitment. Generate a replacement method and, if obligations or participants change, obtain the necessary contract revision and confirmations. Preserve unaffected evidence only conditionally.

This is a candidate application of NCII inheritance and MTE (Minimal Threshold Evolution): propose small bounded changes, test their consequences, and preserve unaffected qualified structures. MET (Method Evolution and Transfer) supplies the separate generation, execution and verification responsibilities. Neither framework guarantees successful recovery.

## 11. Metrics and computational economy

Measure task correctness and completeness, obligation fulfillment, authorization violations, incorrect calls, interaction rounds, disclosure volume, caller and responder processing cost, contract formation cost, verification cost, learning overhead, maintenance and recovery cost. Report cold-start and warm performance separately. Record wall-clock latency and resource consumption in their native units; if combining costs, publish conversion weights before evaluation.

For N episodes, a simplified fixed baseline costs NB. A growing method costs F + NR + U(N), where F is setup, R recurring cost and U maintenance, learning and recovery overhead. If B=15, F=40, R=8 and U(N)=2N, equality occurs at N=8. At N=20, illustrative costs are 300 and 240 units, a 20% reduction. These numbers are hypothetical, not measurements. If maintenance grows faster than savings, or the baseline already caches effectively, no break-even may occur.

Require matched correctness and authorization compliance before interpreting cost reduction as improvement. Report failure costs, abandoned episodes and recovery attempts rather than excluding them. Measure partner-record hit rate together with valid reuse rate: a high cache hit rate with stale mappings is not intelligence growth.

## 12. Comparative analysis and falsification

Primary contrasts are E2–E1 for progressive interaction and contract overhead/benefit, E3–E2 for partner reuse, and E4–E3 for method learning. Compare E4 with E0 for end-to-end economy. Use paired replicate-level differences and uncertainty intervals; choose replicate count through a pilot variance estimate and a predeclared meaningful effect size. Treat phase-level results as dependent repeated measurements. Publish negative outcomes and all treatment configurations.

H1 and H2 concern disclosure and mapping economy; H5 concerns persistent partner reuse; H6 concerns qualified method learning; H7 concerns compatibility under local evolution. H3 and H4 are supporting hypotheses about localization and contract structure. A failure to reduce total cost at matched quality challenges the economy hypotheses. Increased semantic errors, unauthorized behavior, or degraded compatibility challenges the proposed qualification mechanism even when latency improves. A one-off task may favor E0 without falsifying a conditional repeated-cooperation hypothesis.

## 13. Candidate conformance tests

| ID | Test | Required behavior |
|---|---|---|
| GL01 | Fixed base capability | Same professional service across arms |
| GL02 | Cold-start record | No fabricated prior qualification |
| GL03 | Warm reuse | Valid evidence and dependencies checked |
| GL04 | Unknown expiry | No unconditional reuse |
| GL05 | Index perturbation | Affected mapping invalidated |
| GL06 | Semantic perturbation | No index-only repair |
| GL07 | Unchanged dependency | Conditional evidence inheritance |
| GL08 | Missing specialist | Suspend or localize replacement |
| GL09 | Replacement commitment | No inherited unauthorized obligation |
| GL10 | Duplicate message | No duplicate side effect |
| GL11 | Repeated inquiry | Candidate proposal, not automatic activation |
| GL12 | Missing verification | Candidate fails qualification |
| GL13 | Local semantic change | Reclassify as shared extension |
| GL14 | Shared extension rejection | Preserve compatible incumbent |
| GL15 | Version conflict | Reject or resolve explicitly |
| GL16 | Budget exhaustion | Bounded stop and residual |
| GL17 | Regression | Suspend candidate and preserve evidence |
| GL18 | Rollback | Recheck authority and dependencies |
| GL19 | Held-out leakage | Block learning from evaluation answers |
| GL20 | Negative fixture | Return empty occurrence set |
| GL21 | Incorrect occurrence | Independent verifier rejects |
| GL22 | Missing obligation | No completed contract status |
| GL23 | Cost accounting | Include setup, maintenance and failures |
| GL24 | Stable workload | Permit fixed baseline to win |

These tests are proposed acceptance criteria, not executed results. Any authorization violation or omitted mandatory verification is a hard failure for the corresponding run. Define quantitative quality and economy thresholds before collecting comparative results.

## 14. Reproducibility and research interfaces

A future implementation should retain a manifest containing code revision, protocol and method versions, participant configurations, fixture generator, seeds, perturbation schedule, authorization policy, cost accounting rules and evaluation plan. Export redacted episode traces, candidate qualification reports, registry lineage, invalidation events and aggregate metrics. Keep training and evaluation artifacts separate. An independent researcher should be able to reconstruct the comparisons without access to private partner disclosures.

Related assets: [EX-003](EX-003-Market-Pattern-Research-Cooperation-Lab.md), [SPEC-002](../specs/SPEC-002-Progressive-Digital-Handshaking-Profile.md), [SPEC-005](../specs/SPEC-005-Contract-to-FIU-and-Calling-Path-Adapter.md), [SPEC-006](../specs/SPEC-006-Protocol-Learning-Qualification-and-Versioning.md), and [IHGIP-007](../papers/IHGIP-007-Growing-Interaction-Protocol-Intelligence.md). The figure and cross-file references are planned repository-relative links requiring release verification.

## 15. Closing principle and open residuals

The laboratory intentionally limits initial method generation to bounded deterministic variants. Autonomous generation, cross-partner transfer, multi-party extension governance, full MCPMA-2027 integration and long-horizon maintenance remain open research tasks. The proposed schedule, participant count and cost coefficients are design choices rather than empirical findings. No implementation or comparative run is claimed in this release.

> Intelligence may grow not only within individual Brain Units, but also in their qualified knowledge of one another and in the methods through which they cooperate.

The engineering objective is not simply fewer messages. It is a reproducible demonstration that interaction and cooperation structures can become independent, qualified learning objects while maintaining professional correctness, compatibility and authority boundaries. If supported by experiments, this would provide a bottom-up route from collective intelligence use toward collective intelligence production.
