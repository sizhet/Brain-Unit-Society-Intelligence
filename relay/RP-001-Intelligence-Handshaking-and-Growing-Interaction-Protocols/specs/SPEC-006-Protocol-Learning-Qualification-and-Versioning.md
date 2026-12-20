# SPEC-006 — Protocol Learning, Qualification and Versioning

**Intelligence Handshaking and Growing Interaction Protocols (IHGIP)**  
Parent research: Brain Unit Society Intelligence (BUSI), Relay Piece RP-001  
Author: Sizhe Tan | Research date: 2026-12-19 | Version: v0.1.0  
Status: Candidate engineering specification | Evidence: EV0–EV1

## 1. Purpose and scope

This specification defines candidate interfaces for learning, qualifying, retaining, deploying, revising and retiring interaction methods among independently growing Brain Units (BUs). It operationalizes IHGIP-007 without requiring changes to the professional intelligence of the participating units. Its object of learning is the method of interaction, rather than merely the content exchanged during interaction.

A protocol implementation may learn how to select disclosure profiles, reuse directional mappings, organize calls, resolve negotiation residuals and recover from invalidated dependencies. Such learning must preserve the meaning of public primitives, the responsibilities established by contracts and the authority boundaries of participants.

The terms MUST, SHOULD and MAY describe proposed conformance requirements for this research profile, not an adopted industry standard. No implementation or empirical superiority is asserted.

## 2. Engineering invariants

1. Generation MUST NOT imply qualification.
2. Qualification MUST NOT imply deployment authorization.
3. Local learning MUST preserve externally observable obligations and public primitive semantics.
4. Shared semantic changes MUST require confirmation from every affected participant or an explicitly authorized governance mechanism.
5. A method MUST identify its applicable context, dependencies and evidence.
6. Reuse MUST check current validity and authorization, not merely historical success.
7. Method revision MUST NOT silently revise a cooperation contract.
8. Learning MUST respect disclosure, retention and inheritance permissions.
9. Deployment MUST preserve an auditable version history and a bounded recovery path.
10. Economic improvement MUST be evaluated at comparable task quality, including learning, maintenance and recovery costs.

## 3. Three scopes of protocol evolution

| Scope | Examples | Qualification and deployment boundary |
|---|---|---|
| Stable Public Protocol Skeleton | Primitive semantics, envelope interpretation, commitment and authorization rules | Explicit protocol governance and compatibility review |
| Qualified Shared Extensions | Negotiated profiles, shared adapters, composite interaction conventions | Joint qualification and version-specific confirmation by affected parties |
| Learnable Local Interaction Methods | Profile selection, caller-side mapping, search ordering, local reuse and recovery | Local qualification and authorization within unchanged shared semantics |

The public skeleton includes the sixteen primitives defined by SPEC-001: GREET, INTRODUCE, INQUIRE, DISCLOSE, CALL, ECHO, PROPOSE, COUNTER, ACCEPT, DECLINE, COMMIT, CONTRACT, VERIFY, REVISE, WITHDRAW and LEARN. Composite methods are not automatically new public primitives. A local method that changes a peer's expected message interpretation must be reclassified as a shared extension.

The three scopes are logical responsibilities rather than mandatory physical services. An implementation may colocate their registries, provided their permissions and version histories remain distinguishable.

![Stable protocol skeleton and learnable extensions](../figures/Fig-008-Stable-Protocol-Skeleton-and-Learnable-Extensions.png)

## 4. Learning objects and experience records

Three learning domains should remain distinguishable: professional problem-solving methods, interaction methods and cooperation methods. The latter two can use common learning infrastructure, but their qualification criteria differ. An efficient handshake does not prove that a numerical algorithm is correct, and a correct numerical result does not establish that the handshake is economical.

An interaction experience record SHOULD contain an episode identifier, participants or authorized pseudonyms, protocol and method versions, relevant perspective and profile references, context, observable actions, outcome evidence, resource measurements, typed residuals and retention policy. Raw messages need not be retained when a permitted derived record is sufficient. Confidential payloads and credentials MUST NOT be copied into reusable methods merely because they appeared in a successful episode.

A successful episode supplies conditional evidence, not universal permission or proof of generalization. Negative episodes and rejected proposals should be retained where permitted, because they can reveal boundaries that successful traces conceal.

## 5. Residual registry and learning triggers

| Candidate residual | Candidate learning response |
|---|---|
| REPEATED_INQUIRY | Reuse qualified partner knowledge or compress redundant inquiries |
| REDUNDANT_DISCLOSURE | Select a smaller sufficient disclosure profile |
| SEMANTIC_MISMATCH | Generate or revise directional perspective mappings |
| STALE_DEPENDENCY | Invalidate affected assets and requalify locally |
| FAILED_CALLING_PATH | Search alternative qualified calling paths |
| NEGOTIATION_AMBIGUITY | Improve proposal structure or clarification methods |
| MISSING_VERIFICATION_PATH | Add an independent verification step |
| RESOURCE_LIMIT | Reorder, bound or terminate interaction |
| COMPATIBILITY_CONFLICT | Negotiate a supported version or reject the extension |
| AUTHORIZATION_GAP | Obtain explicit authorization or decline action |

These codes describe learning triggers and do not replace the source residuals defined by SPEC-001 through SPEC-005. Implementations should preserve original code, source object, evidence and affected dependency references. An authorization gap is not a target for bypass optimization. A candidate method must resolve it through permitted action or preserve the refusal.

## 6. Candidate interaction method record

The following JSON is illustrative, not a qualified registry entry. Empty evidence and authorization references intentionally prevent deployment.

```json
{
  "method_id": "IHGIP-IM-001",
  "version": "0.1.0",
  "parent_method_refs": [],
  "scope": "local",
  "owner": "BU-A",
  "status": "candidate",
  "purpose": "reuse-qualified-pattern-search-profile",
  "protocol_version": "0.1.0",
  "applicability": {
    "partner": "BU-B",
    "perspective": "pattern-occurrence-search",
    "required_profile_level": "P2",
    "profile_version": "1.0.0"
  },
  "dependencies": ["profile:BU-B:1.0.0", "mapping:AB:1.0.0"],
  "steps": ["check-validity", "INQUIRE-if-needed", "VERIFY", "CALL-if-authorized"],
  "fallback_method_ref": "baseline-full-handshake:1.0.0",
  "qualification": {"status": "pending", "evidence_refs": []},
  "authorization_refs": [],
  "limits": {"max_remote_calls": 4, "max_recursion_depth": 1},
  "retention_policy_ref": "policy:interaction-learning:1.0.0"
}
```

The local steps are orchestration operations, not additions to the public primitive registry. Each emitted message MUST conform to SPEC-001. Conditional steps require explicit predicates in an executable implementation. The method registry MUST bind the method to an immutable content digest or equivalent version identity, and MUST NOT overwrite a qualified version in place.

## 7. Residual-driven learning and qualification procedure

![Growing interaction protocol learning](../figures/Fig-007-Growing-Interaction-Protocol-Learning.png)

The proposed loop is experience collection, residual localization, candidate generation, comparative qualification, authorized deployment, execution verification and conditional retention. Method generation, execution and verification are distinct responsibilities, following Method Evolution and Transfer (MET).

```text
learn(experience, registry, context):
    require permitted_learning(experience, context)
    residuals = localize_residuals(experience)
    candidates = propose_methods(residuals, registry, context)
    for candidate in bounded(candidates, context.learning_budget):
        register_immutable_candidate(candidate)
        evidence = independent_qualification(candidate, context)
        if not evidence.passes_required_gates:
            record_rejection(candidate, evidence)
            continue
        retain_qualified(candidate, evidence)
        if deployment_authorized(candidate, context):
            deploy_with_monitoring(candidate)
    return qualified_assets_and_unresolved_residuals
```

Qualification SHOULD test semantic preservation, applicable context, dependency validity, responsibility coverage, resource bounds, security and privacy, interoperability, recovery and comparative task quality. Deterministic conformance tests precede controlled comparative trials. A candidate failing a hard constraint cannot compensate with a higher efficiency score.

For the MVP, the verifier should be a separate deterministic function or independently configured service rather than the same unexamined generation judgment. Independence is a responsibility boundary; it need not imply a separate physical machine.

## 8. Method lifecycle and registry operations

| State | Meaning |
|---|---|
| Candidate | Generated but not qualified |
| Evaluating | Under bounded qualification |
| Qualified | Evidence supports conditional fitness |
| Active | Authorized for a defined deployment scope |
| Suspended | Temporarily unavailable for reuse |
| Invalidated | Required qualification conditions no longer hold |
| Retired | Removed from future selection, history preserved |
| Rejected | Failed qualification for the evaluated context |

Registry operations include propose, qualify, authorize, activate, select, verify, suspend, invalidate, rollback and retire. These are service operations rather than new message primitives. Every transition records the actor, target version, previous state, reason and relevant evidence. An active method can remain qualified for one context while suspended for another; deployment state should therefore be scoped separately from qualification records.

## 9. Versioning and compatibility

Protocol version, shared extension version, local method version, profile version, mapping version and contract version are distinct. A change in one does not automatically invalidate every other asset. The MVP may use semantic version labels, but labels alone cannot establish semantic compatibility.

A compatibility record SHOULD identify source and target versions, supported primitive and payload semantics, applicable participants, test evidence, limitations and expiration. Unknown compatibility MUST be treated as unresolved, not as compatible. Breaking changes require a new explicit agreement or a qualified adapter; neither party may unilaterally reinterpret an existing commitment.

In-flight conversations and execution instances SHOULD pin their method and protocol versions. Migration requires explicit validation of pending obligations and state. New interactions may select newer qualified versions without rewriting historical evidence.

Shared extensions require a version-specific proposal and confirmation from affected participants. Acceptance of an extension is not authorization for unrelated data access or execution. If confirmation fails, the system may fall back to a supported public skeleton or terminate the attempted interaction.

## 10. Conditional inheritance, MTE and rollback

Minimal Threshold Evolution (MTE) motivates small, controlled method variations: replace a profile selection rule, change a calling order or substitute a qualified mapping while preserving the remaining method skeleton. It is distinct from MET. A small change is a candidate for economical validation, not proof of safety.

A reverse dependency index can map profile, mapping, contract, primitive and verification versions to dependent methods and active instances. When a dependency changes, mark affected qualification scopes stale, traverse dependent records and requalify the impacted portion. Inherit unaffected evidence only where its original conditions still hold. Unknown impact requires conservative suspension or broader validation.

Rollback selects a previously qualified version only after checking current compatibility, validity and authority. Rollback does not undo external effects, erase commitments or restore expired permissions. Where effects cannot be reversed, invoke an authorized compensation or recovery procedure and retain unresolved obligations. A failed recovery must be escalated rather than concealed by a successful registry update.

## 11. Bottom-up example: repeated market-pattern research cooperation

BU-A coordinates research, BU-B supplies pattern occurrence search, and BU-C independently validates results. The professional search interface may expose VIP sequence search, triggering-anchor framing and fine matching from MCPMA-2027. This example evaluates interaction methods, not the financial predictive validity of those algorithms.

Initially A requests a P2 qualified capability profile and P3 problem-specific semantics from B. It discovers an index convention mismatch and qualifies a directional mapping. After repeated verified episodes, A proposes a local method that checks cached profile and mapping versions before requesting only missing information. B's public interface and C's verification obligations remain unchanged.

If B changes its index convention, the reverse dependency index marks the mapping and dependent method scope stale. A falls back to a fresh handshake, generates a candidate mapping, and obtains new evidence before reuse. If C becomes unavailable, A must not silently substitute self-validation for independent validation required by the contract. It must localize an authorized replacement or renegotiate the responsibility.

This example illustrates a candidate intelligence increment in the relationship and interaction method while holding individual professional capabilities fixed. No episodes have been executed for this specification.

## 12. Computational economy and comparative evaluation

Let B be the per-episode cost of a strong non-learning baseline, F the initial learning and qualification cost, R the recurring cost of a retained method, and U(N) its cumulative maintenance and recovery cost over N episodes. Reuse is economical only if:

```text
F + N * R + U(N) < N * B
```

For an illustrative F=30, B=12, R=7 and U(N)=N, strict savings begin at episode eight. These are hypothetical cost units, not measured results. The comparison must include both caller and responder costs, verification, failed attempts, disclosure overhead and task-quality differences. A one-off task or rapidly changing partner may favor the baseline.

Use the IHGIP cumulative experimental conditions E0 fixed API/simple query; E1 standardized capability discovery and task interaction; E2 progressive handshaking and structural contracts; E3 persistent partner intelligence; E4 qualified protocol method learning. Keep base models, task distribution, professional tools and evaluation criteria fixed. Compare E4 with E3 to isolate incremental protocol learning; add ablations for mapping reuse, profile selection and local invalidation. Include an optimized caching baseline, held-out episodes and partner-interface perturbations. Report quality, total cost, interaction rounds, wrong calls, recovery time, qualification overhead and compatibility failures. H5–H7 remain hypotheses, not results.

## 13. Candidate conformance tests

| ID | Test condition | Required outcome |
|---|---|---|
| T01 | Generate candidate | Not active |
| T02 | Missing qualification evidence | Reject activation |
| T03 | Qualified but unauthorized | No deployment |
| T04 | Local method preserves public semantics | Eligible for qualification |
| T05 | Local method changes peer semantics | Reclassify or reject |
| T06 | Shared extension lacks confirmation | No shared activation |
| T07 | Unsupported protocol version | Fallback or reject |
| T08 | Unknown compatibility | No assumed compatibility |
| T09 | Expired profile | Suspend affected reuse |
| T10 | Changed mapping dependency | Local requalification |
| T11 | Unrelated profile change | Conditional evidence inheritance |
| T12 | Missing retention permission | Do not retain protected content |
| T13 | Duplicate LEARN message | No duplicate registry effect |
| T14 | Concurrent candidate revisions | Preserve distinct lineage or report conflict |
| T15 | In-flight version change | Pin or explicitly migrate |
| T16 | Failed hard constraint | Reject despite efficiency gain |
| T17 | Recursion budget exhausted | Bounded termination |
| T18 | Contract obligation silently removed | Reject method revision |
| T19 | Verification independence lost | Block affected execution |
| T20 | Rollback target invalid | Reject rollback and recover |
| T21 | Irreversible external effect | Record and invoke authorized recovery |
| T22 | Candidate underperforms baseline | Do not claim economic improvement |
| T23 | Partner capability perturbation | Detect and requalify affected scope |
| T24 | Retired method requested | Reject new selection, preserve history |

All tests are proposed. Passing a finite test suite would establish limited conformance evidence, not general safety or universal superiority.

## 14. Dependencies and open research residuals

This specification depends on [SPEC-001](SPEC-001-Interaction-Primitives-and-Message-Envelope.md), [SPEC-002](SPEC-002-Progressive-Digital-Handshaking-Profile.md), [SPEC-003](SPEC-003-Interaction-Lifecycle-and-State-Transitions.md), [SPEC-004](SPEC-004-Negotiation-and-Cooperation-Contract.md) and [SPEC-005](SPEC-005-Contract-to-FIU-and-Calling-Path-Adapter.md). Its theoretical foundation is [IHGIP-007](../papers/IHGIP-007-Growing-Interaction-Protocol-Intelligence.md). The planned repeated cooperation laboratory is [EX-004](../examples/EX-004-Growing-Protocol-and-Partner-Intelligence-Lab.md).

NCII supplies candidate conditional inheritance mechanisms; SISL supplies secondary structures for dependency localization; DSMEI supplies cross-system perspective interaction; FIU supplies composite method representation and lineage; EFI supplies the open-ended evolution research direction. These are proposed research interfaces rather than demonstrated interoperability.

Open residuals include automatic discovery of useful interaction abstractions, transfer across partners, semantic equivalence testing, multi-party extension governance, adversarial experience contamination, forgetting policies, long-run economic thresholds and emergent protocol standardization. The initial MVP deliberately uses bounded deterministic method selection and explicit approvals. Autonomous shared protocol evolution remains outside its initial deployment scope.

## 15. Closing engineering principle

Stable shared semantics should enable independently growing interaction intelligence, not prevent it. The engineering objective is not merely to execute a protocol more quickly, but to produce reusable, qualified intelligence about how intelligences interact. Each retained improvement must preserve evidence, responsibility, compatibility and authority boundaries. In this way, interaction experience may become a substrate for collective learning without requiring uncontrolled changes to the shared protocol.

---
Research status: EV0–EV1. No implementation, conformance execution, benchmark result or external standard compliance is claimed. Figure references and planned companion assets require final repository release checking.
