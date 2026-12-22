---
name: ci-optimize
description: Use when a CI pipeline is slow or expensive — auditing which steps earn their minutes, cutting run time or billed minutes, caching, path-filtered workflows, test parallelism, or Docker build/deploy time. Use when CI jobs fail to start because of a spending limit.
---

# Optimizing a CI pipeline

The goal is fewer billed minutes and a shorter wait on every push, with the same
bugs still caught. Work from **measurements**, not from how a step looks: most
wins come from steps that do nothing useful, run on every push when they only
matter for a few paths, or repeat per-test overhead.

Load the references that match the project before changing anything:

- [`references/github-actions.md`](references/github-actions.md): billing,
  runners, caches, path filters, gotchas. Read for any GitHub Actions pipeline.
- [`references/rails.md`](references/rails.md): RSpec, Capybara/Chrome,
  Postgres, search, Docker bundle layers.
- [`references/node.md`](references/node.md): npm installs, frontend checks,
  vendored packages, package-manager switches.

For another stack or CI provider, apply the steps below and record what you
learn as a new reference file, written from measurements in that project.

## 1. Baseline

Pull the last successful run of every workflow: each job's duration and each
step's duration, the runner's CPU count, cache hit or miss lines, and the test
framework's own timing output (slowest examples, per-group totals).

Done when every step over ~5s has a number, and you know which job is the
critical path and how each job is billed.

## 2. Audit each job, then each step

First map the repo's paths to the jobs they can affect. For each top-level
path, ask which jobs its change can turn red or change the output of:

- **Tests** run for code, tests, dependencies and test config. Docs, READMEs and
  design assets change none of them.
- **Image build and deploy** run for what the image contains and how it starts.
  Specs, test-only tooling, docs and CI config change none of it; a push that
  touches only those needs tests, not a new image.
- **Subsystem checks** run for that subsystem's paths only.

Check the claim against the Dockerfile's `COPY` lines and any code that reads
non-code paths at runtime (`grep -rn 'Rails.root.join("spec'`, fixture loaders).
Encode the map as workflow `paths-ignore`, per-workflow `paths`, and one filter
step that gates the build steps and the deploy together.

Then, for every step, answer from logs and code, not from its name:

- **What does it catch that no other step catches?** Look for duplicates across
  jobs (the same typecheck or build in two jobs) and for checks a later step
  already implies.
- **Is its output used?** A service that is started but that every test
  depending on it skips (because an env flag is never set in CI) is pure cost.
  Count the skips in the log.
- **Does it need to run on every push?** Integration checks for one subsystem
  (an image smoke, a vendored-package contract) belong in a workflow filtered to
  that subsystem's paths. Docs-only pushes need no CI at all.
- **Does it belong in this job?** Image builds and their smoke tests belong in
  the build/deploy job, which builds the image anyway.
- **Is its time setup or work?** Setup (installs, service boot, apt) is cut by
  caching the *installed* output; work is cut by removing per-test overhead.

Classify each step: **keep**, **speed up**, **move** (path-filtered workflow or
build job), or **remove**. Done when every step has a class and a reason
grounded in a log line or a file.

## 3. Change and measure

- Group changes so a regression points at one cause. Parallelism, browser
  drivers and caching are separate experiments.
- Before pushing, run the exact CI commands locally.
- Treat parallelism as a hypothesis: measure it on the real runner's CPU count
  against the single-process time, then keep or revert it on the numbers.
- Fix output noise at its source (silence the notice, assert expected stderr,
  replace the deprecated call) so real warnings stay visible.

## 4. Verify

Read the step timings of the **next two** runs: the first after a cache change
only saves the cache, so the warm run is the real number. Lockfile changes also
invalidate Docker layers once.

Done when you can show a before/after table per job, plus what each push now
costs in billed minutes, and every removed check is either redundant (name the
step that covers it) or moved (name the workflow that runs it).
