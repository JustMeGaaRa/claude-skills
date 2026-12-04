# santas-workshop

A Claude Code plugin with helper skills for day-to-day tasks.

## Skills

| Skill | What it does |
|---|---|
| `/santas-workshop:visualize` | Explains a topic like an expert teacher, using visual and interactive aids |
| `/santas-workshop:reprompt` | Rewrites a request into a more accurate prompt using a prompt engineering framework (C.O.R.E., C.R.E.A.T.E., D.A.R.E., P.A.R.A., R.O.A.D. or R.I.S.E.N.) |

The framework definitions are in [skills/reprompt/references](skills/reprompt/references), which is installed with the plugin.

## Install

The plugin is distributed through the `justmegaara` marketplace, which lives in a separate repository:

```shell
claude plugin marketplace add JustMeGaaRa/marketplace
claude plugin install santas-workshop@justmegaara
```

## Marketplace entry

The marketplace references this repository as follows:

```json
{
  "name": "santas-workshop",
  "source": {
    "source": "git-subdir",
    "url": "https://github.com/JustMeGaaRa/claude-skills.git",
    "path": "."
  },
  "description": "A set of helper skills and agents to help with day-to-day tasks",
  "category": "productivity"
}
```

## Layout

```
.claude-plugin/plugin.json          plugin manifest
agents/                             plugin agents
skills/<name>/SKILL.md              one folder per skill
skills/reprompt/references/         prompt framework definitions
```

## Development

Load the plugin from your working copy for one session:

```shell
claude --plugin-dir .
```

Validate before committing:

```shell
claude plugin validate .
```

For each release, bump `version` in `.claude-plugin/plugin.json`. Installed copies stay on the old version until it changes.
