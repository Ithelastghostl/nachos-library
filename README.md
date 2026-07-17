# Nacho's Library

A personal, curated collection of **prompts, skills, workflows, and agents** for AI coding
agents (Claude · Codex · Gemini), gathered from many people and places so I can
browse and filter them through my own IDE ([Nacho's IDE](https://github.com/Ithelastghostl/agent-ide)).

This is a *filtering convenience*, not a redistribution claim. **Every item that
originates from someone else remains under its own original license**, credited in
the table below. Nothing here is intended to infringe — if you authored something
listed here and want it changed or removed, open an issue and I'll fix it promptly.

## Layout

```
skills/<name>/SKILL.md     # a skill — YAML frontmatter (name, description) + body
prompts/<name>.md          # a reusable prompt — frontmatter (description) + body
workflows/<name>.js        # a multi-phase workflow — export const meta = { name, description, phases }
agents/<slug>.md           # a subagent — frontmatter (name, description, tools) + # Instructions / # Data / # Context
```

Agent authoring rules live in [`AGENT-PRINCIPLES.md`](AGENT-PRINCIPLES.md); `agents/index.md`
is the routing catalog (which agent for which task), and `agents/MANIFEST` gates which
slugs propagate into Claude Code configs.

These are plain files in the formats the agent CLIs already read natively, so they
work whether you use them through the IDE or directly.

## How the IDE uses this

Nacho's IDE clones this repo to `~/AgentIDE/library` and shows the three categories
as filterable pills in the cockpit. Picking a prompt inserts it into the active
session; skills/workflows are mounted into the project's devcontainer so the agent
CLI can run them.

## Credits & attribution

All third-party items retain their original licenses. Sources are credited here.

| Item | Category | Author / Source | Original license | Link |
|------|----------|-----------------|------------------|------|
| Useful Subagents (council + verifier, 7 agents) | agents | Ithelastghostl — methodology inspired by public "roast council / independent verifier" community patterns | repo LICENSE | `agents/` |

> When adding an item from an external source, add a row here with the author,
> the item's original license, and a link to the source. Items I write myself are
> marked author **Ithelastghostl** and released under this repo's LICENSE.

## License

Original content in this repo (items I authored) is released under the repository
`LICENSE`. Third-party items are governed by their own licenses as noted in the
credits table above — the repository license does **not** override those.
