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

- Measure on the real runner: on a small runner, processes compete with each
  other and with service containers, and each pays app boot again.
- Concurrent browsers are a separate risk; if parallel browser tests lose
  sessions, run them in one process and parallelize the rest.
- Parallel processes need isolated state: per-process databases (in Rails,
  `TEST_ENV_NUMBER` in the database name, and a `DATABASE_URL` without a name),
  temp dirs, ports.

## Setup steps

- Load the schema instead of running every migration from scratch.
- A separate "does the app load" check is redundant when CI already eager-loads
  the app to run the suite (e.g. Rails `zeitwerk:check` with `eager_load` on
  in CI).
- Native libraries the app loads at boot (image processing, PDF) are needed;
  cache their installation instead of removing them.

## Output noise

Warnings that print on every run hide the ones that matter. Fix each at its
source: silence expected database notices on the connection that causes them,
assert expected stderr instead of letting it print, route library loggers to
the test log, replace deprecated calls.
