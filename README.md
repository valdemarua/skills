# Skills

Agent skills (Claude Code, Codex and other `SKILL.md`-compatible agents).

| Skill | Use it for |
|---|---|
| [`ci-optimize`](skills/ci-optimize/SKILL.md) | Auditing a CI pipeline and cutting its run time and billed minutes |

## Install

Use them as they are (update later with `npx skills update -g`):

```bash
npx skills add valdemarua/skills -g
```

Or edit them: clone the repo and link each skill, so a `git pull` updates it:

```bash
git clone git@github.com:valdemarua/skills.git ~/Sites/skills
ln -s ~/Sites/skills/skills/ci-optimize ~/.claude/skills/ci-optimize
```

Each skill is `skills/<name>/SKILL.md` plus optional `references/`. Keep skills
generic: concrete project findings become general checks or "prefer X, measure
first" rules, with at most a short example.
