# IHGIP-005 — Negotiation, Commitment, and Structural Contracts

*From Qualified Cooperation Candidates to Generated and Verifiable Cooperation Structures*

**Research program:** Brain Unit Society Intelligence (BUSI)  
**Research relay:** RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Author:** Sizhe Tan  
**Version:** 0.1.0  
**Research date:** 2026-12-19  
**Evidence status:** EV0–EV1 — conceptual proposal and engineering design; no completed comparative experiment.

## Abstract

Discovering complementary intelligence does not establish cooperation. Independent Brain Units may interpret an objective differently, possess incompatible interfaces, compete for resources, or lack authority to undertake a proposed obligation. This paper proposes a structural account of negotiation in which interaction generates explicit candidate agreements, scoped commitments, and qualified cooperation contracts. The contract is a shared representation of what participants undertake to accomplish, under which conditions, and with what verification and revision procedures. It is not automatically an executable method, a legal agreement, or a grant of authority. The proposed architecture separates negotiation intelligence, commitment intelligence, and contract generation intelligence, while preserving their mutual reinforcement through evidence-driven method learning. An obligation graph, typed residuals, versioned consent records, and qualification gates provide candidate engineering mechanisms. A market-pattern research example illustrates the transformation from a localized cooperation candidate into a contract suitable for subsequent method generation. Comparative hypotheses, failure cases, and open residuals define a bottom-up validation agenda.

**Keywords:** Structural Intelligence; Brain Unit Society Intelligence; negotiation; commitment; structural cooperation contract; obligation graph; method learning; collective power; qualification; governance.

## 1. The problem after cooperation localization

IHGIP-004 treats a cooperation structure, rather than an isolated partner, as the object of localization. A promising structure may contain a coordinator, two complementary specialists, and an independent verifier. Its relevance and feasibility may be provisionally established, yet no participant has necessarily undertaken a responsibility. Localization identifies a possibility; negotiation determines whether a mutually acceptable version of that possibility can be constructed.

A conventional workflow often embeds the answer in its implementation. The programmer specifies roles, dependencies, exception handlers, and acceptance tests. This remains a valuable baseline, particularly for stable and repetitive tasks. The research question is whether some of this design responsibility can become an explicit, independently growing intelligence function without sacrificing predictable execution or accountable control.

The proposed transition is not from deterministic software to unrestricted autonomous bargaining. It is from exclusively preprogrammed cooperation to a hybrid architecture in which fixed policies constrain the generation and qualification of new cooperation structures. The resulting contract should be inspectable by participants and by an authorized control plane.

## 2. Three distinct intelligence responsibilities

**Negotiation Intelligence** concerns the generation and comparison of candidate cooperation arrangements. It searches for compatible objectives, role assignments, resource allocations, and verification criteria. It can learn which questions and counterproposals are productive in a given context.

**Commitment Intelligence** concerns whether a participant can undertake a specific obligation. It must distinguish willingness, capability, resource availability, and authorization. A unit may understand a proposal and accept its technical merits without being authorized to commit resources.

**Contract Generation Intelligence** concerns the assembly of compatible commitments into a coherent shared structure. It checks coverage, dependency consistency, version agreement, verification responsibilities, and exception handling. It also identifies residuals that must be resolved before qualification.

These responsibilities may reside in separate units or in one implementation. Their logical separation permits independent evaluation and method learning. A successful negotiation strategy does not establish that a commitment is valid; valid individual commitments do not establish that their composition is feasible.

## 3. From proposal to contract: semantic distinctions

| Object | Meaning | What it does not establish |
|---|---|---|
| Proposal | Candidate arrangement with scope and conditions | Acceptance or permission |
| Counterproposal | Versioned alternative to an identified proposal | Supersession without confirmation |
| Agreement | Recorded acceptance of specified terms | Resource commitment or execution authority |
| Commitment | Scoped undertaking by an authorized participant | Completeness of the collective arrangement |
| Structural cooperation contract | Organized responsibilities, commitments, constraints and verification rules | Executability or legal enforceability |

The interaction primitives PROPOSE, COUNTER, ACCEPT, DECLINE, COMMIT and CONTRACT operate on these objects. REVISE and WITHDRAW support controlled change and exit. VERIFY produces evidence about qualification or fulfillment. LEARN proposes reusable intelligence increments from the resulting experience.

An ACCEPT record refers to an exact proposal version. COMMIT must separately identify the undertaking and its authorization conditions. CONTRACT assembles a versioned structure; it must not silently infer a commitment from conversational agreement. A refusal is a legitimate outcome, not necessarily a failure of intelligence.

## 4. Negotiation as structural localization

Let a candidate arrangement be represented as

`X = (P, O, D, R, V, K)`

where P is the participant and role set, O the obligations, D the dependencies, R the resource allocation, V the verification rules, and K the governing constraints. Negotiation searches a space of such structures. A counterproposal may change a single component rather than restart the entire interaction.

For participant i, a candidate is admissible only when its hard constraints are satisfied and its acceptance policy permits the arrangement. A shared arrangement is a candidate for agreement when all required participants accept the same relevant version. This condition does not guarantee that their preferences are truthful or that a feasible arrangement exists.

A practical search can begin with inexpensive checks of identity, scope and capability, followed by more expensive comparisons of dependencies and resource feasibility. This extends multi-perspective sequential differentiation into the negotiation space. A protected candidate frontier can retain alternatives whose complementarity is uncertain, subject to a bounded search budget.

Negotiation residuals should remain explicit: incompatible units, uncovered obligations, unresolved semantics, uncertain capacity, disputed verification rules, and missing authorization. A residual is a research and engineering object, not a reason to conceal disagreement behind a single confidence score.

## 5. Commitment qualification

A candidate commitment should contain an identifier, participant identity, proposal version, obligation reference, scope, resource ceiling, validity interval, conditions, evidence references, authorization references, and revocation or revision rules.

Qualification evaluates whether the undertaking is meaningful and supported under its stated conditions. Authorization determines whether the participant is permitted to undertake it. Both are necessary where the obligation requires controlled resources or external effects. Authentication alone proves neither capability nor authority.

Commitments can be conditional. A specialist may undertake a computation only if a required dataset is available, a resource reservation succeeds, and a verifier accepts the input schema. Such conditions should be represented explicitly rather than left to conversational interpretation. An expired or revoked commitment cannot be reused as if it remained active.

For multi-party cooperation, partial commitment is not equivalent to collective commitment. A coordinator must distinguish reservations from finalized undertakings, release abandoned reservations, and prevent execution while mandatory commitments remain unresolved. A distributed implementation may require transactional coordination or compensating actions; the present proposal does not establish atomic commitment across arbitrary systems.

## 6. Structural cooperation contract: candidate representation

The contract organizes twelve components consistent with the BUSI contract interface.

| Component | Responsibility |
|---|---|
| Identity and lineage | Contract ID, version, parent and supersession references |
| Participants | Qualified identities and scoped roles |
| Shared objective | Intended outcome and explicit exclusions |
| Qualified perspectives | Mappings, semantics, units and applicability |
| Obligations | Deliverables, owners and dependencies |
| Resources | Limits, reservations and accounting rules |
| Verification | Acceptance tests and verifier responsibilities |
| Commitments | Version-bound undertaking records |
| Exceptions | Failure, withdrawal, revision and recovery rules |
| Learning policy | Permitted retention, reuse and inheritance |
| Qualification | Evidence, unresolved residuals and decisions |
| Lifecycle | Current state and permitted transitions |

A contract should be sufficiently explicit to permit inspection, but it need not encode every execution step. Over-specification can freeze a poor method and make cooperation unnecessarily expensive. Under-specification can leave responsibility ambiguous. Finding an appropriate structural granularity is itself a candidate learning problem.

![Structural contract and executable cooperation](../figures/Fig-006-Structural-Contract-and-Executable-Cooperation.png)

*Figure placeholder: the contract is followed by method generation, qualification and authorized execution; it does not directly imply executable cooperation.*

## 7. Obligation graph as a secondary intelligence structure

Represent obligations as a directed graph G = (O, D). A node identifies an obligation, its owner, required inputs, expected outputs, verification rule and completion condition. An edge indicates that one obligation depends on a qualified output or condition of another.

The graph provides a secondary intelligence structure in the sense explored by SISL. It supports coverage checking, dependency localization, critical-path analysis, and identification of affected branches when a commitment changes. It does not replace the contract or the eventual execution method.

A minimum qualification pass checks that every mandatory obligation has an owner, that each required input has a source, that output semantics are compatible, that resource bounds are respected, and that verification is assigned. Cycles are not universally invalid: an iterative method may legitimately contain feedback. An unexplained cycle with no initialization or termination condition, however, remains a residual.

A reverse dependency index can identify the obligations, mappings and candidate methods affected by a revised commitment. Unaffected assets may be inherited only when their validity conditions remain satisfied. This connects contract evolution to NCII-style conditional inheritance rather than wholesale regeneration.

## 8. Lifecycle, revision and withdrawal

A candidate lifecycle is Draft → Negotiating → Committed → Qualified → Active → Completed. Suspension, revision, supersession and cancellation are alternative transitions. The sequence is a semantic reference, not a mandatory sequence of network messages.

A contract becomes qualified only after required commitments and structural checks succeed. Activation additionally requires an authorized and qualified execution method. Completion requires evidence against the agreed acceptance criteria. A failed verification may lead to revision, recovery or termination rather than automatic completion.

Revisions should reference the prior version and identify changed obligations, affected participants and required requalification. Changes to shared responsibilities require the consent of affected parties according to the governing policy. Local implementation changes may be permitted without renegotiation if they preserve the contract and remain within authorization.

Withdrawal must have explicit consequences. It may release unspent resources, suspend dependent obligations, invoke an approved substitute, or terminate cooperation. It cannot erase historical evidence or undo irreversible external effects. Compensation and rollback must therefore be distinguished.

## 9. Contract-to-method residual

A structural contract specifies what must be accomplished. A cooperation method specifies how the obligations will be fulfilled. The mapping between them is not trivial. Multiple methods may satisfy one contract, and a contract may be internally consistent while no available method can fulfill it.

The proposed pipeline is:

1. Negotiated agreement and scoped commitments.
2. Structural cooperation contract and obligation graph.
3. Candidate method generation.
4. Method qualification against obligations and constraints.
5. Authorization and executable FIU or Calling Path instantiation.
6. Execution and result verification.
7. Retention of qualified cooperation experience.

This separation follows MET (Method Evolution and Transfer): method generation, execution and verification are distinct responsibilities. FIU (Flow Intelligence Units) provides a candidate representation for reusable execution flows. IHGIP-006 will develop the adapter and its residuals. MTE (Minimal Threshold Evolution) may guide controlled incremental improvements, but does not itself establish the correctness of a generated method.

## 10. Bottom-up example: market-pattern research cooperation

Consider three Brain Units: A coordinates a market-pattern research task; B supplies pattern-matching expertise; C independently evaluates statistical evidence. The example uses MCPMA-2027 as a domain reference, not as a claim of market predictive performance.

A proposes that B locate occurrences of a frozen target pattern in a specified dataset, C evaluate the resulting evidence on a held-out segment, and A integrate the report. B counters that the index convention and normalization must be fixed before execution. C requests chronological separation of development and evaluation data and an explicit statement of uncertainty. A accepts these changes in proposal version 2.

The units then separately evaluate whether they can commit. B requires an available dataset and a bounded call budget. C requires access to occurrence records and the frozen evaluation protocol. A must confirm that the data use and resource budget are authorized. If any required condition is absent, the arrangement remains a candidate.

The obligation graph is O1 → O2 → O3 → O4: A freezes the request; B produces occurrence records; C produces a validation report; A integrates the results. C's independence is a verification constraint, not simply another high-scoring capability. The contract prohibits tuning against the held-out segment and requires explicit reporting of insufficient evidence. No trading or external transaction is authorized.

The following compact JSON is illustrative, not a complete schema or an active contract:

```json
{
  "contract_id": "IHGIP-DEMO-C001",
  "version": 2,
  "state": "draft",
  "proposal_ref": "P-DEMO-v2",
  "objective": "Evaluate a frozen pattern on authorized research data",
  "participants": ["BU-A", "BU-B", "BU-C"],
  "obligations": [
    {"id": "O1", "owner": "BU-A", "output": "frozen_request", "depends_on": []},
    {"id": "O2", "owner": "BU-B", "output": "occurrence_records", "depends_on": ["O1"]},
    {"id": "O3", "owner": "BU-C", "output": "validation_report", "depends_on": ["O2"]},
    {"id": "O4", "owner": "BU-A", "output": "integrated_report", "depends_on": ["O3"]}
  ],
  "resource_limits": {"specialist_calls": 8},
  "constraints": ["no_holdout_tuning", "no_external_transactions"],
  "commitment_refs": [],
  "authorization_refs": [],
  "qualification": {"status": "pending", "residuals": ["commitments_missing", "authorization_missing"]}
}
```

Empty commitment and authorization references are intentional. The example demonstrates structural generation without pretending that consent, qualification or permission has occurred. If B becomes unavailable, replacing B requires checking the substitute's capability, mappings, commitments and effects on downstream obligations. A previously qualified C method might remain reusable if its input contract is unchanged.

## 11. Learning negotiation and contract methods

Interaction experience can reveal recurring ambiguities, unnecessary negotiation rounds, expensive verification steps, or frequent failures of particular obligation compositions. These observations can become inputs to candidate method generation.

Three learning objects are distinguished: a negotiation method that selects questions and counterproposals; a commitment qualification method that identifies necessary evidence and conditions; and a contract generation method that composes obligations and checks structural consistency. Their learning signals differ. A short negotiation is not necessarily good if it hides unresolved disagreement. A contract with many commitments is not necessarily useful if it cannot be executed.

A retained method should record its context, source experience, applicable partner profiles, evidence, cost, version and known failure conditions. Local improvements can be evaluated independently. Shared protocol changes require compatibility checks and appropriate participant confirmation. Learning does not grant authority to alter another participant's commitments.

The stable public skeleton preserves the semantics of PROPOSE, ACCEPT, COMMIT and CONTRACT. Learnable local methods can improve how these primitives are composed. Qualified shared extensions may add expressive capacity without silently changing the meaning of existing records.

## 12. Computational economy and counterexamples

For N comparable cooperation episodes, let the fixed baseline cost be NB and the growing architecture cost be F + NR + U(N). F includes preparation; R includes negotiation, contract generation, execution and verification per episode; U includes learning, maintenance and recovery. The growing architecture has a cost advantage only when F + NR + U(N) < NB at comparable quality and risk constraints.

For illustration, if B = 15, R = 8, F = 40 and U(N) = 2N, equality occurs at N = 8; savings begin at N = 9. These are arbitrary cost units, not measured performance. Contract generation may increase cost for one-off tasks, stable fixed APIs, or rapidly changing partners. An optimized workflow may outperform a learned negotiation method. Such outcomes are legitimate evidence about applicability boundaries.

A separate comparison should measure responsibility ambiguity, invalid execution attempts, recovery cost, and unmet obligations. A lower message count is insufficient evidence of improved cooperation if verification quality declines or burdens are shifted to another participant.

## 13. Comparative validation and falsification

IHGIP H4 (Structural Contract Effectiveness) is the principal hypothesis: explicit qualified contracts may reduce responsibility ambiguity and execution deviation relative to strong alternatives. H5 and H6 concern reuse and protocol method learning. Parent BUSI H06 and H08 provide related but separately identified hypotheses.

Compare an optimized fixed workflow, dynamic discovery with ordinary task assignment, a qualified contract architecture without learning, and the same architecture with retained negotiation and contract methods. Hold base models, tools, task distributions, budgets and verification criteria constant. Use ablations to isolate obligation graphs, version-bound commitments and local requalification.

Candidate tests include conflicting proposal versions, missing commitment, expired authorization, incompatible data semantics, unavailable specialist, insufficient budget, ambiguous acceptance criteria, cyclic dependency, withdrawal during execution, and attempted unauthorized revision. Deterministic conformance tests should precede comparative trials. Report success rates, ambiguity counts, invalid activations, total cost, recovery latency, and quality distributions, including negative results.

H4 is weakened if contracts do not reduce ambiguity or deviation under matched conditions, or if their overhead outweighs benefits within the intended application scope. H6 is weakened if learned methods fail to generalize or increase unsafe or invalid transitions. No experiment is reported as completed here.

## 14. Governance, related work and open residuals

Contract Net, speech-act approaches, distributed transactions, workflow systems, service-level agreements and agent communication protocols provide relevant comparison families. They already address important aspects of task allocation, communication and commitment. The proposed research emphasis is the explicit learning and conditional inheritance of cooperation-generation methods. A formal literature review is required before asserting novelty or comparative superiority.

A structural cooperation contract is an engineering artifact, not automatically a legally enforceable contract. External commitments, financial transactions, access to restricted data and other consequential actions remain subject to applicable authorization and human oversight. A governance policy cannot be expanded merely because a learning system proposes a more efficient arrangement.

Open residuals include multi-party agreement under conflicting objectives; credible capability and commitment evidence; contract granularity; asynchronous and partial commitment; strategic misrepresentation; independent verification; contract-to-method feasibility; and transfer of learned negotiation methods across partners. IHGIP OR-003, OR-004, OR-005 and OR-007 are especially relevant. The proposed obligation graph and local requalification mechanism require implementation and comparison against existing workflow and dependency-management techniques.

## 15. Conclusion

Negotiation can be studied as the progressive localization and generation of cooperation structures. Agreement, commitment and contract are distinct intelligence objects. Their explicit representation makes it possible to examine the production, qualification, execution and inheritance of cooperation intelligence separately. The central research opportunity is not to replace all preprogrammed workflows, but to determine which cooperation-design responsibilities can become independently growing intelligence while preserving stable semantics, verifiable obligations and accountable authority.

> A contract can be a generated and qualified cooperation structure. Its value depends on the evidence supporting its commitments and on the qualified methods available to fulfill them.

### Research navigation

- [IHGIP-004 — Multi-Perspective Cooperation Localization](IHGIP-004-Multi-Perspective-Cooperation-Localization.md)
- [IHGIP-006 — From Structural Contracts to Executable Cooperation](IHGIP-006-From-Structural-Contracts-to-Executable-Cooperation.md)
- [SPEC-004 — Negotiation and Cooperation Contract](../specs/SPEC-004-Negotiation-and-Cooperation-Contract.md)
- [EX-002 — From Mutual Exploration to Cooperation Contract](../examples/EX-002-From-Mutual-Exploration-to-Cooperation-Contract.md)
- [BUSI — Negotiation, Commitment and Structural Contracts](../../../papers/BUSI-007-Negotiation-Commitment-and-Structural-Contracts.md)

Forward links and the figure are planned repository assets; verify them during release assembly.
