# IHGIP-001 — From Social Protocol ABC to Intelligence Interaction

## Social Interaction Protocols as Explicit and Growing Intelligence Objects

**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** 0.1.0  
**Parent research:** Brain Unit Society Intelligence (BUSI)  
**Relay:** RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Evidence status:** EV0–EV1 — conceptual proposal and engineering design; comparative validation pending.

## Abstract

Human social interaction contains an often overlooked infrastructure of accumulated intelligence. Greeting, introduction, mutual exploration, focused discussion, negotiation, commitment, and contract formation do more than transmit information: under suitable conditions, they progressively create the structures through which independent participants can cooperate. This paper proposes that these familiar social protocols provide a useful reference architecture for interactions among independently developing Brain Units. Rather than treating interaction as a fixed communication interface, IHGIP investigates whether interaction methods themselves can become explicit, qualified, reusable, and growing intelligence objects. The proposed transition preserves stable communication semantics while allowing local interaction and cooperation methods to evolve under evidence, compatibility, and authorization constraints. We distinguish connectivity, collaboration, and growing social intelligence; formulate a ten-stage candidate interaction lifecycle; and identify three mutually reinforcing learning loops. A bottom-up engineering design and falsifiable comparative hypotheses establish a path toward validation without assuming that human social evolution must be reproduced by digital systems.

**Keywords:** Social Protocol ABC; Brain Unit Society Intelligence; digital handshaking; interaction primitives; partner intelligence; cooperation localization; structural contracts; method learning.

![Candidate progression from greeting to structural cooperation](../figures/Fig-002-From-Greeting-to-Contract.png)

*Figure 2 (planned): Social protocol as a reference for structure-producing intelligence interaction.*

## 1. The Research Problem

A system may contain highly capable intelligence units and still be poor at organizing their capabilities. A caller may not know which specialist is relevant, how to express a problem in the specialist's perspectives, whether its answer is qualified, or whether it can undertake a sustained responsibility. Increasing the intelligence of individual units does not automatically resolve these relational problems.

Conventional software engineering often addresses them through explicit integration work. Developers choose services, define schemas, implement adapters, establish workflows, allocate resources, and specify error handling. These activities are themselves substantial intellectual work. Once implemented, however, their intelligence is frequently embedded in fixed configurations rather than represented as an object that the participating system can inspect and improve.

This observation does not imply that conventional systems cannot adapt. Dynamic discovery, distributed scheduling, planning, service composition, and learned coordination already address important parts of the problem. IHGIP asks a more specific question: can the intelligence required to discover, establish, execute, and improve cooperation be organized as a persistent, independently growing research object?

The proposed unit of analysis is not a message alone. It is the relationship between a message, its interpretation, the structures it may create, and the evidence required to qualify those structures.

## 2. Social Protocol ABC as a Reference Architecture

Human participants rarely begin a complex cooperation by exchanging a complete specification. They establish contact, identify each other, explore relevance, develop a shared understanding, negotiate responsibilities, and sometimes formalize commitments. The process can be abbreviated when previous experience already supplies sufficient evidence.

These familiar operations constitute what this research calls Social Protocol ABC. The term is an organizing metaphor, not a claim that all human cultures share a single universal protocol. Social conventions vary, and many conventions reflect power, history, or habit rather than computational efficiency. The research objective is to extract candidate functional responsibilities rather than reproduce etiquette.

Greeting may establish interaction availability. Introduction may disclose relevant identity and capability. Exploration may reveal the limits of mutual understanding. Negotiation may resolve conflicting resource constraints. Contract formation may preserve the resulting allocation of responsibilities beyond the immediate conversation.

Each operation can therefore be studied in terms of inputs, resulting structures, qualification conditions, costs, and residual uncertainty. A digital system need not use natural-language greetings when a compact authenticated availability exchange serves the same function. Conversely, a natural-language conversation may be useful when the participants lack a shared schema.

**Human society is a reference architecture, not a limiting architecture.** Digital intelligence can exploit parallelism, structured records, exact versioning, automated verification, and selective disclosure in ways that have no direct human equivalent.

## 3. Three Levels of Interaction Capability

| Level | Primary responsibility | Candidate result |
|---|---|---|
| Connectivity | Establish communication and exchange interpretable messages | Reachable, authenticated interface |
| Collaboration | Coordinate participants toward a specified objective | Executable joint activity |
| Growing social intelligence | Learn and retain qualified ways of establishing and improving cooperation | Reusable relational, interaction, and cooperation intelligence |

These are analytical distinctions, not a mandatory maturity sequence. A system can combine advanced collaboration with fixed interaction methods, or learn a narrow adapter without possessing general organizational intelligence.

Connectivity is necessary for many forms of collaboration, but a successful connection does not establish semantic compatibility. Collaboration can succeed through a carefully designed workflow without producing reusable knowledge about how the cooperation was established. Growing social intelligence adds an explicit learning responsibility: identify what was learned, qualify it, preserve its conditions of validity, and make it available to future interactions.

This distinction also clarifies the role of existing infrastructure. Transport protocols, authentication, service discovery, agent messaging, and task execution remain valuable foundations. IHGIP is not a proposal to replace them with an unrestricted conversation layer.

## 4. From Information Exchange to Structure Generation

The following lifecycle is a candidate functional decomposition. The stages may be skipped, repeated, composed, or revisited when justified by existing evidence and authority.

| Social Protocol ABC | Candidate intelligence structure | Qualification question |
|---|---|---|
| Greeting | Interaction availability | Is interaction possible and permitted? |
| Introduction | Partner profile | What is declared, and by whom? |
| Mutual exploration | Partner knowledge | What is understood and supported by evidence? |
| Focused discussion | Shared problem structure | Are relevant meanings sufficiently aligned? |
| Cooperation discovery | Candidate cooperation | Are capabilities relevant and complementary? |
| Negotiation | Candidate agreement | Are objectives and constraints reconcilable? |
| Agreement and commitment | Mutual commitment | Have authorized participants explicitly committed? |
| Contract formation | Structural cooperation contract | Are responsibilities and verification conditions sufficiently specified? |
| Execution and verification | Verified cooperation evidence | Were obligations fulfilled under the stated conditions? |
| Relationship learning | Growing partner intelligence | Which findings remain valid and reusable? |

A generated structure is not automatically a qualified structure. A profile can contain unsupported claims; an apparent agreement can conceal semantic disagreement; a successful result can occur despite an unsuitable method. Qualification must remain distinct from generation.

For example, a specialist's declaration that it supports peak detection creates a capability record. A successful test on a specified input may add evidence about one operating condition. Neither alone establishes competence across all time series. The resulting partner knowledge should preserve scope, provenance, uncertainty, and version dependencies.

The proposed structure-producing interpretation makes interaction amenable to engineering inspection. Instead of asking only whether a message was delivered, a system can ask what state changed, what evidence supports that change, and whether the resulting structure may be reused.

## 5. Interaction Primitives and Composability

IHGIP adopts sixteen candidate primitives organized into six families: connection (GREET, INTRODUCE), exploration (INQUIRE, DISCLOSE), intelligence calling (CALL, ECHO), negotiation (PROPOSE, COUNTER, ACCEPT, DECLINE), commitment (COMMIT, CONTRACT), and verification and adaptation (VERIFY, REVISE, WITHDRAW, LEARN).

Their purpose is to distinguish functional state changes rather than prescribe a particular message syntax. A single exchange may implement several primitives, provided that each relevant precondition and state transition remains observable. A compound operation should not silently bypass authorization or evidence requirements.

ACCEPT records acceptance of a proposal under specified semantics. COMMIT records an authorized undertaking. CONTRACT establishes the structured cooperation record. These operations must not be conflated merely because they occur together in a familiar human conversation.

The proposed set is not established as minimal, complete, or independent. Alternative decompositions should be evaluated by expressiveness, composition cost, ambiguity, interoperability, and the ease of verifying state transitions. Detailed semantics belong to [IHGIP-002](IHGIP-002-Brain-Unit-Society-Interaction-Primitives.md).

## 6. Progressive Handshaking and the Cost of Mutual Understanding

Exchanging all available knowledge about every potential partner is neither economical nor necessarily permissible. Progressive handshaking proposes to disclose information according to the needs of the current interaction.

The shared BUSI disclosure coordinates are P0 Greeting Profile, P1 Basic Capability Profile, P2 Qualified Capability Profile, P3 Problem-Specific Profile, P4 Cooperation Profile, and P5 Contract Profile. These are disclosure granularities, not security classifications or mandatory sequential steps.

A responder can prepare stable capability descriptions offline and expose qualified portions online. The caller can retain directional knowledge about the responder's interfaces, perspectives, operating conditions, and observed performance. Subsequent interactions can reuse this knowledge when its dependencies remain valid.

The default responsibility proposed here is that the caller learns how to use the responder's published qualified capabilities. This does not require all mapping computation to run on the caller's hardware. A shared adapter or responder-side translation may be preferable when it reduces total cost without weakening control or accountability.

A mapping is directional and conditional. A successful conversion of a caller's request into a specialist's perspective does not prove that every response can be interpreted in the reverse direction. Mapping residuals and qualification evidence must remain explicit.

See [IHGIP-003](IHGIP-003-Progressive-Handshaking-and-Intelligence-Disclosure.md) for the specialized disclosure design.

## 7. Cooperation Localization Before Execution

A capability registry identifies available services, but availability is not equivalent to useful collective power. A cooperation candidate must be relevant to the problem, complementary to other participants, feasible under resource constraints, and supported by appropriate commitments.

IHGIP proposes six localization perspectives: identity, capability, relevance, complementarity, feasibility, and commitment. Candidate SI tools include UTN-based identification, differential-tree localization, Mountain-Echo calling, Two-Ways CCC comparison, and uncertainty-aware scoring trees. These are proposed engineering options rather than required implementations or demonstrated superior algorithms.

Sequential differentiation may avoid expensive comparisons when an earlier perspective already excludes a candidate. Joint evaluation may be preferable when perspectives are strongly dependent. The choice and ordering of perspectives can itself become a method-learning object, subject to testing against simpler baselines.

The output is not merely a ranked list of partners. It may include a qualified cooperation candidate, unresolved dependencies, alternative compositions, and evidence explaining why the candidate is suitable. The specialized treatment is [IHGIP-004](IHGIP-004-Multi-Perspective-Cooperation-Localization.md).

## 8. Negotiation, Contract and the Execution Residual

Independent units may have different objectives, constraints, capabilities, and availability. Negotiation provides a mechanism for exploring compatible cooperation structures rather than assuming that a caller can unilaterally assign responsibilities.

A structural cooperation contract records participants, shared objectives, obligations, resources, verification criteria, commitments, exception rules, and learning permissions. It is an engineering artifact; it is not automatically a legally enforceable contract.

The contract specifies what must be achieved and under which conditions. It does not necessarily specify how to achieve it. The difference is the contract-to-method residual. A cooperation method must be generated or selected, qualified against the obligations, authorized, executed, and verified. FIU (Flow Intelligence Unit) composition and Calling Paths provide candidate representations for this transformation.

This separation follows MET (Method Evolution and Transfer): method generation, execution, and verification are distinct responsibilities. A plausible generated workflow must not be treated as verified merely because it is consistent with the contract's wording.

See [IHGIP-005](IHGIP-005-Negotiation-Commitment-and-Structural-Contracts.md) and [IHGIP-006](IHGIP-006-From-Structural-Contracts-to-Executable-Cooperation.md).

## 9. Three Mutually Reinforcing Learning Loops

| Loop | Candidate progression | Retained intelligence |
|---|---|---|
| A — Interaction Intelligence | Greeting → Handshaking → Exploration → Qualification | Growing partner knowledge |
| B — Cooperation Intelligence | Discovery → Negotiation → Contract → Execution and verification | Growing cooperation methods |
| C — Protocol Method Learning | Experience → Proposal → Validation → Retention | Growing interaction protocols |

Loop A can reduce repeated semantic adaptation. Loop B can preserve effective cooperation arrangements. Loop C can improve how the first two loops operate. Their feedback is not necessarily beneficial: an incorrect partner model can propagate into a poor contract, and an overfitted protocol can make future cooperation less reliable.

Consequently, learning should retain negative evidence and invalidation conditions as well as successful methods. A local improvement must be tested against the public protocol skeleton and relevant partner expectations. MTE (Minimal Threshold Evolution) supplies a candidate perspective for controlled incremental changes; it does not eliminate the need for verification.

The three loops can be studied while holding individual base models fixed. This experimental isolation is central to determining whether relational and cooperation intelligence contribute independently of model scaling.

## 10. Stable Public Semantics and Learnable Local Methods

The public skeleton establishes common meanings, message identity, version negotiation, state transition requirements, evidence references, and authorization boundaries. Local methods can learn which questions to ask, which mappings to reuse, how to order localization perspectives, and when a previously qualified interaction path is sufficient.

A local change that preserves the shared contract may be evaluated locally. A change that alters shared semantics requires compatibility evaluation and explicit confirmation by affected participants. No learned method may silently expand authority or weaken required verification.

This architecture seeks to reconcile interoperability with independent evolution. Its effectiveness remains an empirical question. Excessively rigid shared semantics may inhibit specialization; excessively flexible semantics may increase translation costs and ambiguity. The balance must be studied rather than assumed.

## 11. A Minimal Engineering Entry Point

Consider two Brain Units: A, a research coordinator, and B, a numerical specialist. A needs a peak-detection result for a synthetic sequence. B publishes a versioned interface and a precise peak definition. A first discovers the interface, maps its problem representation, and qualifies the mapping on a small deterministic example.

The participants establish an explicit obligation: B returns indices under the agreed definition, and A verifies them against a reference function. A retains the mapping and its conditions only after verification. In a later episode, A can reuse the mapping if the interface version and definition remain unchanged.

A perturbation changes B's index convention from zero-based to one-based. A correct system should detect the dependency change, invalidate or requalify the mapping, and avoid silently applying stale knowledge. This simple case tests whether the retained intelligence is conditional rather than merely memorized.

A strong baseline uses an optimized fixed API with an explicit adapter and equivalent verification. Additional treatments introduce progressive disclosure, persistent partner knowledge, and qualified method learning. The experiment must count setup, mapping, execution, verification, maintenance, and recovery costs. It must not compare an optimized growing system against a deliberately inefficient baseline.

The example is a proposed laboratory design, not a completed experiment. See [EX-001](../examples/EX-001-From-Greeting-to-Qualified-Interaction.md) and [EX-004](../examples/EX-004-Growing-Protocol-and-Partner-Intelligence-Lab.md).

## 12. Computational Economy and Counterexamples

Let N be the number of comparable cooperation episodes, B the per-episode cost of a fixed method, F the initial preparation cost of a growing method, R its per-episode operating cost, and U(N) its cumulative learning, qualification, maintenance, and recovery cost.

```text
C_fixed(N)   = N * B
C_growing(N) = F + N * R + U(N)
```

Under equivalent task quality and constraints, a cost advantage requires F + N R + U(N) < N B. If U(N) = N u, a finite positive break-even threshold requires B > R + u. This elementary model makes clear that growth alone does not establish economy.

One-off interactions, volatile partners, expensive verification, and high compatibility-maintenance costs can eliminate the advantage. Fixed methods may remain preferable for stable, high-volume tasks with inexpensive deterministic integration. A growing method may be valuable in heterogeneous or changing environments, but this is a conditional hypothesis, not an established result.

## 13. Comparative Research and Evidence Boundaries

Existing work on speech acts, agent communication languages, Contract Net, distributed planning, service discovery, adaptive orchestration, and contemporary agent interoperability provides relevant comparison families. Tool-access and agent-to-agent protocols can supply useful infrastructure. IHGIP does not claim that these systems lack negotiation, adaptation, or learning. A precise comparison requires version-specific examination of their actual capabilities and published evidence.

The proposed research contribution is the integrated treatment of structure-producing interaction, directional partner knowledge, progressive cooperation localization, structural contracts, and qualified protocol method learning as independently inspectable intelligence objects.

The seven relay hypotheses are H1 progressive disclosure economy, H2 caller-side mapping economy, H3 multi-perspective cooperation localization, H4 structural contract effectiveness, H5 partner knowledge reuse, H6 qualified protocol method learning, and H7 stable skeleton with local protocol evolution. These are relay-local identifiers, distinct from BUSI H01–H10.

Each hypothesis should be evaluated against strong baselines, with explicit failure criteria and held-out perturbations. Metrics include task quality, total cost, interaction rounds, wrong calls, responsibility ambiguity, recovery cost, and compatibility failures. Report negative results and uncertainty. Current evidence is EV0–EV1; no comparative advantage has been empirically established here.

## 14. Open Residuals and Research Outlook

The proposed architecture leaves substantial research open: primitive adequacy, truthful capability disclosure, semantic mapping under uncertainty, multi-party negotiation, contract-to-method transformation, local protocol transfer, adversarial interaction, and autonomous protocol emergence. These questions should not be hidden by a successful demonstration of a narrow workflow.

A particularly important residual concerns how new interaction semantics emerge. Human language offers an inspiring analogy, and DSMEI proposes cross-system calling and perspective translation as relevant mechanisms. Neither analogy establishes a historical explanation or a general theory of language emergence. Digital experiments should instead test whether repeated interactions can produce useful shared conventions under controlled conditions.

IHGIP is the primary research home for interaction protocol engineering within BUSI. Partner intelligence, collective power, organization, and governance retain their own research responsibilities. Qualified findings can be inherited across those boundaries without duplicating their entire research programs.

## 15. Conclusion

Social protocols can be investigated as carriers and generators of interaction intelligence. Their engineering significance lies not in reproducing human conversation, but in making the structures created through interaction explicit, qualified, reusable, and capable of controlled growth.

The proposed transition from preprogrammed to growing cooperation is a redistribution of intelligence production responsibility. It preserves the value of stable interfaces while opening the methods of interaction and cooperation to independent learning.

> The evolution of intelligence societies may depend not only on the intelligence of their members, but also on the expressive power, computational economy, and learning capability of their interaction protocols.

## Research Navigation

- [IHGIP abstract](../ABSTRACT.md)
- [DISC-001 — Human Social Protocol as Intelligence](../discussions/DISC-001-Human-Social-Protocol-as-Intelligence.md)
- [DISC-002 — From Preprogrammed to Growing Cooperation](../discussions/DISC-002-From-Preprogrammed-to-Growing-Cooperation.md)
- [Claims and evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [Baselines and related work](../research/BASELINES-AND-RELATED-WORK.md)
- [Parent BUSI glossary](../../../GLOSSARY.md)

*Planned relative links are retained for repository assembly. Literature verification, figure reconciliation, and complete link checking remain release tasks.*
