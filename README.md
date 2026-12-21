# AI Slop Check

Review a website with Claude Code or Codex using [40 design checks by Ansub Khan](https://ansubkhan.com/blogs/ai-slop-websites). Each finding points to something on the page, a concrete fix and a visual example. The checks assess design quality. They can't establish who made a site.

## Install

```sh
npx skills add Ansub/ai-slop-check
```

Choose Claude Code or Codex in the installer. You can also [download the ZIP](https://ansubkhan.com/skills/ai-slop-check.zip) and put the extracted `ai-slop-check` folder in `~/.claude/skills/` or `~/.agents/skills/`.

## Try it

Open your project in a new session and ask your agent:

> Use ai-slop-check on my homepage. Look at desktop and mobile. Give me the three most useful changes, the evidence for each, and links to the matching examples. Leave the files alone.

For example, if three equally prominent buttons compete for attention, the skill can suggest making the main action easier to find. If the buttons offer equally valid choices, such as two platform downloads, the rule allows that. [See the comparison](https://ansubkhan.com/blogs/ai-slop-websites#every-button-looks-primary).

## How it works

- The skill looks at identity, structure, copy, trust, visual details and process.
- It fetches the [public JSON](https://ansubkhan.com/api/design/anti-patterns.json) with a read-only request. The rules service needs no account, API key, screenshot or project upload.
- Offline, the skill reads [the bundled rules](skills/ai-slop-check/rules.json). The agent itself may require a connection.
- [Read the skill instructions](skills/ai-slop-check/SKILL.md) before installing.

## Source

The [illustrated guide](https://ansubkhan.com/blogs/ai-slop-websites), [agent discovery index](https://ansubkhan.com/.well-known/agent-skills/index.json) and [download](https://ansubkhan.com/skills/ai-slop-check.zip) come from ansubkhan.com. This repository mirrors the two files in that download. Link to the relevant example when you share a finding.
