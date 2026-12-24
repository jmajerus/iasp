# Conformance cases

These cases say what IASP markup means, in a form any implementation can test itself against. Two tools implement IASP ([iasp-mcp](https://github.com/jmajerus/iasp-mcp) and [iasp-build](https://github.com/jmajerus/iasp-build)), in different languages. Each runs these cases, so when they disagree about what a piece of markup means, a test shows it.

The cases cover meaning only: which terms a block carries. How a term looks in a PDF, an EPUB or a web page is up to each tool, and isn't tested here.

## The cases

[blocks.json](blocks.json) holds the cases. Each one gives:

| Field | Meaning |
|---|---|
| `id` | A stable name for the case. Implementations refer to cases by it. |
| `title` | What the case shows, in one line. |
| `spec` | The section of the guide or the review that the case rests on. |
| `status` | `settled`, or `under-review` when the case rests on an open question in [the review](../review.md). |
| `markdown` | The input: a short piece of Pandoc Markdown. |
| `expect` | What the input carries: one entry per marked element, in document order (an outer block before the blocks inside it). |

Each entry in `expect` has:

| Field | Meaning |
|---|---|
| `element` | `div` for a fenced div, `heading` for a heading. |
| `delivery_roles` | The delivery roles (Axis A) the element carries, by slug. Usually one; none in some cases. Two is an authoring error, but both are still reported. |
| `modifiers` | The modifiers (Axis B), by slug. |
| `other_classes` | The element's classes that aren't IASP terms, as written. |

An element is *marked* if it has at least one class. Unmarked divs and headings don't appear in `expect`. Identifiers and key–value attributes are not terms and aren't reported.

Compare the three lists as sets. Class order carries no meaning: the cases `note-bridge` and `bridge-note` give the same terms in both orders.

A case says how markup is read, not that it is good markup. `note-bridge` names two delivery roles, which [the authoring guide](../authoring.md#combining-terms) rules out. The case checks that a tool reports both, so it can warn about them, instead of silently picking one.

Terms are given by slug, as in [the vocabulary](https://id.linkcite.org/iasp), not by the class name written in the input. For example `.insight .major` gives the modifier `insight-major`.

## Running them

Each implementation keeps a copy of `blocks.json` and runs every case through its own reading of the markup. An implementation:

- should pass every `settled` case. A failure is a bug in the implementation, or in the case.
- should report each `under-review` case it fails, and not fail its build over one. When the review settles the question, the case either becomes `settled` or changes to the answer chosen.

An implementation may keep a list of the `under-review` cases it knowingly fails, recording for each the result it gives now. Its tests then check that:

- each listed case gives exactly that result, so any other change to it is caught as well as a fix;
- each listed case is still `under-review`, so when a case is settled, the implementation has to pass it.

## Adding a case

Add a case when a question about what markup means comes up, especially one the two implementations answer differently. Point `spec` at the text that answers it. If no text does, the question belongs in [the review](../review.md) first, and the case is `under-review` until it is settled.

Don't change an `id` once implementations use it. A case whose meaning changes gets a new `id`.
