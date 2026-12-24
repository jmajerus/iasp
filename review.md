# IASP review: open questions

IASP is provisional (scheme version 0.1). Before it is declared stable, it gets a critical review. This file lists the questions that review has to answer. Each entry says what IASP does today and what needs deciding. When a question is settled, remove its entry and record the outcome where it belongs: the vocabulary (terminology-mcp), [IASP Core](core.md), or the implementations ([iasp-mcp](https://github.com/jmajerus/iasp-mcp), [iasp-build](https://github.com/jmajerus/iasp-build)).

The public IRIs under `https://id.linkcite.org/iasp/` are already served. They may still change, though: id.linkcite.org isn't advertised yet, and renaming a term changes its IRI.

## Vocabulary

### What `breadcrumb` points to

When `note.breadcrumb` was proposed, it was meant to point the interested reader to **outside work**: other authors and traditions near the argument, offered without saying the argument depends on them. The proposal's example: "Relevant work includes Jürgen Habermas's analysis of legitimacy, David Graeber's reflections on bureaucratic power, and legal theory on authority and obedience."

The term's scope note now says something else: "Pointer back to where an idea was introduced or forward to where it continues." That describes an **internal cross-reference**, which is closer to `navigation` or `transition`.

These are two different authorial moves. To decide:
- widen the scope note to cover both;
- keep `breadcrumb` for outside work and leave internal cross-references to `navigation`;
- keep `breadcrumb` for internal cross-references and propose a separate term for outside work, such as `further-reading`; or
- keep the scope note as it is and state the outside-work sense in the output instead. Every work cited inside a `note.breadcrumb` would be rendered as `cito:citesAsRecommendedReading` ([CiTO](https://sparontologies.github.io/cito/current/cito.html): "cites the cited entity as an item of recommended reading"). A breadcrumb that cites works points outside the book, and one that cites none points inside it. Authors write nothing new, and no new term is needed. See [Aligning IASP with other vocabularies](alignment.md#cito-relations-not-types).
