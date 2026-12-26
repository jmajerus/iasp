# Proposing new terms

IASP's vocabulary grows from use. When you write a passage and no term says what it is doing, that may be a missing term. This page describes how to propose one and how a proposal is judged.

This is not a standards process, a vote, or an attempt to make the vocabulary complete. Proposals are field notes that may become terms later. Rejecting one is a normal outcome: it keeps the vocabulary sharp.

## What a proposal says

1. **The term.** The class token exactly as authors would write it, in the singular (`breadcrumb`, not `breadcrumbs`). Plurals belong in rendered labels, not tokens.
2. **The axis.** Is it a delivery role (Axis A: how the passage sits in the flow) or a modifier (Axis B: what the passage does)? Either way, say whether it belongs to a [domain](#domains).
3. **The intent, in one sentence.** What does this let an author say about a passage that they can't say cleanly now? This is the most important part.
4. **One or two examples.** Real or plausible prose, marked up as it would be written:

   ```markdown
   ::: {.note .breadcrumb}
   Relevant work includes Jürgen Habermas's analysis of legitimacy, David Graeber's
   reflections on bureaucratic power, and legal theory on authority and obedience.
   :::
   ```

5. **How it differs from existing terms.** Name the closest terms (`list_terms` with a `query` finds them) and say what this one does that they don't. If it overlaps one, say why the overlap is acceptable.
6. **Where it belongs.** Core, a [core add-on or a specialization](#domains), or provisional.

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

## Domains

A domain is a group of terms that go together. IASP has two kinds:

- **A core add-on** is a concept set inside the `iasp` scheme, for moves any nonfiction writer might make, such as offering evidence.
- **A specialization** is a separate vocabulary for one field, such as clinical writing, whose terms rest on that field's own practice.

No specialization exists yet. The rules are here because they reserve class names and addresses.

### Which one a term belongs to

Ask these in order, and stop at the first yes:

1. **Does a standard in the field already name it?** Point to that standard and add no term.
2. **Would a writer outside the field use it in the same sense?** Propose it for IASP, as part of a core add-on if it belongs to a group.
3. **Does its meaning rest on the field's own practice?** It belongs in a specialization.

A term in either kind still has to name what a passage does. A field's topics and its standard document sections don't qualify.

Two more rules keep related terms together. If a term's opposite is in IASP, the term belongs in IASP too. If a second, unrelated field needs a specialization's term, the term moves into IASP.

### Rules for a specialization

| Question | Rule |
|---|---|
| Where it lives | In its own scheme in terminology-mcp, published under IASP: `https://id.linkcite.org/iasp/clinical/safety-net` |
| Class names | The field's name, a hyphen, then the term: `clinical-safety-net` |
| What it may add | Modifiers only. Delivery roles stay IASP's, so every tool can still place the block |
| Falling back | Every term links to one broader IASP term (`skos:broadMatch`), and authors write that class too: `{.note .warning .clinical-safety-net}` |
| Naming it in a document | Optional: `iasp-specializations: [clinical]` in the front matter. It can help a checker, but never changes what a class means, so an included file means the same wherever it is included |
| Adding one | It needs a free name, a broader IASP term for every entry, links to the field's own standards, and two real documents that use it |
| Local ones | A project may keep its own under the same rules, with class names starting `local-` and no public address |

### Names IASP reserves

- No IASP class or address starts with a specialization's name and a hyphen, or with `local-`.
- A specialization can't take a name that an IASP class already starts with. `case`, `front`, `back`, `insight`, `sidebar` and `epigraph` are taken this way (`case-study`, `front-matter` and so on), and so is every term that is a class name by itself.

## Outcomes

| Outcome | What happens |
|---|---|
| Accepted for Core | Added to the `iasp` scheme as `active` and to the `core` set |
| Accepted for a core add-on | Added to the `iasp` scheme as `active`, and to the add-on's concept set |
| Accepted for a specialization | Added as `active` to that specialization's own scheme, with a link to a broader IASP term |
| Provisional | Added with status `provisional`, to be reviewed after it has been used in real writing |
| Rejected | Not added. Recorded below with the reason, so it isn't proposed again without new arguments |

Terms are added in terminology-mcp (its `propose_term` tool). iasp-mcp picks them up through the changelog with `npm run terms`. Rendering a new term is optional: until it gets its own style, a modifier renders in the plain note box.

## Rejected proposals

| Term | Reason |
|---|---|
| `confidence.low`, `confidence.medium`, `confidence.high` | Covered by `uncertainty`; gradations weren't needed |
| `citation-needed` | A workflow flag, not an authorial move; belongs with stage hints such as `.draft` |
| `primary-source`, `secondary-source`, `archival`, `data` | Kinds of source, not what a passage does |
| `method` | Covered by `methodology` |
| `roadmap`, `recap`, `prereq`, `pointer`, `signpost`, as a reader-navigation domain | Covered by the reader-navigation group. `summary` is already a structural class in both tools |
| `rebuttal`, `concession`, `diagnosis` | Near-synonyms of `counterpoint`, `qualification` and `diagnostic` |
| `pattern`, `anti-pattern`, `symptom`, `mechanism`, `signature`, `intervention`, `tradeoff` | Parts of a pattern entry, which a pattern catalog's own structure defines. If pattern writing ever needs markup, it would be a specialization |
| `harm`, `dignity`, `rights`, `agency`, `complicity`, `justice`, `care` | What a passage is about, not what it does. Use `concepts="…"` |

## Waiting for a passage

These aren't rejected. Each may be proposed on its own when a real passage needs it:

- `evidence`, the first term to propose for a core add-on: the vocabulary can say `claim` but has no term for what supports one;
- `testimony` and `estimate`, in the same add-on;
- `critique`, `call-to-action`, `prescription`, `lament` and a term for a recommendation.
