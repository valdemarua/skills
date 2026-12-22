# Node / frontend

## Installs

- `npm ci` deletes `node_modules` and re-extracts every package even when the
  download cache (`~/.npm`, `setup-node` `cache: npm`) hits. That cache is the
  safe default. Caching `node_modules` and skipping `npm ci` on a hit is faster;
  key it on the lockfile, the Node version file and the OS (a `node_modules`
  built for another Node version can break), and compare its restore time with
  the install it replaces (`du -sh node_modules`).
- Switching package manager (pnpm, bun) speeds cold installs, but a cached
  install removes most of the gap. The switch touches build files, docs and
  anything reading the lockfile; decide it across related repos, not as a CI fix.

## Checks

- Typecheck, lint and bundle builds are often duplicated between a frontend job
  and a backend job that builds assets for browser tests. Keep each in one job.
- Lint and format with **Biome** (one fast binary for both, replacing
  ESLint + Prettier); in CI run `biome ci`, which checks without writing. It
  takes seconds, so run it in the frontend job, not its own.
- Tests that verify a **vendored or packaged dependency** (tarball provenance, a
  consumer of the packed build) belong in that package's repo and release step.
  In the consumer, the lockfile integrity check already covers the tarball; run
  the rest only when the vendored paths change.

## Sidecar services

A service the app calls over HTTP needs its image built and smoke-tested only
when its build inputs change. Keep the app's suite on a stub and run the live
round-trip in a workflow filtered to the sidecar's paths.
