# Brand Skills

Agentic skills for brand teams, as a Claude Code plugin. **Early release: the skills are placeholders** while the brand team writes the real text and scoring system.

## Install (Claude Code)

```
/plugin marketplace add lebecchio/brand-skills
/plugin install brand-skills@brand-skills
```

## Skills

| Skill | What it does |
|---|---|
| `brand-project-plan` | Turns a brand initiative into a plan with phases, milestones, owners and risks. |
| `brand-fit-evaluation` | Scores how well a partnership proposal fits your brand, audience and vision. |

## Layout

- `skills/<name>/SKILL.md`: the skill itself (`name` and `description` front matter, then instructions).
- `site.json`: titles, summaries and categories used by the Brand Skills website. It is read at the website's build time; Claude Code ignores it.
- `docs/skills-repo-plan.md`: the original plan for this repo.

## Contributing

Edit a `SKILL.md`, open a pull request. Bump `version` in `.claude-plugin/plugin.json` when you release.

## Licence

MIT. See `LICENSE`.
