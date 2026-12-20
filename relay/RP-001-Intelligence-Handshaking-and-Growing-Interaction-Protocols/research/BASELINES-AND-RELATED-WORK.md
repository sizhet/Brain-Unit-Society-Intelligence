# Baselines and Related Work

**Intelligence Handshaking and Growing Interaction Protocols (IHGIP)**  
Parent project: Brain Unit Society Intelligence (BUSI) · Relay Piece RP-001  
Author: Sizhe Tan · Research date: 2026-12-19 · Version: v0.1.0  
Status: Architecture proposal and comparative research design (EV0–EV1)

## 1. Purpose and comparative position

IHGIP investigates whether interaction protocols, directional partner knowledge and cooperation methods can become independently growing intelligence objects. Its contribution is a proposed organization of these objects, their qualification conditions and their evolution interfaces, rather than the invention of agent communication or negotiation. The research must be compared with mature communication infrastructure, distributed problem solving, semantic interoperability, adaptive orchestration and learned coordination.

This document separates related work from executable experimental baselines. A published protocol is not automatically a runnable baseline; an experimental implementation must identify its version, supported features, configuration and operational limitations. Conversely, a simplified laboratory comparator must not be represented as the full capability of a research field or standard.

The initial release establishes a selective literature map and a proposed comparative design. It does not establish novelty priority, comprehensive literature coverage, standards compliance or measured superiority.

## 2. Communication infrastructure and fixed interfaces

Remote procedure calls, typed APIs, service registries, schema validation, authentication, authorization, transaction processing and workflow engines already provide powerful engineering mechanisms. They are especially effective when participants, semantics and responsibilities are stable. Optimized implementations can cache discovery results, reuse connections, batch requests, validate schemas locally and recover from transient failures.

IHGIP should inherit these mechanisms rather than replace them. Its additional research question concerns the production and maintenance of qualified knowledge about which interfaces to use, under which conditions, and how to organize them into cooperation methods when the environment changes.

A fixed API baseline must therefore be optimized and allowed ordinary caching and retry policies. Comparing a growing method with an intentionally inefficient implementation would not establish an intelligence advantage. For a stable, frequently repeated numerical task, a direct call with a prequalified adapter may remain the best engineering solution.

## 3. Speech acts and agent communication languages

Speech-act theory provides a conceptual foundation for distinguishing the effects of requesting, informing, promising and accepting. Agent communication languages and interaction protocols translate related distinctions into machine-oriented communication structures. FIPA interaction protocols, for example, distinguish proposals, refusals, acceptance and subsequent interaction outcomes [R2].

IHGIP's sixteen candidate primitives are not claimed to be the first semantic message vocabulary or a proven minimal set. GREET, INTRODUCE, INQUIRE, DISCLOSE, CALL, ECHO, PROPOSE, COUNTER, ACCEPT, DECLINE, COMMIT, CONTRACT, VERIFY, REVISE, WITHDRAW and LEARN are proposed as a stable skeleton for the present research.

The comparative question is whether explicit generated objects, evidence dependencies and qualification boundaries make interaction methods easier to reuse and revise. A mapping between an existing performative and an IHGIP primitive must preserve its semantics; a similar name alone does not demonstrate equivalence. Formal speech-act semantics and commitment-based agent languages deserve a deeper comparison in subsequent research.

## 4. Contract Net and distributed negotiation

Smith's Contract Net Protocol established negotiation-based task distribution in distributed problem solving in 1980 [R1]. The FIPA Contract Net interaction pattern subsequently formalized related communicative exchanges [R2]. These are direct antecedents of cooperation discovery and negotiation, not merely transport mechanisms.

IHGIP proposes to investigate negotiation as structural localization across objectives, capabilities, complementary responsibilities, resources, verification and commitments. The resulting Structural Cooperation Contract is a versioned technical artifact. Its Obligation Graph is separated from the candidate executable method, and the latter requires independent qualification and authorization.

A strong Contract Net comparator should support multiple bidders, task-specific selection criteria, refusal, deadlines, failure reports and reallocation. A richer comparator should also permit task decomposition and explicit verification responsibilities. The experiment must determine whether the additional IHGIP structures reduce ambiguity or recovery cost enough to justify their overhead. Neither the term contract nor negotiation itself constitutes a novelty claim.

## 5. Contemporary agent interoperability: MCP and A2A

The Model Context Protocol (MCP) and Agent2Agent (A2A) provide relevant integration foundations. Google's A2A announcement and developer guide describe MCP as a complementary mechanism for access to tools and context, and A2A as a mechanism for discovering and interacting with remote agents [R3, R4]. A2A includes advertised agent capabilities and task-oriented interaction. These mechanisms overlap substantially with the connectivity and discovery responsibilities of IHGIP.

IHGIP's proposed P0–P5 disclosure profiles add a research organization for selective disclosure, directional perspective mapping, qualification evidence and conditional partner knowledge reuse. They are not asserted to be mandatory extensions of A2A or MCP. Existing implementations may already provide some or all of these behaviors through application-level mechanisms.

An adapter study should identify which IHGIP objects can be represented directly, which require application metadata and which have no demonstrated mapping. An Agent Card is a useful discovery input, not by itself proof that a particular capability is suitable for a particular task. Similarly, a completed remote task does not necessarily establish fulfillment of every obligation in a separate cooperation contract.

Use version-pinned protocol implementations in experiments. The references here establish broad relationships, not the latest normative feature inventory. Consult the relevant official specifications before claiming conformance or implementing wire-level adapters.

## 6. Semantic interoperability and partner modeling

Ontology alignment, schema matching, service composition, capability registries and agent modeling are established research directions relevant to IHGIP. A full review of these literatures remains an open task. They must not be treated as absent from existing systems merely because they are not the central focus of a communication standard.

IHGIP distinguishes a published capability profile, a directional caller-side mapping and an observer-specific partner intelligence record. The mapping from A to B need not be equivalent to the reverse mapping. A numerical index conversion can be deterministic, while a difference in the definition of a peak may require semantic investigation and new evidence.

Caller-side responsibility is a default research allocation, not a requirement that every computation physically execute on the caller. Shared adapters or responder-side translation may be more economical. Compare these placements using the same semantic task and record costs for both participants and the entire system.

## 7. Learned communication and multi-agent learning

Foerster and colleagues demonstrated learned communication protocols using deep multi-agent reinforcement learning [R5]. A later survey by Zhu, Dastani and Wang reviews communication in multi-agent deep reinforcement learning [R6]. These works make clear that learning communication is an established research area.

IHGIP studies a complementary setting: explicit, versioned interaction methods that can change while the participating professional base models remain fixed. Candidate methods are generated from structured residuals, qualified independently, deployed within authorization boundaries and retained conditionally. This does not exclude neural learning; learned policies may generate or rank candidate methods.

Comparisons should distinguish training-time adaptation of agent parameters from runtime adaptation of external method assets. A learned coordination baseline may be trained with a declared budget and then frozen for evaluation. An online learning comparator may also be appropriate if its adaptation cost is included. Do not infer superiority of explicit structures from differences in training resources or task difficulty.

## 8. Experimental baseline registry

The following identifiers are local to IHGIP. They are comparator families, not claims that implementations already exist.

| ID | Baseline family | Required competitive features |
|---|---|---|
| BL01 | Optimized Fixed API | Typed interfaces, caching, batching, retries, preconfigured mappings |
| BL02 | Standards-Based Agent Interaction | Discovery, task lifecycle, authentication, structured outputs |
| BL03 | Semantic Mapping Alternatives | Caller-side, responder-side and shared mapping under equal semantics |
| BL04 | Contract Net / Dynamic Allocation | Competitive proposals, selection, deadlines, reallocation |
| BL05 | Adaptive Workflow and Contract-Oriented Orchestration | Explicit responsibilities, dependency checks, verification, recovery |
| BL06 | Persistent Partner Memory | Version-aware cached profiles, mappings and invalidation |
| BL07 | Learned Coordination Policy | Declared training or adaptation budget, comparable task access |
| BL08 | Versioned Extensible Protocol | Capability negotiation, compatibility tests, staged deployment and rollback |

BL06 is particularly important: ordinary version-aware caching may explain a substantial portion of apparent partner intelligence gains. BL08 likewise prevents attributing conventional software versioning benefits to a novel learning mechanism without evidence.

## 9. Mapping baselines to hypotheses

| Hypothesis | Principal comparison | Primary outcome |
|---|---|---|
| H1 Progressive Disclosure Economy | BL01/BL02 full relevant disclosure vs selective disclosure | Total discovery and disclosure cost at matched quality |
| H2 Caller-Side Mapping Economy | BL03 placement alternatives | Caller, responder and combined cost; semantic correctness |
| H3 Multi-Perspective Localization | BL04 ranking/allocation vs sequential multi-perspective search | Qualified group recall, feasibility and search cost |
| H4 Structural Contract Effectiveness | BL05 workflow with and without generated contract | Obligation violations, ambiguity and recovery cost |
| H5 Partner Intelligence Reuse | BL06 strong cache vs qualified partner record | Valid reuse, stale reuse, maintenance and total cost |
| H6 Qualified Protocol Method Learning | BL07 and frozen qualified methods | Held-out quality, cumulative cost and adaptation overhead |
| H7 Interoperability and Evolutionary Freedom | BL08 versioned extensions vs IHGIP qualification policy | Compatibility, successful local adaptation and rollback outcomes |

H3 requires special attention to complementarity: compare group-level feasibility, not merely individual ranking accuracy. H7 requires a dedicated compatibility experiment rather than an inference from task success alone.

## 10. Cumulative experiments and independent ablations

EX-004 defines five cumulative configurations: E0 fixed API/simple query; E1 standardized agent interaction; E2 progressive handshaking and structural contracts; E3 persistent partner intelligence; E4 qualified protocol method learning. These configurations measure integrated system increments. They are not interchangeable with BL01–BL08, which identify comparator families.

The E2 increment bundles multiple mechanisms. Separate experiments must disable selective disclosure, change mapping placement, replace sequential localization with joint search, and remove generated contracts while preserving equivalent verification obligations. E3 should be compared against a strong persistent cache, not only against a stateless system. E4 should distinguish interaction method learning from cooperation method learning.

Use paired task schedules and identical base intelligence, professional algorithms, tool access and resource ceilings. Freeze learned assets before held-out evaluation. Repeat the entire episode sequence across independent seeds or environments; episodes within one learning trajectory are not independent replicates.

## 11. Computational economy and qualification constraints

Measure setup, discovery, mapping, negotiation, execution, verification, learning, maintenance and recovery costs. Report messages, bytes, latency, compute time and model usage separately before applying any declared cost conversion. Include failures and retries rather than analyzing only successful episodes.

For a simplified analytical comparison, let fixed cost be NB and growing cost be F + NR + U(N). With F=40, B=15, R=8 and U(N)=2N, equality occurs at N=8 and strict savings begin at episode 9. These values are illustrative, not observations. If maintenance eliminates the per-episode advantage, no positive break-even may exist.

Cost comparisons are meaningful only under prespecified quality and reliability constraints. Unauthorized execution, silently omitted obligations or incompatible semantic transformations cannot be counted as successful savings. Report uncertainty intervals, practical effect sizes and the cost of obtaining qualification evidence. Set noninferiority margins and statistical analysis plans before evaluating held-out data.

## 12. Laboratory progression and perturbations

EX-001 isolates deterministic semantic mapping and partner discovery. EX-002 adds negotiation, commitments and structural contract formation. EX-003 integrates three professional Brain Units through a contract-to-FIU adapter. EX-004 investigates repeated interaction and learning with fixed base intelligence.

The first MVP should use deterministic fixtures, including exact window matching as a substitute for the full MCPMA-2027 professional algorithm. This isolates cooperation correctness from market-model quality. Real market data and statistical significance testing require a separate domain qualification program.

Perturbations should include interface version changes, altered peak semantics, partner unavailability, expired commitments, duplicate messages, resource conflicts and incompatible extensions. Record whether the system rejects, repairs, renegotiates or safely stops. Compare local invalidation with complete requalification and test whether retained evidence remains valid. A failed cooperation can be the correct outcome when no qualified alternative exists.

## 13. Cross-SI research interfaces

DSMEI supplies the candidate cross-system perspective calling and translation framework. SISL supplies secondary intelligence structures and multi-perspective sequential differentiation. MET (Method Evolution and Transfer) separates method generation, execution and verification. FIU supplies candidate flow-unit composition and lineage. NCII investigates conditional intelligence inheritance. EFI investigates open-ended intelligence evolution. MTE (Minimal Threshold Evolution) supplies a candidate principle for bounded incremental changes.

These are internal research relationships, not independent empirical confirmations. The parent BUSI project provides the broader organization and collective learning questions. The present relay concentrates on interaction protocols and their interfaces to cooperation; it should not duplicate every organizational research responsibility.

## 14. Evidence, reproducibility and limitations

For every comparator, retain its implementation revision, protocol version, feature inventory, configuration, task fixtures, random seeds, cost accounting policy and raw outcome records. Record unsupported features explicitly and distinguish a failed implementation from a failed scientific hypothesis. Publish negative and inconclusive findings alongside positive results.

The literature review is selective. Further work should examine commitment-based protocols, automated negotiation, organizational multi-agent systems, semantic service composition, adaptive workflows, agent memory and formal protocol verification. No claim is made that these fields lack growing interaction methods. The current evidence level remains EV0–EV1; no baseline experiment or interoperability conformance test has been executed for this document.

## 15. References and research navigation

### External references consulted

- **R1.** Smith, R. G. (1980). *The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver*. IEEE Transactions on Computers, C-29(12). [Author-hosted paper](https://reidgsmith.com/The_Contract_Net_Protocol_Dec-1980.pdf).
- **R2.** Foundation for Intelligent Physical Agents. *FIPA Contract Net Interaction Protocol*. [Archived interaction protocol collection](https://www.eecis.udel.edu/~decker/courses/886f04/pubs/FIPA-ips.pdf#page=27).
- **R3.** Google Developers Blog (2025). *Announcing the Agent2Agent Protocol (A2A)*. [Announcement](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/).
- **R4.** Google Developers Blog. *Developer’s Guide to AI Agent Protocols*. [Guide](https://developers.googleblog.com/developers-guide-to-ai-agent-protocols/).
- **R5.** Foerster, J. N., Assael, Y. M., de Freitas, N., & Whiteson, S. (2016). *Learning to Communicate with Deep Multi-Agent Reinforcement Learning*. NeurIPS 29. [Paper](https://arxiv.org/abs/1605.06676).
- **R6.** Zhu, C., Dastani, M., & Wang, S. (2024). *A survey of multi-agent deep reinforcement learning with communication*. Autonomous Agents and Multi-Agent Systems, 38, article 4. [DOI](https://doi.org/10.1007/s10458-023-09633-6).

### Internal research navigation

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md) (planned companion)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md) (planned companion)
- [Protocol Learning, Qualification and Versioning](../specs/SPEC-006-Protocol-Learning-Qualification-and-Versioning.md)
- [Growing Protocol and Partner Intelligence Lab](../examples/EX-004-Growing-Protocol-and-Partner-Intelligence-Lab.md)

**Closing research principle:** A growing intelligence architecture should demonstrate its comparative advantages against the strongest applicable alternatives, while preserving the conditions under which simpler or established methods remain preferable.
