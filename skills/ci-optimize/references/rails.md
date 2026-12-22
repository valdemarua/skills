# Rails

Findings from auditing a Rails 8 + RSpec + Capybara/Selenium suite (~2,000
examples, 80 system specs) on 2-vCPU GitHub runners.

## Where the time goes

- `.rspec` with `--profile` prints the slowest examples and groups; read it
  before touching anything. System specs are usually most of the total
  (observed ~2.5s per example against ~0.05s for the rest).
- **Per-example browser restarts.** Capybara 3.40 resets Chrome with
  `Storage.clearDataForOrigin(origin: "*")`, which Chrome 158+ rejects. A
  rescue-and-`quit` workaround then starts a new Chrome for every example.
  Override `execute_cdp` on the Chrome driver to clear cookies
  (`Storage.clearCookies`) and the app server origin's storage
  (`Capybara.current_session.server.base_url`) instead; keep `quit` as the
  fallback. Observed system specs 2m19s → 1m06s locally. Check which storage the
  app really uses (`grep -r "localStorage\|sessionStorage"`) and run two random
  seeds to confirm nothing leaks between examples.
- Migrating Selenium → Cuprite (direct CDP) is a separate experiment; measure it
  after the reset fix, not together with it.

## Parallelism

- `parallel_tests` on a 2-vCPU runner was **slower**: two processes took 117s
  for non-system specs that run in ~90s in one (Postgres competes for the same
  CPUs, and each process eager-loads the app). Measure before keeping it.
- Concurrent headless Chromes (even two) lost sessions
  (`InvalidSessionIdError`). If you parallelize, keep system specs in one
  process.
- Per-process databases: `database: app_test<%= ENV["TEST_ENV_NUMBER"] %>` in
  `database.yml`, with a `DATABASE_URL` that has **no database name**. A URL
  with a name overrides the yml name for every process.

## Redundant steps

- `zeitwerk:check` when `config.eager_load = ENV["CI"].present?`: booting the
  suite already eager-loads.
- Search services (Elasticsearch/OpenSearch) when the search specs are tagged
  and skip without an env flag CI never sets. Searchkick has no fake mode; stub
  `Searchkick.search` / `Model.search`, keep `Searchkick.disable_callbacks`, and
  run the few live-index examples locally.
- `db:migrate` from scratch: `db:schema:load` is faster and is what the suite
  runs against.

## Setup

- `libvips` (ruby-vips dlopens it): cache the apt package.
- `vendor/bundle` cached on `Gemfile.lock`; bundle install is then ~0s.
- Docker images that `COPY Gemfile Gemfile.lock` before `bundle install`
  rebuild the gem layer on any lockfile change (observed 3 → 5.5 min). Batch
  gem changes rather than adding and reverting a gem.

## Output noise worth fixing at the source

- Postgres NOTICEs from raw `PG.connect` (e.g. `DROP ... CASCADE`): pass
  `options: "-c client_min_messages=warning"`.
- A spec that releases a lock behind the code's back: `SET client_min_messages
  TO error` in `before`, `RESET` in `after`.
- `unknown OID` warnings: cast `to_regclass(...)` and similar to `::text`.
- Rake tasks that `abort`: assert the message with `output(...).to_stderr`.
- Shrine logs to STDOUT: `Shrine.logger = Rails.logger` in spec support.
- json-schema (via rswag): `JSON::Validator.use_multi_json = false`.
- Rack: `:unprocessable_entity` → `:unprocessable_content` (same 422).
