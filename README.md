# Skills

Agent skills (Claude Code, Codex and other `SKILL.md`-compatible agents).

| Skill | Use it for |
|---|---|
| [`ci-optimize`](skills/ci-optimize/SKILL.md) | Auditing a CI pipeline and cutting its run time and billed minutes |

## Install

```bash
npx skills add valdemarua/skills          # from GitHub, once pushed
ln -s ~/Sites/skills/skills/ci-optimize ~/.claude/skills/ci-optimize   # local checkout
```

Each skill is `skills/<name>/SKILL.md` plus optional `references/`. Stack- or
provider-specific findings go in a skill's `references/`, written from
measurements in a real project.
