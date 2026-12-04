# IASP: Informative Authoring Semantics Profile

IASP gives authors names for *what a passage of long-form nonfiction is doing*. It has two axes, which authors combine as Pandoc classes (`::: note.insight`, `::: sidebar.example`):

- **Delivery roles** (Axis A): how a passage sits in the flow of the text, such as `chapter`, `sidebar`, `note` or `bridge`.
- **Modifiers** (Axis B): the work the passage does, such as `thesis`, `counterpoint`, `example` or `uncertainty`.

IASP is informative: it offers guidance and enforces nothing, and leaving a passage unmarked is always valid. It is provisional at version 0.1. The questions to settle before it is declared stable are in [the review](review.md).

This repository holds the profile itself. The tools that implement it, and the vocabulary data, live elsewhere (see [Where the rest lives](#where-the-rest-lives)).

## Documents

| Document | What it covers |
|---|---|
| [IASP Core](core.md) | The profile: its philosophy, the two axes, the 33 Core terms, composition, and why silence is allowed |
| [Authoring with IASP](authoring.md) | How to write the markup, combine terms and choose between close terms, for any tool |
| [Proposing new terms](proposing-terms.md) | How to propose a term, how proposals are judged, and what has been rejected |
| [Review: open questions](review.md) | What has to be decided before IASP is declared stable, including add-on domains |
| [Aligning with other vocabularies](alignment.md) | Draft links from IASP terms to AMO, DEO, DoCO and CiTO, with Rhetorical Structure Theory for comparison |
| [History](history/) | Early design conversations, kept for the record |

## Where the rest lives

| What | Where |
|---|---|
| The vocabulary (authoritative): every term, its definition, relations and concept sets | The `iasp` scheme in terminology-mcp |
| Public identifiers: each term's IRI, its page, and Turtle or JSON-LD | [id.linkcite.org/iasp](https://id.linkcite.org/iasp) |
| Book builds: a Python CLI for multi-chapter manuscripts, PDF, EPUB and KDP | [iasp-build](https://github.com/jmajerus/iasp-build) |
| Authoring server: an MCP server that composes, validates and renders IASP markup | [iasp-mcp](https://github.com/jmajerus/iasp-mcp) |

IASP Core defines the 33 Core terms. The scheme in terminology-mcp also holds the build extensions, note variants and grouping concepts. Those are defined there, not here, so this repository doesn't repeat them.

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md), the license IASP Core was published under in iasp-build.
