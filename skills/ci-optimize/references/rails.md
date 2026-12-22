# Rails

How to apply [`test-suites.md`](test-suites.md) in a Rails app. Each item is a
check or a default to measure, not a verdict.

## Profile

- `rspec --profile 20` (or `--profile` in `.rspec`) for the slowest examples and
  groups; `bin/rails test` prints durations with `-v`.
- TestProf: `FPROF=1` (factory cascades), `EVENT_PROF=sql.active_record`,
  `TAG_PROF=type` (time per spec type). `let_it_be` / `before_all` replace
  per-example setup that never changes.

## External services

- Find what each CI service backs: `grep -rn "ENV\[\"\(ELASTIC\|REDIS\|OPENSEARCH\)" spec config`,
  tags like `elastic: true`, and skip messages in the CI log.
- Searchkick has no fake mode: keep `Searchkick.disable_callbacks` in tests, stub
  `Searchkick.search` / `Model.search` in unit and request specs, and keep the
  few live-index specs tagged and off the default CI run.
- Sidekiq: fake mode (`rspec-sidekiq`, `Sidekiq::Testing.fake!`) needs no Redis.
- External HTTP: WebMock or VCR; a live call in CI is slow and flaky.

## Browser specs

- Cuprite (`cuprite` + `ferrum`) removes chromedriver and Selenium's moving
  parts. Its speed gain comes mostly over setups that restart the browser per
  example; against a suite that already reuses one browser it can be even.
  Benchmark both on the same machine and seed. Migration gotchas: Cuprite waits
  for pending requests, so set `url_allowlist` to the test server (third-party
  scripts stall visits); wrap the action that opens a dialog in
  `accept_confirm { ... }`; replace `driver.browser` calls with Capybara or
  `evaluate_script`.
- Count browser starts: a driver patch that rescues reset errors with `quit` (a
  Chrome/Capybara version mismatch) starts Chrome per example. Clear cookies and
  the app origin's storage instead, then run `--order rand:SEED` twice.
- Use `rack_test` for specs without JavaScript, and request specs where no page
  is involved.

## Database and boot

- `bin/rails db:schema:load` (or `db:prepare`) instead of `db:migrate` from zero.
- Transactional cleanup for everything but browser specs.
- `config.eager_load = ENV["CI"].present?` makes a separate `zeitwerk:check`
  step redundant.
- `ruby/setup-ruby` with `bundler-cache: true` caches installed gems; system
  libraries the app loads at boot (libvips, ImageMagick) need an apt cache, not
  removal.

## Parallelism

- `parallel_tests` or Rails' `parallelize`: see the parallelism rules in
  `test-suites.md`. Locally, `bundle exec parallel_rspec` with `-n` set to the
  core count is a cheap win to offer.
- Per-process databases: `database: app_test<%= ENV["TEST_ENV_NUMBER"] %>` and
  a `DATABASE_URL` without a database name (a name in the URL wins for every
  process).

## Images

- Copy dependency manifests (`Gemfile*`, `package*.json`) and install before
  copying app code, so code-only changes reuse the dependency layers.
- Private git gems need build-time credentials; vendoring the gem or making it
  public removes the secret from the build.

## Lint and format

- Prefer a fast native linter such as `rbcop` (RuboCop-compatible, reads
  `.rubocop.yml`) over plain RuboCop or Standard, run in check mode inside the
  test job (or a light job without the database).
- RuboCop-compatible tools: cache their result cache (`RUBOCOP_CACHE_ROOT`, default `~/.cache/rubocop_cache`)
  keyed on the config files and `Gemfile.lock`, and use `--parallel`.
- During a linter migration, run only the tool the project has switched to;
  running old and new side by side doubles the step for no extra signal.
