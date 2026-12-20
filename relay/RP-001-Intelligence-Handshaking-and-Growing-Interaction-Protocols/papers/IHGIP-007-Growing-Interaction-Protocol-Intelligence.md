# IHGIP-007 — Growing Interaction Protocol Intelligence

## Stable Public Protocol Skeleton, Learnable Local Interaction Methods, and Qualified Shared Extensions

**Research program:** Intelligence Handshaking and Growing Interaction Protocols (IHGIP), RP-001 of Brain Unit Society Intelligence (BUSI)  
**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** 0.1.0  
**Evidence status:** EV0–EV1 — conceptual proposal and candidate engineering design

## Abstract

An intelligence society may improve not only by improving its individual members but also by learning better methods of interaction. This paper proposes an architecture in which interaction experience becomes a source of explicit, reusable protocol method intelligence. A stable public protocol skeleton provides shared semantics; qualified shared extensions provide negotiated interoperability; and learnable local interaction methods provide independent evolutionary freedom. The architecture separates method generation, qualification, authorization, execution, verification and retention. It treats redundant exchanges, semantic mismatches, failed calls, stale partner knowledge and negotiation residuals as candidate learning signals. Progressive handshaking, directional perspective mapping, structural cooperation contracts and executable cooperation methods supply the structural substrate. A bottom-up experimental design isolates protocol learning from changes in individual base intelligence. The proposed comparative advantages remain hypotheses, including the possibility that maintenance and qualification costs outweigh savings from reuse.

**Keywords:** protocol method learning; interaction intelligence; partner intelligence; structural intelligence; progressive handshaking; conditional inheritance; interoperability; MTE; collective learning.

## 1. From using a protocol to learning an interaction method

A protocol can enable communication without enabling the participants to learn how to communicate more effectively. A fixed interaction workflow can be reliable and economical for a stable task, yet require human redesign when the task distribution, partner capabilities or semantic interfaces change. The research question is whether some of that redesign responsibility can become an explicit intelligence function of the participating systems.

This proposal does not replace networking, authentication, transport reliability or established interface contracts. It adds a method-learning layer above those mechanisms. A system should be able to identify that a particular sequence of requests repeatedly resolves the same uncertainty, that a qualified mapping is repeatedly reconstructed, or that a partner routinely needs a different problem representation. These observations can motivate candidate interaction methods rather than immediate changes to public semantics.

The distinction is important: a system that remembers a successful conversation has accumulated experience; a system that extracts, qualifies and conditionally reuses a procedure has begun to accumulate explicit method intelligence. Neither memory nor successful execution alone establishes that a new method is generally valid.

## 2. Three independent learning domains

| Domain | Learning object | Example |
|---|---|---|
| Problem-solving method learning | Domain procedure | Improve a pattern matching algorithm |
| Interaction method learning | Calling, disclosure and mapping procedure | Reuse a qualified index-convention mapping |
| Cooperation method learning | Composition and responsibility fulfillment | Improve a multi-unit research workflow |

These domains can reinforce one another without being collapsed into a single optimization objective. A better domain algorithm may require a different disclosure profile. A better interaction method may reduce the cost of discovering an appropriate domain algorithm. A better cooperation method may expose previously hidden interface requirements.

A useful experiment freezes the domain algorithm and base models while varying only the interaction method. A separate experiment can later permit domain learning. This separation is essential to attributing observed improvements to the intended mechanism rather than to an uncontrolled change in underlying capabilities.

## 3. Three scopes of protocol evolution

![Candidate stable protocol skeleton and learnable extensions](../figures/Fig-008-Stable-Protocol-Skeleton-and-Learnable-Extensions.png)

| Scope | Content | Change responsibility |
|---|---|---|
| Stable Public Protocol Skeleton | Primitive semantics, envelope, evidence and authority boundaries | Explicit compatibility and governance process |
| Qualified Shared Extensions | Negotiated profiles, composite methods and shared adapters | Qualification and confirmation by affected participants |
| Learnable Local Interaction Methods | Local selection, ordering, mapping, caching and retry policies | Local qualification within existing authority |

The stable skeleton includes the sixteen candidate primitives defined in IHGIP-002. It preserves distinctions such as ACCEPT versus COMMIT, and qualification versus authorization. Local optimization must not reinterpret these meanings. The public skeleton is stable relative to local learning, not immutable forever. Public changes require a separate versioned process.

A caller may learn to omit a redundant inquiry when a current, qualified answer is already available. It may not omit an authorization requirement merely because previous calls were successful. A shared shorthand may replace a long message only when both sides have confirmed its meaning, version and scope. A local method may change the order of independent operations without requiring a public protocol revision, provided its preconditions and obligations remain satisfied.

## 4. Interaction experience as a learning substrate

An interaction trace should record more than the text exchanged. A candidate experience record includes task context, participant and interface versions, selected P0–P5 profiles, directional mappings, primitive sequence, qualification decisions, resource consumption, outcome evidence, residuals and permitted retention scope.

The record must distinguish observations from inferred explanations. A timeout is an observation; the assertion that a partner is unreliable is an inference requiring further evidence. A successful call is evidence for that invocation, not unconditional evidence for all future calls. Records should carry provenance, uncertainty and validity conditions.

Potential learning signals include repeated questions, redundant disclosures, rejected proposals, incompatible units, missing evidence, stale profiles, failed verification and unnecessary negotiation rounds. Positive examples matter as well: a compact successful exchange may reveal a reusable composite interaction method. Negative examples constrain its applicability.

Retention is itself governed. Raw messages may contain information that cannot be reused or disclosed to other participants. The learning system should prefer permitted structural summaries and minimize retained sensitive data. An experience record is not a license to train, share or expand access.

## 5. A residual-driven protocol learning loop

![Candidate protocol method learning loop](../figures/Fig-007-Growing-Interaction-Protocol-Learning.png)

The proposed loop consists of experience collection, residual localization, candidate generation, comparative qualification, authorized deployment, verification and conditional retention. These are logical responsibilities rather than mandatory sequential network calls.

A residual can be represented as a typed object with an observed symptom, affected structure, supporting evidence, uncertainty, proposed repair and unresolved conditions. Typical residual classes are semantic mismatch, unnecessary disclosure, repeated discovery, incompatible version, negotiation ambiguity, missing verification and unauthorized action request.

Different residuals call for different methods. A stale mapping may require local requalification; a missing capability may require Mountain-Echo discovery; a resource conflict may require renewed negotiation. A failed authorization check must not be treated as an obstacle to optimize away.

The loop should also permit a no-change outcome. If a candidate cannot improve on the incumbent method under comparable conditions, the system retains the incumbent and records the counterexample. Learning is not synonymous with accepting every proposed change.

## 6. Candidate method representation

Let a protocol method be represented by

$$M=(I,P,A,D,Q,V,L)$$

where I denotes typed inputs and applicability conditions, P the primitive composition, A the required authority, D the dependencies, Q the qualification conditions, V the verification procedure and L the lineage and retention policy.

A candidate record is illustrated below. It is a design example, not a deployed interface.

```json
{
  "method_id": "IHGIP-M-007-001",
  "version": "0.1.0",
  "scope": "local",
  "status": "candidate",
  "parent_method_ref": "baseline-full-discovery",
  "public_protocol_version": "0.1.0",
  "applicability": {
    "partner": "BU-B",
    "interface_version": "1.0",
    "task_type": "pattern-occurrence-search"
  },
  "operations": ["check_cached_profile", "check_mapping_validity", "CALL", "ECHO", "VERIFY"],
  "fallback": "baseline-full-discovery",
  "required_authorization_refs": [],
  "qualification_evidence_refs": [],
  "retention_policy": "authorized-structural-summary-only"
}
```

The internal operations in this example are not additional public primitives. Empty evidence and authorization references mean that qualification and execution permission have not been established. A method registry must prevent a candidate from being dispatched as a qualified production method simply because it is syntactically well formed.

## 7. Generation, qualification and controlled deployment

MET (Method Evolution and Transfer) supplies the conceptual separation of method generation, execution and verification. IHGIP adds explicit qualification and authorization gates before deployment. Generation can use rule-based transformations, historical retrieval, search or a model-assisted proposal. No particular generator is assumed to be sufficient.

Qualification checks primitive semantics, applicability, dependency compatibility, preservation of mandatory disclosures and obligations, expected resource bounds, fallback behavior and comparative evidence. Hard constraints must be evaluated independently of a utility score. A candidate that saves tokens while bypassing an authorization gate is inadmissible regardless of its apparent efficiency.

A qualified method may still lack authorization for a particular task. Deployment requires current permissions, compatible partner versions and any necessary shared confirmation. Verification after execution checks the actual outcome, not merely whether the procedure ran to completion.

A candidate may be evaluated in a deterministic test harness, replay environment or bounded sandbox before deployment. Replay alone cannot establish live interoperability because partners may respond differently to a changed sequence. Live tests should therefore be scoped, reversible where possible and explicitly authorized.

## 8. Composite methods and MTE

Repeated interaction paths can be abstracted into composite methods. For example, a sequence of INQUIRE, DISCLOSE and VERIFY operations may become a reusable qualified capability-check method. The composite retains its constituent semantics and failure paths. Compression is not permission to hide a required commitment or evidence check.

MTE (Minimal Threshold Evolution) provides a candidate direction for controlled incremental evolution. Instead of replacing an entire protocol workflow, a system can propose a small change: reorder independent inquiries, reuse a current mapping, or select a less costly profile that still satisfies the task requirements. The proposed change is compared with its parent under explicit conditions.

A minimal change is not automatically safe. Even a single omitted message can invalidate a commitment or cause an incompatible interpretation. The threshold should therefore be defined by qualification criteria and observed evidence, not merely by the number of changed operations.

FIU-style composition and lineage may represent parent methods and qualified variants. A child method inherits only those properties supported by unchanged dependencies and applicable evidence. MET and MTE remain distinct research concepts.

## 9. Versioning, compatibility and local invalidation

Every retained method should reference the public protocol version, partner interface versions, relevant mappings and qualification evidence. A reverse dependency index can locate methods affected by a changed profile or interface. This is a candidate secondary intelligence structure consistent with SISL.

When a dependency changes, the system marks affected methods as requiring requalification. Unaffected methods may remain reusable if their validity conditions still hold. NCII-style conditional inheritance motivates this local treatment, but the dependency index must itself be checked for omissions.

A shared extension requires an explicit compatibility check and confirmation by affected participants. A version identifier alone does not prove compatibility. A fallback must also be checked against current authorization and interface conditions. Rolling back a method cannot undo external effects already produced by its execution; compensation or renewed negotiation may be necessary.

The registry should distinguish candidate, qualified, authorized-for-context, active, suspended, superseded and retired records. Qualification and authorization should be recorded separately even if a user interface summarizes them as a lifecycle state.

## 10. Bottom-up example: repeated market-pattern research cooperation

Consider BU-A, a research coordinator; BU-B, a pattern matching specialist; and BU-C, an independent statistical validation specialist. Their cooperation follows the structural responsibilities established in IHGIP-005 and IHGIP-006. The market algorithm is held fixed. This example studies interaction, not predictive market performance.

Initially BU-A discovers BU-B's capability profile, resolves index conventions and normalization requirements, and verifies the mapping. BU-A then negotiates a scoped contract with BU-B and BU-C. The contract preserves independent validation and prohibits tuning against held-out evaluation data.

After several comparable tasks, BU-A identifies repeated mapping inquiries. It proposes a local method that checks the version and validity of a retained mapping before issuing a new inquiry. If the checks succeed, it reuses the mapping. Otherwise it returns to the full discovery path. The method cannot omit independent validation or alter the agreed data split.

A later interface change from zero-based to one-based indexing invalidates the affected mapping. The reverse dependency index suspends methods relying on that convention. BU-A requalifies the mapping with a deterministic boundary test before reuse. Other methods may remain valid if their dependencies are unaffected.

This example distinguishes partner knowledge (what BU-A knows about BU-B), interaction method intelligence (how BU-A efficiently establishes a valid call), and cooperation method intelligence (how A, B and C fulfill shared obligations). Their improvements should be measured separately.

## 11. Computational economy

Let B be the mean per-episode cost of a strong fixed interaction baseline, F the initial preparation cost, R the mean recurring cost of the learned method, and U(N) the cumulative learning, qualification, maintenance and recovery cost over N episodes.

$$C_b(N)=NB,\qquad C_g(N)=F+NR+U(N).$$

If U(N)=Nu, the learned method is cheaper only when B-R-u is positive and N exceeds F/(B-R-u). For illustrative values F=40, B=15, R=8 and u=2, equality occurs at eight episodes; savings begin at nine. These numbers are hypothetical cost units, not measured results.

The comparison must account for all participants, not just the caller. It must also match task quality, verification coverage and authority constraints. Costs may include compute, tokens, communication rounds, latency, human review and recovery. Different units should be reported separately or combined using declared weights.

For one-off tasks, rapidly changing interfaces or rare high-consequence failures, a fixed method may remain preferable. A learned method may reduce average cost while increasing tail latency or failure severity. Report these distributions rather than relying solely on a mean saving.

## 12. Comparative validation and falsification

The specialized IHGIP experiment uses five cumulative treatments, distinct from the parent BUSI E0–E5 experiment.

| Treatment | Capability introduced |
|---|---|
| E0 | Fixed API or simple query baseline |
| E1 | Standardized capability discovery and task interaction |
| E2 | Progressive handshaking and structural contract |
| E3 | Persistent partner intelligence |
| E4 | Qualified protocol method learning |

Use the same base models, tools, task distribution, resource limits and independent verification criteria. Include a strong optimized fixed workflow rather than an artificially inefficient baseline. Freeze evaluation tasks before method selection. Use paired episodes and multiple seeds where stochastic behavior is involved. Record failures, rejected candidates and maintenance overhead.

Primary comparisons for this paper are E4 versus E3 and a no-retention ablation. Additional ablations remove dependency-aware invalidation or shared-extension confirmation in a safe test harness. Perturb partner availability, interface versions, task requirements and disclosure constraints. Measure task success, verification coverage, total cost, interaction rounds, incorrect calls, stale reuse, recovery cost and interoperability failures.

H6 predicts that qualified protocol method learning can lower long-run interaction cost while maintaining required quality under specified recurring conditions. H7 predicts that a stable skeleton with controlled local growth can preserve interoperability while enabling specialization. H5 concerns the related but distinct contribution of partner knowledge reuse.

These hypotheses are weakened or falsified for the tested conditions if savings disappear after accounting for maintenance, if quality degrades beyond a predefined tolerance, or if compatibility failures increase beyond the accepted bound. Any unauthorized execution or mandatory verification bypass is a hard failure. No experiments are reported as completed in this paper.

## 13. Governance and interference

Protocol learning creates a new surface for interference. A misleading partner profile may encourage an unsafe shortcut; repeated successful low-risk calls may induce an unjustified generalization to a higher-risk task; an optimizer may suppress evidence requests because they increase measured cost. The learning system must preserve uncertainty and explicit authority boundaries.

Local learning must not expand permissions. Shared extensions must not silently redefine commitment, refusal, withdrawal or verification. Governance policies require an independent change process. A participant must be able to decline an extension and retain a compatible baseline interaction route where available.

Method lineage, provenance, version checks and bounded deployment help diagnose failures, but they are not guarantees of security. Independent adversarial testing, data minimization, access control and incident recovery remain necessary. Governance intelligence may grow without authority expanding automatically.

## 14. Cross-research interfaces and open residuals

| Research framework | Candidate contribution |
|---|---|
| BUSI | Collective learning and organization-level responsibility |
| DSMEI | Directional perspective calling and cross-system mapping |
| SISL | Dependency indexes and secondary intelligence structures |
| NCII | Conditional inheritance and local requalification |
| MET | Separation of method generation, execution and verification |
| FIU | Composite methods and parent–child lineage |
| EFI | Controlled open-ended method evolution |

Open residuals include the minimality of the primitive set, automatic discovery of reusable interaction paths, semantic compression, cross-partner transfer, compatibility testing, adversarial profile disclosure, and the conditions under which new shared protocol semantics should emerge. The emergence of language through repeated calling remains a research hypothesis, not an established account of human language evolution.

Existing agent communication standards, service discovery, workflow adaptation and learned coordination provide important comparison families. Their precise current capabilities and the novelty of this proposal require a dedicated literature review. This paper does not claim that adaptive protocols or learned cooperation are unprecedented.

## 15. Conclusion

A growing intelligence society needs more than a collection of increasingly capable individuals. It may also need methods for improving how those individuals discover, understand, call and cooperate with one another. The proposed architecture makes those methods explicit learning objects while preserving stable shared semantics and independent qualification.

The central design principle is to separate the stability of public meaning from the evolutionary freedom of local methods. Qualified shared extensions bridge the two when mutual confirmation is necessary. Residual-driven generation, comparative validation, conditional inheritance and controlled deployment form a candidate engineering loop.

The research goal is not protocol change for its own sake. It is measurable improvement in qualified interaction and cooperation under shared constraints, with the ability to reject, suspend or retire changes that fail to deliver that improvement.

> Stable shared semantics should enable independently growing interaction intelligence, not prevent it.

## Related repository assets

- [IHGIP-002 — Interaction Primitives](IHGIP-002-Brain-Unit-Society-Interaction-Primitives.md)
- [IHGIP-003 — Progressive Handshaking](IHGIP-003-Progressive-Handshaking-and-Intelligence-Disclosure.md)
- [IHGIP-006 — Executable Cooperation](IHGIP-006-From-Structural-Contracts-to-Executable-Cooperation.md)
- [IHGIP-008 — Reference Architecture](IHGIP-008-Interaction-Protocol-Architecture-and-Research-Outlook.md)
- [SPEC-006 — Protocol Learning, Qualification and Versioning](../specs/SPEC-006-Protocol-Learning-Qualification-and-Versioning.md)
- [EX-004 — Growing Protocol and Partner Intelligence Lab](../examples/EX-004-Growing-Protocol-and-Partner-Intelligence-Lab.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

Future asset links and figures are planned repository references and require final release verification.
