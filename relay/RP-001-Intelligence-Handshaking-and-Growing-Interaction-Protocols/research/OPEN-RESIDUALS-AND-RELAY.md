# Open Residuals and Relay

## Intelligence Handshaking and Growing Interaction Protocols (IHGIP)

**Parent research:** Brain Unit Society Intelligence (BUSI)  
**Research asset:** RP-001 / Research  
**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** v0.1.0  
**Status:** Open research agenda; EV0–EV1

## 1. Purpose and research boundary

IHGIP proposes that interaction protocols, directional partner knowledge, and cooperation methods can become explicit intelligence objects. Its initial architecture separates communication, progressive handshaking, cooperation localization, negotiation, structural contracts, execution, verification, and learning. The present document records what remains unresolved rather than treating the architecture as a completed system.

An open residual is a discrepancy between a desired intelligence capability and the capability currently specified, qualified, or supported by evidence. It may be conceptual, structural, methodological, or empirical. A missing implementation is not necessarily a theoretical contradiction; conversely, a successful implementation does not settle a comparative research claim.

The purpose of the residual registry is to make unfinished research discoverable, independently approachable, and suitable for conditional inheritance. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), and the [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md).

## 2. Residual registry

All identifiers below are local to IHGIP. They do not replace the parent BUSI residual identifiers. Priority A denotes a foundational qualification dependency; B denotes a comparative or extension question; C denotes a longer-horizon exploration. Priorities are proposed, context-dependent, and distinct from disclosure levels P0–P5.

| ID | Open residual | Priority | Initial milestone |
|---|---|---|---|
| OR-001 | Primitive minimality, completeness and composition | A | M1 |
| OR-002 | Dynamic discovery, profile truth and trust | A | M1, M4 |
| OR-003 | Multi-party and concurrent negotiation | B | M2 |
| OR-004 | Contract generation, revision and conflict | A | M2 |
| OR-005 | Contract-to-execution transformation | A | M3 |
| OR-006 | Local protocol learning and cross-partner transfer | B | M4–M6 |
| OR-007 | Adversarial interaction, permission and governance | A | M0–M6 |
| OR-008 | Autonomous protocol emergence and open evolution | C | M6 and beyond |

## 3. OR-001 — Primitive adequacy and composition

**Existing foundation.** IHGIP-002 and SPEC-001 propose sixteen interaction primitives in six families. SPEC-003 separates conversation state from the state of commitments, contracts, methods, and execution instances.

**Unresolved questions.** Are the primitives sufficient for the intended interaction class? Which primitives are irreducible, and which are convenient compositions? Can asynchronous and recursive conversations be represented without ambiguous state transitions? Can a composite interaction preserve the observable obligations of its expanded sequence?

**Candidate research.** Define a bounded trace language, typed preconditions, effects, and observation equivalence. Enumerate small traces and search for unreachable states, ambiguous effects, deadlocks, and redundant primitives. Compare the resulting semantics with established communicative acts and interaction patterns. The FIPA Contract Net specification already provides a concrete negotiation protocol with proposal, selection, and result-reporting semantics; it is a useful comparison, not a claim of novelty for negotiation itself ([FIPA specification, archived copy](https://www.eecis.udel.edu/~decker/courses/886f04/pubs/FIPA-ips.pdf#page=27)).

**Qualification target.** A versioned primitive registry, executable transition tests, and documented counterexamples. Demonstrate equivalence only within a stated observation model. A shorter trace must not silently remove a required authorization, commitment, or verification.

**Relay interface.** IHGIP-002, SPEC-001, SPEC-003, EX-001; C01 and H7. Retain primary ownership in RP-001.

## 4. OR-002 — Dynamic discovery, profile truth and trust

**Existing foundation.** Progressive disclosure P0–P5, caller-side perspective mapping, and directional partner intelligence separate what a partner declares from what another unit has qualified through evidence.

**Unresolved questions.** How can a caller discover useful capabilities that are not advertised in its vocabulary? How should contradictory, incomplete, expired, or misleading profiles be represented? When is a previously qualified mapping reusable? How can discovery remain economical without excluding unfamiliar but complementary partners?

**Candidate research.** Develop a typed profile dependency graph, evidence provenance, selective challenge tests, and a protected candidate frontier. Compare full disclosure, cached discovery, progressive disclosure, and shared mapping services. Measure caller, responder, and total cost separately. Inject capability revisions, changed index conventions, revoked permissions, and inconsistent declarations. Preserve uncertainty instead of interpreting missing information as a negative capability assertion.

**Qualification target.** Detect stale dependencies before affected execution, retain unaffected evidence where justified, and demonstrate bounded requalification. Measure false acceptance and false rejection against known fixtures. Authentication establishes provenance, not truth; a qualified capability does not imply authorization to use it.

**Relay interface.** IHGIP-003/004, SPEC-002, EX-001/004; H1–H3 and H5. Coordinate with future BUSI RP-004 Partner Intelligence Learning and RP-005 Collective Power Localization.

## 5. OR-003 — Multi-party and concurrent negotiation

**Existing foundation.** IHGIP-005 and SPEC-004 distinguish proposals, counterproposals, acceptance, commitment, and structural contracts. The initial laboratory assumes bounded participants and explicit agreement from necessary parties.

**Unresolved questions.** How should partial agreements compose? What happens when two concurrent negotiations reserve the same resource? Can a group renegotiate locally without invalidating every unaffected commitment? How should timeout, withdrawal, deadlock, and competing proposals interact?

**Candidate research.** Introduce version-bound proposal branches, reservation records, conflict detection, and explicit decision policies. Begin with three participants and a single shared resource. Enumerate message reorderings and duplicates, then compare sequential negotiation, parallel negotiation, and Contract Net allocation. Explore group-level negotiation only after bilateral invariants are stable.

**Qualification target.** No commitment may silently attach to a superseded proposal. No resource may be allocated beyond its authorized capacity. A terminated conversation must not be confused with successful cooperation. Report unresolved conflicts and bounded termination behavior, including cases in which no agreement is possible.

**Relay interface.** SPEC-003/004, EX-002/003; H3 and H4. Future BUSI RP-006 owns broader cooperation-method and contract research.

## 6. OR-004 — Contract generation, revision and conflict

**Existing foundation.** A structural cooperation contract records participants, objectives, qualified perspectives, obligations, resources, verification, commitments, exceptions, learning policy, qualification, identity, and lifecycle. The obligation graph exposes responsibility dependencies.

**Unresolved questions.** Can a contract generator identify missing obligations rather than merely restate a request? How should contradictory requirements, uncertain deliverables, or incompatible verification criteria be localized? Which contract revisions permit conditional inheritance of prior evidence and which require renewed consent?

**Candidate research.** Build a constraint-based draft generator with explicit residual outputs. Use EX-002 budget conflicts and EX-003 independent validation obligations as fixtures. Inject missing owners, cyclic dependencies, impossible deadlines, incompatible output semantics, and stale commitments. Compare generated contracts with optimized fixed workflow specifications and manually authored contracts.

**Qualification target.** Every mandatory obligation has an owner, deliverable, dependency and verification rule. Necessary participants explicitly confirm the applicable revision. Unresolved constraints block qualification rather than being hidden by fluent contract language. Technical contracts are not automatically legally enforceable agreements.

**Relay interface.** IHGIP-005, SPEC-004, EX-002/003; C05 and H4. Coordinate with RP-006 and future RP-008 Intelligence Society Governance.

## 7. OR-005 — Contract-to-execution transformation

**Existing foundation.** IHGIP-006 and SPEC-005 distinguish a structural contract, candidate cooperation method, execution instance, verification record, and reusable method asset. The proposed adapter composes FIUs and calling paths from obligations.

**Unresolved questions.** Can method generation reliably cover all obligations under resource, interface, and authorization constraints? Can local replacement preserve the semantics of an existing contract? How should partial completion and irreversible external effects be handled? How can an independent verifier establish that a generated method actually satisfies the contract?

**Candidate research.** Start with finite directed acyclic obligation graphs and deterministic professional services. Enumerate candidate FIU compositions and test coverage, dependency consistency, resource bounds, and verification paths. Preserve typed residuals such as UNCOVERED_OBLIGATION, INCOMPATIBLE_INTERFACE, RESOURCE_CONFLICT, MISSING_VERIFICATION_PATH, and AUTHORIZATION_GAP. Expand later to conditional branches and bounded recursion. Compare with workflow compilation and established orchestration methods.

**Qualification target.** A generated method must be independently qualified and separately authorized before execution. A substitute specialist must satisfy the affected obligation and interface conditions; prior commitments do not automatically transfer. Rollback of a method version cannot undo an external effect. Recovery may require a separately authorized compensating action.

**Relay interface.** SPEC-005, EX-003; C07 and H4. Connect MET (Method Evolution and Transfer), FIU lineage, and future RP-006.

## 8. OR-006 — Local protocol learning and cross-partner transfer

**Existing foundation.** IHGIP-007 and SPEC-006 separate the stable public protocol skeleton, qualified shared extensions, and learnable local interaction methods. EX-004 proposes longitudinal comparison with fixed individual base intelligence.

**Unresolved questions.** Which observed residuals justify generating a new method? How can the system distinguish useful specialization from overfitting to one partner? When does maintenance cost exceed reuse benefit? Can a method learned with one partner transfer to another without inheriting unsupported assumptions?

**Candidate research.** Maintain a versioned candidate-method registry and replayable interaction evidence. Generate bounded variants for redundant inquiries, unnecessary disclosure, mapping failures, and repeated negotiation. Compare against version-aware caching, adaptive orchestration, and learned coordination policies. Test on held-out partners and changed capabilities. Use independent ablations for partner memory, interaction learning, and cooperation learning.

**Qualification target.** Preserve task quality, authorization, shared semantics, and recovery capability. Record setup, learning, qualification, maintenance and failure costs. Retain only methods whose evidence supports the stated context; suspend invalid dependencies. Cross-partner transfer requires fresh qualification of partner-specific assumptions.

**Relay interface.** SPEC-006, EX-004; H5–H7. Connect NCII conditional inheritance, MET, FIU, and MTE (Minimal Threshold Evolution). MTE is distinct from MET.

## 9. OR-007 — Adversarial interaction, permission and governance

**Existing foundation.** The specifications distinguish acceptance, commitment, qualification and authorization. Profiles and received messages are evidence candidates, not trusted instructions.

**Unresolved questions.** How can cooperating units resist fabricated evidence, deceptive capability claims, unauthorized delegation, and false consensus? Who may approve shared protocol changes? How can privacy, accountability, and withdrawal be maintained across recursive cooperation structures?

**Candidate research.** Establish a sandbox with synthetic identities and data, explicit capability grants, least-privilege access, audit records, and revocation. Test replayed messages, forged provenance, conflicting authority, malicious payloads, and unauthorized disclosure. Include an independent governance decision point. Separate operational method learning from changes to shared authority and policy.

**Qualification target.** Unauthorized actions and disclosures are blocked; evidence provenance and responsibility remain traceable; revocation invalidates affected future actions. No learned method may enlarge its own permissions. A failure to establish authority must produce a safe stop or a request for explicit approval. Security tests are mandatory throughout M0–M6, not a final optional extension.

**Relay interface.** All specifications and examples; cross-cutting prerequisite for H1–H7. Coordinate with future RP-008. Broader adversarial robustness remains unproven.

## 10. OR-008 — Autonomous protocol emergence and open evolution

**Existing foundation.** The architecture permits qualified local method growth and jointly approved shared extensions. DSMEI motivates investigation of interaction-driven language emergence; EFI motivates open-ended intelligence evolution.

**Unresolved questions.** Can repeated cooperation generate useful new interaction conventions without centrally prescribing every convention? Can independently evolving communities establish shared meaning? What limits prevent protocol fragmentation, uncontrolled proliferation, or loss of accountability?

**Candidate research.** Begin with bounded synthetic symbol systems and independently specified tasks. Allow local proposals for new composite interaction methods, compare against fixed and extensible protocols, and require bilateral semantic tests before shared deployment. Measure communication cost, transfer to unfamiliar partners, compatibility, and method proliferation. Later study whether new conventions support genuinely new cooperation structures rather than merely compressing old traces.

**Qualification target.** Demonstrate reproducible, context-bound improvements with explicit semantic and governance constraints. Preserve fallback to the stable skeleton. Distinguish learned compression, shared convention formation, and emergence of new functional capabilities. No experiment here establishes the historical origin of human language or inevitable open-ended AI evolution.

**Relay interface.** IHGIP-007/008, SPEC-006, EX-004; H6/H7 and BUSI collective-learning research. Coordinate with DSMEI, EFI and future RP-009.

## 11. Residual dependencies and research scheduling

OR-001 provides the transition semantics needed by OR-003 and OR-004. OR-002 supplies qualified capability and mapping evidence for OR-004 and OR-005. OR-004 supplies the responsibility structure that OR-005 must cover. OR-006 depends on observable interaction and execution evidence from earlier mechanisms. OR-008 builds on qualified extension and transfer experiments. OR-007 constrains every branch.

These are logical dependencies, not a mandatory serial project schedule. Independent teams may build profile tests, negotiation models, and method adapters concurrently against versioned interfaces. Integration requires explicit compatibility evidence. A negative result in one branch should invalidate only dependent claims and artifacts unless a wider contradiction is established.

## 12. Machine-readable residual and relay records

The following illustrative record is a research-management proposal, not a deployed schema.

```json
{
  "residual_id": "IHGIP-OR-006",
  "record_version": "0.1.0",
  "status": "open",
  "priority": "B",
  "primary_home": "BUSI/relay/RP-001",
  "hypothesis_refs": ["IHGIP:H5", "IHGIP:H6", "IHGIP:H7"],
  "dependency_refs": ["IHGIP-OR-002", "IHGIP-OR-005"],
  "cross_relay_refs": ["BUSI:RP-004", "BUSI:RP-006"],
  "candidate_experiment": "EX-004",
  "evidence_level": "EV1",
  "observed_results": null,
  "qualification_status": "not_evaluated",
  "owner": null,
  "resolution_evidence_refs": [],
  "limitations": ["No experiment executed"]
}
```

Suggested lifecycle: Open → Scoped → Investigating → Candidate Resolution → Independently Reviewed → Resolved within Scope. Deferred, Contradicted, and Reopened are also valid outcomes. Closure requires evidence, a stated scope, remaining limitations, and a review record. A failed candidate resolution must remain discoverable.

## 13. Open relay and independent research qualification

Use one primary research home and multiple qualified research links. RP-001 remains the primary home of protocol-specific questions. BUSI RP-002 (BME-GMI) and RP-003 (CLCC-GBL) are included complementary research links for reciprocal discovery and story-and-rules society applications. Future BUSI RP-004 through RP-010 are coordination destinations, not completed assets. IHGIP retains primary ownership of its eight protocol-specific residual families; their identifiers and local hypotheses are distinct from those of the BUSI core and other relays. A contribution may begin as a small fixture, counterexample, adapter, or experiment report without requiring a new DOI repository.

The proposed research organization has three levels: L1 Research Seed DOI, L2 Research Relay Piece, and L3 Independent Research DOI. These are research-asset levels, not the L0–L7 logical protocol architecture. Promotion to an independent DOI should require a distinct research question, coherent scope, traceable dependencies, sufficient standalone documentation, and explicit evidence boundaries. Promotion is not itself empirical qualification.

Contributors should identify the residual, baseline, fixture, implementation revision, observed result, uncertainty, and limitations. Preserve negative findings and competing methods. Do not silently overwrite earlier evidence or duplicate ownership across repositories. Shared improvements require review and versioned integration.

## 14. Evidence and release boundary

The initial release contains proposals, specifications, and candidate experiments. No conformance or comparative experiment is asserted to have been executed. EV2 requires reproducible deterministic conformance evidence; EV3 requires controlled comparison; EV4 requires independent replication or transfer; EV5 requires sustained operational evidence. Evidence is assigned to scoped claims, not automatically to an entire repository.

A useful relay contribution can disprove a claim, expose an interface defect, or identify a simpler superior method. Research progress is not measured solely by the number of residuals closed. It also includes improved localization of uncertainty, stronger baselines, and more precise boundaries of applicability.

## 15. Closing principle

> An open residual is not merely an unsolved problem. It can become a structured seed for future intelligence growth.

The long-term objective is a research organization in which independently developed intelligence pieces can be discovered, qualified, composed, challenged, and conditionally inherited. Focused Core, Distributed Research, Open Relay, and Collective Learning provide the organizational direction. Whether the proposed mechanisms deliver reliable and economical growing cooperation remains an open empirical question.
