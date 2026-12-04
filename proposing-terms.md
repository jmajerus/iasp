# Proposing new terms

IASP's vocabulary grows from use. When you write a passage and no term says what it is doing, that may be a missing term. This page describes how to propose one and how a proposal is judged.

This is not a standards process, a vote, or an attempt to make the vocabulary complete. Proposals are field notes that may become terms later. Rejecting one is a normal outcome: it keeps the vocabulary sharp.

## What a proposal says

1. **The term.** The class token exactly as authors would write it, in the singular (`breadcrumb`, not `breadcrumbs`). Plurals belong in rendered labels, not tokens.
2. **The axis.** Is it a delivery role (Axis A: how the passage sits in the flow), a modifier (Axis B: what the passage does), or a term for a named domain (see [Domains](review.md#domains))?
3. **The intent, in one sentence.** What does this let an author say about a passage that they can't say cleanly now? This is the most important part.
4. **One or two examples.** Real or plausible prose, marked up as it would be written:

   ```markdown
   ::: {.note .breadcrumb}
   Relevant work includes Jürgen Habermas's analysis of legitimacy, David Graeber's
   reflections on bureaucratic power, and legal theory on authority and obedience.
   :::
   ```

5. **How it differs from existing terms.** Name the closest terms (`list_terms` with a `query` finds them) and say what this one does that they don't. If it overlaps one, say why the overlap is acceptable.
6. **Where it belongs.** Core, a named domain, or provisional.

## How a proposal is judged

A strong term:
- names a recurring move an author makes, not a topic;
- makes the passage's purpose less ambiguous to collaborators and readers;
- can't be replaced by a sentence of prose without losing something;
- composes cleanly with delivery roles (`note.X`, `sidebar.X`, `bridge.X`);
- puts no obligation on the reader and enforces nothing.

A weak term:
- is only a tone ("sad", "angry");
- names what a passage is about rather than what it does;
- exists mainly to get a particular rendering or UI behaviour;
- adds a near-synonym without a sharp boundary.

### Functions and topics

IASP classes say what a passage **does**: they become `dct:type` in the rendered output. What a passage is **about** belongs in `concepts="…"`, which becomes `dct:subject` and points at a concept in its own scheme (see [SKOS & multi-server provenance](https://github.com/jmajerus/iasp-mcp/blob/main/docs/semantic-output.md)):

```markdown
::: {.note .counterpoint concepts="human-work:dignity"}
```

A proposed term that names a subject (`harm`, `dignity`, `justice`) should be a concept, not an IASP class.

## Outcomes

| Outcome | What happens |
|---|---|
| Accepted for Core | Added to the `iasp` scheme as `active` and to the `core` set |
| Accepted for a domain | Added as `active` to that domain only |
| Provisional | Added with status `provisional`, to be reviewed after it has been used in real writing |
| Rejected | Not added. Recorded below with the reason, so it isn't proposed again without new arguments |

Terms are added in terminology-mcp (its `propose_term` tool). iasp-mcp picks them up through the changelog with `npm run terms`. Rendering a new term is optional: until it gets its own style, a modifier renders in the plain note box.

## Rejected proposals

| Term | Reason |
|---|---|
| `confidence.low`, `confidence.medium`, `confidence.high` | Covered by `uncertainty`; gradations weren't needed |
| `citation-needed` | A workflow flag, not an authorial move; belongs with stage hints such as `.draft` |
