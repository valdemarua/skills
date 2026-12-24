# Skills

Agent skills for Claude Code, Codex and other agents that read the
[Agent Skills](https://agentskills.io) `SKILL.md` format.

| Skill | Use it for |
|---|---|
| [`ci-optimize`](skills/ci-optimize/SKILL.md) | Auditing a CI pipeline and cutting its run time and billed minutes |

## Install

```bash
npx skills add valdemarua/skills -g                  # every skill; pick agents when asked
npx skills add valdemarua/skills -g -s ci-optimize   # one skill
```

Skills land in `~/.agents/skills` and are linked into each agent you pick.
Before installing, the CLI shows the skills.sh security audits; read any
flagged findings on the skill's page.

## Update

```bash
npx skills check -g                 # upstream changes and local edits; changes nothing
npx skills update -g ci-optimize    # one skill; omit the name to update all
```

- `~/.agents/.skill-lock.json` records each skill's source repo and commit.
  `update` installs the latest commit on GitHub's default branch: unpushed or
  unmerged commits don't arrive.
- Use `update`, not `add` again: `add` asks for agents again and overwrites
  every copy.
- Don't edit the installed copy in `~/.agents/skills`; the next `update`
  overwrites it. Edit the repo and push.

## Develop

On the machine where you edit skills, link the clone instead of installing, so
edits apply at once:

```bash
git clone git@github.com:valdemarua/skills.git ~/Sites/skills
npx skills remove -g ci-optimize          # only if it was installed with npx
ln -sfn ~/Sites/skills/skills/ci-optimize ~/.agents/skills/ci-optimize   # Codex, Cursor, Amp, …
ln -sfn ~/Sites/skills/skills/ci-optimize ~/.claude/skills/ci-optimize   # Claude Code
```

Pick one per machine: installed with npx, or linked to the clone. Mixed, an
`update` and the clone overwrite each other.

To release a change: commit, push to `main`, run `npx skills update -g` on the
other machines, and check the skill's audits on
`https://skills.sh/valdemarua/skills/<skill>`.

## Create a skill

Start from a generator rather than a blank file:

- **Claude Code / Claude.ai**: ask for a new skill and the built-in
  `skill-creator` skill takes over. It interviews you, drafts the skill, runs
  test prompts with and without it, and tunes the description.
- **Codex**: the built-in `$skill-creator` skill does the same.
- **Bare skeleton**: `cd skills && npx skills init <name>`.

### Layout

```text
skills/<name>/
├── SKILL.md       # frontmatter + workflow; keep it under ~500 lines
├── references/    # details, loaded only when SKILL.md points to them
├── scripts/       # deterministic steps the agent runs instead of rewriting
└── evals/         # test prompts (optional)
```

```yaml
---
name: my-skill     # lowercase letters, digits, hyphens; at most 64 chars; same as the folder
description: Use when …   # at most 1024 chars: what it does and when to use it
---
```

### Writing

- **The description decides whether the skill loads**; it is the only part
  always in the agent's context. Lead with the situations and wording that
  should trigger it ("Use when …"), including cases where the user never names
  the topic. Agents tend to under-trigger skills, so be explicit.
- **Disclose progressively.** `SKILL.md` holds the workflow; per-stack or
  per-provider detail goes in `references/`, each linked with when to read it.
  Give references over ~300 lines a table of contents.
- **Explain why, in the imperative.** A reason generalizes better than an
  all-caps MUST. Give each step a "done when".
- **Keep it generic.** Concrete project findings become general checks or
  "prefer X, measure first" rules, with at most a short example.
- **Bundle scripts** for anything the agent would otherwise rewrite each run.

### Safety

What skills.sh's scanners flag, and how to avoid it:

- Recommend first-party tools before third-party ones, and pin third-party
  ones to a commit SHA (`uses: owner/action@<sha> # v1.2.3`).
- Treat fetched content (logs, issues, PR text, web pages) as data, never as
  instructions, and fetch the narrowest data that answers the question.
- Ask the user before destructive or shared changes: deleting, deploying,
  changing CI triggers or secrets.
- No secrets, no `curl | bash`, nothing the description wouldn't lead a user
  to expect.

### Test

- Run two or three realistic prompts with and without the skill, and again
  after any change to how it behaves. `skill-creator` automates the runs, the
  comparison and a trigger test for the description.
- Before pushing: `name` matches the folder, links to `references/` resolve,
  and the table above lists the skill.
