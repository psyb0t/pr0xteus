# Changelog

## v0.11.10 - 2026-12-06

- The Tailscale sidecar moves from `tailscale/tailscale:v1.96.5` to `v1.104.7`, pinned by digest, in `docker-compose.yml` and the bootstrap copy. Tailscale's Android 1.106 client could not exchange traffic with 1.96 peers under Headscale 0.29.7 and older, and the newer sidecar keeps the node reachable from current clients. `pr0xteus upgrade` refreshes the Compose files and picks it up.

## v0.11.9 - 2026-11-27

- Fixes the two reachable vulnerabilities that `make sec` reported. The Go builders move from Go 1.26.10 to 1.26.11, which fixes GO-2026-6859 (an HTTP/1 server crash caused by a `MaxBytesReader` header race in `net/http`). OpenTelemetry moves from v1.44.0 to v1.47.0, with go-logr/logr following from v1.4.3 to v1.4.4, which fixes GO-2026-6974 (a bypass of the attribute value length limit with U+FFFD characters). The controller, cell, development and integration images all build with Go 1.26.11.
- The development image pins the Alpine package revisions that Alpine ships now (`docker-cli` 29.9.3-r1, `docker-cli-compose` 5.7.2, `git` 2.54.1, `python3` 3.14.10-r2 and `py3-pip` 26.1.2-r1). Alpine had dropped the old ones, so the image no longer built.
- The documentation site is now built by Docusaurus, a static site generator, instead of Jekyll, and every page keeps its address. A new `docs.yml` workflow publishes it. `make docs` builds the site in a pinned Node container and fails on a broken link or anchor, and `make docs-lock` refreshes its lockfile.
- The agent skill says that setup is operator work to run only when the user asks, that it installs a command and starts containers, that the system-wide install uses `sudo`, and that the stack mounts the host Docker socket into a socket-proxy container. Its metadata lists the hosts it contacts and the files it writes. Its proxy example takes the token from the environment instead of reading the operator's settings file.
- When the skill is published to the ClawHub skill registry, it names the released `psyb0t/pr0xteus` image by tag and digest instead of `latest`, and its links to files in this repository point at the release tag instead of `main`. The files in the repository keep `latest` and `main`.
- The pipeline's code job now fails when the security scan produces no report or GitHub rejects the upload.

## v0.11.8 - 2026-11-10

- The development image pins `docker-cli` 29.9.3, because Alpine dropped 29.9.2 and the image no longer built. v0.11.7 never published for that reason; its changes ship in this release.
- The project rules in `.agents/rules/` keep only what is specific to pr0xteus.

## v0.11.7 - 2026-11-10

- Published the documentation at https://psyb0t.github.io/pr0xteus/ and moved the reference material from the README files there.
- The pipeline now runs lint, the tests with the coverage gate and the security scan on every branch push, and a release tag promotes the images already built on main instead of rebuilding them.
- The controller's baked-in build version and the cell image it pulls are now `sha-<commit>` and `cell-sha-<commit>` instead of `latest`, so `:latest` and a promoted release both pull the cell built from the same commit.
- Added Buy Me a Coffee to the funding links, and committed AGENTS.md plus project rules in .agents/rules/ for coding agents.

## v0.11.6 - 2026-11-04

- Shortened the README for Docker Hub and moved installation, configuration, agent integrations, direct Docker deployment, and security details into focused documentation.
- Refreshed unavailable Alpine package pins so development, controller, and cell images build again.
- Updated project image builders to Go 1.26.10 to fix the reachable certificate-validation advisory GO-2026-6809.
- Spread the issue and pull request maintenance schedule across the day.

## v0.11.5 - 2026-10-16

- Updated servicepack from v1.9.2 to v1.10.0.
- Moved the Docker images to Go 1.26.9 and the current Alpine 3.24 packages.
  This clears the Go standard library vulnerabilities that `make sec` reported
  for Go 1.26.6.
- Fixed the image builds after upstream Alpine package revisions moved. The
  `bind-tools` pin in `cell/Dockerfile` is now 9.20.29-r0 and the
  `ca-certificates` pin in `Dockerfile` and `Dockerfile.integration` is now
  20260909-r0.

## v0.11.4 - 2026-09-06

- Fixed the cell image build. The pinned `bind-tools` version in `cell/Dockerfile`
  had drifted upstream (9.20.26-r0 moved to 9.20.27-r0), so `apk add` could no
  longer satisfy the exact pin and the coverage test setup, which builds the cell
  image, failed. Bumped the pin to the currently published revision.

## v0.11.3 - 2026-09-06

- Fixed the development image build. The pinned Alpine package versions in
  `Dockerfile.dev` had drifted upstream (curl, docker-cli, docker-cli-compose,
  jq, and shfmt moved to new revisions), so `apk add` could no longer satisfy
  the exact pins and every Make-driven lint, test, and security check failed at
  image build. Bumped the five pins to the currently published revisions.
- Bumped dependencies: `golang.org/x/net` to 0.58.0,
  `github.com/moby/moby/client` to 0.5.1, `github.com/things-go/go-socks5` to
  0.1.3, and `github.com/stretchr/testify` to 1.12.1. Bumped
  `github.com/moby/go-archive` to 0.3.0, which fixes a high-severity
  path-traversal issue where a crafted tar archive could write outside the
  extraction directory.

## v0.11.2 - 2026-09-06

- Fixed the `pkg/client` SOCKS5 transport dropping the lease credentials. It
  dialed the gateway with no authentication even when the lease URL carried a
  username and password, so every authenticated SOCKS5 lease failed its
  handshake with "no acceptable authentication methods". The transport now
  offers the lease credentials during the SOCKS5 greeting.
- Added regression coverage: a unit test for the credential extraction and an
  integration test that routes through a relay requiring username and password
  auth and rejecting an unauthenticated greeting, which the previous
  credential-blind test relay could not catch.

## v0.11.1 - 2026-08-26

- Fixed `pr0xteus upgrade` so it refreshes the installed command before
  starting the selected release. Upgrades now apply current Tailscale routes
  and proxy-address wiring without a separate `setup` or `start` command.
- Added wrapper-upgrade regression coverage for tagged and rolling releases,
  user and system installs, and failed command refreshes.

## v0.11.0 - 2026-08-26

**Breaking before 1.0:** `POST /v1/proxies` no longer returns a top-level
`url`. Read `proxies.socks5` instead. The response now also includes
`proxies.http`, an authenticated HTTP forward-proxy URL for the same lease,
cell, credentials, expiry, and egress IP.

- Added the controller HTTP proxy on port 8080. It supports HTTP requests and
  HTTPS `CONNECT` tunnels, with all traffic routed through the selected cell.
  It strips proxy credentials and hop-by-hop headers before forwarding.
- Fixed the controller SOCKS relay so domain-form requests retain their target
  hostname instead of being forwarded as `0.0.0.0`. Failures now produce safe,
  structured logs without exposing lease credentials or destinations.
- Added HTTP proxy host-port and public-address settings, including Tailscale
  Serve wiring. The default remains loopback-only at `127.0.0.1:8080`.
- Expanded control API, real-provider, installed-stack, proxy protocol, and
  configuration tests. The 90% coverage gate now includes the HTTP proxy.
- Removed stale comments from the pipeline configuration.

## v0.10.6 — 2026-08-21

Updates the Servicepack framework to v1.9.2 and drops the removed `make audit`
target.

- Updated Servicepack from v1.9.1 to v1.9.2, which removes the framework's
  `make audit` target. `make sec` already runs `govulncheck` (with semgrep,
  merged into `sec.sarif`), so the standalone vulnerability target was
  redundant.
- Removed the `make audit` line from the README target list and the development
  docs. `make audit-compose` (Compose safety checks) is unchanged.

## v0.10.5 — 2026-08-21

Fixes the badges job, the last thing keeping CI red.

- The v0.10.3 migration set the code job's `coverage_artifact` to
  `coverage-percent.txt`, but the badges job downloads the coverage artifact
  under its default name `coverage`. The two never matched, so once the code job
  went green (v0.10.4) the badges job failed with "Artifact not found for name:
  coverage". Removed the explicit `coverage_artifact` so the code job and the
  badges job both use the shared `coverage` default. `coverage-percent.txt` stays
  the file name inside the artifact.

## v0.10.4 — 2026-08-21

Fixes CI, which had been red since v0.10.2.

- The v0.10.2 test-lifecycle wrapper started the installer dev-stack (`make
  restart`) before every `make test*` target, including the `make test-coverage`
  that CI runs. That stack needs wireguard secrets CI does not have, so its
  config check failed and the whole run went red. Removed the wrapper from the
  Testcontainers targets (`make test`, `make test-unit`, `make test-integration`,
  `make test-coverage`, `make test-api`, `make test-real`); they stand up their
  own containers and need no local stack, which is what lets CI run them.
  `make test-installed`, which drives the live installer stack, keeps the
  reset/start/stop lifecycle and stays a local-only target.

## v0.10.3 — 2026-08-21

Development and CI tooling only. No change to the pr0xteus controller or proxy
behavior.

- Updated the servicepack framework from v1.6.4 to v1.9.1: the testcontainers
  integration harness now runs on the host network so sibling containers'
  published ports are reachable, framework files re-sort their imports after a
  module rename, a `make sec` target is available (govulncheck + semgrep), and
  `make servicepack-update` itself is hardened (a git-defined backup that does
  not choke on a dev stack's root-owned files, and a guard that fails the update
  if a downstream `.gitignore` would silently drop a synced framework file).
- Migrated CI from the Go-specific `go-workflow` to the generic `code-workflow`.
  It runs `make lint`, `make test-coverage`, `make sec`, and `make generate`
  (codegen-drift gate) in the dev image, uploads the coverage percentage for the
  badge, and posts the security SARIF to the Security tab. The image build,
  badges, and ClawHub publish now depend on this `code` job.
- Added semgrep to the dev image so `make sec` runs, and marked two
  false-positive `math/rand` findings (upstream selection and retry-backoff
  jitter, neither needs crypto entropy) with a bare `// nosemgrep`.

## v0.10.2 — 2026-08-21

- Every `make test*` target now owns the local stack lifecycle: it resets and
  starts the installer-equivalent development stack before its suite and stops
  it on success, failure, or interruption, through the new
  `scripts/test-local-lifecycle.sh` wrapper. Tests no longer need a manual
  `make run` beforehand and never leave the local Compose project running.
  `test-installed` no longer depends on the `run` target; the wrapper handles
  startup and teardown.

## v0.10.1 — 2026-08-18

- Fixed `pr0xteus upgrade` with the optional Tailscale profile. Upgrade now
  restores the API, metrics, and SOCKS Serve routes after recreating the
  sidecar, then refreshes the public SOCKS address before reporting success.

## v0.10.0 — 2026-08-18

- Made local development use the same installer-generated configuration and
  installed wrapper lifecycle as production, while building and retaining the
  local `:dev` controller and `:cell-dev` images.
- Added an installed-stack smoke test that exercises every API route and proves
  real SOCKS egress changes the public IP.
- Completed the optional Tailscale path: API, metrics, and lease-authenticated
  SOCKS traffic are served through the sidecar without host port bindings, and
  disabling the profile now tears the sidecar down cleanly.
- Fixed startup with owner-only WireGuard configuration and Tailscale state,
  kept the dynamic-cell egress network alive, and excluded local `.config/`
  state from Git and Docker build contexts.
- Renamed the opt-in real-provider test and paths so public source does not
  disclose which provider an operator uses.

## v0.9.7 — 2026-08-17

- Fixed a Tailscale startup race in the installed wrapper. `pr0xteus start`
  now waits for the sidecar backend to reach `Running` before configuring
  Tailscale Serve, instead of mistaking a logged-out JSON status for readiness.

## v0.9.6 — 2026-08-17

- Fixed installed controller startup with the default owner-only config
  directory. The generated Compose stack now runs the controller as the
  installing operator's UID:GID, so it can read WireGuard pools and routing
  without making them world-readable. `setup` and `upgrade` refresh that value
  for existing installs.

## v0.9.5 — 2026-08-17

- Fixed an intermittent end-to-end cell-proxy test failure. The test now waits
  for the real control endpoint to observe completed SOCKS traffic before
  asserting its metrics, matching the asynchronous connection lifecycle.

## v0.9.4 — 2026-08-17

- Restored the controller startup hook that selects the exact release-paired
  cell image from its build version. A versioned controller again uses its
  matching `:cell-vX.Y.Z` image instead of leaving the cell selection unset.
- Updated to Servicepack v1.6.4. pr0xteus now uses the framework's shared
  Docker-in-Docker test runner instead of maintaining a duplicate one, while
  retaining the project-specific real-egress test variables. This fixes the
  same Make targets across a host, a container with the Docker socket, and CI.

## v0.9.3 — 2026-08-17

- Restored the 90% coverage gate after the v0.9.2 bootstrap helper split. The
  bootstrap file writer now has direct tests for create/preserve, runtime
  template refresh, and write-error behavior.

## v0.9.2 — 2026-08-17

- Fixed the release lint failure from v0.9.1. Configuration bootstrap and the
  `config init` command are split into focused helpers without changing their
  behavior.

## v0.9.1 — 2026-08-17

- Fixed the installed command on owner-only configuration directories. `start`
  and `restart` now validate `.env` as the configuration owner instead of
  failing with a misleading permission error before Compose starts.
- `setup` and `upgrade` now refresh the generated base and host-port Compose
  templates alongside `.env.example`, while preserving operator-owned `.env`,
  pool and routing policy, WireGuard files, and Tailscale state. This delivers
  new runtime wiring to an existing install without making users rebuild their
  configuration.

## v0.9.0 — 2026-08-17

**Breaking before 1.0:** host-port settings now use complete `HOST:PORT`
values: `PR0XTEUS_HTTP_HOST_PORT`, `PR0XTEUS_METRICS_HOST_PORT`, and
`PR0XTEUS_SOCKS_HOST_PORT`. If you customized the old `*_PORT` settings, move
each value to its matching new variable with the intended bind address. Also
set `PR0XTEUS_SOCKS_PUBLIC_ADDRESS` to the real address clients should receive
in lease URLs — never `0.0.0.0`.

- Added `PR0XTEUS_DISABLE_HOST_PORTS=false`. Set it to `true` to remove every
  controller, metrics, and SOCKS host binding, leaving a Tailscale sidecar or
  another private Docker-network gateway as the only route in.
- Added generated host-port and no-host-port Compose overlays. The installed
  command chooses one on every Compose call, so `pr0xteus upgrade` can add the
  new behavior without replacing the operator-owned base Compose file.
- Tailscale deployment docs now use `PR0XTEUS_DISABLE_HOST_PORTS=true` for an
  entirely internal controller-to-sidecar hop.

## v0.8.3 — 2026-08-17

- Made the Makefile development image fully vendored. It no longer makes an
  unused network `go mod download` during CI image builds, so test execution
  uses the repository's committed dependency tree.

## v0.8.2 — 2026-08-17

- Fixed local development and real-infrastructure tests: the locally built
  `:cell-dev` worker is now used as-is. Released controllers still pull their
  exact paired `:cell-vX.Y.Z` worker before allocating a tunnel.

## v0.8.1 — 2026-08-17

- Restored the Servicepack quality-target contract: removed the stale root
  recipes that Make was already overriding, so linting, testing, formatting,
  and image builds all use the framework implementation.
- The documented Servicepack coverage hook now builds the local cell image
  first, then delegates to the framework coverage runner. This keeps the real
  cell integration precondition without maintaining a second test workflow.
- Fixed the lint findings in the controller error paths, pool startup helpers,
  config validation test, and public proxy field tags.

## v0.8.0 — 2026-08-17

**Breaking before 1.0:** cells are now release-paired to their controller.
`PR0XTEUS_CELL_IMAGE`, `PR0XTEUS_BUILT_CELL_IMAGE`, and the unpinned-cell
development escape hatch are gone. Set `PR0XTEUS_CONTROLLER_IMAGE` to choose a
release; its controller selects and pulls exactly its matching cell image.

- Controller images now carry their own build version. `:latest` starts
  `:cell-latest`; `:vX.Y.Z` starts `:cell-vX.Y.Z`; local builds consistently
  use `:cell-dev`. The controller pulls the exact cell image before creating a
  tunnel, so a missing worker image produces a clear allocation failure instead
  of a later opaque Docker create error.
- Image publication builds the cell first, then the matching controller. The
  controller build receives its published tag as a build argument rather than
  relying on a runtime environment setting.
- Updated to Servicepack v1.6.0, which includes the application name, commit,
  and build version in the process scope used by structured logs.

## v0.7.1 — 2026-08-16

- Added `pr0xteus restart` to the installed command. It stops the stack and
  starts it again through the normal validation path.

## v0.7.0 — 2026-08-16

- **Control API collections are now consistent.** `GET /v1/proxies`,
  `GET /v1/pools`, and `GET /v1/cells` all accept `limit` and `offset` and
  return their items with `limit`, `offset`, and exact `total` fields.
- **Cell discovery errors now report correctly.** A Docker discovery failure
  returns the normal `500` error envelope for both the cell collection and a
  single-cell lookup; it no longer looks like an empty collection or a missing
  cell.
- Made every documented allocation call explicitly use `--request POST`, so it
  is obvious that `POST /v1/proxies` creates one lease while `GET /v1/proxies`
  lists active exits.

## v0.6.0 — 2026-08-16

**Breaking before 1.0:** `POST /v1/proxies` no longer returns a cell hostname
usable only inside Docker. It now returns a short-lived, credentialed
controller SOCKS5 URL. Pass the full returned URL to your SOCKS client (for
example, `curl --proxy "$url" …`); callers no longer need membership of the
cell egress network.

- Added a loopback-published, lease-authenticated controller SOCKS5 gateway.
  A random URL is bound to exactly one selected cell, expires after the
  configured TTL, accepts TCP CONNECT only, and sends destination DNS plus
  egress through that cell's WireGuard interface.
- Added `GET /v1/proxies`, a bounded, read-only active-proxy inventory with
  pool, cell state, exit metadata, last use, and the latest issued URL plus its
  expiry. It never allocates a new cell or credential.
- The controller now runs only on the internal cell-control network; it has no
  egress-network route or destination DNS resolution. Cells join that network
  alongside egress, and the controller gateway reaches their private SOCKS5
  listeners there.
- Added gateway and lease regression coverage, including invalid credentials,
  expiry, no controller-side DNS, real controller→cell proxying, and a
  real-provider test topology with a separate direct baseline client.
- Updated the image-first quick start, deployment guide, architecture, API
  reference, and agent skill for host or trusted-client SOCKS usage.

## v0.5.0 — 2026-08-16

Security + reliability hardening. No REST/MCP contract change and no config
migration; the `socks5://` URL from `POST /v1/proxies` is unchanged.

- **Security: the cell no longer accepts new inbound on the WireGuard side.**
  The cell firewall carried a blanket `-A INPUT -i wg0 -j ACCEPT` that left
  cellproxy's SOCKS5 port and its `/status` control endpoint reachable from the
  tunnel (egress) side — the VPN provider, and co-tenant peers on providers that
  don't isolate them. Return traffic for the proxy's own outbound flows is
  already covered by the ESTABLISHED,RELATED accept, so nothing legitimate
  relied on it; new inbound is now accepted only on the cell's docker network.
- **Fix: the orphan reaper no longer reaps a cell mid-spawn.** The reconciler
  protected only cells already published to a pool, so a spawn in progress
  (running, not yet tracked) could be killed and surface as a spurious 503. The
  ticker path now leaves containers younger than the spawn deadline alone; boot
  reaping still clears everything a prior process left behind.
- **Fix: data race on a freshly-spawned tunnel.** The returned acquisition copy
  is taken before the tunnel is published, so a concurrent acquire can no longer
  mutate the struct while it is being read (a `-race` finding).
- **Prometheus tunnel-pool metrics now emit.** `spawns_total`, `reaps_total`,
  `acquires_total`, `hot_tunnels`, and `spawn_seconds` were registered but never
  updated; they now record spawn outcome + duration, reaps by reason, successful
  acquisitions, and the per-pool hot-tunnel gauge.
- **Client: an exhausted pool fails fast.** `pkg/client` maps the server's 503
  pool-unavailable response to `ErrPoolExhausted`, so the documented terminal
  path fires instead of retrying the full backoff.
- Docs: rewrote `docs/architecture.md` with the real control/data-plane design
  (it was framework boilerplate), removed a stale getting-started page,
  documented the `/v1/cells` surface in the agent skill, hardened the installer
  `uninstall` path resolution, and corrected the `make build` vs `docker-build`
  and `config-init` notes.

## v0.4.0 — 2026-08-16

- **Installer: per-user and system-wide modes.** `install.sh` now installs
  either per-user (no root → `~/.local/bin` + `~/.config/pr0xteus`) or
  system-wide (sudo → `/usr/local/bin` + `/etc/pr0xteus`, root-owned and
  readable by the `docker` group so any docker-group operator drives the one
  shared stack). The mode auto-detects from `EUID`, with `--user` / `--system`
  to force it; `--rolling` still pins the moving `:latest`. A per-user install
  that finds `~/.local/bin` off `PATH` prints the exact bash/zsh one-liner to
  add it.
- **Breaking: per-user config moved to `~/.config/pr0xteus`** (XDG,
  `$XDG_CONFIG_HOME`-aware) from `~/.pr0xteus`. Re-running the installer writes
  the new location; an existing `~/.pr0xteus` is left untouched — move it, or
  set `PR0XTEUS_HOME=~/.pr0xteus` to keep using it.
- **Agent skill install-safety.** The `.agents/` skill now tells the model to
  download and inspect `install.sh` before running it (never `curl | bash`),
  documents both install modes plus a direct `config init` + `docker compose`
  path, and uses the new config paths.
- Test coverage now runs through the servicepack v1.5.0 engine, gating every
  package (controller services included) instead of a custom subset. Added
  `make test-api`, which builds the image from its Dockerfile in Testcontainers
  and drives every control-plane route over real HTTP.

## v0.3.0 — 2026-08-14

- Replaced microSocks in the cell with `cellproxy`, a first-party Go SOCKS5
  proxy built from this repo's own source. It records per-cell traffic — request
  counts, bytes up/down, live-connection count, dial failures, and a bounded
  byte-ranked destination breakdown — and serves them, plus a real liveness
  check, on an internal control HTTP port reachable only over the cell network.
  The public `socks5://` contract from `POST /v1/proxies` is unchanged.
- Each cell now records its parent controller (a `pr0xteus.parent.id` label plus
  a `PR0XTEUS_PARENT_ID` env var), so the controller rediscovers its children by
  querying Docker rather than trusting only in-memory state.
- The reaper now probes each cell's real `cellproxy` `/healthz` instead of a
  handshake-age timer, and idle-reap is session-aware: a cell still carrying live
  connections is not killed underneath its callers.
- Added the cell observability API: `GET /v1/cells` (every live cell with its
  traffic snapshot), `GET /v1/cells/{containerID}` (one cell), and
  `DELETE /v1/cells/{containerID}` (destroy a cell on demand). Routes remain
  hand-wired on `aichteeteapee`.
- New config: `PR0XTEUS_CELL_CONTROL_PORT` (default `9090`) and the auto-derived
  `PR0XTEUS_PARENT_ID`.

## v0.2.3 — 2026-08-14

- Bumped the alpine base from 3.20.6 to 3.24.1 across the controller, cell, and
  integration images, regenerating the pinned apk versions for the 3.24 branch.
- Updated Go dependencies: `testcontainers-go` 0.43.0 → 0.44.0,
  `moby/moby/api` 1.54.2 → 1.55.0, and `prometheus/client_golang`
  1.23.2 → 1.24.1.

## v0.2.2 — 2026-08-14

- Fixed the cell image build so the published multi-architecture image ships:
  `cell/Dockerfile` copied `entrypoint.sh` relative to the wrong directory, but
  the image is built with the repository root as its context, so the copy failed.
  It now copies `cell/entrypoint.sh`, and the local build uses the same root
  context as the published build.
- Added unit tests for config-bootstrap error paths, API country-code
  validation, and the client retry / dispatch / backoff helpers so the suite
  clears the 90% coverage floor.

## v0.2.1 — 2026-08-14

- The installer now pins the local stack to the latest tagged release instead of
  `:latest`, writing that exact tag into `~/.pr0xteus/.env`; the controller
  derives its matching `cell-<tag>` image, so both move only on an explicit
  upgrade. Pass `--rolling` to the installer or to `start` / `upgrade` to use the
  moving `:latest` image for a single run.
- Added `pr0xteus upgrade` (re-pin to the newest release, pull it, drop the
  previous image) and `pr0xteus uninstall` (stop the stack, remove the command,
  and delete `~/.pr0xteus` and its volumes only after a prompt). Installer and
  wrapper output is now plain human-readable progress rather than JSON log lines.
- Ignored `.backup` and `scripts/.post-update-temp` so a Servicepack update's
  backup archive and scratch directory can never be committed.

## v0.2.0 — 2026-08-14

- Made the published Docker image the operator path: `pr0xteus config init`
  creates the ignored local skeleton and `pr0xteus config check` validates it;
  `docker-compose.yml` starts the released controller and matching cell image.
- **Breaking.** Replaced `PR0XTEUS_API_TOKEN_FILE` and Docker Compose secrets
  with the required `PR0XTEUS_API_TOKEN` in the owner-only, ignored `.env`.
  Run `pr0xteus config init` in the deployment directory, then keep the
  generated token in that `.env`.
- Kept source checkout and Makefile commands development-only, and preserved
  pr0xteus's custom `.golangci.yml` during future Servicepack updates.

## v0.1.2 — 2026-08-14

- Fixed vendoring so Go can resolve Moby's `api/types/build` package and
  Testcontainers' `internal/config` package in CI instead of losing them to
  broad root-output ignore rules.
- Pinned the reusable Go workflow to the repository's required Go 1.26.6
  toolchain and granted the collaborator gate its required issue and pull
  request permissions.

## v0.1.1 — 2026-08-14

- Granted each reusable-workflow caller the minimum token permissions its
  called jobs require, fixing GitHub Actions startup failures for CI, releases,
  mirrors, archives, badges, Docker publication, and ClawHub publication.

## v0.1.0 — 2026-08-14

- Extracted pr0xteus into its own reusable Go and Docker project.
- Hardened the private controller, Docker socket boundary, WireGuard cell, and
  local configuration workflow.
- Added a complete local setup, allocation, and private SOCKS5 egress proof
  guide, plus the matching Claude Code/Codex documentation skill.
- CI now reports merged unit and Testcontainers controller coverage, publishes
  both multi-architecture images, syncs Docker Hub metadata, cuts tag releases,
  and publishes the documentation skill to ClawHub on tagged releases.
- Published controller images now carry their matching cell reference
  (`latest` -> `cell-latest`, `vX.Y.Z` -> `cell-vX.Y.Z`), while operators can
  still override it with an immutable digest.
- Added the Docker Compose plugin to the development image so `make
  config-check` actually validates the rendered stack.
- Existing local `.env` files that name `psyb0t/pr0xteus-cell:dev` now get a
  non-destructive migration warning from `make config-init`.
