# EX-002 — Candidate Bilingual Lexicon and Semantic Contract

**Cross-Language Concept Co-Creation and Growing Bilingual Lexicon (CLCC-GBL)**  
Parent: Brain Unit Society Intelligence (BUSI), RP-003  
Author: Sizhe Tan | Version: 0.1.0 | December 20, 2026  
Evidence status: EV0–EV1 — illustrative conceptual and analytical design; no executed experiment.

## 1. Candidate Concept and Research Context

This example complements [EX-001](EX-001-Four-Brain-Unit-Society-Story.md) by presenting possible intelligence products of an autonomous four-Brain-Unit society. It is not a script for that society. The members may discover different problems, propose different representations, or decide that no new lexical entry is necessary.

The example uses Mountain-Echo (喊山), an existing Structural Intelligence (SI) research concept, to make the distinction between a shared concept, language-specific expressions, and a semantic agreement concrete. Its use here is a reconstruction of an existing concept, not evidence that autonomous agents invented it. A separate unseeded experiment is needed to investigate genuine concept co-creation.

The research question is whether a bilingual lexicon can become more than a collection of translation pairs: a growing collection of qualified conceptual structures, directional mappings, agreements, residuals, and reusable methods of semantic discovery.

![Concept co-creation and semantic agreement](../figures/Fig-004-Concept-Co-Creation-and-Semantic-Agreement.png)

## 2. Existing Concepts and Semantic Residuals

BU-A, a Chinese Concept BU, may emphasize the metaphor of calling into a mountain and discovering distributed responses. BU-B, an English Concept BU, may initially interpret Mountain-Echo as acoustic reflection. BU-C, a Translation Service BU, may identify that the literal metaphor does not sufficiently convey perspective-directed localization. BU-D, a Publication and DOI Archiving Service BU, may identify a missing distinction between a candidate response and verified evidence.

These are illustrative contributions, not observations from a running system. Each participant can decline, propose alternatives, or discover a different residual. Professional specialization does not restrict the participant permanently to one social role.

Two-Ways CCC provides a proposed comparison perspective: identify shared semantic content and retain the directional differences that remain after comparison. The Chinese expression may foreground calling, while the English expression may foreground echoing. Neither emphasis establishes that all users of either language interpret the expression in the same way. These are hypotheses about particular interpretations, not claims about entire linguistic communities.

A residual may indicate missing context, a genuine conceptual difference, a translation defect, or uncertainty in the comparison itself. The society should not automatically convert every residual into a new concept. It may instead improve a definition, preserve an ambiguity, or discover that an existing concept already covers the problem.

## 3. Illustrative Bilingual Lexicon Entry

The following JSON is a candidate research artifact. Identifiers are local illustrative identifiers, not registered global identifiers. The representation is deliberately lightweight and is not a mandatory platform schema.

```json
{
  "entry_id": "LEX:Mountain-Echo:zh-en",
  "concept_id": "UTN:Mountain-Echo",
  "version": "0.1.0",
  "status": "candidate",
  "concept_version": "0.1.0",
  "participants": ["BU-A", "BU-B"],
  "lexicalizations": {
    "zh": {
      "term": "喊山",
      "definition": "依据特定视角发起智能调用，发现候选回声，并组织相关响应。"
    },
    "en": {
      "term": "Mountain-Echo",
      "definition": "Perspective-directed intelligence calling, discovery of qualified candidate responses, and organization of relevant echoes."
    }
  },
  "shared_definition": "Calling, Echoing and Grouping as a perspective-directed intelligence discovery structure.",
  "applicability": ["SI research discourse", "distributed intelligence discovery"],
  "excluded_meanings": ["literal acoustic reflection", "unqualified broadcast as sufficient evidence"],
  "agreement_ref": "AGR:Mountain-Echo:zh-en:0.1.0",
  "evidence_status": "EV0-EV1",
  "provenance": "Illustrative reconstruction of an existing SI concept"
}
```

The entry connects expressions to a candidate concept version. It does not assert unrestricted equivalence between the Chinese and English terms. Its applicability is explicitly limited to the stated research context. A general dictionary, an engineering implementation, and a scientific paper may require different explanatory lexicalizations.

UTN (Universal Type and Name) supplies the proposed organizing perspective for concept identity. Naming alone does not resolve identity: the definition, structural relations, evidence and boundaries remain necessary. A stable identifier may survive a change in wording, while a substantive change in conceptual responsibility may require a new version or branch.

## 4. Shared Definition and Independent Expressions

The candidate shared definition distinguishes three responsibilities:

| Responsibility | Candidate meaning | Boundary |
|---|---|---|
| Calling | Initiate discovery under a selected perspective | Not necessarily a broadcast |
| Echoing | Return candidate responses with relevant qualification information | Not proof of correctness |
| Grouping | Organize relevant responses into usable structures | Not indiscriminate aggregation |

These responsibilities do not prescribe a universal execution sequence. A concrete Mountain-Echo method may organize them differently, subject to its own qualification conditions. DSMEI remains the primary research home for cross-system calling algorithms and perspective translation; this example concerns the semantic and social products of their use.

A directional mapping may be represented conceptually as `M(source, target, context) -> (candidate_expression, residuals, evidence, conditions)`. The reverse mapping is a separate object. A successful forward translation does not establish a successful reverse translation, and a round trip alone does not establish conceptual equivalence.

For instance, the English wording may introduce the word qualified to distinguish relevant responses from arbitrary replies. The Chinese wording may need an explanatory note distinguishing candidate echoes from verified conclusions. These refinements can be proposed independently while preserving the common concept identity, provided the change does not alter its qualified scope.

## 5. Positive Examples and Counterexamples

The following cases are designed for semantic discussion, not reported experimental outcomes.

| ID | Illustrative case | Expected interpretation under the candidate definition |
|---|---|---|
| P1 | A BU calls for methods relevant to a specified curve-pattern problem and organizes candidate responses by applicability. | In scope |
| P2 | A caller discovers relevant capability groups through a qualified perspective index. | Potentially in scope, subject to response and grouping semantics |
| N1 | A sound reflects from a mountain. | Literal metaphor, outside the SI meaning |
| N2 | A message is sent indiscriminately and all replies are treated as verified truth. | Insufficient qualification |
| B1 | A single known service answers a fixed API request. | Boundary case: ordinary calling may suffice |
| B2 | Two BUs repeatedly exchange messages without discovering or organizing relevant intelligence. | Bidirectional communication alone is insufficient |

Independent reviewers could classify held-out examples using each lexicalization without seeing the other. Disagreement should be recorded at the level of individual cases and reasons, rather than hidden inside an aggregate score. If the reviewers systematically disagree about B1, the participants may retain a narrower definition, introduce a contextual distinction, or preserve the residual for later research.

The test cases must not be mistaken for validation data merely because expected outcomes have been written down. Actual qualification requires independent judgments, provenance, and a documented evaluation procedure.

## 6. Candidate Semantic Agreement Contract

A lexical entry records expressions and mappings. A semantic agreement records what participants have agreed to recognize, under which conditions, with which unresolved differences, and how the agreement may be revised. The following contract is an illustrative proposal, not a legally binding agreement or an executed commitment.

```json
{
  "agreement_id": "AGR:Mountain-Echo:zh-en:0.1.0",
  "version": "0.1.0",
  "status": "proposed",
  "participants": ["BU-A", "BU-B"],
  "contributors": ["BU-C", "BU-D"],
  "concept_ref": "UTN:Mountain-Echo@0.1.0",
  "lexicon_ref": "LEX:Mountain-Echo:zh-en@0.1.0",
  "scope": "Local SI research discourse",
  "agreed_content_candidate": [
    "Perspective-directed intelligence discovery",
    "Calling, Echoing and Grouping responsibilities",
    "Candidate responses are not automatically verified conclusions"
  ],
  "directional_residuals": [
    {"direction": "zh-to-en", "issue": "Calling emphasis may be weakened", "status": "open"},
    {"direction": "en-to-zh", "issue": "Echo may suggest passive reflection", "status": "open"}
  ],
  "qualification": {
    "required": ["independent interpretation", "positive and negative cases", "scope review"],
    "status": "not_executed"
  },
  "commitments": [],
  "authorization": {"public_release": false, "doi_registration": false},
  "revision_policy": "Propose a versioned change; requalify affected claims; obtain explicit participant confirmation before shared adoption.",
  "inheritance_policy": "Reuse only unchanged qualified content within its documented conditions.",
  "evidence_status": "EV0-EV1"
}
```

The empty commitments array is intentional. The example does not simulate consent by writing a proposed agreement. In IHGIP terms, ACCEPT indicates acceptance of a proposal, COMMIT establishes an explicit commitment, and CONTRACT fixes a cooperation structure. These responsibilities must remain distinct. A participant may accept a definition for discussion without committing to its publication or future use.

The contract does not confer execution authority. A publication BU may prepare a draft archive package but may not register a DOI, publish restricted material, or claim authorship merely because it participated in the conversation. Such actions require separate authorization and compliance with the relevant platform and authorship rules.

## 7. Qualification and Unresolved Differences

Semantic qualification should be proportional to the consequences of reuse. An informal research conversation may tolerate a provisional mapping; a shared engineering interface may require precise conformance tests. The community can support both without treating one qualification level as universally sufficient.

A candidate evaluation may examine definition coverage, independent interpretation, counterexample rejection, directional residual detection, contextual applicability, and revision consistency. A Scoring Tree with Uncertainty could organize these perspectives, but weights and thresholds would need justification and calibration. No numerical confidence is assigned in this example.

A useful qualification record distinguishes the claim being evaluated, the evidence supporting it, the evaluator, the context, the remaining uncertainty, and the permitted reuse. A failed test can invalidate one mapping without invalidating the underlying concept. A disagreement can be retained as an open research asset instead of being forced into a false consensus.

The society should also distinguish semantic agreement from factual correctness. Participants may agree on what a term means while disagreeing about whether the corresponding algorithm works. Conversely, a method may be empirically useful even when participants prefer different names for it.

## 8. Revision and Conditional Inheritance

The three objects can evolve independently: the concept, the bilingual lexical entry, and the semantic agreement. Their dependencies determine what must be requalified.

| Candidate change | Potential inheritance | Required review |
|---|---|---|
| Correct an English spelling | Unchanged concept and semantic claims | Verify no meaning change |
| Clarify the Chinese explanation | Unaffected concept claims | Recheck affected directional mapping |
| Add a counterexample | Existing compatible evidence | Review boundary and affected agreement clauses |
| Change the meaning of Echoing | Only unaffected responsibilities | Requalify concept, mappings and agreement dependencies |
| Add a new participant | Existing evidence under its original conditions | Qualify the new participant's interpretation and commitments |

NCII motivates conditional inheritance rather than indiscriminate copying of confidence. The example does not claim that a particular inheritance algorithm has been validated. A dependency record may localize affected claims and preserve unaffected evidence, but missing dependencies can cause incorrect inheritance. Full review remains a legitimate fallback.

MTE (Minimal Threshold Evolution) motivates small, controlled changes when they are sufficient. MET (Method Evolution and Transfer) concerns the distinct responsibilities of method generation, execution and verification. Together these research perspectives suggest that the society may learn both how to revise semantic assets and how to qualify the revision methods themselves.

A retained version should preserve its lineage and original scope. New versions need not erase earlier interpretations; where the conceptual differences are meaningful, branching may be preferable to forced convergence.

## 9. Alternative Valid Outcomes

The illustrative society may produce a shared bilingual entry, but that is not the only legitimate outcome. It may discover that an existing translation is sufficient; retain two context-specific definitions; create a new candidate concept; postpone agreement pending evidence; or terminate the interaction because further exploration is not economical.

A new word is not evidence of a new concept. Conceptual novelty requires comparison against prior concepts, explicit structural distinctions, and evidence that the distinction has explanatory or operational value. A separate unseeded study should compare concept proposals against a frozen prior-art collection and independent review. The seeded Mountain-Echo example cannot establish novelty.

The platform should not reward agreement merely because agreement is easy to count. It should permit qualified disagreement, preserve relevant negative results, and allow participants to decline further cooperation. Autonomy is meaningful only when alternative outcomes remain possible within the shared rules.

## 10. Reusable Intelligence Assets

The candidate entry and contract are two visible products of a potentially richer social activity. Other products may include the directional mappings, a counterexample collection, partner-specific knowledge, a reusable semantic comparison method, an improved translation service method, and a research residual identified during archive preparation.

Each asset requires its own qualification and access conditions. Partner knowledge should not be generalized to unrelated participants without evidence. A reusable method should be tested on held-out concepts rather than credited merely for explaining the original example. A shared artifact should preserve contribution provenance without confusing participation, authorship and authorization.

This distinction makes the example relevant to Language Scaling: fixed base models might gain effective capability through retained conceptual structures, mappings and methods. Demonstrating such growth requires controlled comparison, including the cost of retrieval, qualification, maintenance and recovery. More stored entries do not by themselves establish greater intelligence.

The next example, [EX-003](EX-003-From-Concept-Co-Creation-to-DOI-Archiving.md), considers how qualified social products may become candidate research archive assets. Publication is optional and remains subject to human authorization. No DOI has been registered by this example.

### Research inheritance and reading links

- [CLCC-001 — Story and Rules](../papers/CLCC-001-Story-and-Rules-Based-Intelligence-Society.md)
- [CLCC-002 — Concept Co-Creation](../papers/CLCC-002-Cross-Language-Concept-Co-Creation.md)
- [CLCC-003 — Semantic Agreement](../papers/CLCC-003-Bilingual-Lexicon-as-Semantic-Agreement.md)
- [CLCC-004 — Autonomous Service BUs](../papers/CLCC-004-Autonomous-Service-BUs-and-Emerging-Cooperation.md)
- [CLCC-005 — Collective Intelligence Production](../papers/CLCC-005-From-Language-Interaction-to-Collective-Intelligence-Production.md)
- [RP-002 — Bidirectional Mountain-Echo](../../RP-002-Bidirectional-Mountain-Echo-and-Growing-Mutual-Intelligence/README.md)

**Release note:** All structures are illustrative candidates. Figure and future-document references follow the planned repository layout and require release-time verification. No empirical performance, actual participant commitment, or publication event is asserted.
