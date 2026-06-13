# Changelog

All notable changes to GondolaSync will be documented here.
Format loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
I keep forgetting to update this before tagging releases. sorry.

---

## [0.9.4] - 2026-06-13

### Fixed
- **critical**: gondola position drift accumulating over long sessions — was off by like 47 meters after 8 hours, unacceptable (#GS-881)
- websocket reconnect logic was swallowing errors silently, Yusra noticed this in staging last week and I've been meaning to fix it since May
- telemetry flush on shutdown now actually waits for the buffer to drain (fixes the data loss bug reported in GS-903, hat tip to Benedikt)
- config parser no longer crashes when `sync_interval_ms` is set to 0 — now clamps to 50ms minimum with a warning. who is setting this to 0. why
- fixed the race condition in `SessionCoordinator.reconcile()` that would occasionally deadlock under high gondola count (>32 cars). reproducible on the Grindelwald test bench, not in CI because of course not
- RBAC token expiry was not being surfaced correctly to the client — it was just hanging, no error. GS-917, blocked since April 14

### Changed
- bumped retry backoff ceiling from 30s → 90s for unstable uplink environments (per feedback from the Zermatt deployment)
- log verbosity at INFO level reduced — we were logging every single heartbeat which was insane, hundreds of MB/day

### Improved
- initial sync handshake is ~200ms faster on cold start, mostly by parallelizing the cert fetch and config pull
- `GondolaStateMap` now uses a flat array internally instead of a hashmap for small fleets (<16 cars). tiny thing but the allocator pressure was real

### Known Issues / TODO
- GS-922: multi-line telemetry events still occasionally get split across two flushes. i know. it's on the list
- TODO: ask Przemek about the EU region latency numbers before 1.0 branch cut
- elevation correction still hardcoded to Alps profile — generalization blocked on GS-888

---

## [0.9.3] - 2026-05-02

### Fixed
- session tokens not refreshing properly when idle > 20min (GS-799)
- UI flicker on gondola status panel when fleet > 8 (CSS race, not our bug but we worked around it)
- missing null check in `AltitudeInterpolator` — would panic on first position frame if baseline not set yet

### Added
- basic fleet health dashboard endpoint (`/api/v1/health/fleet`) — undocumented for now, CR-2291
- configurable heartbeat interval (was hardcoded to 5000ms, embarrassing)

---

## [0.9.2] - 2026-03-29

### Fixed
- corrected an off-by-one in the gondola index enumeration that caused car #1 to be skipped in status reports. we shipped this. it was in prod. ja, ich weiß.
- dependency: bumped `libsync-core` to 3.1.4 to pick up their TLS fix (CVE not public yet as of this writing)

### Changed
- default log path moved from `/tmp/gondola.log` to `$XDG_STATE_HOME/gondola-sync/gondola.log`

---

## [0.9.1] - 2026-02-11

### Fixed
- installer was not setting correct permissions on `/etc/gondola-sync/` on Debian-based systems
- `--dry-run` flag was actually writing state changes. classic. (GS-741)

---

## [0.9.0] - 2026-01-20

Initial beta release. There are bugs. We know. Please file issues.

<!-- NOTE: versions before 0.9.0 were internal only, changelogs exist but are in Confluence somewhere, ask Fatima -->