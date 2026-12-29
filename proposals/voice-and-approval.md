# Proposal: whose voice, and who approved it

**Status, 29 December 2026:** level 0 is in use. Approval is an [optional setting](https://github.com/jmajerus/provenance-mcp/blob/main/docs/approvals.md), off by default, for work that needs a record of it. It is designed and not scheduled. The `voice` values are left for later.

## The problem

When AI agents help draft an essay that carries a person's byline, two things get lost:

- **Whose thought it is.** A sentence that says "I suspect" speaks for the person in the byline, even when an agent wrote it as its own inference.
- **Whether that person agreed to it.** Nothing records that they read the sentence and stand by it.

A contributor record doesn't help here. It says who took part in the whole work, not who is speaking in one sentence.

## The proposal in brief

1. **A rule:** in work under a person's byline, "I", "me", "my" and "myself" outside quotations mean that person. An agent never uses them for its own inference, and a sentence that uses them isn't published until that person has seen it and agrees. An agent doesn't use "we" or "our" for its own inference either.
2. **An attribute, `voice`,** for passages that carry a person's words or thoughts. It has two values, `said` and `conveyed`.
3. **Approval kept apart from the text.** Publishing is the approval, unless the publisher turns on a recorded one. No agent can give it, in the text or through a tool.
4. **Three levels of work for agents.** The lowest takes about 50 words of instruction, with no markup and no tool call, and it is enough by itself.

**In use now:** the lowest level. Recorded approval is optional. `conveyed` and then `said` are added only if they turn out to be needed.

## What an agent is asked to do

The levels describe **the task, not the model**. An agent can't reliably judge its own ability, and a server often can't tell which model is calling. So whoever writes the skill or prompt picks the level, and the default is 0.

| Level | The agent… | New markup | If the agent gets it wrong |
|---|---|---|---|
| **0. Don't speak for them** | writes its own inferences without "I" or "we" | none | The server lists the sentence for the person |
| **1. Say what came from them** | also marks what the person told it | `voice="conveyed"` | An unmarked passage is treated as level 0. The server would list each mark for the person, as it does "I" |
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
- **Mistyped markup reaches the reader.** Of nine ways of writing the attribute, right and wrong, four printed raw brackets in Ghost: a name without quotation marks (`by=Jane Doe`), a space before the brace, a colon in place of `=`, and round brackets in place of braces. The server now warns about all four.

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

**By default, publishing is the approval.** The server points out the sentences that speak for the person, the agent rewords its own and shows them the rest, and they decide what to publish. Nothing is recorded sentence by sentence.

That is enough for most writing. Asking a person to sign in and answer for each sentence is real work, and it is worth it only where someone will need the evidence. Some work does: in regulated or exacting fields it can matter who approved a text, exactly which words, when, and in what sense.

So a recorded approval is **a setting the publisher turns on**:

| Setting | What happens |
|---|---|
| **Everyday** (default) | Warnings only. Publishing is the approval |
| **Recorded** | A named, signed-in person approves an exact text, and the history is kept |
| **Required** | The same, and a final version can't be produced without it |

It isn't part of IASP. The same document means the same thing under every setting. The [design](https://github.com/jmajerus/provenance-mcp/blob/main/docs/approvals.md) covers what can be approved (a document, a block or a sentence), who may approve it, and what a regulated field might ask for.

**When it is on:**

- Only a signed-in person can approve, and no agent tool can.
- For a sentence that says "I" or has a `voice` mark, the sign-in has to belong to the person whose words they are: the one `by` names, or else the person in the byline. If the byline has several people and nothing says whose sentence it is, any of them can answer, and the record names the one who does.
- For a whole document or a block, the publisher says who may approve it.
- An approval covers the exact words, and any `voice` mark on them. Changing either asks again.

**The limits, under any setting**

- This guards against mistakes and against agents working through the tools. It can't stop an agent that has full control of the person's computer.
- The server finds "I", not ideas. It can't tell when an agent credits the person with a thought in the third person and leaves it unmarked, or states its own inference as if a source had made it. Only reading catches those.
- The server doesn't check "we" or "our". Essays often use them for people in general, and the server can't tell that from an agent speaking for the person, so most warnings would be false. The instruction is the only guard there.

## What exists today

| Piece | State |
|---|---|
| First-person warning in `validate_markdown` | In use. It repeats on every check, because nothing records which sentences the person has seen, and has some false alarms |
| The same check in `publish_to_ghost` | In use. It lists the sentences that the draft shows |
| The level 0 instruction in the drafting skills | In use |
| `voice` in HTML | Kept as `data-voice` |
| `voice` in Ghost and clean Markdown | Removed, leaving the text |
| Warning for mistyped span markup | In use |
| Recorded approval | Designed, optional, not built |

## Order of work

1. **Level 0.** Done. The check runs in `publish_to_ghost`, mistyped spans are reported, and the drafting skills carry the instruction.
2. **Use it on real essays.** If agents rarely write "I" for the person, stop here.
3. **Level 1**, if it helps to see which sentences came from something the person said.
4. **Level 2**, only once there is somewhere to keep a person's own words from a conversation. Nothing does that now, so until then `said` would be reported as unconfirmed.

Recorded approval is not a step in this list. It starts when a publisher needs it.

### Testing the levels

Before step 3, give the same two short tasks to Claude Haiku 5.5, one local model and one large model. One task calls for an inference from two sources. The other includes three things the person said. Run each with only the level it needs, and again with all three levels. Count:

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
| Recorded approvals, where a publisher wants them | provenance-mcp |

## Decided

Decided by John Majerus, 28 and 29 December 2026:

1. **Level 0 comes first,** and both `voice` values are left for later.
2. **Recorded approval is an optional setting,** off by default. It was first agreed as the next step for every essay, and changed because of the work it would give the person.
3. **"We" and "our" follow the same rule** for an agent's own inference, in the instruction only. The server doesn't check them.
4. **Readers see nothing at first.** Where approval is recorded, the credit line could later say that the first-person sentences are the author's own.
5. **Where approval is recorded,** it covers every `voice` mark as well as every sentence that uses "I", it covers the mark as well as the words, and only the person whose words they are can approve those sentences.
6. **Approvals are kept in provenance-mcp.**

## Still open

**Are the names right?** `conveyed` could be `reported` or `paraphrased`. This matters only if level 1 is built.
