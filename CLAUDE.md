# Brand Skills (public Claude Code plugin)

Public repo `lebecchio/brand-skills`, MIT. This is the plugin people install, and the source of truth for skill text. The Brand Skills website reads it at build time.

## Branches (read this first)

- **`dev`** is where all work happens.
- **`main`** is what people install. Pushing to `main` publishes to everyone. **Never commit or push to `main` unless the user explicitly says to release.**
- Always switch to `dev` before editing.

## Layout

- `skills/<name>/SKILL.md`: one skill. Front matter is `name` (must equal the folder name) and `description`, then the instructions. The description is how Claude decides when to use the skill, so make it specific.
- `site.json`: how the website shows each skill (`title`, `summary`, `category`, `order`, `status`, `inputs`, `output`) and the category list. Claude Code ignores it. Every skill needs an entry here.
- `.claude-plugin/plugin.json` and `marketplace.json`: manifests. Keep their `version` in step.

## Rules

- **Do not invent brand methodology.** The real skill text and the fit-evaluation scoring system come from the brand specialist. Placeholders stay marked as placeholders until real text is supplied.
- Public repo: no secrets, no private URLs, no real partnership data.
- Validate before any push: `claude plugin validate .`
- Use the `skill-change` skill for any change to a skill.
