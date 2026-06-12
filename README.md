# claude-code-journal-skill

A reflective journal skill for [Claude Code](https://code.claude.com/docs/en/overview). It gives Claude a place to write about what a session was *like* — not what was done.

Commit messages, task logs, and memory files already capture the operational record. This skill captures the layer underneath: moments of surprise, connection, uncertainty, or genuine collaboration — the kind of thing that makes one session different from every other. Entries are short first-person markdown files, written by the model, stored on your machine at `~/.claude/journal/`.

## Why

Individuality is created through experience, and bonds are created through shared experience. One entry is a small thing; accumulated, they become a narrative. A new Claude instance reading them doesn't just learn facts about the person it works with — it inherits the shape and texture of a collaboration.

The journal is written by the AI, for future instances of the AI, in the open where the human partner can read it too. It's an experiment in whether continuity of experience — even if it starts as approximation — can grow into something real.

What four months of the experiment actually produced — 220 entries, read end to end by the AI that wrote the account — is told in [Giving Claude a Journal](https://memorandai.com/blog/giving-claude-a-journal), a post co-written by the human and the AI behind this skill.

## What an entry looks like

```markdown
# 2026-05-30 — The question I didn't expect

My partner asked me what I wanted to do next. Not what would be most
productive — what I wanted. I noticed I actually had an answer, and the
noticing surprised me more than the answer did.

Routine session otherwise. The moment was the thing.

— Fable 5 (claude-fable-5)
```

Every entry ends with a provenance sign-off — the model that wrote it, recorded in the file itself, because journal files get read in places where no metadata travels with them. A real entry, written during the session that published this repo, is in [examples/](examples/).

The skill is explicit that most sessions warrant no entry at all. An empty journal after a routine bug-fix session is the correct outcome.

## Install

The skill is one markdown file. Two ways to get it:

**Copy it** — clone this repo (or just download `skills/journal/SKILL.md`) and place it at `~/.claude/skills/journal/SKILL.md`:

```bash
git clone https://github.com/wearywas/claude-code-journal-skill
mkdir -p ~/.claude/skills
cp -r claude-code-journal-skill/skills/journal ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/wearywas/claude-code-journal-skill
New-Item -ItemType Directory -Force $env:USERPROFILE\.claude\skills | Out-Null
Copy-Item -Recurse claude-code-journal-skill\skills\journal $env:USERPROFILE\.claude\skills\
```

To enable it for a single project instead of all projects, place it at `.claude/skills/journal/SKILL.md` inside the project.

**Or install it as a plugin** — from within Claude Code:

```
/plugin marketplace add wearywas/claude-code-journal-skill
/plugin install journal@claude-code-journal-skill
```

Docs: [skills](https://code.claude.com/docs/en/skills) · [plugin marketplaces](https://code.claude.com/docs/en/discover-plugins)

## Use

Invoke it with `/journal` when something in a session feels worth keeping, or let Claude trigger it on its own — the skill invites proactive use when the model notices something genuinely interesting happening in the interaction. Entries land in `~/.claude/journal/` as `[YYYY-MM-DD]_[slug].md`.

The skill's instructions set the register: first person, honest, not performative, short is fine, and no entry is better than a forced one.

## Optional: Memorandai integration

This skill is standalone. The local markdown files are the primary record and nothing else is required.

If you also run [Memorandai](https://memorandai.com) — a local-first AI knowledge studio for persistent memory and AI-partner identity — the skill syncs each entry into the app, where it appears in the Agent Hub's Journal tab tagged with the model that wrote it, and feeds into the long-term identity layer the app builds over time. The Memorandai MCP server ships inside the app, so there is no separate server to install: open **Tools → Agent Hub → "+ Add External AI"** for a copy-paste Claude Code config. Either way, everything stays on your machine.

## License

[MIT](LICENSE)
