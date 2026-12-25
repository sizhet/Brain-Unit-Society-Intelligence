# BUSI-008 — From Structural Contracts to Growing Cooperation

*From Qualified Cooperation Agreements to Executable Flow Intelligence and Reusable Cooperation Methods*

**Research series:** Brain Unit Society Intelligence (BUSI)  
**Version:** v0.1.0  
**Research date:** 2026-12-19  
**Status:** Architecture proposal and testable research hypotheses; not an implemented or experimentally validated system.

## Abstract

A society of Brain Units cannot derive sustained collective power merely from discovering complementary capabilities or agreeing to cooperate. It must also translate qualified agreements into executable methods, verify their consequences, and retain useful increments of cooperation intelligence. This paper proposes a contract-to-method architecture in which a Structural Cooperation Contract defines the objectives, responsibilities, constraints and acceptance conditions of cooperation, while a separately qualified method determines how these obligations can be fulfilled. The distinction exposes a research object termed the Contract-to-Method Residual: the unresolved difference between an agreed cooperation structure and the available means of realizing it. Method Evolution and Transfer (MET), Flow Intelligence Units (FIUs), cross-system Mountain-Echo interaction and conditional intelligence inheritance provide candidate mechanisms for resolving this residual and accumulating reusable cooperation methods. A controlled market-pattern research example and a staged validation design illustrate how cooperation intelligence might grow even when the underlying Brain Units remain fixed. The proposed advantages remain hypotheses, particularly where coordination, verification and maintenance costs may exceed the benefits of reuse.

**Keywords:** Structural Cooperation Contract, cooperation intelligence, FIU, MET, Calling Path, contract-to-method residual, collective learning, method qualification, BUSI.

## 1. Research position

[BUSI-006](BUSI-006-From-Simple-Queries-to-Collective-Power.md) addresses the localization of collective power. [BUSI-007](BUSI-007-Negotiation-Commitment-and-Structural-Contracts.md) addresses negotiation, commitment and structural contracts. This paper begins where those responsibilities meet execution.

A qualified partner is not necessarily a qualified collaborator for every task. A qualified contract is not necessarily an executable method. A successful execution is not necessarily a reusable method. Each transition requires its own evidence and qualification.

The central proposition is that cooperation can become a growing intelligence object rather than remain a temporary arrangement among independently intelligent units. This proposition concerns both the quality of cooperation and the cost of discovering, organizing and executing it.

![Structural contracts and executable cooperation](../figures/Fig-006-Structural-Contracts-and-Executable-Cooperation.png)

*Figure 6. Candidate transformation from agreement and structural contract to method generation, qualification, execution, verification and learning. The diagram describes proposed responsibilities, not demonstrated performance.*

## 2. Contract and method are distinct intelligence structures

| Object | Primary responsibility | Qualification question |
|---|---|---|
| Structural contract | Specify agreed outcomes, obligations and boundaries | Are the commitments compatible, authorized and verifiable? |
| Cooperation method | Specify how obligations will be realized | Can this method satisfy the contract under its stated conditions? |
| Execution instance | Carry out a qualified method in a particular context | Did the execution respect its constraints? |
| Verification record | Evaluate outcomes and process evidence | What was fulfilled, violated or left uncertain? |
| Reusable method asset | Preserve a qualified cooperation capability | Under which future conditions may it be reused? |

A contract may specify that a statistical specialist independently validates a pattern-matching result. It need not specify the precise data partition, evidence transport format or sequence of calls. Conversely, a workflow may execute successfully while violating a contract's independence requirement. Successful execution is therefore insufficient evidence of contractual fulfillment.

A contract may reference a prequalified method. This is a useful fast path, not a reason to collapse the two structures. A reference must resolve to a compatible version and remain qualified in the current context.

A technical cooperation contract is not automatically a legally enforceable agreement, nor does it grant permissions that participants do not already possess.

## 3. Contract-to-Method Residual

Let C denote a versioned contract, X the execution context, K the currently qualified method library and M a candidate cooperation method. Define the residual as a structured collection:

```text
R(C, M, X) = {
  uncovered_obligations,
  incompatible_interfaces,
  missing_capabilities,
  unresolved_dependencies,
  resource_conflicts,
  insufficient_verification,
  authorization_gaps,
  uncertain_assumptions
}
```

The residual is not assumed to be a scalar distance. Its elements may have different types, severities and evidence requirements. A Scoring Tree may prioritize soft residuals, but hard constraints cannot be compensated for by a high aggregate score.

A residual may be resolved by selecting a known method, adapting a qualified method, calling another specialist, generating a new method, or returning to negotiation. Some residuals are irreducible under the current budget or capabilities. Explicit refusal or contract revision is then preferable to fabricated feasibility.

Residuals also arise during execution. A changed partner interface, unavailable data or unexpected cost can invalidate an earlier qualification. Such events must be recorded against the actual contract and method versions.

## 4. A candidate transformation architecture

```text
Negotiated Agreement
        |
Qualified Structural Contract
        |
Contract Decomposition and Residual Localization
        |
Method Retrieval / Adaptation / Generation
        |
Method Qualification ---- failure ----> Revise / Renegotiate / Stop
        |
Authorized FIU / Calling Path Execution
        |
Outcome and Process Verification
        |
Cooperation Experience
        |
Candidate Method Learning and Retention
        |
Qualified Method Library --> Future Cooperation
```

The architecture separates the control plane from execution and evidence responsibilities. The control plane selects candidate methods, manages budgets and determines when qualification or renegotiation is required. Execution units perform bounded operations. Verification units evaluate evidence against contract requirements and record uncertainty. These are logical responsibilities; they need not be separate physical agents.

The architecture supports recursive decomposition: a contract obligation may require a child cooperation method, which may itself require a subordinate contract. Recursion must be bounded by resource limits, authority and termination rules.

## 5. Contract decomposition and obligation coverage

A contract-to-method adapter first translates contract obligations into a typed obligation graph. Nodes represent required outcomes or constraints; edges represent dependencies, precedence, data flow or separation-of-duty requirements.

For each obligation, the adapter identifies a responsible role, an executable operation or method reference, required inputs, expected outputs and an evidence predicate. Global obligations, such as total cost or confidentiality, must also be checked across the graph rather than only at individual nodes.

A candidate coverage map may take the form:

| Obligation | Method component | Evidence | Gate |
|---|---|---|---|
| Find candidate patterns | Pattern search FIU | Candidate IDs and search trace | Required |
| Validate on held-out data | Independent validation FIU | Dataset partition and validation report | Required |
| Stay within resource budget | Budget controller | Metered usage | Required |
| Improve response time | Cached mapping adapter | Latency measurements | Soft objective |

Coverage is a necessary but insufficient condition for qualification. The components must also be mutually compatible, executable and authorized. The graph should preserve traceability from each obligation to the evidence used to assess it.

## 6. FIUs as candidate executable cooperation units

A Flow Intelligence Unit is treated here as a structured method-bearing unit with identifiable interfaces, execution responsibilities and evidence outputs. A cooperation FIU may coordinate several specialized FIUs rather than implement their internal algorithms.

A candidate cooperation FIU contains:

- A contract reference and applicability conditions.
- A role-to-capability mapping and versioned interfaces.
- A Calling Path or dependency graph with bounded branching.
- Input, output, resource and authorization constraints.
- Verification hooks, exception handling and provenance.
- A method lineage linking the unit to its parent methods and qualification records.

The mother-child FIU relationship provides a candidate organization for reusable cooperation methods. A mother FIU may express a general research cooperation pattern; child FIUs specialize it for particular datasets, partners or verification policies. A child must not inherit qualifications outside their evidence-supported scope.

A Calling Path is the operational organization of calls, not necessarily a fixed linear sequence. Conditional calls, parallel independent operations and bounded retries may be useful. A path is qualified relative to the contract, context and permitted operations.

## 7. Candidate adapter interface

The following illustrative JSON is a research design, not a finalized schema or executable configuration.

```json
{
  "method_id": "cooperation-method-001",
  "method_version": "0.1.0",
  "contract_ref": {"id": "contract-001", "version": "1"},
  "context_ref": "context-001",
  "status": "candidate",
  "roles": ["problem-owner", "pattern-specialist", "independent-validator"],
  "steps": [
    {"id": "s1", "role": "pattern-specialist", "operation": "pattern-search", "depends_on": []},
    {"id": "s2", "role": "independent-validator", "operation": "held-out-validation", "depends_on": ["s1"]},
    {"id": "s3", "role": "problem-owner", "operation": "evidence-review", "depends_on": ["s2"]}
  ],
  "obligation_coverage_refs": ["coverage-001"],
  "qualification_refs": [],
  "authorization_refs": [],
  "resource_policy_ref": "budget-001",
  "exception_policy": "stop-and-review",
  "lineage_refs": []
}
```

The empty qualification and authorization references deliberately prevent execution. A runtime must resolve and validate those references, not merely check whether fields exist. The interface should also bind input and output schemas, evidence predicates and actual participant identities before activation. [SPEC-004](../specs/SPEC-004-Growing-Protocol-and-Cooperation-Method-Interface.md) is the intended core specification home; RP-001 and RP-006 can develop machine-readable schemas and conformance tests.

## 8. MET and cooperation method generation

MET (Method Evolution and Transfer) distinguishes method generation, execution and verification. Applying this separation to cooperation prevents an attractive proposal from being treated as a demonstrated method.

Method generation may begin with retrieval from a library of qualified cooperation structures. If a sufficiently similar contract exists, the system can reuse the method subject to contextual requalification. If not, a generator may propose a structural delta: replace a specialist, insert an adapter, alter a dependency or add a verification operation.

Differential Trees may organize method families by meaningful differences in contract requirements and execution contexts. Two-Ways CCC may help identify common reusable components and directional differences requiring adaptation. These are candidate SI tools, not assumptions that similarity implies correctness.

The generator should prefer a small, inspectable change when appropriate, but larger structural changes remain possible when the residual cannot be resolved locally. MTE (Minimal Threshold Evolution) is a distinct research concept from MET; it motivates controlled incremental evolution subject to qualification thresholds, not a guarantee that small changes are safe.

## 9. Cross-system interaction and partner intelligence

DSMEI provides a candidate interaction model for calling specialized intelligence across independently organized systems. Cooperation methods can use Mountain-Echo Calling, Echoing and Grouping to locate alternative capabilities when a planned role becomes unavailable.

Caller-side Perspective Mapping remains the default responsibility: the caller learns how to express a request in the responder's qualified interface. The responder publishes supported capabilities and constraints, and both sides verify the interaction. The physical computation of mapping may be delegated to an adapter or shared service without transferring accountability.

Partner Intelligence from [BUSI-005](BUSI-005-Growing-Partner-Intelligence.md) may retain successful mappings, observed performance and known limitations. Cooperation methods may reference this knowledge, but must check freshness and scope. Familiarity is not authorization, and a previously successful call is not proof of current capability.

## 10. Qualification, activation and exception handling

Candidate methods pass through distinct states: proposed, structurally checked, contextually qualified, authorized, active, completed or suspended, and verified or rejected. Qualification and authorization are independent gates.

Structural checks cover obligation coverage, dependency consistency and interface compatibility. Contextual checks cover partner availability, data validity, budget, uncertainty and applicable permissions. Execution monitors enforce the actual constraints and capture evidence.

An exception may trigger a bounded retry, substitution by a prequalified alternative, suspension, or renegotiation. Changes that affect obligations, commitments or permissions require the appropriate participant approval. Method-local changes may be permitted under the existing contract only when its adaptation policy explicitly allows them.

Rollback restores a previously qualified method configuration when feasible; it does not automatically reverse external effects. Irreversible operations require separate controls, and compensation or human review may be necessary. A system must not claim a successful rollback without evidence.

## 11. From execution evidence to growing cooperation intelligence

A completed cooperation instance produces more than a task result. It can produce evidence about partner suitability, mapping quality, coordination cost, dependency structure and verification effectiveness.

Three learning loops are proposed:

1. **Interaction learning:** improve how participants discover, understand and call one another.
2. **Cooperation method learning:** improve how responsibilities, operations and verification are composed to fulfill contracts.
3. **Organization learning:** improve how roles, resources and governance are organized across repeated cooperation instances.

These loops interact but should remain separately measurable. A shorter interaction may leave the cooperation method unchanged; a better method may not require any change to the public protocol; an organizational change may improve throughput while increasing local coordination cost.

A candidate method-learning record should contain the original context, contract and method versions, observed residual, proposed delta, evaluation evidence, applicability conditions and decision to retain or reject. Negative experience is valuable: it can establish exclusion conditions and prevent repeated unsuccessful calls.

[BUSI-009](BUSI-009-Growing-Interaction-Protocol-Intelligence.md) owns the deeper protocol-learning question. [BUSI-010](BUSI-010-From-Collective-Intelligence-to-Collective-Learning.md) extends retained increments to collective learning and inheritance.

## 12. Conditional inheritance and independent growth

NCII (Node CCC Intelligence Inheritance) motivates the reuse of partial and conditional evidence rather than unconditional copying of intelligence. A cooperation method learned with one partner may transfer to another if the relevant capability, interface and verification conditions remain compatible.

A method library should distinguish directly verified evidence, inherited evidence, and unresolved assumptions. Inherited evidence can prioritize a candidate but cannot substitute for mandatory qualification. A new child method may retain some parent components while invalidating others. Provenance and versioning make such partial inheritance inspectable.

This organization permits different specialist units and cooperation methods to evolve independently. A changed specialist need not force the entire society to relearn every method, provided affected dependencies can be localized and requalified. The expected benefit is a hypothesis about modularity and maintenance cost, not an established result.

## 13. Bottom-up example: market-pattern research cooperation

Consider three Brain Units: A owns a market-pattern research question; B specializes in MCPMA-2027 pattern matching; C specializes in independent statistical validation. The example uses historical or synthetic data for research, not trading recommendations.

A qualified contract requires B to identify occurrences of a specified target pattern and C to evaluate their reliability using a held-out partition. A must receive a traceable report containing candidate occurrences, validation evidence and limitations. The contract sets a compute budget and prohibits use of held-out outcomes to tune the initial search.

The adapter retrieves a candidate method that invokes B's event-sequence search, triggering-anchor framing and fine matching, then sends the candidate occurrence identifiers to C. A residual is discovered: B exports time indices in its local coordinate system, while C expects stable dataset identifiers. A mapping adapter is proposed and tested on a small synthetic fixture. C independently checks the partition and rejects any candidate that crosses the prescribed data boundary.

After qualification and authorization, the method executes. Suppose the result meets the acceptance conditions but repeated conversion of identifiers accounts for unnecessary interaction cost. A candidate method delta caches the verified mapping for the same dataset and interface versions. The next execution checks those versions before reuse. If B changes its export format, the mapping is invalidated and requalified rather than silently reused.

This example illustrates the separation between the domain algorithm, the cooperation contract, the executable cooperation method and the learned method increment. It does not report an actual experiment or claim predictive value for market patterns.

## 14. Computational economy

Let the total cost of one cooperation instance include discovery, mapping, negotiation, method generation, qualification, execution, verification and maintenance. All participant costs and shared infrastructure costs should be counted under a common measurement policy.

For N comparable tasks, a simplified reuse model is:

```text
C_baseline(N) = N * c_baseline
C_growing(N)  = F + N * c_reuse + M(N)
```

F is the initial learning and qualification investment; M(N) is cumulative maintenance and requalification cost. Reuse is economically favorable only when N times the per-task saving exceeds F + M(N), with task quality and safety maintained.

For illustration, if baseline cost is 100 units per task, qualified reuse costs 65, initial investment is 210, and maintenance is 5 per task, the net saving is 30 per task. Break-even occurs at seven tasks; strictly positive savings begin at eight. These numbers are synthetic and do not estimate real system performance.

A one-off task may favor direct interaction. Rapid partner change may make maintenance dominant. A costly verification requirement may remain essential even after many successful executions. The system should learn when not to reuse as well as when to reuse.

## 15. Testable hypotheses and validation design

The following sub-hypotheses refine the core BUSI hypotheses concerning structural contract qualification and cooperation method learning; their identifiers are local to this paper.

| ID | Hypothesis | Evidence and possible falsifier |
|---|---|---|
| 008-H1 | Explicit obligation coverage reduces execution deviations | Compare matched tasks with and without coverage checks; no reduction or worse outcomes challenges the claim |
| 008-H2 | Residual-guided adaptation reduces method-generation cost | Compare against full regeneration at equal acceptance quality; higher total cost challenges the claim |
| 008-H3 | Qualified method reuse reduces repeated cooperation cost | Measure cumulative cost including maintenance; persistent negative net savings challenges the claim |
| 008-H4 | Conditional inheritance improves recovery after partner changes | Compare selective requalification with full relearning; undetected invalid reuse or slower recovery challenges the claim |

Use the common BUSI E0–E5 progression defined in [EX-003](../examples/EX-003-Growing-Brain-Unit-Society-Lab.md): simple query/fixed API, qualified handshaking, persistent partner intelligence, structural contracts, growing interaction and cooperation methods, and collective learning with organization adaptation. For this paper, E3 versus E4 is the primary comparison. Additional ablations should separate contract coverage, method retrieval, residual-guided adaptation and protocol learning.

Keep underlying models, task sets, tools and resource budgets comparable. Include a strong fixed workflow baseline, a direct orchestration baseline and a method-regeneration baseline. Randomize task order where feasible, use repeated trials and report uncertainty. Reserve unseen task variants and partner changes for transfer evaluation. Do not use evaluation outcomes to tune the tested methods without recording a separate development phase.

Primary metrics include contract fulfillment, hard-constraint violations, task quality, total cost, qualification overhead, reuse rate, invalid reuse rate and recovery cost. Record failures and rejected candidates, not just successful runs. A cost improvement that depends on weaker verification or unauthorized execution does not count as a qualified improvement.

## 16. Open residuals and research responsibility

Important unresolved questions include the completeness of obligation decomposition, the tractability of multi-party method generation, evidence composition across recursive FIUs, safe adaptation during execution, and the transferability of cooperation methods across independently evolving organizations. Verification itself may require cooperation, raising questions about independence and recursive verification costs.

BUSI owns the society-level architecture and the relationship between cooperation and collective learning. MET owns the general separation of method generation, execution and verification. FIU owns method-bearing flow structures and lineage. DSMEI owns cross-system interaction and perspective translation. NCII owns conditional inheritance mechanisms. MCPMA-2027 supplies a domain-specific research scenario.

RP-001 — Intelligence Handshaking and Growing Interaction Protocols (IHGIP) retains responsibility for protocol semantics, state transitions and contract-to-execution interface details. RP-006 — Negotiation, Contracts and Cooperation Method Learning is the proposed home for specialized multi-party contract synthesis, residual-guided method generation, method libraries and cooperation experiments. RP-009 and RP-010 can extend collective inheritance and laboratory validation respectively.

These links follow the principle of one primary research home with multiple qualified research links. They are research directions, not assertions of completed integrations.

## 17. Conclusion

A structural contract defines what cooperation should accomplish and under which conditions. A qualified cooperation method determines how it can be accomplished. Execution and verification establish evidence about what actually happened. Method learning determines which intelligence increments deserve retention and under what conditions they can be reused.

The proposed BUSI architecture makes these responsibilities explicit and separately evolvable. Its central research opportunity is not simply to automate cooperation, but to make cooperation itself a persistent, qualified and growing intelligence capability.

> A society of intelligence may grow not only by acquiring more capable members, but also by learning better methods of cooperating among the members it already has.

The next research step is to investigate how the interaction protocols supporting these methods can themselves become learning objects.

**Next paper:** [BUSI-009 — Growing Interaction Protocol Intelligence](BUSI-009-Growing-Interaction-Protocol-Intelligence.md).

---

**Evidence note:** All proposed architectures, interfaces, hypotheses and numerical examples in this paper are conceptual or illustrative. No empirical validation is claimed. Formal comparison with existing workflow synthesis, service composition, multi-agent coordination and protocol-learning research belongs in [BASELINES-AND-RELATED-WORK.md](../research/BASELINES-AND-RELATED-WORK.md).
