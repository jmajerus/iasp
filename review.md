# IASP review: open questions

IASP is provisional (scheme version 0.1). Before it is declared stable, it gets a critical review. This file lists the questions that review has to answer. Each entry says what IASP does today and what needs deciding. When a question is settled, remove its entry and record the outcome where it belongs: the vocabulary (terminology-mcp), [IASP Core](core.md), or the implementations ([iasp-mcp](https://github.com/jmajerus/iasp-mcp), [iasp-build](https://github.com/jmajerus/iasp-build)).

Code paths below are in iasp-mcp unless another repository is named.

The public IRIs under `https://id.linkcite.org/iasp/` are already served. They may still change, though: id.linkcite.org isn't advertised yet, and renaming a term changes its IRI.

## Composition

### `note.bridge`: a delivery role used as a modifier

`bridge` is a delivery role (Axis A). Yet when `note` is already the delivery role, `bridge` is read as a modifier, giving the "bridge note" variant ([authoring guide](https://github.com/jmajerus/iasp-mcp/blob/main/docs/authoring.md)). The Lua filter (`iasp-semantics.lua`, in both implementations), iasp-mcp's Ghost renderer (`src/ghost.ts`) and its `validate_markdown` tool all apply this rule.

It is the one place where class order matters:
- `note.bridge` is a note with the bridge modifier;
- `bridge.note` is a bridge, with `note` as a second delivery role that `validate_markdown` warns about (`multiple-delivery-roles`).

Everywhere else, the classes on a block form a set and their order carries no meaning.

To decide: is a bridge note its own kind of passage? If so, a single term, or a modifier distinct from the `bridge` role, would remove the exception and the order rule along with it.

### `insight-major`: a precoordinated compound

`insight-major` is one term in the scheme, but authors write it as two classes: `note.insight.major`. `major` means something only next to `insight`: the code treats `major` as a build modifier when `insight` is present.

To decide: make `major` a general emphasis modifier that composes with any term, or keep `insight-major` as a single term and accept that it is precoordinated.

### Modifiers that stand as blocks

`example` and `definition` are modifiers (Axis B), but they can also be used on their own, as in `::: example`. Used that way, they take the place of a delivery role (`STANDALONE_MODIFIER_BLOCKS` in `src/rendering-profile.ts`).

To decide: are they modifiers with a default delivery role, or do they also belong on Axis A?

### Combining structural roles

`validate_markdown` warns when a block names two delivery roles, e.g. `{.chapter .appendix}`.

To decide: is any such pairing valid, such as an "appendix chapter"? If so, one of the pair should be a modifier, or the blocks should be nested.

## Vocabulary

### How delivery roles are ordered

`delivery-order` lists the Core delivery roles in one sequence. It is labelled a listing order: a convention for listing the roles, not a claim about where they occur in a book. Its roles are really ordered by different things:
- structural divisions (`series` ⊃ `part` ⊃ `chapter` ⊃ `section`) by nesting;
- `front-matter`, `endnotes` and `appendix` by position in the book;
- connective and parallel text (`interlude`, `bridge`, `sidebar`, `note`, `footnote`) by nothing at all.

To decide: keep the single listing order, or model the order properly. Two candidates:
- an ordered collection of four tier collections, with only the structural tier ordered (plain SKOS);
- real relations: a nesting property for the structural divisions, and a placement property (front, body, back) matching EPUB's frontmatter, bodymatter and backmatter, which IASP already links to with closeMatch.

Whether the slug `delivery-order` should change too (e.g. to `listing-order`) is undecided. If it changes, iasp-mcp's set slug and docs change with it.

### What `breadcrumb` points to

When `note.breadcrumb` was proposed, it was meant to point the interested reader to **outside work**: other authors and traditions near the argument, offered without saying the argument depends on them. The proposal's example: "Relevant work includes Jürgen Habermas's analysis of legitimacy, David Graeber's reflections on bureaucratic power, and legal theory on authority and obedience."

The term's scope note now says something else: "Pointer back to where an idea was introduced or forward to where it continues." That describes an **internal cross-reference**, which is closer to `navigation` or `transition`.

These are two different authorial moves. To decide:
- widen the scope note to cover both;
- keep `breadcrumb` for outside work and leave internal cross-references to `navigation`;
- keep `breadcrumb` for internal cross-references and propose a separate term for outside work, such as `further-reading`; or
- keep the scope note as it is and state the outside-work sense in the output instead. Every work cited inside a `note.breadcrumb` would be rendered as `cito:citesAsRecommendedReading` ([CiTO](https://sparontologies.github.io/cito/current/cito.html): "cites the cited entity as an item of recommended reading"). A breadcrumb that cites works points outside the book, and one that cites none points inside it. Authors write nothing new, and no new term is needed. See [Aligning IASP with other vocabularies](alignment.md#cito-relations-not-types).

### Links to other vocabularies

The scheme links 18 terms to EPUB structural semantics, DPUB-ARIA and WAI-ARIA, nearly all of them delivery roles. No modifier is linked to anything outside IASP.

[Aligning IASP with other vocabularies](alignment.md) proposes links to AMO (Toulmin's model of argument), DEO and DoCO, compares the modifiers with Rhetorical Structure Theory, and ends with five questions.

To decide: which proposed links to add, and the questions at the end of that page. They include what `claim` means, and whether rendered output should also state the outside types.

### Second class tokens

Some terms carry two class tokens:
- `front-matter` and `frontmatter`
- `endnotes` and `footnotes`
- `sidebar` and `aside`

To decide, for each: keep both as equals, or mark one as preferred and the other as deprecated. Note that `footnote` is also a separate term, distinct from the `footnotes` token on `endnotes`.

### How a passage's terms are stated in RDF

In rendered HTML, a passage is a `dct:Text` with one `dct:type` per IASP term ([semantic output](https://github.com/jmajerus/iasp-mcp/blob/main/docs/semantic-output.md)). This uses Dublin Core properties rather than properties minted for IASP.

To decide: keep `dct:type`, or mint IASP properties that keep delivery role and modifier apart, e.g. `iasp:deliveryRole` and `iasp:modifier`.

## Domains

### How add-on domains are added

All 63 terms are in one scheme, `iasp`, and nothing in iasp-mcp knows about domains. Early design notes proposed optional domains that add terms without changing Core. Each domain would be a declarative bundle:
- its terms;
- optional mappings to output (`epub:type`, ARIA, classes);
- optional render assets (CSS, LaTeX);
- examples that act as tests.

Rendering must never depend on a domain's assets: a domain term with no assets renders in the plain note box, as unstyled modifiers do today.

To decide:
- **Where a domain lives.** It could be a concept set in the `iasp` scheme, or a scheme of its own (e.g. `iasp-evidence`). A separate scheme gives its terms separate IRIs. A concept set keeps a single namespace.
- **Whether a document declares its domains.** For example `iasp-domains: [evidence]` in front matter. With a declaration, `validate_markdown` could hint when a term comes from a domain the document hasn't declared. Without one, every domain term is always valid.
- **Whether users can add local domains.** For example, a folder of terms and assets in their own project, merged with the built-in domains, without forking iasp-mcp.

### Candidate domains

These are the domains proposed so far. Each is checked against the heuristics in [Proposing new terms](proposing-terms.md).

| Domain | Candidate terms | Assessment |
|---|---|---|
| Evidence and provenance | `primary-source`, `secondary-source`, `testimony`, `archival`, `data`, `estimate`, `method` | Strongest candidate. These terms say what kind of support a passage gives, and they pair with the quote and holdings provenance already in the output. `confidence.*` is covered by `uncertainty`. `citation-needed` is a workflow flag and belongs with stage hints such as `.draft`, not in the vocabulary. |
| Reader navigation | `roadmap`, `summary`, `recap`, `prereq`, `pointer`, `signpost` | Mostly covered by `navigation`, `transition`, `prelude`, `closing`, `scope` and `breadcrumb`. Possible gaps: `summary` or `recap`. `prereq` overlaps `assumption`. |
| Rhetorical mode | `critique`, `rebuttal`, `concession`, `diagnosis`, `prescription`, `call-to-action`, `lament` | Near-synonyms of existing terms: `rebuttal` of `counterpoint`, `concession` of `qualification`, `diagnosis` of `diagnostic`. Possible gaps: `prescription` or `call-to-action`, `critique`, `lament`. |
| Patterns | `pattern`, `anti-pattern`, `symptom`, `mechanism`, `signature`, `intervention`, `tradeoff` | Optional by nature and only useful in pattern writing. A good first test of the domain mechanism. Open: should `pattern` and `anti-pattern` be delivery roles or modifiers? |
| Ethical stance | `harm`, `dignity`, `rights`, `agency`, `complicity`, `justice`, `care` | Fails the rule that a term names a function, not a topic. These are what a passage is *about*, and should be stated with `concepts="…"` (`dct:subject`), not as IASP classes. Recommended: reject as a domain. |

## Publication

### The scheme's description

The scheme's description doesn't yet say that IASP is provisional.

To decide: add that wording until the review is done, or leave the description as it is.

### References to the IASP Core text

The `core` collection's description cites "Semantic Vocabulary §6–7". (`delivery-order` cited §6 too; the citation was dropped when it was relabelled.) That text is now [IASP Core](core.md) in this repository; it was `docs/Semantic Vocabulary.md` in iasp-build. §6 is Delivery Roles (Axis A) and §7 is Modifiers (Axis B), and together they are exactly the `core` set's 33 terms. The description doesn't link to it, so readers of id.linkcite.org can't follow the reference.

The comments at the top of the scheme's Turtle exports (`vocab/iasp.ttl` in iasp-mcp and iasp-build) also name `iasp_tooling/docs/Semantic Vocabulary.md` as the source of truth.

The `note-variants` description has a related problem. It cites `iasp_tooling/lua/iasp-semantics.lua`, a path inside iasp-build, without naming the repository. iasp-mcp has its own port of that file at `assets/lua/iasp-semantics.lua`.

To decide: link the descriptions to IASP Core here; say what the sections contain instead of citing them; or drop the references. A GitHub file URL moves whenever the file is renamed, so a link might point to a tagged release rather than `main`.
