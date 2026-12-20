# agent-skills

My skills for coding agents, in the open [Agent Skills](https://agentskills.io/) format.

- [testing](skills/testing/SKILL.md): decides whether a test is worth having, and the cheapest level that proves it.
- [technical-docs](skills/technical-docs/SKILL.md): writes and reviews technical documentation that a reader can act on.

## Install

Pick one per agent, or you get every skill twice.

<details>
<summary><strong>Claude Code</strong></summary>

```sh
claude plugin marketplace add jaimebuildsthings/agent-skills
claude plugin install jaimebuildsthings-skills@jaimebuildsthings
```

Start a new session, or run `/reload-plugins`, to load it. Update with `claude plugin marketplace update jaimebuildsthings`, then `claude plugin update jaimebuildsthings-skills@jaimebuildsthings`.

</details>

<details>
<summary><strong>Codex</strong></summary>

```sh
codex plugin marketplace add jaimebuildsthings/agent-skills
codex plugin add jaimebuildsthings-skills@jaimebuildsthings
```

Restart Codex to load it.

</details>

<details>
<summary><strong>Pi</strong></summary>

```sh
pi install git:github.com/jaimebuildsthings/agent-skills
```

Update with `pi update --extensions`.

</details>

<details>
<summary><strong>Hermes</strong></summary>

```sh
hermes skills install jaimebuildsthings/agent-skills/skills/testing
hermes skills install jaimebuildsthings/agent-skills/skills/technical-docs
```

Installs one skill per command. Update with `hermes skills update`.

</details>

<details>
<summary><strong>Any other agent</strong></summary>

**curl**

```sh
mkdir -p ~/.agents/skills
curl -fsSL https://github.com/jaimebuildsthings/agent-skills/archive/main.tar.gz |
  tar -xz -C ~/.agents/skills --strip-components=2 agent-skills-main/skills
```

Use your agent's skills folder if it isn't `~/.agents/skills`. Run it again to update.

**npx skills**

```sh
npx skills add jaimebuildsthings/agent-skills
```

Uses Vercel's third-party [`skills`](https://github.com/vercel-labs/skills) package. Update with `npx skills update`.

</details>
