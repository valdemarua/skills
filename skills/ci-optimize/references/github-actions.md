# GitHub Actions

## Billing

- Each job is billed separately, **rounded up to the whole minute**. A 40s job
  costs a minute. Splitting work across more jobs (matrix sharding, a separate
  lint job) adds a full setup and a rounded minute per job: faster wall time,
  higher cost. Merging a short job into a long one saves under a minute but
  lengthens the critical path; prefer separate jobs unless cost dominates.
- Wall time of a job is what you pay for, whatever the CPU use. Idle cores in a
  single-process test run are already paid for.
- Private repos get the standard runner with **2 vCPUs** (public repos get
  more). Check with `nproc` in a step before planning parallelism.
- When the spending limit is hit or a payment fails, runs "fail" in seconds
  with the annotation *"The job was not started because recent account payments
  have failed or your spending limit needs to be increased"*. That is billing,
  not code.

## Measuring

```bash
gh run list --workflow test.yml -L 10 --json databaseId,conclusion,createdAt,updatedAt
gh api repos/OWNER/REPO/actions/runs/RUN_ID/jobs --jq '.jobs[] | .name as $j | .steps[] |
  "\($j)\t\(.name)\t\(((.completed_at|fromdate)-(.started_at|fromdate)))s"'
gh run view RUN_ID --log --job JOB_ID > run.log   # only after the whole run completes
```

A run takes a few seconds to appear after `git push`; `gh run list -c SHA`
before that returns nothing, and `gh api .../runs/<empty>` 404s.

## Caches

- Cache the **installed output** keyed on the lockfile, runtime version file and
  OS, and skip the install step on a hit
  (`if: steps.<id>.outputs.cache-hit != 'true'`). Caching only the download
  directory still pays the full install.
- `awalsh128/cache-apt-pkgs-action` replaces `apt-get update && apt-get install`
  (observed 16s → 4s for libvips once warm).
- The repo cache is capped (10 GB) with eviction. `docker/build-push-action`
  with `cache-to: type=gha,mode=max` stores every layer and can evict other
  entries; a sibling image then rebuilds from scratch (observed 9s → 158s).
  Prefer a registry cache next to the image
  (`type=registry,ref=ghcr.io/OWNER/IMAGE:buildcache,mode=max`, needs
  `packages: write`), and build an image only when its inputs change.
- The first run after adding a cache misses and saves; measure the second.

## Path filters

- `on.push.paths-ignore: ["docs/**", "**/*.md"]` skips docs-only pushes.
- A separate workflow with `on.push.paths` runs subsystem checks only when that
  subsystem changes. It does not gate jobs in other workflows (no `needs:`
  across workflows); say so in a comment. Add `workflow_dispatch` for manual
  runs, and list the workflow's own file in its paths.
- Inside one job, `dorny/paths-filter` gates a step (e.g. build an image only if
  the files its Dockerfile `COPY`s changed). Mirror the `COPY` list exactly.
- "Everything except" needs `predicate-quantifier: every` with `'**'` plus
  `'!spec/**'`-style negations. That setting applies to **every** filter in the
  step, so a filter listing several positive paths must become one brace glob
  (`'{.nvmrc,package.json,services/x/**}'`), or it matches nothing. Matching
  uses picomatch with `dot: true`; test patterns locally with
  `node -e 'require("picomatch")(...)'` before pushing.
- Gate the deploy on the same filter outputs as the builds, so a push that
  builds nothing deploys nothing.

## Gotchas

- `concurrency: cancel-in-progress` cancels a running build/deploy when you push
  again. Wait for a deploy to finish before pushing follow-ups.
- The `CI` env var is always set; frameworks often key headless browsers and
  eager loading off it, which makes driver setup steps (chromedriver, Xvfb) and
  separate load checks redundant.
- Chrome is preinstalled on ubuntu runners; Selenium Manager fetches the matching
  driver.
