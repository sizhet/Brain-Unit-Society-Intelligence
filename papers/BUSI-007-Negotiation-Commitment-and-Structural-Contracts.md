# BUSI-007 — Negotiation, Commitment, and Structural Contracts

*From Cooperation Discovery to Qualified and Evolvable Cooperation Structures*

**Research series:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0 | **Research date:** 2026-12-19  
**Status:** Architecture proposal and testable research hypotheses; not an implemented protocol or empirical report.

## Abstract

Discovering complementary intelligence does not establish that its owners can or will cooperate. Brain Units (BUs) may have different objectives, perspectives, resource limits, permissions, evidence requirements and operational constraints. This paper proposes negotiation, commitment and structural contracting as explicit intelligence responsibilities bridging collective power localization and executable cooperation. A structural cooperation contract is a versioned, machine-readable representation of a qualified cooperation arrangement, including participants, objectives, responsibilities, resources, verification criteria and revision conditions. It is distinguished from a proposal, an agreement, an individual commitment and an executable method. The architecture permits progressive negotiation, conditional commitments, multi-party confirmation and controlled revision while preserving authorization and evidence boundaries. It further proposes that successful and unsuccessful negotiations can become sources of interaction and cooperation method learning. The expected advantages are hypotheses requiring comparison with fixed workflows, ordinary agent conversations and existing coordination protocols.

**Keywords:** Brain Unit Society Intelligence, negotiation, commitment, structural contract, cooperation localization, method learning, FIU, governance.

## 1. Research position

BUSI-006 investigates how distributed intelligence can be discovered, qualified and composed for a problem. This paper addresses the next question: how can the owners of that intelligence establish a sufficiently explicit and verifiable arrangement to cooperate?

A relevant capability is not necessarily available. An available capability is not necessarily authorized. An authorized capability is not necessarily committed to a particular task. Even a committed participant may misunderstand its responsibility. These distinctions motivate an explicit contracting layer rather than an assumption that a successful call automatically establishes cooperation.

Human social negotiation offers a reference architecture, not a limiting architecture. Digital units may negotiate in parallel, exchange typed structures and reuse qualified historical agreements. They need not reproduce every human conversational ritual. Conversely, a machine-readable message does not guarantee mutual understanding or legitimate consent.

![From greeting to structural contract](../figures/Fig-003-From-Greeting-to-Structural-Contract.png)

## 2. Five distinct cooperation structures

| Structure | Responsibility | What it does not establish |
|---|---|---|
| Proposal | Express a candidate arrangement | Acceptance or authorization |
| Counterproposal | Offer a revision to a candidate arrangement | Agreement with the previous version |
| Agreement | Record compatible acceptance of identified terms | Resource reservation or execution authority |
| Commitment | Record a participant's qualified undertaking | Commitment by other participants |
| Structural contract | Assemble compatible, confirmed commitments and cooperation conditions | Successful execution or legal enforceability |

An agreement concerns shared terms; a commitment concerns an accountable participant's undertaking under those terms. A structural contract organizes these undertakings into a coherent cooperation structure. In simple tasks these objects may be created together, but their logical responsibilities remain distinguishable.

A structural contract in BUSI is a technical coordination artifact. It is not inherently a legal contract, a grant of authority, or permission to spend resources. External legal and organizational requirements remain applicable.

## 3. Negotiation as progressive localization

Negotiation is proposed as a process of localizing a feasible cooperation arrangement within a changing space of alternatives. It builds on the six perspectives in BUSI-006 rather than replacing them.

| Perspective | Negotiation question |
|---|---|
| Identity | Which participant and authorized representative is involved? |
| Capability | Can the participant perform the proposed responsibility? |
| Relevance | Does the proposed contribution address the shared problem? |
| Complementarity | Does it add useful capability rather than unnecessary duplication? |
| Feasibility | Can the arrangement satisfy resources, timing and constraints? |
| Commitment | Will authorized participants undertake the specified responsibilities? |

The initial proposal may be incomplete. Each exchange can eliminate infeasible alternatives, identify residual disagreement or generate a new candidate. A counterproposal can alter the role assignment, resource allocation, deliverable or verification criterion. The process is not necessarily monotonic: new evidence may reopen a previously qualified perspective.

SISL-style sequential differentiation provides a candidate low-cost skeleton. Mountain-Echo can discover alternative contributors when a negotiation residual cannot be resolved locally. Two-Ways CCC may help distinguish common terms from directional residual requirements. These are proposed uses of SI mechanisms, not demonstrated guarantees of negotiation convergence.

## 4. Interaction primitives and lifecycle

The primitive vocabulary follows BUSI-003. PROPOSE creates a candidate arrangement; COUNTER creates a linked alternative; ACCEPT identifies an accepted version; DECLINE rejects a candidate; COMMIT records a scoped undertaking; CONTRACT assembles and confirms the qualified cooperation structure. VERIFY checks evidence or conditions; REVISE proposes a controlled change; WITHDRAW records an exit subject to applicable obligations; LEARN proposes retention of qualified experience.

A candidate lifecycle is:

```mermaid
flowchart TD
    A[Qualified cooperation candidate] --> B[Proposal]
    B --> C{Terms acceptable?}
    C -->|Counter| B
    C -->|Decline| X[Close or discover alternative]
    C -->|Accept| D[Agreement on identified version]
    D --> E{Commitments qualified?}
    E -->|No| B
    E -->|Yes| F[Contract assembly and confirmation]
    F --> G{Activation conditions satisfied?}
    G -->|No| H[Pending or expired]
    G -->|Yes| I[Eligible for method qualification]
    I --> J[Execution and verification]
    J --> K[Close, revise or learn]
```

This is a logical lifecycle, not a mandatory sequence of network round trips. Cached profiles, preauthorized templates and existing commitments can shorten the path. A missing authorization check cannot be skipped merely because a partner is familiar. Timeouts, duplicate messages and concurrent revisions require explicit handling. Silence is not acceptance.

## 5. Negotiation residuals

Let a candidate arrangement be represented by a typed set of terms T. For each participant i, let A_i(T) denote its acceptance predicate, Q_i(T) its capability qualification and U_i(T) its authorization predicate. A candidate may proceed only when the required predicates are satisfied and shared constraints are jointly feasible.

A residual is a structured record of a mismatch or unresolved condition, not simply a numerical distance. Examples include an incompatible data schema, insufficient compute budget, contradictory deadlines, missing evidence and an unassigned responsibility. Residual records should identify affected terms, participants, severity, evidence, candidate remedies and whether the issue is blocking.

Soft preferences may be negotiated; hard safety, authorization and resource constraints may not be traded away by a high aggregate score. An unknown predicate remains unknown rather than being silently treated as true. Where no qualified solution exists, a legitimate outcome is no contract.

## 6. Commitment as an accountable intelligence object

A commitment should identify the committing participant, the accepted proposal version, the undertaking, its scope, preconditions, resource ceiling, validity interval, evidence and authorized confirmation. It should also identify dependencies and termination conditions.

Conditional commitments are particularly important in multi-party arrangements. A statistical verifier may undertake validation only if a specialist provides a reproducible output and the problem owner supplies an approved dataset. The verifier's commitment must not be interpreted as an unconditional guarantee of a result.

A commitment is not a capability claim. Nor is it proof of performance. Qualification establishes a basis for reliance under specified conditions; execution evidence establishes whether the undertaking was fulfilled. The system should retain this distinction when updating partner intelligence.

## 7. Structural cooperation contract

A candidate contract contains the following logical components.

| Component | Required responsibility |
|---|---|
| Identity and version | Unique contract identifier, parent version, provenance |
| Participants | Roles, identity references, authorized confirmations |
| Shared objective | Problem scope, success definition, exclusions |
| Qualified perspectives | Agreed meanings, mappings, unresolved residuals |
| Responsibilities | Accountable owners, dependencies, deliverables |
| Resources | Compute, time, data access, spending and usage limits |
| Verification | Acceptance tests, evidence, verifier responsibilities |
| Commitments | Version-bound undertakings and activation conditions |
| Exceptions and revision | Failure, timeout, withdrawal, dispute and change rules |
| Learning and inheritance | Permitted retention, reuse, confidentiality and provenance |

An illustrative machine-readable representation follows. It is a candidate data shape, not a normative schema or an actual agreement.

```json
{
  "contract_id": "demo-market-001",
  "version": "1",
  "status": "draft",
  "proposal_ref": "proposal-003:v2",
  "objective": "Evaluate a candidate market curve pattern on approved historical data",
  "participants": [
    {"id": "BU-A", "role": "problem-owner"},
    {"id": "BU-B", "role": "pattern-specialist"},
    {"id": "BU-C", "role": "statistical-verifier"}
  ],
  "responsibilities": [
    {"owner": "BU-A", "deliverable": "approved-dataset-and-pattern-definition"},
    {"owner": "BU-B", "deliverable": "candidate-occurrences-and-method-trace"},
    {"owner": "BU-C", "deliverable": "out-of-sample-validation-report"}
  ],
  "constraints": {"max_compute_units": 100, "external_trading": false},
  "verification": {"criteria_ref": "demo-validation-plan:v1", "verifier": "BU-C"},
  "commitment_refs": [],
  "authorization_refs": [],
  "activation_conditions": ["all-required-confirmations", "approved-data-access", "resource-reservation"],
  "revision_policy": "new-version-and-affected-party-confirmation",
  "learning_policy": "retain-approved-method-metadata-only"
}
```

Empty commitment and authorization references deliberately prevent activation in this example. The resource unit is illustrative and must be defined by a deployment. SPEC-003 will refine field semantics and validation requirements.

## 8. Contract qualification and activation

Qualification should examine structural completeness, semantic consistency, capability evidence, authority, resource feasibility, dependency satisfiability and verification adequacy. For multi-party arrangements it must also check that individual undertakings jointly cover the objective without conflicting obligations.

Confirmation binds a participant to a specific contract version or canonical content identifier. A changed material term invalidates the relevant prior confirmation unless an explicitly authorized change policy covers it. A contract may be qualified yet pending activation because a required resource or external approval is absent.

A candidate state vocabulary is Draft, Qualified, Confirmed, Active, Suspended, Completed, Terminated and Expired. Qualification failure produces residuals; it does not automatically trigger execution. Completion requires the specified closure evidence or an explicitly recorded exception. A durable audit record should distinguish contract status from individual commitment status.

For distributed implementations, confirmation and resource reservation can fail independently. Idempotency keys, version checks, expiration and compensating actions are candidate mechanisms. Atomic agreement across autonomous systems should not be assumed without an appropriate coordination mechanism and failure model.

## 9. From bilateral to multi-party contracting

Bilateral agreements are a useful bottom-up starting point. Multi-party cooperation introduces dependencies that cannot always be decomposed into independent bilateral arrangements. A set of pairwise agreements may be globally infeasible because participants compete for the same resource or rely on circular prerequisites.

A contract can therefore be represented as a typed responsibility graph: nodes represent participants, deliverables, conditions and verification objects; edges represent ownership, dependency, commitment and evidence relations. Qualification checks graph coverage and consistency. Where a dependency cycle is intentional, the contract must specify an iterative execution rule and termination criterion.

Hierarchical contracts may delegate a subproblem to a qualified cooperation group. The parent contract should retain visibility of the group's externally relevant obligations without requiring disclosure of every internal method. Delegation does not erase accountability or expand permissions.

## 10. Contract-to-method boundary

![Structural contracts and executable cooperation](../figures/Fig-006-Structural-Contracts-and-Executable-Cooperation.png)

A structural contract describes what cooperation has been agreed and under what conditions. A method describes how the cooperation is to be carried out. The two structures may overlap but are not identical.

The proposed transition is:

**Qualified contract → candidate method generation → method qualification → executable FIU or Calling Path → execution → verification → retained experience.**

MET (Method Evolution and Transfer) supplies the separation of method generation, execution and verification. FIU supplies a candidate representation of executable and reusable flow intelligence. DSMEI supplies cross-system calling and perspective translation mechanisms. BUSI-008 takes primary responsibility for this transformation.

A contract-to-method residual occurs when the agreed outcome cannot yet be translated into an executable qualified method. The correct response may be method search, clarification, renegotiation or termination, rather than unqualified execution.

## 11. Growing negotiation and contracting intelligence

Repeated cooperation creates opportunities to learn which proposals are feasible, which terms are frequently misunderstood, which verification conditions are sufficient and which negotiation paths are unnecessarily expensive. This experience can support reusable proposal templates, conditional commitment patterns, mapping methods and negotiation strategies.

Three learning objects should remain distinct: partner intelligence about a particular participant; interaction method intelligence about how to reach a qualified agreement; and cooperation method intelligence about how to deliver the agreed result.

The stable public protocol skeleton should preserve shared semantics and mandatory checks. Local negotiation methods may evolve independently where compatibility permits. Changes to shared obligations require affected-party confirmation. MTE (Minimal Threshold Evolution) is a candidate principle for controlled incremental changes; MET is the method-learning framework, not an alternative expansion of MTE.

Retention requires evidence, scope, version and expiry. A previously successful contract template is a candidate for reuse, not an automatic entitlement to repeat the same action. NCII-inspired conditional inheritance may transfer useful fragments across similar partners or tasks, but transferred fragments require requalification.

## 12. Computational economy

Contracting introduces costs: discovery, negotiation, validation, confirmation, storage and maintenance. Its benefit may include reduced rework, fewer invalid calls, clearer responsibility and improved reuse. The relevant comparison is end-to-end society cost at comparable outcome quality and risk constraints.

For N comparable tasks, define an illustrative baseline cost C_b(N) = N b and structured contracting cost C_s(N) = F + N s, where F is initial setup and learning cost, b is baseline expected per-task cost and s includes recurring negotiation, execution, verification and maintenance costs. If b > s, the structured approach breaks even when N >= F/(b-s). If b <= s, this simplified model has no positive break-even advantage.

For illustration only, let F = 120 cost units, b = 50 and s = 35. Break-even occurs at eight tasks. At ten tasks the baseline costs 500 units and structured contracting costs 470 units. These numbers are synthetic, not measurements. Capability drift, failed negotiations and requalification can change both F and s. One-off low-risk tasks may favor a simple query or fixed API.

## 13. Bottom-up example: market pattern research

Consider the MCPMA-2027 research scenario. BU-A owns a question about the occurrence and subsequent behavior of a specified curve pattern. BU-B specializes in VIP event sequence search, triggering-anchor framing and fine matching. BU-C specializes in statistical verification and uncertainty assessment.

BU-A proposes that BU-B identify candidate occurrences and BU-C evaluate their evidence. BU-B counters that the pattern definition must specify event vocabulary, normalization and boundary rules. BU-C requests a held-out evaluation interval and a predefined success metric to reduce retrospective selection bias. BU-A revises the proposal and supplies approved data references.

The three units accept the revised terms. BU-B conditionally commits to producing occurrence identifiers and method traces within the budget; BU-C commits to evaluating the frozen outputs against the agreed validation plan; BU-A commits to supplying the specified inputs. The contract remains pending until data access and resource permissions are confirmed.

If the held-out dataset is unavailable, the arrangement must be revised or closed rather than silently substituting training data. If BU-B cannot satisfy the event vocabulary, BU-A may seek another specialist through collective power localization. If the final report finds no reliable effect, the cooperation can still be successful when its agreed objective was an unbiased evaluation rather than a positive result.

The example concerns research coordination, not live trading or an empirical claim about market patterns.

## 14. Governance and failure boundaries

Negotiation must not be treated as a mechanism for bypassing permissions. A participant cannot grant rights it does not possess. A generated contract cannot override a resource owner's policy, user approval requirements or external obligations.

Important failure cases include false capability claims, stale profiles, incompatible interpretations, unauthorized commitments, resource overbooking, strategic misrepresentation, collusive verification and excessive disclosure. The architecture should support selective disclosure, provenance, independent checks where needed, bounded retries and safe termination.

Rollback is not a universal undo operation. Some external actions are irreversible; the contract must identify them and require appropriate authorization before execution. Compensation, notification and incident review may be necessary when reversal is impossible. Governance research belongs primarily to BUSI-011 and RP-008.

## 15. Testable hypotheses and validation

The following are candidate sub-hypotheses supporting BUSI H06 (Structural Contract Qualification), H07 (Growing Interaction Protocol Intelligence) and H08 (Cooperation Method Learning).

| Hypothesis | Measurement | Failure or counterexample |
|---|---|---|
| Explicit responsibilities reduce ambiguity | Unassigned tasks, conflicting assignments, clarification rounds | No reduction relative to matched baseline |
| Version-bound commitments reduce stale agreement errors | Executions based on superseded terms | Added complexity without fewer errors |
| Qualification reduces execution deviations | Unauthorized or infeasible actions, failed deliverables | False qualification or excessive rejection |
| Reusable negotiation methods improve long-run economy | Total cost per successful task across repeated trials | Maintenance and negotiation overhead outweigh savings |
| Multi-party consistency checks improve feasibility | Joint resource conflicts and dependency failures | Pairwise baseline performs equally well at lower cost |

Compare fixed workflows, ordinary query-response collaboration and structured contracting under matched tasks, models, tools, permissions and budgets. Include one-off and repeated tasks, partner changes, conflicting proposals, missing authorizations and resource shortages. Report success, quality, cost, latency, rejected valid arrangements and accepted invalid arrangements. Separate the marginal effect of contracting from handshaking and partner memory through ablations. No experimental outcomes are asserted here.

## 16. Research boundaries and open relay

Negotiation, commitment and contracts have substantial precedents in multi-agent systems, speech-act approaches, Contract Net, workflow coordination and distributed transaction research. BUSI does not claim to originate these concepts. Its research question concerns their organization as explicit, growing intelligence objects integrated with SI localization, method learning and collective inheritance. Detailed source verification and comparison belong to `../research/BASELINES-AND-RELATED-WORK.md`.

RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP) will deepen primitive semantics, protocol lifecycle, negotiation specifications, interoperability and protocol qualification. RP-006 — Negotiation, Contracts and Cooperation Method Learning will address multi-party optimization, contract generation, contract-to-method residuals and cooperation learning. RP-008 will deepen governance. Open questions include semantic equivalence of terms, negotiation convergence, privacy-preserving qualification, multi-party resource reservation and transfer of qualified contract fragments.

## 17. Conclusion

A society's collective power is not realized merely by identifying capable members. It also requires mechanisms for establishing feasible, authorized and verifiable cooperation. Negotiation localizes candidate arrangements; agreement identifies shared terms; commitment establishes scoped undertakings; structural contracts organize those undertakings into qualified cooperation structures.

The proposed architecture makes these structures explicit objects of learning, verification and controlled evolution. Its value must be demonstrated against existing coordination approaches, especially where the cost of negotiation exceeds its benefits.

> From discovering complementary intelligence to establishing qualified cooperation, and from qualified cooperation to growing cooperation methods.

**Next paper:** [BUSI-008 — From Structural Contracts to Growing Cooperation](BUSI-008-From-Structural-Contracts-to-Growing-Cooperation.md).
