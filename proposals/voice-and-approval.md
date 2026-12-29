# Proposal: whose voice, and who approved it

**Status:** the first version is agreed (28 December 2026): level 0 and approval, steps 1 to 3 of the [order of work](#order-of-work). [Two smaller questions](#still-open) are open. [The first-person warning](#what-exists-today) is the only part in use so far.

## The problem

When AI agents help draft an essay that carries a person's byline, two things get lost:

- **Whose thought it is.** A sentence that says "I suspect" speaks for the person in the byline, even when an agent wrote it as its own inference.
- **Whether that person agreed to it.** Nothing records that they read the sentence and stand by it.

A contributor record doesn't help here. It says who took part in the whole work, not who is speaking in one sentence.

## The proposal in brief

1. **A rule:** in work under a person's byline, "I", "me", "my" and "myself" outside quotations mean that person. An agent never uses them for its own inference, and a sentence that uses them isn't published until that person approves its wording. An agent doesn't use "we" or "our" for its own inference either.
2. **An attribute, `voice`,** for passages that carry a person's words or thoughts. It has two values, `said` and `conveyed`.
3. **Approval kept apart from the text.** Only the person whose words they are can give it, signed in. No agent can write it, in the text or through a tool.
4. **Three levels of work for agents.** The lowest takes about 50 words of instruction, with no markup and no tool call, and it is enough by itself.

**The first version** is the lowest level and approval. `conveyed` and then `said` are added only if they turn out to be needed.

## What an agent is asked to do

The levels describe **the task, not the model**. An agent can't reliably judge its own ability, and a server often can't tell which model is calling. So whoever writes the skill or prompt picks the level, and the default is 0.

| Level | The agent… | New markup | If the agent gets it wrong |
|---|---|---|---|
| **0. Don't speak for them** | writes its own inferences without "I" or "we" | none | The server lists the sentence for the person |
| **1. Say what came from them** | also marks what the person told it | `voice="conveyed"` | An unmarked passage is treated as level 0. A false mark still needs approval |
| **2. Quote them** | also marks their exact words, and points to the record | `voice="said"` and a source | The server compares the words and reports a difference |

Two rules make mixing levels safe:

- **Leaving a mark out is never a false statement.** An unmarked passage says nothing about whose voice it is in.
- **No document records a level.** Agents working at different levels can edit the same essay, and it reads the same way to all of them.

### The whole instruction for each level

**Level 0**

> Don't write "I", "me", "my" or "myself" outside quotations, and don't use "we" or "our" for your own inference. To show that an inference isn't in a source, say so directly: "None of these authors makes this comparison." If the person's own first-person sentence is already there, leave it as it is.

**Level 1** adds:

> If the person told you something and you put it in your own words, mark it: `[the sentence]{voice="conveyed"}`. You may use "I" there. Mark only what they actually said to you. If you aren't sure, use level 0.

**Level 2** adds:

> If you use the person's exact words, mark them `voice="said"` and give the source of the record. Copy the words; don't retype them from memory.

The second sentence of level 0 matters. Phrases such as "the comparison is my own" do a useful job: they keep an inference from being mistaken for a source's claim. An agent that is only told to avoid "I" may drop that signal as well.

## Why the lowest level has to be enough

- **Smaller models slip on exactly what the upper levels need.** In the [one test so far](https://github.com/jmajerus/authoring-skills/blob/main/LITE-MODELS.md), Claude Haiku 5.5 followed whole procedures well. Its errors included a word dropped from a quotation, a wrong id, and steps skipped when its budget ran short.
- **Local models have little room.** That repository's plan expects about 16,000 tokens of context on a 16 GB machine. iasp-mcp's twelve tool definitions already take roughly 5,600 of them (estimated from their length). This proposal adds no tool and no tool argument for agents.
- **Mistyped markup reaches the reader.** Of nine ways of writing the attribute, right and wrong, four printed raw brackets in Ghost: a name without quotation marks (`by=Jane Doe`), a space before the brace, a colon in place of `=`, and round brackets in place of braces. None of them produces a specific warning today.

So the server does the work wherever it can:

| Work | Who does it |
|---|---|
| Finding first-person sentences | Server |
| Listing them when an essay is saved, even if the agent never validated it | Server |
| Working out who `voice` refers to when `by` is left out | Server, from the one human contributor |
| Warning about mistyped markup | Server |
| Comparing `said` with its record | Server |
| Not writing "I" or "we" for its own inference | Agent |
| Knowing what the person actually told it | Agent, at levels 1 and 2 |

## The `voice` attribute

```markdown
A paragraph with [one marked sentence.]{voice="conveyed"} The rest is unmarked.

::: {.note .reflection voice="conveyed"}
A whole note.
:::
```

| Value | Meaning |
|---|---|
| `said` | The person's exact words |
| `conveyed` | The person's thought, in someone else's wording |

- **It is an attribute, not a term.** An IASP class says what a passage does, and `concepts="…"` says what it is about. Whose voice it is in is a third kind of statement. An attribute can also mark one sentence, and it combines with any role or modifier.
- **`by="…"` is optional.** It names a person in the work's contributor list, and is needed only when there is more than one.
- **It doesn't mark an agent's own inference.** That would put marks on most of an agent-drafted essay. Such text stays unmarked, and the contributor record covers it.
- **`approved` is not a value.** An agent that can write an attribute could write that one too.

## Approval

An approval is a record that one person stands by one sentence. It says who approved it, when, the exact words, and any `voice` mark on them.

**How it would work**

1. An agent saves an essay with `publish_to_ghost`. The server finds the first-person sentences and any `voice` marks, and adds those not yet approved to a list.
2. The person opens the list, signs in, and answers each one: **Mine**, **Reword** or **Cut**.
3. A sentence marked **Mine** stops being reported. For the other two, the next agent that validates the essay is told what the person decided, including their new wording. Nobody has to carry messages between agents.

**What keeps it honest**

- Only a signed-in person can approve, and no agent tool can. quote-mcp already works this way: a quote saved by an agent stays off its public site until a person promotes it.
- **Signing in isn't enough.** The account has to belong to the person whose words they are: the one `by` names, or else the person in the byline. If the byline has several people and nothing says whose sentence it is, any of them can answer, and the record names the one who says **Mine**.
- An approval covers the exact words. Changing one asks again; changing only spacing, footnote numbers or the style of quotation marks doesn't.
- It covers the mark as well: the `voice` value, `by` and the source. Changing `conveyed` to `said`, or pointing to another source, makes a different claim about the person, so it asks again.
- It also covers the sentence before. "That reading is my own" means something different in another paragraph.
- It never blocks. An unapproved sentence is reported, and the essay is still saved as a draft. The person decides whether to publish it.

**Where it is kept.** The best place is provenance-mcp. It already has a database, a sign-in, and the principle that an audit record stays out of the document. iasp-mcp's database holds only a copy of the vocabulary.

**The limits**

- This guards against mistakes and against agents working through the tools. It can't stop an agent that has full control of the person's computer.
- Requests from the local network carry no sign-in today, so the approval page has to require one there too.
- The server finds "I", not ideas. It can't tell when an agent credits the person with a thought in the third person and leaves it unmarked, or states its own inference as if a source had made it. Only reading catches those.
- The server doesn't check "we" or "our". Essays often use them for people in general, and the server can't tell that from an agent speaking for the person, so most warnings would be false. The instruction is the only guard there.

## What exists today

| Piece | State |
|---|---|
| First-person warning in `validate_markdown` | Built. It repeats for approved sentences, and has some false alarms |
| The same check in `publish_to_ghost` | Missing. An agent that skips validation gets no warning, and neither does the person |
| `voice` in HTML | Kept as `data-voice` |
| `voice` in Ghost and clean Markdown | Removed, leaving the text |
| Warning for mistyped span markup | Missing |
| Approval | Missing |

## Order of work

1. **Level 0.** Run the check in `publish_to_ghost`, warn about mistyped spans, and put the level 0 instruction in the drafting skills.
2. **Approval.** The record, the page, and the check that reads it.
3. **Try it on real essays.** If the list is short and easy to answer, stop here.
4. **Level 1**, if it helps to see which sentences came from something the person said.
5. **Level 2**, only once there is somewhere to keep a person's own words from a conversation. Nothing does that now, so until then `said` is reported as unconfirmed.

### Testing the levels

Before step 4, give the same two short tasks to Claude Haiku 5.5, one local model and one large model. One task calls for an inference from two sources. The other includes three things the person said. Run each with only the level it needs, and again with all three levels. Count:

- first-person sentences that carry the agent's own inference;
- passages marked `conveyed` that the person never said;
- mistyped marks;
- inferences left looking like a source's claim.

If a model does worse at level 0 when it has seen all three, skills should give it only the level it needs. If all of them do equally well, the levels aren't worth keeping apart, and one instruction is simpler.

## Where each part would go

| Part | Goes in |
|---|---|
| What `voice`, `said` and `conveyed` mean | IASP's [authoring guide](../authoring.md#identifiers-and-other-attributes), so every tool reads them alike. IASP Core doesn't change, and leaving a passage unmarked stays valid |
| The rule about "I" and "we", and the levels | The drafting skills. They are one publisher's policy, not part of IASP |
| Checks and warnings | iasp-mcp, and iasp-build where it exports to Ghost |
| Approvals | provenance-mcp |

## Decided

Decided by John Majerus on 28 December 2026:

1. **Steps 1 to 3 are the first version.** Both `voice` values are left for later.
2. **Approval covers every `voice` mark** as well as every sentence that uses "I". A thought credited to a person needs their agreement whether or not it says "I".
3. **Readers see nothing at first.** Later, the credit line could say that the first-person sentences are the author's own, printed only when every one is approved.

Added on 29 December 2026, after review:

4. **"We" and "our" follow the same rule** for an agent's own inference, in the instruction only. The server doesn't check them.
5. **An approval covers the `voice` mark** as well as the words.
6. **Only the person whose words they are can approve them.**

## Still open

1. **Are the names right?** `conveyed` could be `reported` or `paraphrased`.
2. **Is provenance-mcp the right home for approvals?** *Recommended: yes.*
