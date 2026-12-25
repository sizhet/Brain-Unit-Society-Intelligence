# BUSI Research Guiding Principles

**Brain Unit Society Intelligence (BUSI)**  
*From Simple Queries to Collective Power, Growing Cooperation, and Self-Evolving Organizations*

- Version: v0.1.0
- Research date: 2026-12-19
- Document role: Research charter and engineering decision guide
- Evidence status: Proposed principles; comparative advantages remain to be validated

## 1. Purpose

BUSI investigates whether independently developing intelligence units can form increasingly capable societies through qualified interaction, relational learning, cooperation method learning, organizational adaptation, and collective inheritance. Its central question is not simply how to connect intelligent components, but how to make the structures connecting them independently learnable.

This charter guides architectural decisions, experiments, and distributed research contributions. It is not a claim that BUSI has already demonstrated autonomous societal evolution. Principles are revisable in light of evidence; authorization and safety requirements cannot be bypassed by a learning mechanism.

![BUSI overview](../figures/Fig-001-BUSI-Overview.png)

## 2. Evolutionary orientation

### GP-001 — Human society as a reference architecture, not a limiting architecture

Human specialization, greeting, mutual understanding, negotiation, commitment, and institutional learning offer useful candidate methods for digital intelligence societies. Historical transitions from centralized computing toward networked computing provide another analogy. Neither analogy proves an inevitable trajectory for AI. Digital units have different copying, communication, resource, and accountability properties. Transfer mechanisms selectively and test them against digital alternatives.

### GP-002 — Independent intelligence growth before forced integration

A Brain Unit should be able to improve its professional methods without requiring the entire society to be rebuilt. Expose qualified capabilities through stable interfaces. Treat internal representation and external interaction as separable responsibilities. Centralized architectures remain valid alternatives when coordination costs dominate.

### GP-003 — Intelligence exists potentially in relationships as well as units

Partner knowledge, perspective mappings, interaction methods, cooperation methods, and organizational methods are candidate intelligence assets in their own right. Their value must be established through improved future performance, not inferred merely from the existence of a graph, registry, or stored conversation.

### GP-004 — Multiple scaling axes

Distinguish Individual Intelligence Scaling, Interaction Intelligence Scaling, and Organization Intelligence Scaling. Investigate each independently and in combination. In particular, hold individual base intelligence fixed when measuring improvements attributable to social structures. Do not attribute improvements from additional model calls or compute to structural learning without accounting for those resources.

## 3. Interaction and partner intelligence

### GP-005 — Interaction primitives as intelligence structure generators

A message can generate or modify a partner profile, mapping, proposal, commitment, contract, or verification record. Define the preconditions, output structures, state changes, and qualification requirements of each primitive. The sixteen primitives in SPEC-001 are a candidate vocabulary, not a proven minimal or complete algebra.

### GP-006 — Progressive handshaking rather than exhaustive disclosure

Use P0–P5 profiles to disclose relevant information at appropriate granularity. Prepare reusable descriptions offline and select necessary information online. Permit qualified fast paths and repeated exploration. Disclosure levels are not authorization levels. Avoid unnecessary exposure of private data, internal methods, or sensitive capabilities.

### GP-007 — Caller-side mapping as the default responsibility

The responder publishes qualified capabilities; the caller learns how to use them; both sides verify the interaction. Distinguish responsibility for mapping from its physical execution location. A shared adapter or responder-side translator may be preferable when total cost and correctness justify it. Measure both parties' costs rather than claiming savings from transferring work to the caller.

### GP-008 — Directional, conditional, and temporal partner intelligence

Knowledge held by A about B is not equivalent to knowledge held by B about A. Record provenance, scope, versions, uncertainty, evidence, and validity conditions. Familiarity is not trust, and a successful previous call is not authorization for a new call. Invalidate dependent mappings when relevant capabilities change; retain unaffected knowledge.

## 4. Collective power and cooperation

### GP-009 — Collective power must be localized and qualified

Available intelligence is not necessarily discoverable, callable, composable, or useful for a particular problem. Investigate six localization perspectives: identity, capability, relevance, complementarity, feasibility, and commitment. Their ordering is a candidate computational method rather than an immutable sequence. Mountain-Echo calling, differential trees, CCC, and scoring trees are candidate mechanisms to compare against direct search and established orchestration.

### GP-010 — Complementarity is not simple addition

Use Two-Ways CCC as a candidate means of separating common capabilities and directional residuals. Shared capabilities can provide redundancy and independent verification, not merely waste. Complementary capabilities may still be incompatible. Assess composition costs, dependencies, uncertainty, and failure correlations before claiming collective benefit.

### GP-011 — Separate agreement, commitment, contract, and execution

An accepted proposal is not automatically a commitment. A commitment is not automatically a qualified structural contract. A qualified contract is not an executable method or an execution authorization. Maintain explicit transitions and evidence for each. A technical cooperation contract is not automatically a legally enforceable agreement.

### GP-012 — Make contract-to-method transformation learnable

Use an Obligation Graph or equivalent secondary structure to compare required responsibilities with method coverage. Represent missing capabilities, incompatible constraints, unverified outputs, and uncovered obligations as residuals. Retrieve, adapt, or generate candidate FIU and Calling Paths, then qualify them independently. A successful conversion must cover required obligations and respect resource and authority boundaries.

## 5. Method learning and collective inheritance

### GP-013 — Three distinct method learning domains

Distinguish problem-solving methods, interaction methods, and cooperation methods. They may share components but require different evaluation criteria. An efficient greeting or mapping method does not establish task accuracy; a successful task does not establish efficient cooperation. Retain separate evidence and dependencies for each method asset.

### GP-014 — Stable public skeleton, learnable local methods

Preserve public semantics, compatibility, commitment meaning, and governance boundaries. Permit independent local method improvements within those boundaries. Shared extensions require agreement and compatibility checks by affected parties. Changes to public semantics require authorized version transitions. Retain a tested fallback and avoid unilateral breaking changes.

### GP-015 — Separate method generation, execution, and verification

Following MET (Method Evolution and Transfer), treat these as distinct responsibilities even when implemented in one process. A generator may propose a method but cannot establish its own validity merely by asserting success. Verification should use independent evidence or independently specified checks appropriate to the risk. Authorization remains a separate gate.

### GP-016 — Residual-driven learning with explicit qualification

Record failures, inefficiencies, ambiguities, and uncovered responsibilities as structured residuals. Compare candidate improvements against a retained baseline under equivalent constraints. Promote only qualified increments; preserve rejected candidates as evidence when useful. A residual is an opportunity for investigation, not proof that a new method will be superior.

### GP-017 — Conditional inheritance rather than unconditional copying

Following NCII, permit partial, conditional, and weak-evidence inheritance. Preserve lineage, source evidence, applicability conditions, and uncertainty. Transferred knowledge remains a candidate until sufficient target-context qualification exists. Do not convert repeated copies of one observation into independent corroboration.

### GP-018 — Collective learning as intelligence production

Separate task outcomes from cooperation evidence and qualified intelligence increments. Investigate five asset classes: partner, interaction, cooperation, organization, and governance intelligence. A society learns when qualified assets improve future operations under controlled evaluation, not simply when its logs grow. Define retention, retirement, ownership, and access policies for shared assets.

### GP-019 — MTE and open-ended evolution

Use MTE (Minimal Threshold Evolution) as a research orientation for introducing small, independently testable increments. Distinguish MTE from MET. Small changes are not automatically safe or beneficial; assess cumulative effects and cross-dependencies. EFI motivates open-ended research and composition, not unrestricted authority or unbounded resource consumption.

## 6. Organization and governance

### GP-020 — Organization itself is a learnable intelligence structure

Distinguish organization instances, organization methods, and reusable organization intelligence assets. Investigate role assignment, responsibility distribution, resource allocation, and recursive composition. Permit local adaptation when constraints allow it. Compare learned organization methods against strong fixed workflows, including centralized alternatives.

### GP-021 — Separate logical planes from deployment topology

Capability, Perspective, Relationship, Method, Organization, and Governance are six candidate logical responsibility planes. They need not correspond to six services or databases. Similarly, G0–G6 capability stages and L0–L7 interaction layers describe different dimensions. Do not infer a required physical architecture or linear evolutionary path from these classifications.

### GP-022 — Governance intelligence may grow; authority may not self-expand

Local operational methods can evolve within existing permissions. Shared procedures require approval from affected and authorized parties. Governing policies and authority changes require explicit approval by the designated authority. A learned method cannot grant itself access, waive verification, modify its own approval rules, or override a human stop instruction.

### GP-023 — Preserve dissent, uncertainty, accountability, and exit

Consensus is not proof of correctness. Preserve conflicting evidence, minority assessments, and independent validation. Assign accountable owners for commitments and consequential actions. Support refusal, withdrawal, suspension, and recovery. Rollback must distinguish reversible internal state from irreversible external effects; the latter may require compensation or human intervention.

![Growing Brain Unit Society architecture](../figures/Fig-009-Growing-Brain-Unit-Society-Architecture.png)

## 7. Engineering and evidence

### GP-024 — Bottom-up MVP before generalized autonomy

Begin with deterministic units, explicit registries, bounded tasks, and reproducible ground truth. EX-001 tests two-unit interaction; EX-002 tests professional specialization using a market-pattern research test double; EX-003 investigates repeated cooperation and organization adaptation. Add learning mechanisms only after their prerequisites are testable. An illustrative example is not an executed experiment.

### GP-025 — Computational economy is end-to-end

Account for offline preparation, online calls, mapping, negotiation, verification, storage, learning, invalidation, recovery, and governance. Compare quality and risk at matched constraints. For a simplified repeated task, let baseline cost be N*b and reusable-method cost be P+N*r+U(N). Reuse is economical only if P+N*r+U(N) < N*b at equivalent quality. This is an accounting model, not measured BUSI performance. One-off tasks may favor direct APIs.

### GP-026 — Strong baselines and falsifiable claims

Do not weaken conventional systems to demonstrate BUSI's value. Compare fixed APIs, standardized discovery, conventional orchestration, and other relevant adaptive methods. E0–E5 are cumulative treatments; use ablations to isolate mechanisms. Predefine metrics, quality thresholds, perturbations, held-out tasks, and stopping criteria. Report negative findings and uncertainty. The H01–H10 hypotheses remain open until supported by reproducible evidence.

### GP-027 — Local invalidation and dependency-aware evolution

Maintain explicit dependency links among capability versions, mappings, commitments, contracts, methods, and evidence. When a dependency changes, suspend or requalify affected assets according to risk. Do not discard unrelated qualified knowledge. Test missing notifications, concurrent changes, stale caches, and recovery failures. A reverse dependency index is a candidate engineering mechanism, not a guarantee of complete dependency discovery.

### GP-028 — Interoperability before unnecessary reinvention

Evaluate existing communication, discovery, authentication, workflow, negotiation, and multi-agent technologies as potential substrates or baselines. BUSI's proposed research contribution concerns growing relational and cooperation intelligence, not the invention of networking or agent messaging. Verify literature and current standard versions before making novelty or comparative claims.

## 8. Distributed research organization

### GP-029 — Focused core, distributed research, open relay, collective learning

Keep the core repository responsible for shared concepts, architecture, interfaces, and experiments. Place specialized investigations in independently maintainable Relay Pieces. Promote a Relay Piece to an independent DOI research project when its question, evidence, and engineering scope justify that separation. Maintain one primary research home and multiple qualified research links rather than uncontrolled duplication.

### GP-030 — Research assets should themselves support collective learning

Maintain stable identifiers, versioned definitions, explicit evidence status, cross-project references, reproducible examples, and open residuals. Preserve research high-water marks without confusing them with validated results. Record corrections and failed approaches. A DOI provides a persistent research reference; it does not establish scientific validity.

## 9. Decision gates for proposed intelligence increments

Every proposed increment should identify its primary research home, affected intelligence objects, baseline, dependencies, qualification criteria, resource budget, authorization scope, and rollback or recovery plan.

| Gate | Required decision | Failure disposition |
|---|---|---|
| GATE-A: Scope | Is the problem and affected responsibility explicit? | Return for clarification |
| GATE-B: Evidence | Are provenance, assumptions, and baseline recorded? | Retain as unqualified candidate |
| GATE-C: Qualification | Does the increment meet task, compatibility, and safety criteria? | Reject, revise, or investigate |
| GATE-D: Authorization | Is deployment permitted by the relevant authority? | Do not activate |
| GATE-E: Deployment | Are budget, monitoring, and recovery conditions satisfied? | Suspend or limit deployment |
| GATE-F: Retention | Does independent evidence justify continued reuse? | Retire, roll back, or requalify |

These gates are engineering review labels, distinct from the G0–G6 capability stages. They may be implemented through deterministic checks or authorized review. They do not require a particular agent framework.

## 10. Research traceability

| Principle group | Primary research anchors | Candidate hypotheses |
|---|---|---|
| GP-001–004 | BUSI-001, BUSI-012 | H01, H09, H10 |
| GP-005–008 | BUSI-002–005, SPEC-001–002 | H02, H03, H04 |
| GP-009–012 | BUSI-006–008, SPEC-003 | H05, H06, H08 |
| GP-013–019 | BUSI-008–010, SPEC-004 | H07, H08, H09 |
| GP-020–023 | BUSI-011–012 | H10 and cross-cutting governance checks |
| GP-024–028 | EX-001–003 and research files | H01–H10 |
| GP-029–030 | RESEARCH-MAP and relay index | Research process quality; not a performance hypothesis |

## 11. Relay responsibilities

| Relay | Primary responsibility | Initial release scope |
|---|---|---|
| RP-001 | Intelligence Handshaking and Growing Interaction Protocols (IHGIP) | Included |
| RP-002 | Bidirectional Mountain-Echo and Growing Mutual Intelligence (BME-GMI) | Included — lightweight cross-DOI bridge |
| RP-003 | Cross-Language Concept Co-Creation and Growing Bilingual Lexicon (CLCC-GBL) | Included — illustrative application research |
| RP-004 | Partner Intelligence Learning | Future |
| RP-005 | Collective Power Localization | Future |
| RP-006 | Negotiation, Contracts and Cooperation Method Learning | Future |
| RP-007 | Growing Organization Intelligence | Future |
| RP-008 | Intelligence Society Governance | Future |
| RP-009 | Collective Learning and Inheritance | Future |
| RP-010 | Intelligence Society Laboratory | Future |

The charter applies to all Relay Pieces, but their specialized methods may challenge or refine its candidate architectural principles. Shared semantic changes should be reconciled in the core before being presented as common BUSI interfaces.

## 12. Companion documents

- [Reference architecture](../papers/BUSI-012-BUSI-Reference-Architecture-and-Research-Outlook.md)
- [Interaction primitives and lifecycle](../specs/SPEC-001-Interaction-Primitives-and-Protocol-Lifecycle.md)
- [Digital handshaking and partner profile](../specs/SPEC-002-Digital-Handshaking-and-Partner-Profile.md)
- [Structural cooperation contract](../specs/SPEC-003-Structural-Cooperation-Contract.md)
- [Growing method interface](../specs/SPEC-004-Growing-Protocol-and-Cooperation-Method-Interface.md)
- [Growing society laboratory](../examples/EX-003-Growing-Brain-Unit-Society-Lab.md)
- [Claims and testable hypotheses](CLAIMS-AND-TESTABLE-HYPOTHESES.md)
- [Baselines and related work](BASELINES-AND-RELATED-WORK.md)
- [MVP validation roadmap](MVP-VALIDATION-ROADMAP.md)
- [Open residuals and relay](OPEN-RESIDUALS-AND-RELAY.md)
- [Research map](../RESEARCH-MAP.md)
- [Relay index](../relay/README.md)

## 13. Closing research orientation

> Intelligence is not only a potential property of individual units. It can also grow in the qualified relationships, cooperation methods, and organizations among them.

BUSI seeks to investigate that proposition through explicit structures, controlled method learning, independent verification, and reproducible experiments. Its success should be judged by what a society can reliably accomplish and learn under stated constraints, not by the number of agents it connects or the complexity of its architecture.

**Focused Core · Distributed Research · Open Relay · Collective Learning.**
