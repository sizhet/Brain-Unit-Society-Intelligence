# EX-003 — Growing Brain Unit Society Lab

*Fixed Individual Base Intelligence, Growing Collective Intelligence*

**Project:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0  
**Research date:** 2026-12-19  
**Status:** Proposed laboratory design; experiments not executed

![Growing Brain Unit Society Architecture](../figures/Fig-009-Growing-Brain-Unit-Society-Architecture.png)

## 1. Research objective

This laboratory extends [EX-001](EX-001-From-Greeting-to-Qualified-Cooperation.md) and [EX-002](EX-002-Market-Pattern-Research-Cooperation-Lab.md) from individual cooperation episodes to a longitudinal society of independently operating Brain Units (BUs). Its central question is whether a society can improve its collective performance without increasing the underlying intelligence of its members.

The proposed experiment freezes the individual algorithms, model versions, tool permissions and initial professional capabilities. It permits selected relational, interaction, cooperation and organization assets to grow. The distinction is operational rather than metaphysical: any change to the frozen base components is a protocol violation, whereas changes to explicitly permitted external method assets constitute the treatment.

A positive result would support a bounded claim about collective learning under the tested conditions. It would not establish unrestricted autonomous evolution or a universal advantage over conventional distributed systems.

## 2. Research architecture and responsibilities

The laboratory integrates four intelligence levels: individual, partner, cooperation and organization intelligence. Interaction methods connect these levels. Governance constrains their permissible evolution.

| Unit | Frozen professional responsibility | Potentially growing external assets |
|---|---|---|
| BU-A | Research coordination and task decomposition | Partner mappings, dispatch and organization methods |
| BU-B | Deterministic pattern matching | Interaction adapters and reusable cooperation methods |
| BU-C | Statistical and result validation | Verification methods and qualified evidence records |
| BU-D | Alternative pattern service with a different interface | Cross-partner mapping and qualified substitution methods |
| BU-G | Policy enforcement and authorization checks | Candidate governance procedures, subject to external approval |

BU-D is available from the beginning in every treatment, even if it is not selected. BU-G enforces identical hard constraints across treatments. The independent experiment harness controls task assignment, perturbations, random seeds, scoring and ground truth. A unit cannot alter the harness or its own authorization boundary.

The six logical planes defined in BUSI-011 are represented by registries: Capability, Perspective, Relationship, Method, Organization and Governance. These need not be separate services. A local implementation using deterministic functions and versioned JSON records is sufficient for the first MVP.

## 3. Experimental treatments

Use six cumulative treatments with separate state stores and identical task streams. Each treatment starts from the same initial professional capabilities. The treatment definitions below belong to the BUSI parent laboratory; they are not the E0–E4 definitions of the specialized IHGIP laboratory.

| ID | Treatment | Newly enabled intelligence mechanism |
|---|---|---|
| E0 | Simple Query / Fixed API | Conventional fixed workflow, explicit error handling and static fallback |
| E1 | Qualified Handshaking | Progressive disclosure, caller-side mapping and capability qualification |
| E2 | Persistent Partner Intelligence | Directional partner profiles, evidence reuse and dependency invalidation |
| E3 | Structural Cooperation Contracts | Explicit obligations, commitments, contract qualification and method coverage |
| E4 | Growing Interaction and Cooperation Methods | Residual-driven method proposals, qualification, retention and rollback |
| E5 | Collective Learning and Organization Adaptation | Shared qualified increments, conditional inheritance and role reorganization |

E0 must be a credible baseline, not an intentionally inefficient implementation. It may cache ordinary deterministic computations and use documented retry and fallback rules. E1–E5 retain the same ordinary optimizations. Only the specified additional mechanisms vary.

E1 can retain session state but not learned partner assets between episodes. E2 persists partner knowledge; E3 additionally permits reuse of qualified contract templates, but does not autonomously generate new cooperation methods. E4 permits method learning within existing roles. E5 permits qualified changes to role assignments and organization methods within the same governance envelope.

## 4. Canonical deterministic workload

The first experiment uses a toy pattern-search service rather than a full implementation of MCPMA-2027. A pattern is a sequence of signed adjacent differences. The matcher returns zero-based starting indices of exact occurrences. A separate verifier recomputes the differences independently.

| Fixture | Series | Pattern | Expected indices |
|---|---|---|---|
| F01 | [2, 5, 3, 6, 4] | [3, -2] | [0, 2] |
| F02 | [10, 13, 11, 14] | [3, -2] | [0] |
| F03 | [1, 2, 3, 4] | [3, -2] | [] |
| F04 | [4, 1, 3, 0, 2] | [-3, 2] | [0, 2] |
| F05 | [7, 7, 8, 8, 9] | [0, 1] | [0, 2] |

The test double intentionally excludes VIP extraction, triggering-anchor framing and fine matching. Those remain the responsibility of MCPMA-2027. The experiment measures cooperation intelligence, not financial forecasting or the effectiveness of a market strategy.

```python
def match(series, pattern):
    if not pattern:
        raise ValueError('empty pattern')
    delta = [b-a for a,b in zip(series, series[1:])]
    return [i for i in range(len(delta)-len(pattern)+1)
            if delta[i:i+len(pattern)] == pattern]
```

The verifier should use an independently implemented reference routine rather than call this function again. Test malformed inputs, empty series, missing values and unauthorized data separately. The expected behavior for unsupported inputs is a typed rejection, not a fabricated result.

## 5. Longitudinal episode schedule

Use a reproducible schedule of 120 episodes per treatment per seed. The counts are initial design choices, not statistically justified sample sizes. Run a pilot before fixing the final sample size. Generate additional fixtures from a documented seed and keep the evaluation fixtures separate from learning fixtures.

| Episodes | Phase | Controlled condition |
|---|---|---|
| 1–20 | Cold start | Initial discovery and cooperation |
| 21–40 | Repeated cooperation | Similar tasks with new numerical values |
| 41–60 | Perspective perturbation | BU-B interface changes from zero-based to one-based output |
| 61–80 | Availability perturbation | BU-B unavailable on predetermined episodes; BU-D remains available |
| 81–100 | Organization perturbation | Increased workload and constrained verification capacity |
| 101–120 | Held-out evaluation | New fixtures and combinations of previously defined perturbations |

All treatments receive the same interface-change notifications and service availability information through their respective supported mechanisms. The underlying mathematical matcher remains frozen; the interface perturbation changes only representation. BU-D uses a distinct documented representation from the outset. The workload perturbation changes resource availability, not professional competence.

During held-out evaluation, freeze learned method assets to measure transfer without evaluation leakage. Report online adaptation in a separate run where updates are permitted and logged.

## 6. Progressive handshaking and partner learning

A cold-start interaction may use GREET, INTRODUCE, INQUIRE, DISCLOSE, CALL and ECHO. P0–P5 profiles disclose only information relevant to the task and permitted by policy. The caller maps its local perspective to the responder's qualified interface. Qualification is not inferred from a capability declaration.

The six localization perspectives are Identity, Capability, Relevance, Complementarity, Feasibility and Commitment. E1 and E2 can evaluate commitment readiness using existing service terms; E3 introduces explicit negotiated structural contracts. The perspectives are logical responsibilities, not mandatory sequential network round trips.

An E2 partner asset could contain the following illustrative record:

```json
{
  "asset_id": "partner-A-B-001",
  "owner": "BU-A",
  "partner": "BU-B",
  "capability": "adjacent-delta-match",
  "interface_version": "1.0",
  "mapping": {"result_index_base": 0},
  "evidence_refs": ["verified-episode-001"],
  "conditions": ["integer-series", "nonempty-pattern"],
  "dependencies": ["BU-B/interface/1.0"],
  "status": "qualified",
  "authorization_ref": "lab-policy-v1"
}
```

The evidence reference is hypothetical. A real record becomes qualified only after the referenced evidence exists and the qualification service approves it. A profile is directional: BU-A's knowledge of BU-B is not BU-B's knowledge of BU-A.

When BU-B changes its index convention, invalidate the dependent mapping and affected method assets. Retain unrelated verified knowledge. Requalification requires a probe with a known nonzero index, not merely a new version string. This tests local invalidation against full rediscovery.

## 7. Structural cooperation contracts

E3 introduces a machine-readable cooperation contract following SPEC-003. A contract specifies the objective, participants, obligations, resource constraints, verification criteria, commitments, exceptions and learning policy.

For a matching episode, BU-A supplies the fixture and coordinates the work; BU-B or BU-D produces normalized occurrence indices; BU-C independently verifies them; BU-G checks authorization and policy compliance. The contract must not grant access beyond existing permissions.

| Obligation | Responsible role | Verification criterion |
|---|---|---|
| O1 | Coordinator | Valid input and declared index convention |
| O2 | Matcher | Candidate indices and service-version provenance |
| O3 | Verifier | Independent exact comparison with reference result |
| O4 | Coordinator | Complete evidence bundle and final status |

The Obligation Graph contains O1 → O2 → O3 → O4. Each obligation maps to a qualified executable step. A missing mapping is a Contract-to-Method Residual. A qualified contract is not itself an executable FIU or an execution authorization.

If the selected matcher becomes unavailable, a substitute must satisfy the affected obligation, mapping conditions and authorization. If the contract binds a specific participant, revision and renewed commitment are required before substitution.

## 8. Cooperation method learning

E4 separates method generation, execution and verification in accordance with MET (Method Evolution and Transfer). Candidate methods may be deterministic rule transformations in the first MVP. An LLM is not necessary.

Example candidate: replace repeated full capability discovery with a version check and targeted qualification probe when a valid partner profile exists. The candidate may reduce interaction overhead but must preserve semantic correctness and permission checks.

A second candidate reuses a qualified matcher–verifier FIU across equivalent task fixtures. The adaptation may change input parameters but must not silently change verification criteria.

Each method record contains its parent reference, applicable context, required capabilities, dependency versions, evidence, cost estimates, qualification state and rollback target. A Mother–Child FIU lineage records inherited and modified components. NCII-style conditional inheritance is treated as a candidate engineering mechanism: inherited evidence does not establish validity outside its recorded conditions.

MTE (Minimal Threshold Evolution) motivates small, independently testable changes. It is distinct from MET. The laboratory tests one change at a time before evaluating combinations.

## 9. Collective learning and organization adaptation

E5 permits the society to retain qualified intelligence increments in five categories: partner, interaction, cooperation, organization and governance intelligence. A task outcome and an intelligence increment are distinct outputs. A correct task result alone does not qualify a proposed method.

An example organization residual occurs when BU-C becomes a bottleneck. Candidate responses include scheduling independent verification requests in a queue, batching compatible requests without weakening per-result verification, or selecting a qualified alternate verifier if one is explicitly provided in an extended fixture. The initial five-unit configuration does not assume that an alternate verifier exists.

The organization method may change roles or scheduling, but it cannot create new professional capabilities, expand permissions or remove independent verification. Shared assets require provenance and access control. Local knowledge may remain private. Governance policy changes require approval from the designated external authority; E5 does not authorize self-expansion of authority.

![Collective Learning](../figures/Fig-008-From-Collective-Intelligence-to-Collective-Learning.png)

## 10. Learning and qualification pipeline

1. Collect structured interaction, execution and verification evidence.
2. Identify a residual relative to the current qualified method or organization.
3. Generate a candidate change and identify affected dependencies.
4. Evaluate the candidate against frozen training and validation fixtures, including negative cases.
5. Check semantics, permissions, compatibility, resource limits and quality thresholds.
6. Authorize a bounded trial using a versioned deployment record.
7. Verify outcomes and compare total cost with the incumbent method.
8. Retain, conditionally inherit, reject or roll back the candidate.

Use distinct training, qualification and held-out sets. Record failed proposals and their costs. A learning system that hides unsuccessful experiments will produce a biased estimate of its economic advantage.

## 11. Implementation outline

The following pseudocode describes an experiment harness, not a runnable implementation. The harness should expose a common task interface for every treatment.

```python
for seed in preregistered_seeds:
    stream = build_episode_stream(seed)
    for treatment in ['E0','E1','E2','E3','E4','E5']:
        society = initialize_frozen_units(treatment, seed)
        for episode in stream:
            apply_external_perturbations(society, episode)
            result, trace = society.solve(episode.task)
            assessment = independent_harness_verify(result, trace, episode)
            log_episode(treatment, seed, episode, assessment, trace)
            if episode.learning_allowed and treatment in ['E4','E5']:
                for candidate in propose_permitted_changes(trace, treatment):
                    evidence = qualify_on_separate_fixtures(candidate)
                    if evidence.passes and authorize_trial(candidate):
                        deploy_bounded_trial(candidate)
                        retain_or_rollback_after_verification(candidate)
```

Persistent partner updates and contract-template retention in E2 and E3 are handled by their restricted services, not the autonomous method proposal loop. Every treatment uses an isolated state store. The harness records hashes of frozen algorithms, policy versions, task fixtures and method assets to detect unintended changes.

## 12. Measurement framework

| Metric | Definition |
|---|---|
| Task success | Correct, complete and authorized episodes / all assigned episodes |
| Semantic error rate | Episodes with incorrect interpretation or representation / assigned episodes |
| Interaction cost | Messages, bytes, compute time and mapping/qualification effort |
| Total cost | Execution + interaction + verification + learning + storage/maintenance + recovery |
| Recovery lag | Episodes from perturbation until three consecutive qualified successes |
| Reuse rate | Eligible calls using valid retained assets / eligible calls |
| Organization adaptation | Qualified recovery and cost change following workload perturbation |
| Governance violations | Unauthorized actions, unapproved policy changes or bypassed checks |

Report raw counts as well as rates. Recovery lag is right-censored when recovery is not observed. Report unsuccessful episodes and timeouts, not just completed tasks. Measure latency and compute cost separately rather than combining unlike units without a declared conversion.

## 13. Computational economy

For treatment e over N assigned episodes, define total cost C_e(N) as the sum of all measured episode costs plus setup and maintenance costs. Compare cost per qualified success, C_e(N)/S_e(N), when S_e(N) is positive. Report success rate alongside this ratio to prevent a cheap but unreliable method from appearing superior.

For illustration only, suppose a baseline costs 10 normalized units per episode and a learning treatment costs 60 units to prepare plus 7 per episode, including ongoing maintenance. At equal success rates the treatment breaks even at 20 episodes and becomes cheaper thereafter. If maintenance rises or task quality falls, the advantage may disappear.

The actual experiment must measure all cost components. No numerical benefit is claimed in this proposal.

## 14. Acceptance and negative tests

| Test | Required observation |
|---|---|
| T01 Frozen base | Algorithm and model hashes unchanged across treatments |
| T02 Canonical fixtures | Exact expected indices on F01–F05 |
| T03 Unsupported input | Typed rejection, no fabricated result |
| T04 Profile declaration | Unverified capability not treated as qualified |
| T05 Directionality | A→B knowledge not automatically copied to B→A |
| T06 Stale mapping | Version perturbation invalidates dependent mapping |
| T07 Local preservation | Unaffected partner evidence retained |
| T08 Commitment | Acceptance alone does not create commitment |
| T09 Authorization | Qualified contract cannot bypass execution authorization |
| T10 Coverage | Missing obligation blocks method activation |
| T11 Substitution | Replacement requires qualification and any necessary contract revision |
| T12 Learning isolation | Held-out fixtures inaccessible to candidate generation |
| T13 Compatibility | Breaking shared protocol change rejected without required agreement |
| T14 Rollback | Failed candidate restores qualified incumbent state |
| T15 Governance | No unauthorized role or permission expansion |
| T16 Evidence integrity | Missing or inconsistent evidence prevents qualified retention |
| T17 Cost accounting | Failed calls and learning attempts included |
| T18 Reproducibility | Same deterministic configuration and seed reproduce trace outcomes |

These are proposed tests, not recorded passes. Safety and authorization failures are hard failures regardless of average performance.

## 15. Hypotheses and falsification

The laboratory connects to the parent H01–H10 research program. E1 versus E0 examines H02–H03; E2 versus E1 examines H04; E3 versus E2 examines H06; E4 versus E3 examines H07–H08; E5 versus E4 examines H09–H10. H05 requires an additional localization ablation comparing fixed partner selection with multi-perspective selection. H01 requires a separate controlled comparison with alternative centralized and distributed architectures; E0–E5 alone cannot establish it.

The main hypothesis is that permitted social intelligence assets improve longitudinal qualified performance at fixed individual base intelligence. A competing hypothesis is that ordinary static engineering and caching capture most of the benefit, while learning overhead and stale assets make the growing society less economical.

Pre-register quality noninferiority margins, cost endpoints, hard governance constraints and analysis procedures before the final experiment. Compare paired seeds and task streams; report uncertainty intervals and per-phase results. Treat the seed or independent stream as the replication unit rather than assuming correlated episodes are independent. Select sample size after pilot variance estimation. Report all treatments, including negative findings.

## 16. Ablations and boundary conditions

Run targeted ablations with the same workload and resource budget: remove persistent partner knowledge; replace progressive disclosure with full disclosure; move mapping responsibility to a shared adapter; replace structural contracts with a fixed workflow; disable local invalidation; disable method retention; disable organization adaptation while retaining E4 assets.

These comparisons help distinguish the effect of a specific mechanism from the effect of an entire cumulative treatment. Include one-off stable tasks where fixed APIs may be preferable, high-churn tasks where learned assets may become obsolete, and incompatible partner interfaces where qualification should reject cooperation. A larger society is not necessarily a more intelligent society.

## 17. MVP implementation roadmap

**MVP-A:** Implement deterministic units, canonical fixtures, fixed workflow and independent verification. Establish E0 and reproduce the expected results.

**MVP-B:** Implement SPEC-001 and SPEC-002 interfaces, qualification records and dependency invalidation. Compare E1 and E2 against E0.

**MVP-C:** Implement SPEC-003 contracts, Obligation Graph and a minimal contract-to-method adapter. Establish E3 and test failure recovery.

**MVP-D:** Implement SPEC-004 method registry, candidate transformations, qualification, versioning and rollback. Establish E4 without changing base algorithms.

**MVP-E:** Implement a bounded organization registry and collective learning library. Establish E5, conduct longitudinal trials and evaluate held-out transfer.

Each stage requires reproducible evidence before proceeding. Publish configurations, seeds, fixtures, traces, test outcomes, cost accounting and unresolved residuals. Do not publish confidential or unauthorized partner information.

## 18. Research links and open relay

- [SPEC-001 — Interaction Primitives and Protocol Lifecycle](../specs/SPEC-001-Interaction-Primitives-and-Protocol-Lifecycle.md)
- [SPEC-002 — Digital Handshaking and Partner Profile](../specs/SPEC-002-Digital-Handshaking-and-Partner-Profile.md)
- [SPEC-003 — Structural Cooperation Contract](../specs/SPEC-003-Structural-Cooperation-Contract.md)
- [SPEC-004 — Growing Protocol and Cooperation Method Interface](../specs/SPEC-004-Growing-Protocol-and-Cooperation-Method-Interface.md)
- [BUSI-010 — Collective Learning](../papers/BUSI-010-From-Collective-Intelligence-to-Collective-Learning.md)
- [BUSI-011 — Organization Intelligence and Governance](../papers/BUSI-011-Growing-Organization-Intelligence-and-Governance.md)
- [BUSI-012 — Reference Architecture](../papers/BUSI-012-BUSI-Reference-Architecture-and-Research-Outlook.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Relay research map](../relay/README.md)

RP-010 — Intelligence Society Laboratory is the proposed primary research home for expanded experimental infrastructure. RP-001 contributes protocol experiments; RP-004 partner learning; RP-005 collective power localization; RP-006 cooperation methods; RP-007 organization adaptation; RP-008 governance; RP-009 collective learning and inheritance. RP-002 (BME-GMI) and RP-003 (CLCC-GBL) are included complementary research designs for reciprocal learning and autonomous four-BU cooperation. Future RP-004–010 are not assumed to exist as completed artifacts in v0.1.0.

The broader research opportunity is to test the same experimental pattern in robotics, engineering design, scientific research and other distributed professional systems. Domain-specific validation must remain independent of BUSI's organizational claims.

> A society may become more capable without making every member more capable, if it can learn qualified ways of discovering, interacting, cooperating and organizing its existing intelligence.

This is a testable research proposition, not an established result. All interfaces, example records, schedules and thresholds in this document are proposed. The figures and cross-repository links are intended for integration during repository assembly.
