# GitHub Actions

## Billing

- Public repos on **standard** runners are free; larger runners bill even on
  public repos. Self-hosted runners cost nothing on GitHub's meter. Confirm
  which case applies before optimizing for money.
- Each job is billed separately and **rounded up to the minute**, with OS
  multipliers (Linux ×1, Windows ×2, macOS ≈×10). More jobs means more setup
  and more rounding: matrix sharding buys wall time with cost. Merging a short
  job into a long one saves under a minute and lengthens the critical path.
- You pay for a job's wall time whatever the CPU use.
- Private repos get a smaller standard runner than public ones (often 2 vCPUs).
  Read `nproc` in a step before planning parallelism.
- Runs that "fail" in seconds with *"The job was not started because recent
  account payments have failed or your spending limit needs to be increased"*
  are billing, not code.

## Measuring

```bash
gh run list --workflow WORKFLOW.yml -L 10 --json databaseId,conclusion,createdAt,updatedAt
gh api repos/OWNER/REPO/actions/runs/RUN_ID/jobs --jq '.jobs[] | .name as $j | .steps[] |
  "\($j)\t\(.name)\t\(((.completed_at|fromdate)-(.started_at|fromdate)))s"'
gh api repos/OWNER/REPO/actions/jobs/JOB_ID/logs     # one finished job's log
gh api repos/OWNER/REPO/actions/caches --jq '.actions_caches[] | "\(.key) \(.size_in_bytes)"'
```

A run appears a few seconds after `git push`; querying before that returns
nothing or 404. `gh run view --log` works only once the whole run finished.

## Caches

- Setup actions' built-in caches (`setup-node` `cache:`, `setup-ruby`
  `bundler-cache:`) cache downloads or installed gems with sensible keys; start
  there. Caching the installed output (e.g. `node_modules`) and skipping the
  install on a hit is faster still; key it on the lockfile, runtime version and
  OS, and measure the restore time against the install it replaces.
- System packages: `awalsh128/cache-apt-pkgs-action` instead of `apt-get update`.
- The repo cache is capped (10 GB) and evicts. Docker layer caches with
  `type=gha,mode=max` are large and can evict each other; a registry cache next
  to the image (`type=registry,ref=REGISTRY/IMAGE:buildcache,mode=max`) avoids
  that.

## Triggers and path filters

- `paths-ignore` for docs-only pushes; a separate workflow with `paths` for
  subsystem checks. Workflows cannot `needs:` each other, so a separate
  workflow does not gate a deploy; say so in a comment. Add
  `workflow_dispatch`, and list the workflow's own file in its paths.
- Inside a job, `dorny/paths-filter` gates steps. "Everything except" needs
  `predicate-quantifier: every` with `'**'` plus `'!dir/**'` negations; that
  setting applies to every filter in the step, so a filter with several
  positive paths must be one brace glob (`'{a,b/**}'`). Matching is picomatch
  with `dot: true`: test patterns locally before pushing.
- Gate a deploy on the same outputs as the builds it ships.
- `push` plus `pull_request` runs the same commit twice; pick per branch.

## Gotchas

- `concurrency: cancel-in-progress` cancels a running deploy when you push
  again; let deploys finish before pushing follow-ups.
- The `CI` env var is always set and often switches frameworks to headless
  browsers and eager loading, which can make display and driver setup steps or
  separate load checks redundant. Browsers come preinstalled on hosted runners.
