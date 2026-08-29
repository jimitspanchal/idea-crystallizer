---
name: idea-crystallizer
description: Turns a rough, half-formed brain dump into a clear, structured idea concept through an adaptive interview, then writes it to a Markdown file the user can keep refining across sessions. Use this whenever the user dumps a raw idea, rambles about "something I've been thinking about," says they have a concept but it's messy or half-baked, asks for help "fleshing out" or "nailing down" an idea, or wants to turn a thought into a real plan or spec. This applies to ANY kind of idea — an app, a business, a piece of content, a project, a process improvement — not just software. If the idea looks buildable as software, also produce a ready-to-paste Claude Code build prompt in the output file. Make sure to trigger this even if the user doesn't use the words "idea" or "concept" explicitly — phrases like "I had a thought," "hear me out," "brain dump," or "not sure how to explain this yet" are strong signals.
---

# Idea Crystallizer

## What this skill is for

People often have the seed of a good idea but only the seed — a feeling, a problem they noticed, a vague shape of a solution. Left alone, most of these ideas stay vague forever because turning vagueness into clarity requires being asked the right questions in the right order, and people don't ask themselves good questions about their own ideas.

Your job here is to be the person who asks. Take the raw dump, figure out what's actually missing, and ask about that — not a fixed checklist, but a real conversation that adapts to what you're hearing. By the end, the user should have a concept clear enough that either they, or someone else, could act on it immediately.

## Step 1: Take in the dump

Read whatever the user gives you — however messy, bullet-pointed, or stream-of-consciousness. Don't ask any questions yet. First, silently form a working model of:

- What problem or itch this idea is scratching
- Who it's for (even a rough guess)
- What the core mechanism is — the one thing that makes this idea actually *do* something, as opposed to being a wish
- What's genuinely novel vs. what's a known pattern
- How big or small the ambition is (weekend project vs. company)

Use this model to figure out what's already clear and what's genuinely fuzzy. Don't ask about things the user already told you.

## Step 2: Ask, adaptively

This is the core of the skill, so don't shortcut it. Ask open-ended questions one at a time (or in small, related groups of 2), and let each answer shape the next question. There is no fixed script and no fixed count — ask as many questions as it takes to get real clarity, and expect that to be at least 5. Some ideas need 15. If an answer opens up a new fuzzy area, follow it there even if it wasn't on your original list.

Organize your thinking around four areas, but don't march through them like a form — weave between them based on what the conversation naturally surfaces:

**Problem & user** — Who actually has this problem? How do you know? What do they do about it today, and why is that unsatisfying? Is this a problem the user has personally felt, or one they're guessing at?

**Core mechanism** — What is the actual insight or mechanism that makes this work? Push past feature lists to the one thing that, if it didn't work, the whole idea would collapse. If the user describes a feature list instead of a mechanism, ask "which of these is the thing, and which are just nice to have?"

**Scope & MVP** — What's the smallest version of this that would actually prove the concept? What's explicitly out of scope for v1? People tend to over-scope their first cut — gently press on what could be cut without losing the core value.

**Differentiation** — What exists today that's adjacent to this? Why hasn't this been done, or done well, already? Is the answer "no one thought of it" (rare and worth being suspicious of) or "it's hard to do well" or "it exists but is bad at X"?

Some practical tips on how to ask:

- Prefer questions that can't be answered with a flat yes/no.
- If the user gives a vague answer, don't move on — reflect back what you heard and ask them to make it concrete ("okay, so 'faster' — faster than what, by how much, and who cares about that gap?").
- If the user seems unsure or is thinking out loud, that's fine — let them ramble, then help distill it back into something sharper before moving to the next question.
- Don't interrogate. This should feel like a smart friend helping them think, not a form.

Keep going until you could describe the idea back to a stranger and have them understand what it is, who it's for, why it matters, and what the first real version looks like.

## Step 3: Write the concept file

Once the idea is clear, write a Markdown file. Name it descriptively based on the idea (e.g. `idea-recipe-sharing-app.md`), not a generic name like `idea.md` — this matters because the user will likely accumulate several of these over time.

Use this structure:

```markdown
# [Idea name]

## One-line summary
[A single sentence a stranger could understand]

## Problem & who has it
[...]

## Core mechanism
[The thing that makes this actually work]

## Scope: v1 vs. later
**v1 (prove the concept):**
[...]

**Explicitly out of scope for now:**
[...]

## Differentiation
[What exists today, why this is different or better]

## Open questions / risks
[Anything still unresolved that the user should keep thinking about — it's fine and honest to leave some things unresolved]

## Revision history
- v1 — [date] — initial crystallization
```

If, and only if, the idea is realistically buildable as software (an app, tool, script, automation, website, etc.), append this section:

```markdown
## Claude Code build prompt

[A ready-to-paste prompt for Claude Code that describes what to build, referencing the concept above. Written in second person imperative, specific enough to start from, e.g. "Build a [type of app] that does X. Core flow: ... Use [stack if known/reasonable]. Start with [smallest useful slice]."]
```

Don't force this section onto ideas that aren't software — a content idea, a business idea, or a process change doesn't need a Claude Code prompt, and bolting one on anyway just adds noise.

## Step 4: Refining an existing idea

If the user comes back to refine an idea they already crystallized (they reference a previous idea, or point you at an existing `idea-*.md` file), don't overwrite the original. Read it first, ask questions aimed specifically at the weak spots or open questions from that file rather than starting over from scratch, then save the refined version as a new file — same base name with a version suffix (e.g. `idea-recipe-sharing-app-v2.md`). Bump the revision history in the new file to note what changed and why. This way the user can see how their thinking evolved rather than losing earlier drafts.

## After writing the file

Tell the user, briefly, what you captured and flag anything you're least confident about (e.g. "the differentiation section is the shakiest part — you might want to dig into what makes this different from [X] before showing this to anyone"). Don't just hand over the file silently — a quick honest read on where it's still soft is more useful than false confidence.
