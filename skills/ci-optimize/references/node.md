# Node / frontend

## Installs

- `npm ci` always deletes `node_modules` and re-extracts every package, even
  with `~/.npm` cached (observed 13s for 320 packages). Cache `node_modules`
  keyed on `package-lock.json`, the Node version file and the OS, and skip
  `npm ci` on a hit. Restore time scales with size: measure `du -sh
  node_modules` (observed 443 MB on disk, an 87 MB cache entry, 4s to restore against 12–16s for `npm ci`).
- Switching to pnpm or bun makes cold installs faster, but a cached
  `node_modules` removes most of that gap. The switch touches Dockerfiles, docs,
  and any tool or test that reads `package-lock.json`; decide it across all
  related repos at once, not as a CI fix.

## Checks

- Typecheck and bundle builds tend to be duplicated across a frontend job and
  the backend test job (which builds assets for browser specs). Keep each check
  in one job.
- Tests that verify a **vendored package** (tarball provenance, a real-browser
  consumer of the packed build) belong in the package's own repo and release
  step. In the consumer, `npm ci` already verifies the tarball against the
  lockfile; run the rest in a workflow filtered to the vendored paths.
- Lint is usually seconds (Biome ~0s); not worth its own job.

## Sidecar services

A Node sidecar the app calls over HTTP (e.g. a document renderer) needs its
image built and smoke-tested only when its inputs change: the files its
Dockerfile `COPY`s. Keep the app's own suite on a stub of the service, and run
the live round-trip in the sidecar's path-filtered workflow.
