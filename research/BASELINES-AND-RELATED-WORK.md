# BUSI — Baselines and Related Work

*From Established Distributed Intelligence to Qualified, Growing Intelligence Societies*

**Project:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0 | **Research date:** 2026-12-19  
**Status:** Candidate comparative research design; selective literature review, not a systematic survey.

## 1. Purpose and evidence boundary

BUSI investigates whether independently evolving intelligence units can improve their collective capabilities by learning relationships, interaction methods, cooperation methods, organizational structures and governance procedures. It does not claim to invent distributed computation, negotiation, agent communication, collaborative planning or organizational learning. These are established research areas and indispensable foundations.

The proposed contribution is an integrated structural research program in which these responsibilities become separately identifiable, qualified, versioned and reusable intelligence assets. Its comparative advantages remain hypotheses. The appropriate question is not whether existing systems can cooperate, but under what conditions explicit structural method learning improves cooperation relative to competent alternatives.

![BUSI overview](../figures/Fig-001-BUSI-Overview.png)

## 2. Comparison principles

- Compare implementations rather than labels or aspirational architecture descriptions.
- Match task quality, authority, data access, professional capabilities and resource budgets.
- Allow baselines to use caching, retries, validation, dynamic routing and other ordinary engineering optimizations.
- Account for offline preparation, maintenance, learning and recovery, not only online inference.
- Separate interoperability, task coordination, relational learning and organizational evolution.
- Record negative results and conditions where a simpler architecture wins.
- Do not infer novelty from the absence of a feature in a protocol specification: applications may implement it above that protocol.

## 3. Distributed computing and service-oriented architectures

RPC, service registries, API schemas, workflow engines, distributed transactions and event-driven architectures provide mature mechanisms for organizing independent computational services. They are strong baselines for reliable cooperation. Dynamic discovery, service replacement and orchestration are not unique to BUSI.

BUSI asks whether the selection and adaptation of those arrangements can themselves become reusable intelligence objects. A fixed API with schema validation and cached discovery may be preferable for stable, repetitive work. A dynamic scheduler with health checks and failover may already solve many availability problems without partner-learning machinery.

**Baseline B01:** typed direct API with caching, validation, retry limits and deterministic orchestration. **B02:** dynamic service discovery and scheduling with equivalent observability and recovery policies. Compare H01, H02, H04 and H10 against both where applicable.

## 4. Classical multi-agent systems and negotiation

Smith's Contract Net Protocol (1980) is a direct historical predecessor for distributed task allocation through negotiation [R01]. The FIPA Contract Net interaction protocol further formalizes proposal, refusal, acceptance and related interaction semantics [R02]. These precedents make it inappropriate to characterize earlier multi-agent systems as merely exchanging simple queries.

BUSI's proposed extension is to connect negotiation with persistent directional partner knowledge, explicit obligation coverage, contract-to-method residual localization and qualified reuse of cooperation methods. A structural contract is a technical representation of responsibilities and constraints, not necessarily a legal agreement.

**B03:** Contract Net-style task allocation with capability filtering, bids, award, completion reporting and failure recovery. Include a history-aware variant that learns bidder reliability. Compare H05, H06 and H08 using identical tasks and eligibility constraints. Measure negotiation cost, assignment quality, missed obligations and recovery cost.

## 5. Collaborative planning and commitments

Grosz and Kraus's SharedPlans research addresses collaborative planning, complex group activities and the commitments involved in joint action [R03, R04]. BUSI inherits the importance of distinguishing shared objectives, individual responsibilities and coordinated execution.

The proposed engineering emphasis is on explicit transformation from a qualified contract to a cooperation method, represented by an Obligation Graph and an executable Flow Intelligence Unit (FIU). The transformation must preserve obligations, dependencies and verification criteria. A plan that covers only a subset of obligations is not qualified merely because it runs successfully.

**B04:** shared-plan or hierarchical task-planning implementation with explicit responsibilities, preconditions, execution monitoring and replanning. Compare H06 and H08. Test whether a separate contract-to-method residual representation improves diagnosis and reuse beyond ordinary plan validation.

## 6. Agent communication and contemporary interoperability

### 6.1 Agent2Agent (A2A)

The versioned A2A v0.2.3 specification describes Agent Cards for discovery and interaction configuration [R05]. Its task and message abstractions offer an existing foundation for cross-agent collaboration. BUSI should reuse such mechanisms where appropriate instead of creating an incompatible transport solely for research purposes.

A BUSI adapter could translate advertised skills into P1 capability profiles and associate task artifacts with cooperation evidence. An advertised skill is not automatically a qualified capability. P2 qualification requires evidence, conditions and version binding. P3–P5 add problem-specific, cooperation and contract information as needed. These are candidate application-layer responsibilities, not claims about limitations of all A2A deployments.

### 6.2 Model Context Protocol (MCP)

The A2A project's versioned comparison describes MCP as complementary infrastructure for accessing tools and resources [R06]. A BUSI unit may use MCP to access professional tools while using agent communication interfaces for cooperation. Tool availability, permission and suitability remain distinct.

**B05:** standards-based agent discovery and task interaction, with tool access through MCP where useful. Add cached profiles, persistent memory and validation as explicit baseline variants. Compare H02–H04 and H07 without attributing differences in transport implementation to intelligence growth.

The cited A2A version is a reproducible reference point, not a claim to be the latest specification. Exact adapter conformance and the current MCP specification must be checked before implementation.

## 7. Agent orchestration and multi-agent learning

Modern agent frameworks support role-based workflows, delegation, shared state, tool use and feedback. Multi-agent reinforcement learning studies policies that adapt through interaction; opponent modeling and ad hoc teamwork study adaptation to other participants. These are relevant comparison families, not technologies that BUSI supersedes by definition.

A BUSI experiment should distinguish parameter learning from explicit method-asset learning. Both may coexist. A learned policy can outperform a structural method, and a structural method may be easier to inspect or revise in some settings. Neither property guarantees task superiority.

**B06:** memory-enabled multi-agent orchestration with dynamic delegation, reflection and reusable workflows. **B07:** learned partner-selection or coordination policy under a matched training and inference budget. Compare H04, H05, H07–H10. Include a hybrid condition when explicit structures and learned policies can complement each other.

Specific framework versions and primary literature for these families remain a literature-review and implementation task; no feature-completeness judgment is asserted here.

## 8. Organizational learning and governance

Organizational learning provides a natural intellectual context for BUSI's distinction between individual and collective knowledge. Exploration versus exploitation, organizational memory, routines, distributed expertise and adaptation to changing membership are relevant research themes. Human organizations are reference architectures, not limiting architectures or proof that digital societies must evolve similarly.

BUSI proposes separately versioned organization methods and governance methods. An organization may learn better allocation or review procedures without acquiring additional authority. Governance-policy changes require the designated authority's approval; operational optimization must not silently change permissions.

**B08:** adaptive organizational workflow with role reassignment, organizational memory, audit and policy enforcement. Compare H09 and H10 against a static organization and a competent adaptive scheduler. Measure transfer to new members, coordination overhead, recovery, accountability and policy violations. A primary-source review of organizational learning and institutional governance is required before making stronger historical claims.

## 9. Internal SI research inheritance

| Research family | Candidate contribution to BUSI | Validation responsibility |
|---|---|---|
| DSMEI | Cross-system Mountain-Echo and perspective translation | Mapping and distributed calling |
| SISL | Multi-perspective sequential differentiation and secondary structures | Localization quality and cost |
| MET | Separation of method generation, execution and verification | Method learning and qualification |
| FIU | Executable flow structures and mother–child lineage | Cooperation method composition |
| NCII | Weak, partial and conditional inheritance | Transfer and invalidation |
| EFI | Open-ended intelligence evolution | Long-horizon growth boundaries |
| LMSI | Language-mediated structural intelligence | Interaction semantics |
| MCPMA-2027 | Professional curve-pattern research workload | Cross-domain cooperation test |

These are internal research dependencies, not independent empirical corroboration. MTE means Minimal Threshold Evolution; MET means Method Evolution and Transfer. Their roles must remain distinct. Cross-repository links and release versions should be checked at publication.

## 10. Baseline registry and hypothesis mapping

| ID | Baseline family | Main hypotheses |
|---|---|---|
| B01 | Optimized fixed API | H01–H04 |
| B02 | Dynamic discovery and scheduling | H01, H05, H10 |
| B03 | Contract Net, including history-aware variant | H05, H06, H08 |
| B04 | Collaborative planning and replanning | H06, H08 |
| B05 | Standards-based agent interaction | H02–H04, H07 |
| B06 | Memory-enabled adaptive orchestration | H04, H07–H10 |
| B07 | Learned coordination policy | H04, H05, H08–H10 |
| B08 | Adaptive organizational workflow | H09, H10 |

These IDs are local to this research registry. The B0–B3 labels in individual examples denote local experimental treatments, not aliases of B01–B08.

## 11. Controlled experimental ladder

The parent laboratory [EX-003](../examples/EX-003-Growing-Brain-Unit-Society-Lab.md) uses cumulative treatments:

| Treatment | Added mechanism |
|---|---|
| E0 | Simple query / optimized fixed API |
| E1 | Qualified handshaking |
| E2 | Persistent partner intelligence |
| E3 | Structural cooperation contracts |
| E4 | Growing interaction and cooperation methods |
| E5 | Collective learning and organization adaptation |

Cumulative comparisons estimate the incremental effect of a bundle under a particular preceding configuration. They do not establish that every component in the bundle is necessary. Run targeted ablations: progressive versus full disclosure; caller versus responder versus shared mapping; persistent versus episodic partner memory; explicit contract versus validated plan; frozen versus growing protocol methods; and fixed versus adaptive organization. For H01 and H05, add dedicated distributed-specialization and partner-localization experiments.

Use matched task streams, randomized or counterbalanced order where feasible, identical initial capabilities, and separate development and held-out evaluation. Freeze learning during held-out evaluation when measuring retained knowledge; use a separate online-adaptation evaluation to measure recovery. Report uncertainty across independent runs and determine sample sizes through pilots rather than treating the illustrative 120 episodes as a statistical guarantee.

## 12. Cost and quality accounting

Define total cost as setup + discovery + mapping + negotiation + execution + verification + learning + maintenance + recovery. Report compute time, tokens where applicable, wall-clock latency, storage and human review separately before applying any declared conversion to a common cost unit. Parallelism may reduce latency without reducing aggregate compute.

For N comparable tasks, a simple reuse model is C_fixed = N*b and C_growing = P + N*(r+u), where P is preparation, b baseline per-task cost, r reused interaction cost and u amortized maintenance and learning cost. Break-even requires b > r+u and N > P/(b-r-u). This is an analytical illustration, not measured performance. Nonstationary costs, failed calls and invalidations require episode-level accounting.

Compare costs only at matched quality and safety thresholds. Report task success, obligation coverage, wrong calls, verification failures, unauthorized actions, recovery time, transfer performance and reuse validity. A cheaper system that silently omits obligations does not demonstrate a valid advantage.

## 13. Perturbations and counterexamples

Test interface changes, stale capability claims, unavailable specialists, conflicting commitments, misleading evidence, resource scarcity and organizational bottlenecks. Include stable one-off tasks where handshake and contract overhead may dominate; repeated tasks where simple caching captures most benefits; and rapidly changing environments where learned mappings expire before amortization. Test whether centralized coordination is better for small tightly coupled workloads.

Rollback must restore a qualified configuration or suspend execution safely; it cannot undo arbitrary external effects. Partner familiarity is not authorization. A failed or unqualified learning candidate must not enter the active method library.

## 14. Reproducibility and evidence records

For every run, retain baseline ID, implementation revision, model and tool versions, dataset split, random seed, resource limits, authorization policy, method registry snapshot, task outputs, verification records and cost logs. Record deviations and failed trials. Publish a minimal deterministic test harness before adding autonomous learning.

A candidate evidence record:

```json
{
  "hypothesis_id": "H04",
  "baseline_id": "B06",
  "treatment_id": "E2",
  "comparison_scope": "matched repeated partner interactions",
  "implementation_revision": null,
  "dataset_revision": null,
  "primary_metric": "total cost at matched verified task quality",
  "evidence_refs": [],
  "status": "planned"
}
```

The example contains no experimental result. Use the evidence levels and falsification conditions in [Claims and Testable Hypotheses](CLAIMS-AND-TESTABLE-HYPOTHESES.md). A successful conformance test is not comparative evidence; a single favorable workload is not general transfer evidence.

## 15. Research positioning and open residuals

BUSI's candidate distinctive emphasis is the joint organization of directional partner intelligence, progressive cooperation localization, structural contracts, executable cooperation methods, protocol method learning and qualified organizational evolution. Each component has precedents; novelty of their combination and its utility require further literature review and experiments.

The immediate research priorities are a standards-compatible deterministic adapter, a strong cached-profile baseline, a history-aware negotiation baseline and an obligation-coverage comparison. Later work should examine policy-learning hybrids, multi-party commitments, long-term organizational adaptation and cross-domain transfer. RP-001 owns specialized interaction-protocol engineering; RP-002 (BME-GMI) links reciprocal calling and relational learning to DSMEI, RP-003 (CLCC-GBL) provides an illustrative story-and-rules comparison setting, and future RP-004–010 retain their respective research responsibilities as described in the parent research map.

## 16. Selected references and verification status

The following sources were located in a targeted public-source search. This bibliography is intentionally selective; it does not establish priority or exhaustiveness. Versioned specifications are cited to make the comparison reproducible.

- **R01.** Smith, R. G. (1980). The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver. *IEEE Transactions on Computers*, C-29(12), 1104–1113. [Author-hosted paper](https://reidgsmith.com/The_Contract_Net_Protocol_Dec-1980.pdf).
- **R02.** Foundation for Intelligent Physical Agents (FIPA). Contract Net Interaction Protocol. [Archived interaction protocol collection](https://www.eecis.udel.edu/~decker/courses/886f04/pubs/FIPA-ips.pdf). Consult the normative edition before implementing a conformant adapter.
- **R03.** Grosz, B. J., & Kraus, S. (1993). Collaborative Plans for Group Activities. *IJCAI*, 367–374. [Proceedings](https://ijcai.org/proceedings/1993/52).
- **R04.** Grosz, B. J., & Kraus, S. (1999). The Evolution of SharedPlans. *Foundations of Rational Agency*, 227–262. [DOI](https://doi.org/10.1007/978-94-015-9204-8_10); [Harvard repository](https://dash.harvard.edu/entities/publication/73120378-ed1e-6bd4-e053-0100007fdf3b).
- **R05.** Agent2Agent Protocol. [Specification v0.2.3](https://a2a-protocol.org/v0.2.3/specification/).
- **R06.** Agent2Agent Protocol. [A2A and MCP: Complementary Protocols for Agentic Systems, v0.2.3](https://a2a-protocol.org/v0.2.3/topics/a2a-and-mcp/). This is a protocol-project explanation, not a substitute for the normative MCP specification.

Further primary-source review is needed for speech-act theory, FIPA ACL semantics, organizational learning, multi-agent reinforcement learning, ad hoc teamwork, agent orchestration frameworks and emerging agent-network protocols. Record exact editions and implementation versions before comparative claims are promoted beyond proposal status.

## 17. Conclusion

BUSI should compete against the best applicable existing mechanisms, not an artificially impoverished conception of distributed intelligence. Its research opportunity lies in making cooperation-related intelligence explicit, independently learnable and subject to qualification, while preserving interoperability and governance. Whether this produces sustained collective growth at acceptable cost is an open empirical question.

**Research principle:** inherit established achievements, isolate unresolved responsibilities, and let comparative evidence determine which structural intelligence increments deserve retention.

Related: [Guiding Principles](GUIDING-PRINCIPLES.md) · [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md) · [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md).
