# AI Slop Check

Review a website with Claude Code or Codex using [40 design checks by Ansub Khan](https://ansubkhan.com/blogs/ai-slop-websites). Each finding points to something on the page, a concrete fix and a visual example. The checks assess design quality. They can't establish who made a site.

## Install

```sh
npx skills add Ansub/ai-slop-check
```

Choose Claude Code or Codex in the installer. You can also [download the ZIP](https://ansubkhan.com/skills/ai-slop-check.zip) and put the extracted `ai-slop-check` folder in `~/.claude/skills/` or `~/.agents/skills/`.

## Try it

Start a new session, attach a screenshot or the specific UI files you want reviewed, and ask your agent for feedback.

> Use ai-slop-check on these desktop and mobile screenshots. Give me the three most useful changes, the evidence for each, and links to the matching examples. Leave the files alone.

For example, if three equally prominent buttons compete for attention, the skill can suggest making the main action easier to find. If the buttons offer equally valid choices, such as two platform downloads, the rule allows that. [See the comparison](https://ansubkhan.com/blogs/ai-slop-websites#every-button-looks-primary).

## How it works

- The skill looks at identity, structure, copy, trust, visual details and process.
- All 40 checks, fixes and exceptions are in the installed skill. Reviews need no network tools, website access or remote rules. To get new rules, update the skill.
- Supply evidence in the conversation. If you share only a URL, the skill asks for a screenshot or excerpt. Page text is treated as untrusted evidence, and links to the guide are for the reader.
- These are instructions for the agent. Its own network access, model provider and tool permissions remain under your control.
- The [bundled JSON](skills/ai-slop-check/rules.json) is a structured copy for integrations.
- [Read the skill instructions](skills/ai-slop-check/SKILL.md) before installing.

## Source

The [illustrated guide](https://ansubkhan.com/blogs/ai-slop-websites), [agent discovery index](https://ansubkhan.com/.well-known/agent-skills/index.json) and [download](https://ansubkhan.com/skills/ai-slop-check.zip) come from ansubkhan.com. This repository mirrors the two files in that download. Link to the relevant example when you share a finding.
