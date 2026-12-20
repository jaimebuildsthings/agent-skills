# agent-skills

My skills for coding agents, in the open [Agent Skills](https://agentskills.io/) format.

- [testing](skills/testing/SKILL.md): decides whether a test is worth having, and the cheapest level that proves it.

## Install

Skills go in `~/.claude/skills` for Claude Code, or `~/.agents/skills` for Codex and Gemini CLI. For other agents, check their docs.

### Link

Update with `git pull`.

```sh
git clone https://github.com/jaimebuildsthings/agent-skills.git
cd agent-skills
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/testing" ~/.claude/skills/testing
```

### Copy

No link to the clone; copy again to update. From the clone:

```sh
mkdir -p ~/.claude/skills
cp -R skills/testing ~/.claude/skills/
```

### skills CLI

Uses Vercel's third-party [`skills`](https://github.com/vercel-labs/skills) package.

```sh
npx skills add jaimebuildsthings/agent-skills
```
