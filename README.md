# Skiller

My personal collection of Claude skills for my work as a Full Stack Engineer and Engineering Manager.

The repo is a Claude Code **plugin marketplace**. Each plugin groups the skills for one area of the job.

## Plugins

| Plugin | Description | Skills |
|---|---|---|
| `engineering` | Hands-on full stack engineering | `angular` |

## Install

In Claude Code, add this repo as a marketplace, then install the plugins you want:

```
/plugin marketplace add <path-to-this-repo-or-github-owner/repo>
/plugin install engineering@skiller
```

After pulling new changes, refresh with:

```
/plugin marketplace update skiller
```

## Structure

```
skiller/
├── .claude-plugin/
│   └── marketplace.json           # Lists the plugins in this repo
├── plugins/
│   └── engineering/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── angular/
│               ├── SKILL.md       # Main instructions (always read when the skill is used)
│               └── references/    # Extra detail, read only when needed
├── templates/
│   └── SKILL.template.md          # Starting point for new skills
└── README.md
```

## Adding a skill

1. Copy `templates/SKILL.template.md` to `plugins/<plugin>/skills/<skill-name>/SKILL.md`.
2. Fill in the `name` (must match the folder name) and the `description`. Claude decides whether to use the skill from the description alone, so state what it does and when to use it.
3. Keep `SKILL.md` short. Move long examples into a `references/` folder and link to them.
4. Add the skill to the table above.

## Adding a plugin

1. Create `plugins/<plugin>/.claude-plugin/plugin.json` with a `name`, `version` and `description`.
2. Add the plugin to `.claude-plugin/marketplace.json`.
3. Add a row to the table above.
