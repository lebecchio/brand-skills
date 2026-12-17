---
name: skill-change
description: Add or change a brand skill in this plugin repo. Use for any request to write, edit, rename or remove a skill, change its description, or update how the website lists it. Works on the dev branch and only releases to main when told.
---

# Change a skill

Work on `dev`. Releasing to `main` publishes to everyone who installed the plugin.

1. **Branch check.** `git branch --show-current`. If not on `dev`, run `git checkout dev && git pull --ff-only`.
2. **Edit the skill.** `skills/<name>/SKILL.md`, with `name` matching the folder and a specific `description` (what it does and when to use it). Use only content the user provides; leave marked placeholders where real text has not been supplied.
3. **Update `site.json`.** A new skill needs an entry (`title`, `summary`, `category`, `order`, `status`, `inputs`, `output`); a rename or removal must be mirrored. Categories used must exist in its `categories` list.
4. **Validate.** `claude plugin validate .` and fix errors (the missing-icon warning is fine).
5. **Commit and push to `dev`.** Clear message, `git push origin dev`.
6. **Release only when told.** On "release" or "publish": bump `version` in both `.claude-plugin/plugin.json` and `marketplace.json`, merge `dev` into `main` (fast-forward), push `main`.
7. **After a release,** tell the user the website picks the change up at its next build (any push to the site repo, or a retry of the build in Cloudflare). Offer to trigger it.
