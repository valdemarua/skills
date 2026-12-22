# Test suites

Rails how-tos for each section: [`rails.md`](rails.md).

## Profile first

Use the framework's own profiler before touching anything: slowest examples and
groups (RSpec `--profile`, Jest/Vitest reporters, pytest `--durations`). Browser
tests are usually most of the total; per-test overhead (browser start, data
setup) usually beats per-test work. For Ruby, TestProf finds factory and
`let`/`before` overhead.

## External services

List every service the CI job starts (databases, search engines, caches,
queues, browsers, emulators). For each one:

- Which tests need it? Confirm they **run** in CI: an env flag CI never sets
  (e.g. `ELASTIC_ENABLED`) can skip them all while the service still boots.
- Can those tests use a stub or an in-process fake instead? Keep a small live
  set where the integration itself is what's under test, and run it in a
  path-filtered workflow or locally.
- Does the service's own setup (kernel settings, health waits) cost more than
  the tests that use it?

## Browser tests

- Keep them for flows that need JavaScript; cover the rest with request or
  component tests, which are much faster.
- **Prefer a CDP driver** (Cuprite for Capybara, Playwright) over WebDriver
  (Selenium): one process less and usually faster. Benchmark on the current
  suite before switching, and budget for fixes: faster drivers expose missing
  async waits and clicks on covered elements that a slow driver forgave.
- Check how often the browser restarts. A reset or cleanup error that is
  rescued by quitting the browser starts a new browser per test; clear cookies
  and the app origin's storage instead, then run two random seeds to prove no
  state leaks.

## Parallelism

Parallel processes only help when spare CPUs exist. Decide CI and local
separately: the same suite can win on a laptop and lose on a runner.

- **Count the runner's CPUs** (`nproc` in a step): small hosted runners have 2.
  Service containers (Postgres, Redis, search) share those CPUs with the test
  processes.
- **Estimate before trying.** Parallel time is roughly one boot plus the work
  divided by the CPUs left free, plus the slowest process's tail. Each process
  pays app boot and its own database setup again, so on 2 CPUs with a database
  alongside, two processes can be slower than one.
- **It pays off** when the suite's work is large compared to boot, or on a
  runner with more CPUs. Larger runners cost more per minute, so compare billed
  minutes as well as wall time.
- **Locally**, a many-core machine often wins; offer parallelism as a local
  command without changing CI.
- Example (a Rails suite, ~1,900 examples, Postgres service): on a 2-vCPU
  GitHub runner, the specs without a browser took 117s in 2 processes against
  ~90s in one (boot went from 4s to 9s per process); two concurrent Chromes
  lost 17 of 79 browser sessions. On a 10-core laptop, 4 processes ran the same
  specs in 66s.
- **Browser tests are a separate risk**: concurrent browsers compete for CPU and
  memory and lose sessions. If they do, run them in one process and parallelize
  the rest.
- Parallel processes need isolated state: per-process databases, temp dirs,
  ports.

## Setup steps

- Load the schema instead of running every migration from scratch.
- A separate "does the app load" check is redundant when CI already eager-loads
  the app to run the suite (e.g. Rails `zeitwerk:check` with `eager_load` on
  in CI).
- Native libraries the app loads at boot (image processing, PDF) are needed;
  cache their installation instead of removing them.
