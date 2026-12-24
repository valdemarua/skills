# GitHub Actions

## Billing

- Public repos on **standard** runners are free; larger runners bill even on
  public repos. Self-hosted runners cost nothing on GitHub's meter. Confirm
  which case applies before optimizing for money.
- Each job is billed separately and **rounded up to the minute**, with OS
  multipliers (Linux ×1, Windows ×2, macOS ≈×10). More jobs means more setup
  and more rounding: matrix sharding buys wall time with cost.
- A job's billed time runs from its start to its end, setup and post steps
  included; time queued for a runner and skipped jobs cost nothing. A 5s job
  costs a whole minute, so a run's bill is the sum of each job's seconds
  rounded up, not the run's duration.
- Merging jobs depends on how they run. A short job **in parallel** with a long
  one saves under a minute merged, and adds its time to the critical path:
  keep it separate. A job that **`needs:`** another already waits for it:
  as that job's last step (`if:` for the branch or event), it saves its own
  minute and setup, lengthens nothing, and fits in the long job's last
  minute when short. Typical case: a deploy job after the tests (a deploy job of
  ~45s cost 379 billed minutes over 345 master pushes in one Rails app).
- A deploy step starts the deploy (or builds and pushes the image, then starts
  it) and ends.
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
# billed minutes per job over recent runs: each job's seconds rounded up to a minute
gh run list --workflow WORKFLOW.yml -L 50 --event push --json databaseId --jq '.[].databaseId' |
  while read -r id; do gh api repos/OWNER/REPO/actions/runs/$id/jobs --jq '.jobs[] |
    select(.conclusion == "success") | "\(.name) \((.completed_at|fromdate) - (.started_at|fromdate))"'; done |
  awk '{n[$1]++; b[$1] += int(($2 + 59) / 60)} END {for (j in n) print j, n[j] " runs", b[j] " billed min"}'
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
- System packages: check the runner image's preinstalled software first; a
  container job on an image that already has them skips `apt-get` entirely.
  Third-party apt-cache actions exist; they fall under the pinning rule below.
- The repo cache is capped (10 GB) and evicts. Docker layer caches with
  `type=gha,mode=max` are large and can evict each other; a registry cache next
  to the image (`type=registry,ref=REGISTRY/IMAGE:buildcache,mode=max`) avoids
  that.

## Triggers and path filters

- `paths-ignore` for docs-only pushes; a separate workflow with `paths` for
  subsystem checks. Workflows cannot `needs:` each other, so a separate
  workflow does not gate a deploy; say so in a comment. Add
  `workflow_dispatch`, and list the workflow's own file in its paths.
- Inside a job, gate steps with a shell step: `git diff --name-only BASE HEAD`
  (checkout with `fetch-depth: 0`), match paths with `grep`, write the result
  to `$GITHUB_OUTPUT`, and put `if:` on the gated steps. Test the step locally
  against real commits before pushing.
- If the project already uses `dorny/paths-filter`: "everything except" needs
  `predicate-quantifier: every` with `'**'` plus `'!dir/**'` negations; that
  setting applies to every filter in the step, so a filter with several
  positive paths must be one brace glob (`'{a,b/**}'`). Matching is picomatch
  with `dot: true`.
- Gate a deploy on the same outputs as the builds it ships, compared with the
  **last deployed commit**, not the push's `before`: after a red push, a
  test-only fix would otherwise skip the deploy and the earlier change never
  ships. Without a record of the deployed commit, deploy every push.
- `push` plus `pull_request` runs the same commit twice; pick per branch.

## Third-party actions

- Prefer `actions/*`, the platform's own actions, or a few lines of shell over
  a new dependency.
- Pin any other action to a full commit SHA with its version in a comment
  (`uses: owner/action@<40-char sha> # v2.3.1`), and read its repo before
  adding it: a tag can be moved to different code, a SHA cannot.

## Gotchas

- `concurrency: cancel-in-progress` cancels a running deploy when you push
  again; let deploys finish before pushing follow-ups.
- The `CI` env var is always set and often switches frameworks to headless
  browsers and eager loading, which can make display and driver setup steps or
  separate load checks redundant. Browsers come preinstalled on hosted runners.
