# IHGIP-006 — From Structural Contracts to Executable Cooperation

## Contract-to-Method Transformation, Qualified FIU Composition, and Growing Cooperation Intelligence

**Research series:** Intelligence Handshaking and Growing Interaction Protocols (IHGIP)  
**Parent research:** Brain Unit Society Intelligence (BUSI), RP-001  
**Author:** Sizhe Tan  
**Research date:** 2026-12-19  
**Version:** 0.1.0  
**Evidence status:** EV0–EV1 — conceptual proposal and engineering design

## Abstract

A negotiated structural cooperation contract identifies shared objectives, obligations, commitments, constraints and verification criteria. It does not necessarily identify an executable method capable of satisfying them. This paper proposes the Contract-to-Method Residual as an explicit intelligence object connecting negotiation intelligence to cooperation method intelligence. A candidate transformation architecture separates obligation analysis, method generation, qualification, authorization, execution, result verification and learning. Flow Intelligence Units (FIUs) and typed Calling Paths provide candidate representations for reusable cooperation methods, while an Obligation Graph supports responsibility coverage and dependency analysis. The architecture permits conditional inheritance, local requalification and controlled method proliferation without allowing learned methods to expand their own authority. A market-pattern research example illustrates how independently growing professional intelligence units might cooperate under a common contract. Comparative experiments are proposed to distinguish the value of method generation and reuse from the overhead of contract formation. No implemented system or measured performance advantage is claimed.

**Keywords:** Structural Intelligence; structural cooperation contract; Contract-to-Method Residual; FIU; Calling Path; method learning; obligation graph; collective intelligence; conditional inheritance.

![Structural contract and executable cooperation](../figures/Fig-006-Structural-Contract-and-Executable-Cooperation.png)

*Planned Figure 006. The illustration should preserve the distinction between contract qualification, method generation, method qualification, authorization, execution and verification.*

## 1. The problem after contract formation

The preceding paper, [IHGIP-005](IHGIP-005-Negotiation-Commitment-and-Structural-Contracts.md), treats negotiation as the generation and localization of a qualified cooperation structure. Even if every participant understands and accepts its obligations, the society may still lack a feasible procedure for fulfilling those obligations jointly.

A contract may require independent verification, a bounded resource budget and a particular deliverable without specifying the order of calls, the representation of intermediate evidence or the recovery procedure when a specialist becomes unavailable. These are method questions rather than merely contractual questions.

Traditional software frequently resolves them through a workflow designed by a programmer. That remains an important baseline. IHGIP asks which parts of this design responsibility can become explicit, learnable intelligence objects. The proposed transition is not from reliable software to unrestricted autonomous action. It is from exclusively preprogrammed cooperation toward qualified generation and reuse of cooperation methods within stable constraints.

## 2. Five distinct intelligence structures

| Structure | Primary responsibility |
|---|---|
| Structural Cooperation Contract | Specify agreed objectives, obligations and conditions. |
| Cooperation Method | Specify a candidate procedure for satisfying the contract. |
| Execution Instance | Bind a qualified method to particular inputs, participants and resources. |
| Verification Record | Record evidence of obligation satisfaction, failure and uncertainty. |
| Reusable Method Asset | Preserve a qualified method and its applicability conditions for future use. |

An Obligation Graph is a derived secondary intelligence structure supporting the first two objects. It is not a substitute for either. A method can be reused under multiple compatible contracts; a contract can admit multiple competing methods. An execution instance is historical and must not be confused with the reusable method that produced it.

This separation supports independent versioning. Changing a method need not change a contract if obligations, constraints and authorization remain satisfied. Changing a contract requires checking all dependent method qualifications. Historical verification records remain attributable to the versions actually used.

## 3. The Contract-to-Method Residual

Let a contract be represented by C = (P, O, D, R, V, K), where P denotes participants, O obligations, D dependencies, R resource constraints, V verification criteria and K other applicable constraints. Let M denote a candidate cooperation method and x the execution context.

Define a candidate residual interface:

```text
Residual(C, M, x) -> {
  uncovered_obligations,
  unresolved_dependencies,
  incompatible_interfaces,
  resource_conflicts,
  missing_verification_paths,
  authorization_gaps,
  uncertainty_and_evidence_gaps
}
```

The residual is a typed collection, not necessarily a scalar distance. Some components are hard blockers; others are uncertainties that may be tolerated under explicit conditions. A missing authorization cannot be compensated by a high similarity score. A missing verification path cannot be silently interpreted as successful execution.

An empty residual means only that the specified checks found no unresolved issue. It is not a proof of universal correctness. Qualification remains conditional on the adequacy of the checks and the validity of the evidence.

Residuals can guide further localization, mapping, negotiation or method generation. They also provide structured counterexamples for future learning. The residual should retain the contract version, method version, context and evidence supporting each finding.

## 4. Obligation Graph and responsibility coverage

Represent the obligation graph as a typed directed graph G = (O, E). Nodes identify obligations and their acceptance criteria. Edges identify prerequisite, data, verification or resource dependencies. Different edge types must not be collapsed into a single execution-order relation.

For a method with steps S, define a coverage relation A subset of O × S. A step may support several obligations, and an obligation may require several steps. Coverage is not established merely because a step carries an obligation identifier: the declared output and supporting evidence must satisfy the obligation's criteria.

The graph supports checks for missing responsibilities, unavailable prerequisites, inconsistent assignments and circular dependencies. A cycle may be legitimate if an iterative method has explicit termination conditions; otherwise it remains an unresolved execution risk.

As a secondary structure in the SISL sense, the graph can be derived offline, indexed and reused. A reverse dependency index can identify which methods and qualifications depend on a changed obligation. Local invalidation is appropriate only when the dependency representation is sufficiently complete. Uncertain dependency coverage should trigger broader requalification.

## 5. Method generation as an independent intelligence function

Method generation receives a contract, obligation graph, qualified capability profiles, partner mappings, resource constraints and a registry of reusable methods. It returns candidate methods and explicit residuals rather than an unconditional executable command.

A candidate generator may use several mechanisms:

- Retrieve a previously qualified cooperation method with compatible obligations and context.
- Adapt a mother FIU by replacing a professional child FIU with a qualified alternative.
- Compose methods from typed inputs, outputs and dependencies.
- Propose a new Calling Path using structured search or an LLM-assisted generator.
- Return a residual to negotiation when no feasible method is found within the search budget.

Generation can be performed by a caller, a specialist method-generation unit or a shared service. The architectural responsibility is distinct from physical deployment. A generator must not certify its own output solely because it produced it.

MET (Method Evolution and Transfer) motivates the separation of generation, execution and verification. The generation mechanism itself may be learned and evaluated independently of the generated method. A good generator produces useful candidates economically; it need not produce a correct candidate on every attempt.

## 6. FIU and Calling Path representations

A Flow Intelligence Unit is a candidate reusable representation of a cooperation method. A cooperation FIU may organize professional child FIUs, typed interfaces, dependencies, conditions, verification hooks and resource limits. The mother–child relation records composition or derivation; it does not confer authority.

A Calling Path represents the actual or planned sequence and branching structure of intelligence calls. It can include conditional branches, parallel independent operations, bounded retries and explicit failure exits. A path is qualified against a particular contract and context, rather than being globally trusted.

A candidate adapter maps contract obligations to FIU interfaces and path nodes. The adapter should preserve obligation identifiers, mapping versions and verification references. The contract remains the source of agreed responsibility; the FIU remains a method asset. This separation permits alternative FIUs to compete under the same acceptance criteria.

A local method may call a remote professional BU using DSMEI-style Perspective Calling. The caller-side mapping responsibility established in IHGIP-003 remains applicable. A successful mapping in one direction does not establish the validity of a reverse mapping.

## 7. Qualification and authorization gates

Before deployment, a candidate method should pass the following independent checks:

| Gate | Candidate check |
|---|---|
| Coverage | Every required obligation has a supported execution and verification path. |
| Interface | Input/output types, perspectives and versions are compatible. |
| Feasibility | Dependencies, availability and resource limits are satisfied. |
| Verification | Acceptance criteria can be evaluated with appropriate evidence. |
| Authorization | The actual calls, data access and external effects are permitted. |
| Recovery | Failure, cancellation and revision paths are bounded and explicit. |

Qualification is evidence about suitability; authorization is permission to act. Neither substitutes for the other. An authorized method may be technically unsuitable, and a qualified method may be unauthorized. A method must not acquire new permissions by composing already qualified child methods.

Qualification should record scope, versions, evidence, unresolved residuals and expiry or invalidation conditions. Where independent verification is required, the method must preserve the independence constraint rather than assigning verification to the producer for convenience.

## 8. Candidate contract-to-method adapter

The following illustrative JSON is a design example, not an implemented schema or an authorized execution request.

```json
{
  "method_id": "IHGIP006-M001",
  "method_version": "0.1.0",
  "contract_ref": "EX002-C001@draft",
  "status": "candidate",
  "steps": [
    {"id": "S1", "unit": "BU-A", "obligations": ["O1"], "depends_on": []},
    {"id": "S2", "unit": "BU-B", "obligations": ["O2"], "depends_on": ["S1"]},
    {"id": "S3", "unit": "BU-C", "obligations": ["O3"], "depends_on": ["S2"]},
    {"id": "S4", "unit": "BU-A", "obligations": ["O4"], "depends_on": ["S3"]}
  ],
  "constraints": {"max_specialist_calls": 8, "external_effects": false},
  "qualification_refs": [],
  "authorization_refs": [],
  "residuals": ["qualification_pending", "authorization_pending"]
}
```

A candidate adapter procedure is:

```text
validate contract and version
construct or retrieve obligation graph
localize compatible methods and professional capabilities
propose typed FIU composition and Calling Path
check coverage, dependencies, interfaces and verification
if blocking residual exists: return candidate and residual
record qualification under stated conditions
obtain required execution authorization
bind inputs and resources to a new execution instance
execute with bounded recovery and evidence capture
verify obligations and record unresolved outcomes
propose reusable intelligence increments for separate qualification
```

The adapter must reject execution of the illustrative draft above. Empty qualification and authorization references are not defaults granting permission. SPEC-005 will elaborate the candidate interface and conformance cases.

## 9. Execution, verification and recovery

Execution binds a method to a particular task and records actual calls, inputs, outputs, versions, resource consumption and errors. A runtime should distinguish a successful call from a satisfied obligation. An ECHO may contain a syntactically valid response that fails the contract's acceptance criteria.

Verification should operate at both obligation and integrated-result levels. A locally correct specialist result may still be incompatible with another result. The final report should distinguish verified facts, unresolved uncertainty and failed obligations.

Recovery can include a bounded retry, qualified alternative partner, local mapping revision, method substitution or return to negotiation. A substitute method requires qualification against the same contract and context. A change to obligations or authorized scope requires the appropriate contract revision and renewed commitment. Rollback of method state does not imply reversal of external effects; compensation must be explicitly supported where relevant.

## 10. Bottom-up example: market-pattern research cooperation

Consider the MCPMA-2027 research context. BU-A coordinates the research request, BU-B supplies pattern-matching intelligence, and BU-C independently evaluates statistical evidence. The purpose is to illustrate cooperation mechanics, not to validate a trading strategy or the full MCPMA algorithm.

| Obligation | Responsible unit | Candidate deliverable |
|---|---|---|
| O1 | BU-A | Frozen pattern, dataset partition and acceptance criteria. |
| O2 | BU-B | Occurrence records with indices, method version and evidence. |
| O3 | BU-C | Independent validation report with limitations and uncertainty. |
| O4 | BU-A | Integrated report preserving verification findings. |

The method first freezes the request, then invokes the pattern specialist, then sends the required evidence to the independent validator, and finally integrates the report. BU-B may internally use VIP sequence search, triggering-anchor framing and fine matching; those domain methods remain independently qualified assets. A simple deterministic exact-window matcher can serve as a test double for the cooperation adapter.

For example, a template [0,2,1,3,1] occurs at zero-based positions 0 and 6 in the synthetic sequence [0,2,1,3,1,0,0,2,1,3,1]. This is an illustrative expected result, not a completed experiment. The validator can check indexing and exact equality without claiming statistical significance. Real market evaluation would additionally require chronological separation, leakage controls, dependence-aware uncertainty and appropriate multiple-testing treatment.

If BU-C becomes unavailable, the method must not silently omit O3. It may localize a qualified alternative validator under the existing contract or report a blocking residual. If no alternative satisfies the independence requirement, the integrated report cannot claim completed independent validation.

## 11. Growing cooperation method intelligence

A verified execution can produce two distinct outputs: the task result and evidence about the cooperation method. The second output supports method learning. Useful learning objects include mapping corrections, redundant call elimination, improved dependency ordering, alternative child FIUs and better recovery policies.

A candidate learning loop is:

```text
Execution evidence -> residual localization -> method proposal
-> comparative qualification -> authorized deployment
-> verified experience -> conditional retention
```

A single successful episode is insufficient to establish broad transferability. Retained assets should specify task family, participant and interface versions, constraints, evidence and known counterexamples. NCII-style conditional inheritance provides a candidate mechanism for retaining unaffected intelligence after local changes. Weak evidence can motivate a probe, but cannot replace a required qualification gate.

MTE (Minimal Threshold Evolution) motivates controlled incremental changes with explicit acceptance thresholds. It is distinct from MET (Method Evolution and Transfer). A child method can be compared against its mother under matched conditions; unsuccessful variants should be recorded rather than silently promoted. EFI's open-ended evolution perspective motivates preserving alternative qualified branches without requiring every branch to be deployed.

## 12. Computational economy and negative cases

For N comparable cooperation episodes, let the fixed-workflow cost be NB. Let the growing-method cost be F + NR + U(N), where F includes preparation and initial generation, R is per-episode operation and verification, and U(N) includes learning, maintenance, requalification and recovery. All terms must use consistent cost units and avoid double counting.

If U(N) = Nu, the growing method is cheaper only when N(B-R-u) > F. If B-R-u is nonpositive, repeated use cannot recover a positive preparation cost under this model. For illustrative values F=40, B=15, R=8 and u=2, costs are equal at eight episodes; savings begin at nine. These values are hypothetical.

A stable fixed API workflow may be superior for repetitive tasks with known participants and no meaningful variation. Contract-to-method generation may be uneconomic for one-off tasks. Stale mappings, frequent capability changes or costly verification can erase reuse benefits. Comparative evaluation must account for task quality, failure rates and governance constraints, not merely the number of messages.

## 13. Comparative validation and falsification

Use identical base models, tools, task distributions and resource constraints wherever possible. Candidate treatments include a strong fixed workflow, qualified contract with fixed method, generated method without persistent reuse, and generated method with qualified reuse. These are local ablations, not replacements for the IHGIP EX-004 E0–E4 treatment definitions.

Measure obligation coverage, verified task success, total cost, method-generation cost, recovery cost, unauthorized-action rejection, and retained-method validity on held-out tasks. Report both successful and failed episodes. Separate the effect of contract formation from the effect of method generation and reuse.

Perturbations should include missing obligations, incompatible schemas, unavailable specialists, stale mapping versions, exhausted budgets and attempts to bypass independent verification. Test whether local requalification detects all affected dependencies. Compare against full requalification as a conservative reference.

The architecture supports IHGIP H4 (structural contract effectiveness), H5 (partner intelligence reuse) and H6 (protocol method intelligence), while directly contributing to parent BUSI H08 (cooperation method learning). A negative result is informative if generation adds overhead without improving verified outcomes, reuse propagates errors, or qualification fails to detect invalid methods. No hypothesis is considered confirmed by the design itself.

## 14. Research interfaces and open residuals

| Research interface | Candidate contribution |
|---|---|
| MET | Independent generation, execution and verification responsibilities. |
| FIU | Reusable method composition, lineage and typed execution interfaces. |
| DSMEI | Cross-system Perspective Calling and directional mapping. |
| SISL | Obligation graphs, dependency indexes and secondary intelligence structures. |
| NCII | Conditional inheritance and local requalification. |
| EFI | Open-ended method evolution and controlled retention. |
| BUSI | Collective learning, organization and governance context. |

Open questions include the completeness of obligation coverage, automatic method synthesis under uncertain capabilities, verification independence, cross-contract transfer, multi-party recovery, recursive FIU composition and the economics of qualification. Existing workflow engines, service composition, contract-based design and multi-agent planning provide important comparison families. A formal related-work review and priority assessment remain pending.

Further engineering detail belongs in [SPEC-005](../specs/SPEC-005-Contract-to-FIU-and-Calling-Path-Adapter.md), the [market-pattern cooperation lab](../examples/EX-003-Market-Pattern-Research-Cooperation-Lab.md) and [IHGIP-007](IHGIP-007-Growing-Interaction-Protocol-Intelligence.md). These are planned repository links pending completion.

## 15. Conclusion

A structural contract defines what intelligences commit to accomplish; a cooperation method defines how they can accomplish it together. The gap between these objects is not merely an implementation detail. It is a candidate intelligence-production responsibility that can be localized, represented, learned and verified.

By separating contracts, methods, execution instances, verification records and reusable assets, IHGIP proposes a path from negotiated cooperation to independently growing cooperation intelligence. The proposed architecture preserves stable responsibilities and authorization while allowing qualified methods to evolve. Its value must be established through bottom-up implementation, strong baselines and reproducible evidence.

> A society of intelligences should not only learn which partners to call, but also learn qualified methods for accomplishing shared obligations together.
