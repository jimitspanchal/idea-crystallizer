# Idea Crystallizer — a Claude Skill

Turns a rough, half-formed brain dump into a clear, structured idea concept — through a real, adaptive interview, not a fixed form.

Most ideas stay vague forever because turning vagueness into clarity requires being asked the right questions in the right order, and people rarely ask themselves good questions about their own ideas. This skill does that: it takes your raw dump, figures out what's actually missing (problem & user, core mechanism, scope/MVP, differentiation), asks about *that* — adaptively, one thread at a time — and then writes the result to a clean Markdown file you can keep refining across sessions.

Works for any kind of idea: an app, a business, a piece of content, a project, a process improvement. If the idea is realistically buildable as software, it also appends a ready-to-paste Claude Code build prompt.

## What's in this repo

```
idea-crystallizer/
└── SKILL.md          ← the skill itself
idea-crystallizer.skill  ← the same skill packaged as an installable .skill file
```

## Installing it

**Claude Code (CLI):**
Drop the `idea-crystallizer/` folder into your skills directory:
- Project-level: `.claude/skills/idea-crystallizer/`
- User-level (available in every project): `~/.claude/skills/idea-crystallizer/`

**Claude apps that support uploading skills directly (e.g. Claude / Cowork):**
Use the `idea-crystallizer.skill` file — upload it wherever your Claude app lets you add a skill, and it'll register with the name and description already baked into its frontmatter.

## Using it

You don't need to say "run the idea crystallizer skill." Just dump your idea, however messy — the skill is written to trigger automatically on things like:

- "I've been thinking about something..."
- "Hear me out —"
- "I have this idea but it's still half-baked"
- "Not sure how to explain this yet, but..."

Claude will ask you a handful of adaptive questions (usually 5–15, depending on the idea), then write a structured concept file: one-line summary, problem & who has it, core mechanism, v1 scope vs. what's out of scope, differentiation, and open questions — plus a ready-to-paste build prompt if it's a software idea.

Come back to it later and Claude will refine the existing file into a new version rather than overwriting your original draft, so you can see how your thinking evolved.

## License

Feel free to use, adapt, and share this skill. Attribution appreciated but not required.
