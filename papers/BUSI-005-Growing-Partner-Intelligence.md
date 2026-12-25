# BUSI-005 — Growing Partner Intelligence

*From Knowing Other Intelligence Units to Learning How to Cooperate with Them*

**Research series:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0  
**Research date:** 2026-12-19  
**Status:** Research proposal and candidate architecture; experimental validation pending.

## Abstract

A society of intelligence units cannot be characterized adequately by the capabilities of its members alone. Its members must also discover, interpret, qualify, and effectively invoke one another's capabilities. This paper proposes Growing Partner Intelligence (GPI) as an explicit research object: the directional, evidence-conditioned, reusable intelligence that one Brain Unit develops about another and about the conditions under which their interaction can succeed. Digital handshaking provides initial evidence; cross-system Perspective Mapping converts that evidence into usable calling methods; repeated cooperation supplies observations, counterexamples, and opportunities for method learning. Partner intelligence is neither a static capability directory nor a universal trust score. It includes conditional capability knowledge, mapping methods, interaction history, uncertainty, and qualified cooperation experience. We propose a directional relationship structure, an incremental learning loop, qualification and inheritance rules, and an experimental design that holds individual model capabilities fixed while varying relational learning. The central hypothesis is that reusable partner intelligence can improve collective problem-solving capacity and reduce repeated interaction costs under identifiable conditions. These benefits are not assumed: stale profiles, negative transfer, coordination overhead, and correlated errors may reverse them.

**Keywords:** Brain Unit Society, partner intelligence, digital handshaking, perspective mapping, Mountain-Echo, method learning, weak-evidence inheritance, collective power.

## 1. Research motivation

A Brain Unit may possess substantial domain intelligence without knowing which other units can complement it. A directory can identify potential partners, but knowing that a partner exists is different from knowing how to formulate an appropriate call, interpret its response, recognize its limitations, and combine its contribution with other intelligence.

Human professional cooperation illustrates this distinction. Two specialists may initially require extensive explanation and negotiation. Through repeated work, each can acquire a better understanding of the other's vocabulary, preferred representations, reliable methods, and limitations. Familiarity may reduce coordination cost, but it may also produce unjustified confidence. Human society is a reference architecture, not a limiting architecture or proof of the proposed mechanism.

BUSI treats this relational capability as an independent research responsibility. The goal is not to anthropomorphize digital units but to make their knowledge of one another explicit, testable, and reusable.

> Knowing another intelligence unit is itself a potential form of intelligence. Learning how to use that knowledge is a potential form of method learning.

## 2. Position within BUSI

BUSI distinguishes individual, partner, cooperation, and organization intelligence. Individual intelligence concerns what a unit can accomplish. Partner intelligence concerns what one unit knows about another and how it can interact with that unit. Cooperation intelligence concerns methods for accomplishing shared objectives. Organization intelligence concerns the allocation and evolution of roles, responsibilities, and collective structures.

These categories are logical responsibilities rather than mutually exclusive physical modules. A learned calling adapter may reside within the caller, a shared service, or a qualified external registry. Its ownership, authorization, and evidence dependencies must nevertheless remain explicit.

In the candidate G0–G6 progression, G2 represents Growing Partner Intelligence, following G0 Simple Query and G1 Qualified Intelligence Interaction. It can support G3 Collective Power, G4 Growing Cooperation Intelligence, G5 Growing Organization Intelligence, and G6 Brain Unit Society Intelligence. These are capability distinctions, not mandatory chronological stages.

![Progressive handshaking and partner intelligence](../figures/Fig-004-Progressive-Handshaking-and-Partner-Intelligence.png)

*Figure 4. Candidate relationship between progressive handshaking, caller-side mapping, and directional partner intelligence. The figure is an architectural illustration, not empirical evidence.*

## 3. Definition and boundaries

Let A and B denote Brain Units. Define K(A→B | c,t) as the partner intelligence available to A concerning B under context c at time t. Context includes task type, permitted resources, relevant perspectives, interface versions, and applicable constraints.

K(A→B) is generally different from K(B→A). A may know B's pattern-search interface while B knows A's research objectives and evidence requirements. Neither relationship implies the other, and neither implies permission to act.

Partner intelligence has several distinguishable components:

| Component | Research responsibility |
|---|---|
| Identity and provenance | Identify the unit and the origin of its claims |
| Capability knowledge | Represent supported operations, scope, and limitations |
| Perspective knowledge | Interpret the partner's localization perspectives and vocabulary |
| Mapping intelligence | Transform local problem structures into qualified partner calls |
| Interaction experience | Record outcomes, costs, failures, and contextual evidence |
| Cooperation readiness | Identify compatible roles, dependencies, and resource conditions |
| Uncertainty and validity | Represent evidence strength, version, expiry, and unresolved residuals |

A profile is an input to partner intelligence, not its entirety. A successful interaction is evidence for a conditional claim, not proof of general reliability. Partner intelligence does not establish legal authority, moral character, or unrestricted trust.

## 4. Directional relationship structures

A society may be represented as a directed, typed graph whose nodes are Brain Units and whose edges carry partner intelligence records. Multiple edges may connect the same pair under different perspectives or tasks. A sparse graph is preferable to compulsory all-to-all knowledge: each unit retains only relationships justified by its objectives and resource constraints.

An illustrative record follows. It is not a normative schema.

```json
{
  "relationship_id": "A-to-B-pattern-search",
  "observer": "BU-A",
  "partner": "BU-B",
  "perspective": "market-pattern-search",
  "profile_version": "1.2",
  "mapping_method": "map-vip-sequence-v1",
  "scope": ["qualified-event-sequence-search"],
  "excluded_scope": ["causal-market-impact-inference"],
  "evidence_refs": ["trial-017"],
  "qualification": "conditional",
  "uncertainty": "limited-repeated-evidence",
  "authorization_ref": "scope-search-read-only",
  "review_trigger": "profile-change-or-failed-verification"
}
```

A relationship record should distinguish partner declarations, observed behavior, independently verified outcomes, and inferred generalizations. The record should not silently convert one evidence type into another. Universal Type and Name (UTN) conventions may support stable identification of capabilities, methods, and perspectives without implying that naming alone establishes semantic equivalence.

## 5. From handshaking to partner learning

BUSI-004 proposes progressive P0–P5 disclosure: Greeting Profile, Basic Capability Profile, Qualified Capability Profile, Problem-Specific Profile, Cooperation Profile, and Contract Profile. These levels provide a candidate mechanism for acquiring partner evidence economically.

A caller need not request every profile level. It can reuse a still-valid record, request a missing field, or perform a low-cost probe before requesting expensive information. The responder retains authority over disclosure. A partner's self-description must be distinguished from evidence of its actual capability.

The default responsibility is:

> The Responder Publishes Its Qualified Capabilities; the Caller Learns How to Use Them; Both Sides Verify the Interaction.

This allocation does not require all mapping computation to occur physically within the caller. Shared translation services and responder-assisted mapping are legitimate alternatives when they improve end-to-end cost or qualification. The research question is whether explicit responsibility and reusable mapping reduce unnecessary repeated translation without shifting an excessive burden to another unit.

## 6. Perspective Mapping as learned relational intelligence

A caller may describe a problem using a representation that differs from the responder's accepted input. A mapping method M(A→B,c) transforms a caller-side perspective into a partner-compatible calling perspective, with explicit preconditions and a residual describing what could not be translated.

The transformation should preserve task-relevant semantics rather than merely produce syntactically valid input. A reverse interpretation method may be required to relate the response to the original objective. Forward and reverse mappings need not be inverses.

DSMEI supplies the cross-system Mountain-Echo research context. SISL supplies candidate multi-perspective sequential differentiation structures. Differential Trees may dispatch small-data mapping cases; offline learned models may propose mappings where sufficient evidence exists. Neither approach is presumed superior across all domains.

A mapping becomes reusable only after qualification against its scope, input versions, expected output, and verification criteria. Failed mappings are valuable counterexamples, not merely errors to discard.

## 7. Three levels of relational learning

Partner intelligence can grow through three distinguishable learning responsibilities.

1. **Descriptive learning:** discover and update what the partner claims or demonstrates it can do.
2. **Operational learning:** discover and qualify methods for invoking and interpreting the partner's capabilities.
3. **Cooperative learning:** discover which combinations of partner capabilities and responsibilities contribute to shared objectives.

The third level interfaces with cooperation intelligence but does not replace it. A directional relationship may retain knowledge of a successful role assignment, while the shared cooperation method belongs to a separately qualified structure with its own participants and lifecycle.

This distinction allows partner knowledge to grow without requiring a permanent organization or changes to the underlying model parameters.

## 8. Incremental growth loop

The candidate learning loop is:

```mermaid
flowchart TD
    A[Discover or retrieve partner profile] --> B[Localize relevant capability]
    B --> C[Propose or reuse mapping method]
    C --> D[Authorize and execute bounded interaction]
    D --> E[Verify result and record cost]
    E --> F[Extract evidence and residuals]
    F --> G{Candidate update qualified?}
    G -->|Yes| H[Retain versioned partner intelligence]
    G -->|No| I[Reject or quarantine update]
    H --> B
    I --> B
```

Method Evolution and Transfer (MET) provides the separation of method generation, execution, and verification. Minimal Threshold Evolution (MTE) provides a distinct candidate principle for controlled incremental evolution: an update should meet a defined acceptance threshold before replacing a previously qualified structure. Neither term is interchangeable with the other.

A proposed update can be a new capability claim, a narrower applicability condition, a more economical calling method, or a correction to a prior inference. Growth includes pruning and retirement, not only accumulation.

## 9. Weak evidence, confidence, and inheritance

NCII motivates the study of partial, conditional, and weak-evidence inheritance. A newly discovered partner may share a capability type or interface family with a known partner. Existing mapping knowledge may then serve as a candidate seed, reducing exploration cost.

Inheritance must remain conditional. A shared interface name does not establish identical behavior. A successful method for B must not automatically become a qualified method for C. Candidate transfer should preserve provenance and identify the differences that require new verification.

A scoring tree may organize evidence dimensions such as semantic fit, observed reliability, cost, freshness, and uncertainty. Hard authorization or safety constraints must remain gates rather than compensable scores. Correlated evidence should not be counted as independent support. Confidence scores should be calibrated against outcomes before being interpreted probabilistically.

Negative evidence should also be retained when appropriate: unsupported inputs, systematic failure modes, incompatible versions, and circumstances under which an apparently suitable partner is not suitable.

## 10. Computational economy

Let C_base(N) be the total cost of N comparable interactions without persistent partner learning. Let C_grow(N) include initial discovery, profile preparation, mapping generation, verification, storage, maintenance, invalidation, and execution costs across all participating units.

For a simplified stationary model, write:

- C_base(N) = N b
- C_grow(N) = F + N g + U(N)

Here b and g are expected per-interaction costs, F is initial learning investment, and U(N) is cumulative maintenance and requalification cost. Growing partner intelligence is economical only if N(b − g) > F + U(N), subject to maintained task quality and governance constraints.

For illustration only, if b = 10 cost units, g = 6, F = 20, and maintenance is 1 per interaction, the break-even condition is 3N > 20, or at least seven interactions. These are synthetic values, not measured results.

Real workloads are nonstationary. A changing partner may invalidate the assumed savings. One-off interactions may favor direct queries. Offline computation must be counted, even if it reduces online latency. Experiments should report both caller and responder costs, as well as total cost, quality, and uncertainty.

## 11. Bottom-up example: market-pattern research

Consider the proposed MCPMA-2027 cooperation laboratory. BU-A owns a research question concerning recurring market-curve patterns. BU-B specializes in VIP event sequence search, triggering-anchor framing, and fine matching. BU-C specializes in statistical validation and uncertainty assessment.

Initially A knows only B's advertised capability. A obtains the relevant profile, learns the required event vocabulary and input conditions, and proposes a bounded search call. B returns candidate occurrences with provenance and limitations. A verifies whether the returned occurrences address the original question. C evaluates the statistical evidence under a separately qualified method.

A may retain a mapping for the event sequence representation, a record of B's supported anchor constraints, and a limitation stating that matching alone does not establish predictive or causal validity. B may independently learn A's preferred result representation and evidence requirements. C may learn which matching outputs are suitable for validation.

On a later task, these directional records may reduce repeated explanation and mapping work. If B changes its VIP vocabulary or matching interface, dependent mappings must be requalified. If the task changes from pattern retrieval to causal inference, the earlier relationship record cannot establish suitability for the new objective.

This example is a proposed laboratory scenario, not a completed financial backtest or evidence of investment performance.

## 12. From partner intelligence to collective power

Partner intelligence can support the transition from available intelligence to discoverable, qualified, callable, and composable intelligence. BUSI-006 develops this collective power localization responsibility in greater detail.

The transition is not additive. Two individually strong partners may be incompatible, redundant, or jointly too expensive. Conversely, complementary capabilities may create a feasible cooperation method unavailable to either unit alone. Partner records supply evidence for selection; a separate composition and verification process establishes whether the proposed combination works.

Two-Ways CCC, multi-perspective differentiation, and scoring trees are candidate tools for identifying commonality, complementarity, and constraints. Their contribution must be evaluated against simpler retrieval and selection baselines.

## 13. Governance, forgetting, and controlled evolution

Partner intelligence requires lifecycle management. A relationship record should support candidate, qualified, suspended, expired, and retired states. Version changes, contradictory observations, revoked permissions, or repeated failures may trigger suspension and requalification.

Privacy and authorization apply to both acquisition and retention. A unit should not infer permission to disclose a partner's private profile to third parties. Shared relationship evidence requires appropriate scope and provenance. Sensitive information should be minimized and retained only as justified by the cooperation objective.

An effective architecture must allow unfamiliar partners to compete fairly with familiar ones. Otherwise historical reuse may create lock-in, amplify erroneous trust, or suppress discovery. Periodic exploration and independent verification are candidate countermeasures. Their cost and benefit remain empirical questions.

## 14. Testable hypotheses and validation

The principal hypothesis, aligned with BUSI H04, is that qualified persistent partner intelligence improves repeated cooperation relative to otherwise comparable stateless interaction. Related hypotheses concern caller-side mapping economy (H03), collective power localization (H05), and collective learning and inheritance (H09).

Use the parent EX-003 cumulative experimental progression: E0 simple query/fixed API; E1 qualified handshaking; E2 persistent partner intelligence; E3 structural contracts; E4 growing interaction and cooperation methods; E5 collective learning and organization adaptation. The primary comparison for this paper is E2 versus E1. Additional ablations should isolate persistent capability knowledge, mapping reuse, and evidence-based invalidation.

Hold base models, tools, task distribution, resource budgets, and evaluation criteria constant where feasible. Use repeated and held-out tasks, partner substitutions, changed interfaces, misleading profiles, and deliberately stale records. Record task success, quality, mapping cost, total compute cost, interaction rounds, invalid calls, recovery time, and negative transfer. Report uncertainty across repeated trials and distinguish synthetic simulations from live system evidence.

A result would weaken the hypothesis if persistent partner knowledge fails to reduce total cost or improve quality under the stated repeated-task conditions, or if its apparent gains disappear after accounting for maintenance, verification, and failures. Benefits confined to a narrow stable workload should be reported as conditional, not universal.

## 15. Research interfaces and open residuals

| Research home | Interface with partner intelligence |
|---|---|
| BUSI-004 | Progressive handshaking and caller-side mapping |
| BUSI-006 | Collective power localization |
| BUSI-009 | Growing interaction protocol intelligence |
| BUSI-010 | Collective learning and inheritance |
| DSMEI | Cross-system calling and perspective translation |
| SISL | Secondary structures and sequential differentiation |
| MET | Method generation, execution, and verification |
| NCII | Conditional and weak-evidence inheritance |
| FIU | Reusable cooperation execution structures |
| EFI | Open-ended evolution and controlled proliferation |

RP-001 — Intelligence Handshaking and Growing Interaction Protocols retains responsibility for specialized protocol semantics, profile exchange, state transitions, and interoperability. RP-004 — Partner Intelligence Learning is the natural future research home for directional relationship models, evidence aggregation, mapping transfer, uncertainty calibration, and relationship lifecycle algorithms. The included [RP-002 — BME-GMI](../relay/RP-002-Bidirectional-Mountain-Echo-and-Growing-Mutual-Intelligence/README.md) provides a lightweight reciprocal-calling and mutual-intelligence research link, while [RP-003 — CLCC-GBL](../relay/RP-003-Cross-Language-Concept-Co-Creation-and-Growing-Bilingual-Lexicon/README.md) illustrates possible partner-intelligence production in autonomous bilingual cooperation. Neither replaces the future RP-004 mechanism-specific research home. This paper fixes the common conceptual foundation rather than duplicating those future packages.

Open questions include the minimal sufficient representation of partner intelligence, the economics of sparse relationship graphs, transfer across heterogeneous units, resistance to deceptive profiles, the balance of exploration and reuse, and the qualification of shared versus private relationship knowledge. Related work on multi-agent systems, capability discovery, reputation, organizational learning, and transactive memory should be examined in the repository's baseline document before making claims of novelty.

## 16. Conclusion

The ability to know and effectively interact with other intelligence units may be an important source of intelligence growth independent of changes to individual model parameters. Digital handshaking provides evidence; perspective mapping converts that evidence into usable interaction methods; repeated cooperation generates opportunities for qualification, correction, and inheritance.

Growing Partner Intelligence is proposed as a bridge between individual intelligence and collective power. Its value depends on conditional validity, computational economy, appropriate authorization, and the capacity to learn from failures as well as successes.

> From knowing what another intelligence unit can do, to learning how to use its intelligence, to learning how to grow intelligence together.

This is a research direction and engineering hypothesis, not a claim that the proposed society or learning mechanisms have already been implemented or validated.

---

**Repository navigation:** [Previous: BUSI-004](BUSI-004-Progressive-Handshaking-and-Caller-Side-Mapping.md) · [Next: BUSI-006](BUSI-006-From-Simple-Queries-to-Collective-Power.md) · [Research map](../RESEARCH-MAP.md) · [Relay directions](../relay/README.md)
