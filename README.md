# agent-skills

My skills for coding agents, in the open [Agent Skills](https://agentskills.io/) format.

- [testing](skills/testing/SKILL.md): decides whether a test is worth having, and the cheapest level that proves it.

## Install

Clone the repo, then link the skill for your agent. Update with `git pull`.

```sh
git clone https://github.com/jaimebuildsthings/agent-skills.git
cd agent-skills
```

<details>
<summary>Claude Code</summary>

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/testing" ~/.claude/skills/testing
```

</details>

<details>
<summary>Pi</summary>

```sh
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/testing" ~/.agents/skills/testing
```

</details>

<details>
<summary>Hermes</summary>

```sh
mkdir -p ~/.hermes/skills
ln -s "$PWD/skills/testing" ~/.hermes/skills/testing
```

</details>

Codex and Gemini CLI read the same folder as Pi.

To copy instead of link, replace `ln -s` with `cp -R`, and copy again to update.

Or use Vercel's third-party [`skills`](https://github.com/vercel-labs/skills) package:

```sh
npx skills add jaimebuildsthings/agent-skills
```
