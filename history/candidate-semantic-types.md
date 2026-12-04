## Candidate new semantic types. 

> I'm going to use this thread to propose new IASP semantic types?

####

Yes — that makes sense, and this is a **good use of a dedicated thread**.

You can treat this thread as a **working registry + design review space** for *candidate IASP semantic types*, without prematurely hardening them into Core.

Below is a **lightweight proposal protocol** that stays faithful to the philosophy in *IASP Core* while keeping friction low. It’s intentionally informal and author-centric. 

------

## How to Propose New IASP Semantic Types (Suggested Convention)

### 1. State the **candidate term**

Use the exact token you’re proposing.

```
candidate: note.disclosure
```

If it’s a base modifier rather than composed, note that explicitly.

------

### 2. Identify the **axis**

Be explicit about where it lives:

- **Axis A (Delivery Role)**
- **Axis B (Modifier)**
- **Extension-only modifier** (domain-specific)

This avoids accidental axis creep.

------

### 3. Describe the **authorial intent**

Answer one sentence clearly:

> *What does this let an author say about what this passage is doing that they currently cannot say cleanly?*

This is the single most important test.

------

### 4. Give **1–2 concrete usage examples**

Prefer real or plausible prose contexts.

```
note.disclosure → “The author is revealing something personally or ethically relevant,   without claiming it as evidence or argument.”
```

or

```
sidebar.orientation → “This sidebar helps the reader re-orient after a difficult conceptual jump.”
```

------

### 5. Explain how it **differs from existing terms**

Especially important given IASP’s *non-taxonomic* stance.

- Is it **distinct** from background, notice, reflection, etc.?
- Or is it a **sharpening** that avoids overloading an existing term?

If it overlaps, say so explicitly and justify why the overlap is acceptable.

------

### 6. State whether it belongs in:

- **IASP Core (eventually)**
- **A named extension** (e.g., iasp-epistemic, iasp-patterns, iasp-ethics)
- **Provisional / experimental**

This keeps Core disciplined without blocking evolution.

------

## Evaluation Heuristics (Informal, but Useful)

A candidate is *strong* if:

- It names a **recurring authorial move**, not a topic
- It reduces **interpretive ambiguity** for collaborators
- It cannot be easily replaced by prose alone *without loss*
- It composes cleanly (e.g., sidebar.X, note.X, bridge.X)
- It does **not** smuggle in enforcement, validation, or reader obligation

A candidate is *weak* if:

- It’s purely tonal (“sad”, “angry”)
- It encodes *content* rather than *function*
- It exists mainly to drive rendering or UI behavior
- It proliferates near-synonyms without a sharp boundary

------

## What This Thread Is *Not*

To stay aligned with the Core philosophy:

- Not a standards process
- Not a voting mechanism
- Not a completeness checklist
- Not a taxonomy debate

Think of it as **authorial field notes that may harden later**.

------

## Suggested Outcome Types per Proposal

Each proposal can land in one of four states:

- ✅ **Accepted (Core-candidate)**
- 🧩 **Accepted (Extension-only)**
- 🧪 **Provisional / incubating**
- ❌ **Rejected (with rationale)**

Rejection here is healthy — it preserves semantic clarity.

------

If you like, the *next step* could be:

- proposing the **first candidate term**, or
- sketching a **named extension namespace** you expect to need (even before filling it)

Either way, this thread is a solid and appropriate place to do it.



#### 

> I'd like to propose "note.breadcrumbs", which would point to relevant additional works for the interested reader. Here's one example: ::: {.note.breadcrumb} **Breadcrumbs:** Relevant work includes **Jürgen Habermas’s** analysis of legitimacy, **David Graeber’s** reflections on bureaucratic power, and legal theory on authority and obedience. ::: or, alternatively: ::: {.note.breadcrumb .badge} Relevant work includes **Jürgen Habermas’s** analysis of legitimacy, **David Graeber’s** reflections on bureaucratic power, and legal theory on authority and obedience. ::: The second form eliminates the need for "breadcrumbs" in the title, since a BREADCRUMBS badge will be generated?

#### 

This is a **strong and well-scoped proposal**, and it fits IASP’s intent philosophy cleanly.

I’ll walk through it against the Core heuristics and then answer the *badge vs title* question.

------

## Candidate: note.breadcrumb

### Axis

- **Axis A:** note (delivery role)
- **Axis B:** breadcrumb (modifier)

✔️ Correct axis placement.

This is clearly **ancillary**, **non-argumentative**, and **reader-optional**, which is exactly what note is for.

------

## Authorial Intent (What this names that isn’t named yet)

> *“This passage exists to quietly point the interested reader toward adjacent intellectual terrain, without claiming relevance, endorsement, or argumentative dependence.”*

That is a **distinct authorial move** that currently gets overloaded into:

- note.background (too explanatory)
- note.source-note (too bibliographic)
- note.insight (too interpretive)
- prose parentheticals (hard to visually or semantically distinguish)

So yes — this names something real and recurring.

------

## Functional Distinction from Existing Terms

This is the most important part, and your proposal passes it.

### breadcrumb is **not**:

- background → does *not* explain
- definition → does *not* clarify terms
- example → does *not* illustrate
- source-note → does *not* justify claims
- counterpoint → does *not* argue
- reflection → does *not* interpret

### What it *does* do:

- Signals **intellectual adjacency**
- Encourages **voluntary exploration**
- Preserves **epistemic humility**
- Avoids “you should read this” tone

This is especially valuable in long-form nonfiction where authors want to:

- show intellectual lineage
- acknowledge parallel traditions
- avoid footnote bloat
- avoid derailing the narrative

------

## Your Example (Semantically Clean)

Your example is spot-on in intent:

> Relevant work includes **Jürgen Habermas’s** analysis of legitimacy, **David Graeber’s** reflections on bureaucratic power, and legal theory on authority and obedience.

This is:

- non-exhaustive
- non-prescriptive
- non-hierarchical
- non-instrumental

Exactly what breadcrumbs should be.

------

## On the Two Forms You Proposed

### 1️⃣ Titled form

```
::: {.note.breadcrumb} **Breadcrumbs:** Relevant work includes … :::
```

**Pros**

- Self-describing in pure text
- Survives environments without styling
- Explicit for collaborators and reviewers

**Cons**

- Slight redundancy once the semantic role is known

------

### 2️⃣ Badge-only form

```
::: {.note.breadcrumb .badge} Relevant work includes … :::
```

**Pros**

- Elegant
- Less prose clutter
- Respects the “intent ≠ prose” philosophy
- Lets tooling do the signaling

**Cons**

- Requires rendering support to be obvious to readers
- Less explicit in raw Markdown

------

## Recommended IASP Position (Balanced)

I would suggest this **soft guidance**, not a rule:

> **Authoring guidance (informative):**
> note.breadcrumb MAY optionally include a visible label (e.g. “Breadcrumbs:”) in prose.
> When tooling provides a clear visual affordance (badge, icon, marginal cue), the label MAY be omitted.

This mirrors IASP’s broader stance:

- semantics are primary
- presentation is optional
- silence is allowed

------

## Core vs Extension?

I would mark this as:

> ✅ **Accepted — Core-candidate (Modifier)**

Why?

- It is domain-agnostic
- It supports collaboration
- It appears across philosophy, history, sociology, law, science writing
- It composes cleanly (sidebar.breadcrumb, footnote.breadcrumb if ever needed)

It also aligns *perfectly* with §13 “Status and Evolution” in IASP Core.

------

## One Tiny Naming Note (Optional)

You used both:

- breadcrumb
- “breadcrumbs” (plural)

IASP tokens should stay **singular** for composability:

✔️ note.breadcrumb
❌ note.breadcrumbs

Pluralization can live in presentation if desired.

------

## Verdict

This is a **clean, justified, low-risk addition** that:

- adds expressive power
- avoids semantic sprawl
- respects IASP’s anti-normative stance

If you’d like, next we could:

- formalize a one-sentence Core definition
- list a few *anti-examples* (“do not use breadcrumb for…”)
- or sketch how breadcrumbs differ from a future reading-path or lineage modifier (if those ever arise)

But as-is: this one earns its place.