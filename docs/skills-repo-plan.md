# Plan: host the brand skills in a separate Claude Code plugin repo

Status: **plan only. Nothing has been created.** Waiting for the co-founder to see this, and for the real skill text and scoring system.

## Why

Pasting a skill into a chat does not persist. A Claude Code plugin installs once and the skills are available in every session, and they update when we push changes. This is how [mattpocock/skills](https://github.com/mattpocock/skills) is distributed.

## Decisions so far

- Separate public GitHub repo, not inside the website repo.
- Licence: MIT.
- Repo name: **not decided**. It must differ from the site repo (`lebecchio/brand-skills`).
- Whether to keep the "Copy skill" button on the website as a fallback for people who do not use Claude Code: **not decided**.

## Repo layout

```
<repo>/
├── .claude-plugin/
│   ├── plugin.json         # plugin name, version, list of skills
│   └── marketplace.json    # makes `/plugin marketplace add` work
├── skills/
│   ├── brand-project-plan/SKILL.md
│   └── brand-fit-evaluation/
│       ├── SKILL.md
│       └── scoring.md      # the scoring rubric, supplied by the co-founder
├── LICENSE                 # MIT
└── README.md               # install command and what each skill does
```

Each `SKILL.md` starts with frontmatter (`name`, `description`), then the instructions. The `description` matters most: it is how Claude decides when to use the skill.

## Steps

1. **Draft** the two `SKILL.md` files from the current website placeholders. Leave a clearly marked gap for the scoring system.
2. **Test locally** by pointing Claude Code at the folder before anything is public. Confirm the skills load and trigger.
3. **Publish** once the co-founder has reviewed it and the real content is in: create the public repo, add the licence.
4. **Connect the website.** Skill pages pull their text from the repo (at build time) so there is one source of truth. The Get started page shows the install command.
5. **Release** by pushing changes. Bump the version in `plugin.json` for each release.

## Install command users will run (once the repo exists)

```
/plugin marketplace add <owner>/<repo>
/plugin install <plugin-name>@<marketplace-name>
```

## Needed from the co-founder

- The real instructions for each skill.
- The scoring system for the brand fit evaluation.

## Open questions

- Repo name.
- Keep the copy-paste fallback on the website, or install-only?
- Add support for other agents (Cursor, Codex and so on) later through `npx skills add`?
