# Aligning IASP with other vocabularies (draft)

**Status: draft for review.** Nothing on this page is in the `iasp` scheme yet. Once a row is agreed, its link is added to the term in terminology-mcp, as the existing EPUB and DPUB-ARIA links were.

Today IASP links 18 terms to outside vocabularies (EPUB structural semantics, DPUB-ARIA, WAI-ARIA), and nearly all of them are delivery roles. The modifiers, which carry most of IASP's meaning, link to nothing outside IASP. This page proposes links for them, plus a few more for delivery roles.

## Sources

| Vocabulary | Namespace | What it covers |
|---|---|---|
| [AMO](https://sparontologies.github.io/amo/current/amo.html), Argument Model Ontology | `http://purl.org/spar/amo/` | Toulmin's model of argument: claim, evidence, warrant, backing, qualifier, rebuttal |
| [DEO](https://sparontologies.github.io/deo/current/deo.html), Discourse Elements Ontology | `http://purl.org/spar/deo/` | Rhetorical parts of a (mostly scholarly) text: background, methods, conclusion, prologue… |
| [DoCO](https://sparontologies.github.io/doco/current/doco.html), Document Components Ontology | `http://purl.org/spar/doco/` | Structural parts of a document: part, chapter, section, footnote, front and back matter… |
| [CiTO](https://sparontologies.github.io/cito/current/cito.html), Citation Typing Ontology | `http://purl.org/spar/cito/` | Why one text cites another. A relation between a passage and a work, not a type of passage: see [CiTO](#cito-relations-not-types) |
| [RST](https://www.sfu.ca/rst/01intro/definitions.html), Rhetorical Structure Theory | none | Relations between spans of text. **No published IRIs**, so RST appears below for comparison only and can't be linked |

All AMO, DEO, DoCO and CiTO IRIs below were checked against each ontology's published Turtle file (December 2026). Definitions are quoted from those files.

## Match types

The links are SKOS mapping properties, as IASP's existing links are:

| Match | Meaning |
|---|---|
| `closeMatch` | Close enough to use the two interchangeably in some applications |
| `broadMatch` | The outside concept is broader than the IASP term |
| `relatedMatch` | Associated, but neither is a kind of the other |

No `exactMatch` is proposed. The outside vocabularies were mostly built for research papers, or for annotators labelling text after it was written. IASP is an author declaring intent in long-form nonfiction. Even where the meanings coincide, that difference makes `exactMatch` (which is transitive, and so spreads across every vocabulary linked to it) too strong a claim.

## Argument and reasoning

| IASP term | Proposed link | Match | RST, for comparison | Notes |
|---|---|---|---|---|
| `thesis` | `amo:Claim` | `broadMatch` | (the nucleus) | AMO: "A fact that must be established". A thesis is the central claim, so AMO's Claim is broader. |
| `claim` | `amo:Claim` | `closeMatch` | | IASP's scope note says "supporting assertion", which in Toulmin's terms is closer to evidence for the thesis. See [Questions](#questions-for-review). |
| `qualification` | `amo:Rebuttal` | `closeMatch` | Concession, Unless | AMO's Rebuttal is "Restrictions that may be applied to the claim", **not** an opposing view. That is what IASP calls a qualification. |
| `counterpoint` | none | | Antithesis, Concession | No AMO class presents an opposing view. RST distinguishes presenting an opposing view to reject it (Antithesis) from granting it ground (Concession). |
| `implication` | none | | Volitional / Non-volitional Result | |
| `synthesis` | `deo:Conclusion` | `relatedMatch` | | DEO: "A reflection on the preceding text, summarizing the evidence, arguments or premises … and their logical outcomes." DEO's Conclusion is a section of a paper; a synthesis can be any passage. |
| `contrast` | none | | Contrast | RST's multinuclear Contrast ("similar in many respects, different in a few") is a good fit, but has no IRI. |
| `reflection` | none | | Interpretation, Evaluation | |
| `integration`, `provocation` | none | | | |

## Exposition and support

| IASP term | Proposed link | Match | RST, for comparison | Notes |
|---|---|---|---|---|
| `background` | `deo:Background` | `closeMatch` | Background | DEO: "Presentation of information that is essential for understanding the situation or problem". RST: the satellite helps the reader understand the nucleus. All three agree. |
| `context` | `deo:Background` | `broadMatch` | Circumstance | RST separates the two: Background helps the reader *understand*; Circumstance *sets the framework within which* the passage is read. That distinction could sharpen IASP's own scope notes for `background` and `context`, which are near-synonyms today. |
| `methodology` | `deo:Methods` | `closeMatch` | Means | DEO's Methods is "documenting the specialized methods used", in a research paper. |
| `case-study` | `deo:Scenario` | `relatedMatch` | Elaboration | DEO: "A presentation of a use case or test, based on a real or hypothetical situation". A case study is real; a scenario may not be. |
| `example` | (already `doc-example`) | | Elaboration | |
| `usage` | none | | Enablement | RST's Enablement ("increases the reader's potential ability to perform the action") describes `usage` well. |
| `definition`, `gloss`, `analogy`, `idea`, `insight`, `insight-major`, `diagnostic`, `checklist` | none | | Elaboration (`gloss`) | WAI-ARIA's `definition` role may fit `definition`; not checked in this pass. |

## Reader navigation

| IASP term | Proposed link | Match | RST, for comparison | Notes |
|---|---|---|---|---|
| `prelude` | `deo:Prologue` | `relatedMatch` | Preparation | DEO's Prologue opens a whole work; IASP's prelude opens a passage. RST's Preparation ("makes the reader more ready") is the better fit. |
| `closing` | `deo:Epilogue` | `relatedMatch` | | Same difference of scale as `prelude`. |
| `breadcrumb`, `navigation`, `transition` | none | | | No outside vocabulary types navigation passages. For breadcrumbs that point to outside work, see [CiTO](#cito-relations-not-types). |

## Reader signals and stance

| IASP term | Proposed link | Match | RST, for comparison | Notes |
|---|---|---|---|---|
| `uncertainty` | `amo:Qualifier` | `closeMatch` | | AMO: "Words or phrases that express the degree of certainty of the claim such as 'certainly', 'possible', 'probably'". Despite the name, it matches `uncertainty`, not `qualification`. |
| `assumption` | `amo:Warrant` | `relatedMatch` | | A Warrant bridges evidence to claim and is usually left unstated. A declared premise is often a warrant made explicit. |
| `scope` | `amo:Rebuttal` | `relatedMatch` | Condition | Saying where a claim applies is a restriction on it, from the other side. |
| `notice` | (already EPUB, DPUB-ARIA) | | | |
| `limitation`, `caution`, `warning`, `disclosure`, `misuse`, `reflexive`, `responsibility` | none | | | |

## Delivery roles (DoCO)

| IASP term | Proposed link | Match | Notes |
|---|---|---|---|
| `part` | `doco:Part` | `closeMatch` | |
| `chapter` | `doco:Chapter` | `closeMatch` | |
| `section` | `doco:Section` | `closeMatch` | Not linked to anything today. |
| `appendix` | `doco:Appendix` | `closeMatch` | |
| `footnote` | `doco:Footnote` | `closeMatch` | |
| `front-matter` | `doco:FrontMatter` | `closeMatch` | |
| `back-matter` | `doco:BackMatter` | `closeMatch` | |
| `sidebar` | `doco:TextBox` | `closeMatch` | DoCO: "A space within a document that contains textual content relating to, quoting from or expanding upon the main text". DoCO has no Sidebar class. |
| `callout` | `doco:TextBox` | `broadMatch` | |
| `epigraph` | `doco:BlockQuotation` | `broadMatch` | Neither DoCO nor DEO has an Epigraph class. |

## CiTO: relations, not types

CiTO doesn't say what a passage *is*; it says how a passage relates to a work it cites. So it doesn't belong on IASP terms. It belongs in the output, next to the quote and holdings provenance already there:

```turtle
<#crumb-legitimacy> a dct:Text ;
    dct:type <https://id.linkcite.org/iasp/note> , <https://id.linkcite.org/iasp/breadcrumb> ;
    cito:citesAsRecommendedReading <http://zotero.org/users/827407/items/J2U9WJQC> .
```

The IASP term can supply the CiTO property, so authors write nothing new: every work cited inside a `note.breadcrumb` would be `cito:citesAsRecommendedReading` ("cites the cited entity as an item of recommended reading"). Other pairings are less certain and should wait for use. For example, a work cited in a `counterpoint` might be `cito:disputes`, `cito:critiques` or `cito:discusses`, and only the author knows which.

This would also settle what `breadcrumb` points to (see [IASP review](review.md#what-breadcrumb-points-to)).

## What this shows about IASP

- **The argument modifiers line up with Toulmin, with one gap.** IASP can say thesis, claim, qualification and uncertainty, but has no term for **evidence** (AMO's Evidence: "A fact that represents a foundation for the claim"). That is the gap the proposed Evidence domain would fill.
- **IASP splits finely where Toulmin lumps.** `qualification`, `scope` and `limitation` all sit near AMO's Rebuttal. That is a sign IASP's distinctions are doing work, as long as their scope notes keep them apart.
- **Some IASP terms have no equivalent anywhere checked**: `provocation`, `misuse`, `reflexive`, `responsibility`, `disclosure`, `breadcrumb`, `navigation`, `insight`, `analogy`. These are what IASP adds that the scholarly vocabularies lack: stance and reader guidance in long-form writing.
- **DEO has sections IASP has no term for**: `RelatedWork`, `ProblemStatement`, `Motivation`, `FutureWork`, `Results`. `RelatedWork` ("critical review of current knowledge by specific reference to others' work") is a heavier form of what a breadcrumb to outside work does.

## Questions for review

1. **`claim`.** IASP's scope note ("Supporting assertion") makes a claim subordinate to the thesis, which in Toulmin's terms is closer to evidence. Should the scope note change to match the common sense of "claim", or does `claim` deliberately mean a supporting claim?
2. **`background` and `context`.** Should their scope notes adopt RST's line between helping the reader understand and setting the frame of interpretation?
3. **Output.** Should rendered RDFa also state the outside types (e.g. a second `dct:type` of `amo:Rebuttal` on a `qualification` passage), or leave that to consumers who read the links in the scheme? Stating them makes passages readable by tools that know AMO but not IASP. Leaving them out keeps the output small and avoids repeating the scheme in every page.
4. **SKOS mapping to OWL classes.** SKOS mapping properties are defined between SKOS concepts, and AMO, DEO and DoCO terms are OWL classes. Linking concepts to classes this way is common practice (IASP's EPUB and ARIA links do the same with non-SKOS targets), but a strict reasoner will infer that the outside classes are also SKOS concepts. Acceptable, or should these links use a property of IASP's own?
5. **RST.** RST has no IRIs. Record its relation names in scope notes or `skos:note`s, or leave them on this page only?
