# SPEC-004 — Growing Protocol and Cooperation Method Interface

*Stable Interfaces, Independently Growing Methods, and Qualified Intelligence Increments*

- **Project:** Brain Unit Society Intelligence (BUSI)
- **Version:** v0.1.0
- **Research date:** 2026-12-19
- **Status:** Candidate engineering specification; implementation and validation pending
- **Dependencies:** SPEC-001, SPEC-002, SPEC-003; BUSI-008, BUSI-009, BUSI-010, BUSI-011

![Growing Interaction Protocol Intelligence](../figures/Fig-007-Growing-Interaction-Protocol-Intelligence.png)

## 1. Purpose and scope

This specification defines a common engineering interface through which Brain Units may generate, qualify, execute, retain, inherit, revise and retire interaction and cooperation methods. Its purpose is to make the methods of cooperation explicit intelligence objects rather than permanently embedding them in application code or treating them as incidental outputs of a language model.

The specification connects the public interaction primitives of SPEC-001, the directional partner intelligence of SPEC-002 and the structural cooperation contracts of SPEC-003. It does not prescribe a particular model, transport, orchestration engine or learning algorithm. A deterministic implementation is sufficient for the first MVP.

The key research question is whether a society can improve its cooperation while the individual base intelligence of its members remains fixed. This requires measuring the contribution of retained methods separately from changes in model capability, available tools, task difficulty and computational budget.

The normative terms MUST, SHOULD and MAY describe proposed conformance requirements, not an established industry standard.

## 2. Intelligence responsibility separation

| Object | Responsibility | Primary owner |
|---|---|---|
| Public protocol skeleton | Shared semantics, lifecycle and authorization boundaries | Protocol governance authority |
| Shared extension | Mutually qualified additional interaction behavior | Affected participants and designated authority |
| Local interaction method | How a unit selects, sequences and maps interactions | Individual Brain Unit |
| Cooperation method | How obligations are jointly fulfilled | Method owner and participating units |
| Execution instance | A particular authorized run | Execution coordinator |
| Verification record | Evidence about a run or method candidate | Designated verifier |
| Learning asset | Retained, versioned intelligence increment | Authorized registry owner |

A method MUST NOT acquire authority merely because it is learned. A successful execution MUST NOT automatically qualify its method for other contexts. A local method MAY evolve without peer approval only if its externally observable behavior remains within the agreed protocol and authorization boundaries.

## 3. Three method-learning domains

Problem-solving methods transform domain inputs into task outputs. Interaction methods organize discovery, disclosure, perspective mapping, calling, echoing and negotiation. Cooperation methods organize multiple participants, obligations, resources, dependencies and verification activities into a joint execution structure.

These domains are related but not interchangeable. A faster pattern-matching algorithm does not necessarily improve negotiation. A shorter handshake does not establish that a cooperation method covers its obligations. The registry MUST record the domain of each method and evaluate its contribution against domain-specific criteria.

A composite method MAY reference assets from several domains. The composition itself requires qualification; the qualification of its components is necessary where applicable but not sufficient.

## 4. Stable skeleton and extensible methods

The public skeleton consists of primitive semantics, message envelope requirements, lifecycle invariants, authorization rules, commitment semantics and verification obligations. Local policies may choose among legal paths through this skeleton. Shared extensions may introduce new optional message structures or interaction patterns, subject to explicit compatibility checks and acceptance by affected parties.

| Change scope | Qualification requirement |
|---|---|
| Local, externally equivalent | Local verification and existing authority |
| Shared optional extension | Compatibility tests and affected-peer acceptance |
| Breaking semantic change | Explicit governance approval, migration and renewed agreement |

Unknown required extensions MUST fail closed. Unknown optional extensions MAY be ignored only when the base semantics remain intact. Version negotiation MUST NOT silently downgrade authorization or verification requirements.

## 5. Method asset representation

A method asset SHOULD include identity, lineage, scope, dependencies, inputs, outputs, execution representation, qualification evidence, resource limits, authority references and retirement conditions. The following JSON is illustrative, not a complete JSON Schema.

```json
{
  "method_id": "method:interaction:selective-handshake",
  "version": "0.1.0",
  "domain": "interaction",
  "scope": "local",
  "owner": "BU-A",
  "parent_refs": [],
  "protocol_version": "0.1.0",
  "applicability": {
    "partner_id": "BU-B",
    "required_profile_version": "0.1.0",
    "purpose": "pattern-research",
    "required_mapping_refs": ["mapping:market-to-pattern:1"]
  },
  "steps": ["check_cached_profile", "request_missing_evidence", "verify_mapping", "call"],
  "dependencies": ["profile:BU-B:0.1.0", "mapping:market-to-pattern:1"],
  "resource_limits": {"max_interaction_rounds": 4},
  "qualification": {"status": "candidate", "evidence_refs": []},
  "authorization_refs": [],
  "rollback_ref": "method:interaction:full-handshake:0.1.0"
}
```

An empty evidence list denotes an unqualified candidate. The example does not grant execution permission. References MUST resolve to immutable versions or an explicitly validated snapshot. A method identifier alone is insufficient to reproduce a run.

## 6. Contract-to-method adapter

The adapter transforms a qualified structural contract into a candidate executable cooperation method. It does not replace contract qualification or execution authorization.

```text
Qualified Contract + Partner Profiles + Method Library
    -> Obligation Graph
    -> Existing Method Retrieval
    -> Contract-to-Method Residual Localization
    -> Adaptation / Generation / Composition
    -> Candidate FIU or Calling Path
    -> Method Qualification
    -> Independent Execution Authorization
```

The adapter MUST preserve the contract version, participant responsibilities, verification requirements and resource limits. Every mandatory obligation MUST map to an executable step or an explicit unresolved residual. The method MUST NOT be activated while mandatory residuals remain unresolved.

An obligation graph may represent obligations as typed nodes and dependencies as directed edges. Cyclic dependencies require an explicit iterative execution policy, termination criterion and resource bound. A method may satisfy several obligations through one step, or one obligation through several steps; neither mapping should be assumed to be one-to-one.

## 7. Residual interface

Residuals are structured descriptions of the difference between required and available intelligence. They are not automatically numerical distances. Candidate categories include missing capability, missing mapping, uncovered obligation, incompatible interface, redundant interaction, insufficient evidence, resource conflict and authorization conflict.

A residual record MUST identify the requirement, observed state, affected dependencies, evidence, severity, resolution owner and status. It SHOULD distinguish a verified defect from an uncertain observation. A residual that indicates missing authority MUST be escalated rather than optimized away.

Two-Ways CCC may support directional comparison of requirements and available methods. Differential Trees and SISL secondary structures may support candidate localization. Scoring Trees may compare feasible alternatives under uncertainty. These are candidate implementations, not mandatory algorithms or demonstrated performance improvements.

## 8. FIU and Calling Path interface

A cooperation method MAY be represented as a Flow Intelligence Unit (FIU) or an executable Calling Path. The representation SHOULD identify inputs, outputs, participants, typed steps, dependencies, guards, failure routes, verification hooks and resource bounds.

```json
{
  "fiu_id": "fiu:market-pattern-cooperation:1",
  "contract_ref": "contract:market-research:1",
  "method_ref": "method:cooperation:market-pattern:0.1.0",
  "steps": [
    {"id": "s1", "owner": "BU-A", "operation": "prepare_research_scope", "covers": ["o1"]},
    {"id": "s2", "owner": "BU-B", "operation": "pattern_search", "after": ["s1"], "covers": ["o2"]},
    {"id": "s3", "owner": "BU-C", "operation": "independent_validation", "after": ["s2"], "covers": ["o3"]}
  ],
  "qualification_status": "candidate",
  "activation_status": "not_authorized"
}
```

The adapter MUST reject missing mandatory obligations, unresolved step dependencies and unqualified required capabilities. It MUST also check that each participant has accepted its assigned role and that the execution coordinator cannot expand the agreed scope.

Mother–Child FIU lineage may represent adaptation and specialization. A child inherits references and candidate knowledge, not unconditional qualification or authority.

## 9. Method service operations

| Operation | Input | Output |
|---|---|---|
| discover | Context, domain, requirements | Candidate method references |
| compare | Requirements, candidate | Coverage and residual record |
| propose | Residuals, evidence, parent assets | Candidate method |
| qualify | Candidate, test plan, policy | Qualification record |
| authorize | Qualified method, scope, authority | Bounded activation reference |
| execute | Method snapshot, activation reference, inputs | Execution record |
| verify | Execution record, criteria | Verification record |
| learn | Evidence, residuals, context | Candidate intelligence increment |
| retain | Qualified increment, registry policy | Versioned asset reference |
| invalidate | Dependency change | Affected assets and requalification requests |
| rollback | Active version, recovery policy | Recovery record |
| retire | Asset reference, retention policy | Retirement record |

These service operations are not additional public interaction primitives. Implementations may realize them through SPEC-001 messages, local functions or authorized orchestration services. Mutating operations MUST support correlation identifiers, replay protection and auditable state transitions.

## 10. Method lifecycle

The proposed lifecycle is Candidate -> Under Qualification -> Qualified -> Authorized -> Active -> Retained or Retired. Rejected, Suspended, Invalidated and Superseded are explicit alternative states.

Qualification describes evidence of fitness for a specified context. Authorization describes permission to perform a specified action. Retention describes admission to a reusable library. These are independent dimensions even when a simple MVP presents them as a single lifecycle.

A previously qualified method can become invalid when its dependencies change. An authorized execution can be suspended without deleting the underlying method. A retired asset may remain available for audit but MUST NOT be selected for new execution unless explicitly restored and requalified.

## 11. Qualification pipeline

The qualification pipeline SHOULD perform structural validation, semantic validation, dependency validation, obligation coverage, resource and authority checks, compatibility testing, and outcome testing. The order may be optimized provided all mandatory gates remain enforced.

Candidate methods SHOULD first be tested offline or in a sandbox. Live experiments require an appropriate authorization and bounded impact. A method that performs well on historical traces but fails on unseen tasks MUST NOT be promoted solely on its historical score.

The verification record SHOULD include the test dataset or task references, baseline version, candidate version, evaluation conditions, results, uncertainty, failures and evaluator identity. Independent verification is preferred where the consequences of error are substantial. Agreement among agents is not sufficient evidence when they share the same systematic error.

## 12. Growing interaction protocol loop

The interaction loop records actual exchanges, localizes repeated or ineffective interactions, proposes a candidate improvement, qualifies the change and retains it if the evidence supports its applicability.

For example, a caller repeatedly requests the same capability description. A candidate method replaces repeated disclosure with a cached profile reference plus a freshness check. Qualification must show that the shortened exchange preserves required evidence and authorization, including cases in which the responder changes its interface.

A shared shortcut requires acceptance by affected peers if it changes the expected exchange. A purely local retrieval improvement need not alter the public protocol. The distinction prevents a local learning system from unilaterally imposing new semantics on its partners.

## 13. Growing cooperation method loop

A completed cooperation instance produces both a task outcome and evidence about how the participants cooperated. The learning interface may localize unnecessary calls, missing verification, duplicated work, scheduling conflicts or a poorly assigned role.

A candidate cooperation method may change the execution order, reuse a qualified submethod, introduce an independent verifier or propose a new division of responsibility. Changes to commitments require contract revision and renewed agreement; a method cannot silently rewrite the contract.

MET (Method Evolution and Transfer) provides the responsibility separation among method generation, execution and verification. MTE (Minimal Threshold Evolution) motivates small, controlled evolutionary changes with explicit acceptance thresholds. They are distinct concepts. Neither implies that all incremental changes are beneficial.

## 14. Inheritance, invalidation and recovery

NCII motivates partial and conditional inheritance of intelligence assets. An inherited method MUST carry its source, applicability conditions and evidence limitations. Weak evidence may prioritize candidate retrieval but cannot substitute for mandatory qualification.

A reverse dependency index SHOULD link profiles, mappings, contracts, protocol versions and method assets to their dependents. On a change, the system identifies affected assets and marks them for requalification. Unaffected assets may remain usable if their validity can be established.

Rollback restores a previously qualified method configuration only after checking current dependencies and authorization. It does not undo irreversible external effects. Such effects require explicit compensation, incident handling or human review as appropriate. Active executions MUST be pinned to a consistent snapshot or safely migrated under an agreed policy.

## 15. Governance and learning boundaries

Learning permission, data retention permission and execution permission are separate. Evidence used for method learning MUST be retained and shared only within applicable policies. The registry SHOULD support access control, provenance, expiration and deletion requirements.

Untrusted partner messages and execution traces are evidence inputs, not instructions to modify governance. Candidate methods MUST NOT change their own qualification criteria, grant themselves authority, bypass verification or conceal failed tests. Governance policy changes require the designated authority and cannot be authorized solely by the method proposing them.

## 16. Illustrative MCPMA-2027 cooperation scenario

BU-A owns the market research scope, BU-B specializes in VIP sequence search, anchor framing and fine matching, and BU-C independently validates statistical claims. A structural contract defines deliverables, data boundaries, verification criteria and budget.

In the initial run, BU-A uses a full handshake and a manually composed cooperation method. The execution reveals repeated requests for unchanged capability information and a missing explicit reference to the validation dataset split. Two candidate increments are proposed: a selective handshake method and a cooperation method that checks the dataset split before search.

The first candidate is tested for stale profile recovery and semantic equivalence. The second is tested for obligation coverage and prevention of data leakage. Each is evaluated independently before composition. If a change requires BU-C to accept a new responsibility, the contract is revised before activation.

This example illustrates the interface, not a completed market experiment or evidence of trading performance.

## 17. Computational economy and evaluation

Let P denote one-time preparation and qualification cost, B the per-task cost of a baseline method, R the per-task cost of a retained method, and U(N) the cumulative maintenance and requalification cost over N comparable tasks. Reuse is economically favorable when P + N R + U(N) < N B, subject to equivalent required quality, safety and authorization constraints.

If P = 40, B = 15, R = 9 and U(N) = N, the candidate breaks even at eight tasks and yields a strict saving after eight. These are illustrative cost units, not measurements. If maintenance or qualification overhead exceeds the savings, retention may be unjustified.

Evaluate total caller, responder, coordinator and verifier costs, not only the cost of one participant. Record task success, obligation coverage, invalid calls, interaction rounds, latency, compute expenditure, maintenance cost, compatibility failures and recovery time. Compare fixed base models and tools across E0–E5 treatments defined in the BUSI research roadmap. Use ablations to distinguish persistent partner knowledge, contracts and method learning. Report negative results and uncertainty.

## 18. MVP conformance tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Register candidate without evidence | Candidate remains unqualified |
| T02 | Contract with uncovered mandatory obligation | Adapter reports residual and blocks activation |
| T03 | Valid contract-to-FIU conversion | Traceable obligation coverage |
| T04 | Qualified method without authorization | Execution denied |
| T05 | Local compatible handshake optimization | Existing public semantics preserved |
| T06 | Shared extension without peer acceptance | Extension not activated |
| T07 | Unknown required extension | Safe rejection |
| T08 | Stale partner profile | Affected mapping requalified |
| T09 | Changed unrelated dependency | Unaffected assets preserved when validity established |
| T10 | Inherited method outside applicability | Qualification required |
| T11 | Candidate changes commitment | Contract revision required |
| T12 | Duplicate execution request | No unintended duplicate side effect |
| T13 | Failed verification | Failure retained; no automatic promotion |
| T14 | Rollback with invalid old dependency | Unsafe restoration blocked |
| T15 | Candidate attempts permission expansion | Denied and recorded |
| T16 | Repeated-task cost comparison | Total cost and quality reported against baseline |

All tests are proposed and have not been executed. A first implementation may use deterministic units, an in-memory registry and synthetic tasks before integrating LLM-based method proposal.

## 19. Research responsibility and open residuals

BUSI owns the common interface and the separation of intelligence responsibilities. RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP) owns detailed protocol qualification, message compatibility and extension engineering. RP-004 owns specialized cooperation method generation and contract-to-method adaptation. RP-007 owns collective learning and inheritance experiments. These latter relay directions are planned research, not completed implementations.

Open questions include automatic residual localization, compositional qualification, uncertainty-aware method selection, multi-party extension governance, cross-partner transfer, long-horizon maintenance economics and safe retirement of obsolete methods. H07 and H08 address protocol and cooperation method learning; H09 addresses retained collective intelligence production. Their empirical validity remains open.

## 20. Related repository assets

- [SPEC-001 — Interaction Primitives and Protocol Lifecycle](SPEC-001-Interaction-Primitives-and-Protocol-Lifecycle.md)
- [SPEC-002 — Digital Handshaking and Partner Profile](SPEC-002-Digital-Handshaking-and-Partner-Profile.md)
- [SPEC-003 — Structural Cooperation Contract](SPEC-003-Structural-Cooperation-Contract.md)
- [BUSI-008 — From Structural Contracts to Growing Cooperation](../papers/BUSI-008-From-Structural-Contracts-to-Growing-Cooperation.md)
- [BUSI-009 — Growing Interaction Protocol Intelligence](../papers/BUSI-009-Growing-Interaction-Protocol-Intelligence.md)
- [BUSI-010 — From Collective Intelligence to Collective Learning](../papers/BUSI-010-From-Collective-Intelligence-to-Collective-Learning.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Relative links target the planned repository layout and require release-time verification.

> A growing intelligence society must be able to improve its methods of interaction and cooperation without losing the shared semantics, evidence requirements and governance boundaries that make those methods usable.
