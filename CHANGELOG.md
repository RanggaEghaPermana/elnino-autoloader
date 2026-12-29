# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
* Third-party notice and credit for **Galberik** by **Andrew-dll** (MIT
  License) covering the bundled ElNino `userland.js` and `arena.js` native
  helper files, which entered through the upstream BreadJS/elnino repository.
  See `THIRD_PARTY_NOTICES.md`.

## [v1.0.8-beta15] - 2026-12-30

### Changed
* Removed the automatic reload/retry system completely (`schedule_auto_retry`, retry counters, `Attempt N/3` and `Retrying automatically` logs). Automatic same-process reload after a P12FD failure could freeze at FontRanges or succeed with a shutdown kernel panic.
* Failure now shows an on-page alert: close and reopen the ElNino app, or fully turn off and restart the PS5, then try again. Logs on screen remain available for screenshots.
* Bumped the build version from 1.0.8-beta14 to 1.0.8-beta15 and added `changelogs/v1.0.8-beta15.md`.

## [v1.0.8-beta14] - 2026-12-30

### Testers and feedback
* We tested every beta from `1.0.8-beta01` through `1.0.8-beta14` and picked this build as the latest test candidate. Please test `v1.0.8-beta14` and share feedback at [t.me/eymenhudafeedback](https://t.me/eymenhudafeedback).
* Exploit base includes upstream [BreadJS/elnino PR #54](https://github.com/BreadJS/elnino/pull/54).

### Changed
* `Retrying automatically` messages now show the attempt that just failed: `(attempt 1/3)`, then `(attempt 2/3)`; the third failure reports `Auto-retry limit reached (attempt 3/3)`.
* Bumped the build version from 1.0.8-beta13 to 1.0.8-beta14.
* Added `changelogs/v1.0.8-beta14.md`.

## [v1.0.8-beta13] - 2026-12-30

### Changed
* Removed the `?handoff=0` / `?stay=1` stay-on-page options. Payload Manager handoff after success is always enabled (500 ms default); only the existing diagnostic `?noautoload=1` / `?nopld=1` skip switches remain.
* Bumped the build version from 1.0.8-beta12 to 1.0.8-beta13.
* Added `changelogs/v1.0.8-beta13.md`.

## [v1.0.8-beta12] - 2026-12-30

### Added
* Start-of-attempt log line `=== Attempt N/3 ===` on every page load/auto-retry so testers can see which attempt is running.

### Changed
* Bumped the build version from 1.0.8-beta11 to 1.0.8-beta12.
* Added `changelogs/v1.0.8-beta12.md`.
* Kept beta11 behavior: automatic reload retry up to 3 attempts for `P12FD_*`, `P12V*`, `P12VB*`, `STAGE_STOP*`, 500 ms Payload Manager handoff, 1 ms P12FD reclaim settle, minified boot, ASCII logs.
* No `?simfail` switch in the autoloader page.

## [v1.0.8-beta11] - 2026-12-29

### Added
* Automatic page-reload retry after transient exploit failures (`P12FD_*`, `P12V*`, `P12VB*`, `STAGE_STOP*`): up to 2 retries (3 attempts total), 1200 ms between attempts, counter cleared on success. Testers report the second immediate attempt often succeeds without rebooting.

### Changed
* Kept the proven 500 ms Payload Manager handoff delay (the attempted 2000 ms change was cancelled/reverted before building).
* Bumped the build version from 1.0.8-beta10 to 1.0.8-beta11; `changelogs/v1.0.8-beta11.md` updated.

## [v1.0.8-beta10] - 2026-12-29

### Changed
* Enabled automatic Payload Manager handoff by default after a successful jailbreak (500 ms after success), so ordinary users no longer need to launch the payload manually.
* Opt out and stay on the log page with `?handoff=0` or `?stay=1`; `?noautoload=1` / `?nopld=1` still skip the autoload step too.

### Fixed
* Carried over beta09: shortened the P12FD donor-free settle window from 10 ms to 1 ms to reduce `P12FD_ENTRY_MISS` on busy main-user profiles.

## [v1.0.8-beta09] - 2026-12-29

### Fixed
* `P12FD_ENTRY_MISS` / low success rate on busy main-user profiles (10 tries ~2 successes, guest user succeeds immediately): reduced the post-donor-free settle sleep in the P12FD reclaim chain from 10 ms to 1 ms so the fd-table `dup` allocates from the freshly freed donor pages before background WebKit/kernel allocations steal them. Regenerated `boot.fast.min.js`.

### Changed
* Bumped the build version from 1.0.8-beta08 to 1.0.8-beta09.
* Added `changelogs/v1.0.8-beta09.md`.

## [v1.0.8-beta08] - 2026-12-29

### Fixed
* Reverted the beta06 atomic `close(tgtFd)` + `pipe2()` ROP chain after the "not enough free system memory" popup reproduced on both the autoloader beta06 ELF and the server-served ElNino page (the only shared change was the custom ROP chain). Restored the two proven `p12_frame(6, ...)` / `p12_frame(687, ...)` calls and regenerated `boot.fast.min.js` from the reverted source.
* Removed the page network `/log` beacon/fetch attempts and staged only the minified boot script (carried over from the beta07 work).

### Changed
* Bumped the build version from 1.0.8-beta07 to 1.0.8-beta08.
* Added `changelogs/v1.0.8-beta08.md`.

## [v1.0.8-beta07] - 2026-12-29

### Fixed
* "Not enough free system memory" popup risk after autoloader testing: removed page logger `sendBeacon('/log')` / `fetch('/log')` network attempts from `core.js` (the offline AppCache runtime has no local HTTP server, so these only created failed requests/memory pressure).
* Staged the minified `src/native/boot.fast.min.js` (311,864 bytes instead of 966 KB readable source) while keeping native helper modules; lowers AppCache page size and WebKit script memory. `?unmin=1` loads readable `boot.fast.js`, `?full=1`/`?debug=1`/`?slow=1` load `boot.original.js`.
* Updated staging/tests to stage only `boot.fast.min.js` and exclude readable `boot.fast.js`, `boot.original.js`, `boot.js`, `src/poc`.

### Changed
* Bumped the build version from 1.0.8-beta06 to 1.0.8-beta07.
* Added `changelogs/v1.0.8-beta07.md`.

## [v1.0.8-beta06] - 2026-12-29

### Fixed
* `P12FD_PIPE_SLOT_FAIL` on some consoles/firmwares: `close(p12fdTgtFd)` and `pipe2()` are now executed in a single ROP chain so a background WebKit thread cannot take the freed fd slot between the two syscalls.
* The close return value is saved at `p12fdPipeFdsOff + 0x10` and the pipe2 return at `RESULT_OFF`.

### Changed
* Bumped the build version from 1.0.8-beta05 to 1.0.8-beta06.
* Added `changelogs/v1.0.8-beta06.md`.

## [v1.0.8-beta05] - 2026-12-29

### Changed
* Tester builds now stay on the ElNino page after `Jailbreak complete` so the on-screen log can be screenshotted. Payload Manager / autoloader handoff is disabled by default; pass `?handoff=1` to opt in.
* Bumped the build version from 1.0.8-beta04 to 1.0.8-beta05.
* Added `changelogs/v1.0.8-beta05.md`.

## [v1.0.8-beta04] - 2026-12-29

### Fixed
* Replaced non-ASCII characters in screen/log output with ASCII equivalents so logs opened with legacy Turkish code pages (CP857/CP850) no longer show mojibake: `✓` becomes `[ok]`, `✗` becomes `[fail]`, `—` becomes `-`, and success-banner emoji were removed.
* This fixes the `ÔÇö` / `Öçö` garbage seen where the UTF-8 em dash (`E2 80 94`) in `Detected PS5 firmware ... — supported.` was decoded as DOS Turkish.

### Changed
* Bumped the build version from 1.0.8-beta03 to 1.0.8-beta04.
* Added `changelogs/v1.0.8-beta04.md`.

## [v1.0.8-beta03] - 2026-12-29

### Fixed
* Offline AppCache start: removed cache-busting `?v=<timestamp>` query strings from `load_script()` in the autoloader page loader. AppCache keys include the query string, so the upstream loader's `?v=` URLs missed the cached scripts and the chain never started without the installer HTTP server running.
* Added a staging test guard that requires `script.src = src;` and rejects `?v=` in the embedded page loader.

### Changed
* Bumped the build version from 1.0.8-beta02 to 1.0.8-beta03 to force WebKit AppCache refresh.
* Added the detailed build changelog at `changelogs/v1.0.8-beta03.md`.

## [v1.0.8-beta02] - 2026-12-29

### Changed
* Bumped the build version from 1.0.8-beta01 to 1.0.8-beta02 to force the PS5 WebKit AppCache to refresh the staged ElNino page and its logger code.
* Tester logging: added a `fetch` fallback when `navigator.sendBeacon('/log', line)` returns false or is unavailable, so page logs still reach `/data/elnino_autoloader/autoloader.log`.
* Added the detailed build changelog at `changelogs/v1.0.8-beta02.md`.

## [v1.0.8-beta01] - 2026-12-29

### Changed
* Beta build (not a release): embedded ElNino page synced to upstream main with PR #54 stability fixes and tuned 1.0.8-beta01 wait timings (p12fdwait=1 ms, post-scan kernel wait 1 ms, one-time GPU DMA wait 10 ms, FontRanges yield/stage 10 ms) for faster startup on 14.23.
* Added tester logging: ElNino page logs are posted to the local /log route and appended to /data/elnino_autoloader/autoloader.log.

## [v1.0.7] - 2026-12-27

### Changed
* Synced the embedded ElNino page with the latest fork optimizations:
  parallel script loading with ordered execution, minified
  `boot.fast.min.js` default boot, inlined boot helpers so `rop.js`,
  `call.js`, `arena.js` and `userland.js` are no longer loaded, and dead
  native diagnostics removed.
* Added detailed phase timing marks and the final `[time] counters:` summary
  (`frStage`, wait/spin calls, probe/beacon counts).
* Kept the v1.0.6-safe wait/yield defaults on every firmware: `wait=1`,
  `copywait=1`, `spin=2`, FontRanges yield/stage delays 10 ms. Faster tuning
  (0/2 ms waits, 3 ms yields) caused `P12FD_UCRED_MISMATCH` /
  `P12FD_PIPE_BUF_FAIL` on 14.42 and intermittent `P12FD_PIPE_FP_BAD` on
  14.23, so it remains available only through URL overrides.
* Autoloader handoff keeps the fixed 500 ms delay by default (explicit
  `?autoloaddelay=`/`?plddelay=` still overrides); elfldr polling is available
  as an opt-in diagnostic with `?readypoll=1` but is not the default on the
  offline AppCache page, where a blocked probe could delay the handoff by 5 s.
* Staged page now embeds only `boot.fast.min.js`; the readable source and
  retired helper modules are excluded from the AppCache page.
* Frontend version bumped to 1.0.7 so WebKit AppCache refreshes the pages.

## [v1.0.6] - 2026-12-26

### Changed
* Compact autoloader UI: rem-based scale clamped to 8-10 px, smaller logo,
  title and credits, tighter page padding and gaps.
* More room for logs: removed the console max-height cap, reduced log font size,
  line height, bottom padding and scrollbar width.
* Installer page redesigned to match the autoloader: black monochrome theme,
  monospace font, compact scale, logo/title/credits header, console-style
  status/progress/log panel and matching repair dialog.
* Install-complete instructions (reboot, open from homescreen, you can close
  this page) are shown in a large bordered banner.
* Frontend version bumped to 1.0.6 so WebKit AppCache refreshes the pages.
* Moved the local cache server to port 18183 to avoid stale PS5-LiteJB
  AppCache entries.

## [v1.0.5] - 2026-12-25

### Changed
* Faster ElNino jailbreak chain: FontRanges redirect yield 80 -> 10 ms
  (`?fryield=`), stage delays 100 -> 10 ms (`?frdelay=`), kernel wait default
  1 ms (`?wait=`) and spin cap 2 ms (`?spin=`).
* Autoload handoff delay reduced from 3000 ms to 500 ms
  (`?autoloaddelay=` / `?plddelay=`).
* Optional live detailed probe/timing logging with `?livedetail=1` (after the
  FontRanges handoff) or `?liveall=1` (from the start); off by default to keep
  the exploit stable.

## [v1.0.4] - 2026-12-25

### Changed
* Switched the embedded payload back to the original Payload Manager v0.6.6
  stock theme (no UI theme overrides).

## [v1.0.3] - 2026-12-25

### Changed
* Switched the embedded payload from Payload Manager NG to the original
  Payload Manager v0.6.6, rebuilt with the PS5 Payload SDK (`dfcd88c`,
  firmware 1.00-14.42) and a minimal monochrome UI.
* Installer asset renamed to `eymenhuda-elninoautoloader.elf`.

## [v1.0.2] - 2026-12-24

### Changed
* Embedded the unified autoloader (Payload Manager NG v0.7.8) in the installer
  and wrote it to `/data/elnino_autoloader/autoload.elf`.
* The cached page now hands the payload to elfldr with a local `file:/` URI;
  the post-jailbreak handoff works fully offline.

## [v1.0.1] - 2026-12-24

### Changed
* Updated `frontend/elnino` with upstream ElNino 14.42 support by BreadJS
  (offsets `14.42.js`, boot/FontRanges `14.40 || 14.42` branches, commits
  `3a15add` and `d5c21ce`).
* Branding: **ElNino eymenhuda's Fork** title, project logo icon, rewritten
  README, installer asset named `eymenhuda-elninoautoloader.elf` and updated
  release notes.

## [v1.0.0] - 2026-12-24

### Added
* Offline ElNino autoloader fork for PS5 firmware 14.00-14.42: the ElNino page
  is embedded in the installer ELF, cached by the PS5 browser (AppCache) and
  installed as a homescreen app (title ID `ELNA00001`, process name `elna.elf`).
* Self-contained ElNino frontend under `frontend/elnino/` with its own
  WebKit/kernel chain, bundled `elfldr.elf`, firmware offsets and calibrations,
  and offline AppCache-safe script loading.
* Automatic payload handoff after a successful chain via elfldr on
  `127.0.0.1:9021`, with `?noautoload=1` / `?autoloaddelay=` / `?autoload=`
  diagnostics.
* Installer page, pointer page and HTTP server firmware gate updated to
  14.00-14.42; GitHub Actions build workflow (`build.yml`).

## [v0.9.0] - 2026-12-07

### Dependencies
* Updated Wobkot to [`728f988`](https://github.com/ufm42/wobkot/tree/728f988)
  - Relapse now works fully offline.
* Updated [ps5-unified-autoloader](https://github.com/itsPLK/ps5-unified-autoloader) to v0.1.8
  - includes bundled [Payload Manager](https://github.com/itsPLK/ps5-payload-manager) v0.6.6
* Updated [ps5-elfldr](https://github.com/itsPLK/ps5-elfldr) to v0.28

### Changed
* Dropped the Poops payload; Wobkot Relapse is the only kernel exploit.

## [v0.8.4] - 2026-11-23

### Dependencies
* Updated Wobkot to [`452046e`](https://github.com/ufm42/wobkot/tree/452046e)
  - Added Relapse support for FW 3.00, 3.10, 3.20, 4.00, 4.02, 4.03, 4.50, and 4.51.

This expands supported firmware to **3.00ÔÇô13.60**.

## [v0.8.3] - 2026-11-21

### Dependencies
* Updated Wobkot to [`8abe4a9`](https://github.com/ufm42/wobkot/tree/8abe4a9)
  - Updated offsets for FW 5.00, 5.02, 5.10, 5.50, 6.00, 6.02, and 6.50.

## [v0.8.2] - 2026-11-20

* Fixed FW 5.xx being rejected by the Wobkot adapter before exploitation.

### Dependencies
* Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader)
  to commit [`073718c`](https://github.com/itsPLK/ps5-webkit-remote-loader/tree/073718c) (v0.3.1).

## [v0.8.1] - 2026-11-20

### Dependencies
* Updated Wobkot to [`38ad28e`](https://github.com/ufm42/wobkot/tree/38ad28e)
  - Added Relapse support for FW 5.00, 5.02, 5.10, and 5.50.
  - Updated offsets for FW 6.00, 6.02, 13.40, and 13.60.

This expands supported firmware to **5.00ÔÇô13.60**.

## [v0.8.0] - 2026-11-20

* **Migrated to Wobkot**: Now uses [ufm42's Wobkot](https://github.com/ufm42/wobkot)
  base and Relapse implementation as the preferred exploit,
  with Poops used automatically as the fallback where appropriate.
  This expands supported firmware to **6.00ÔÇô13.60**.

### Dependencies
* Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader)
  to commit `2c87626`.

## [v0.7.1] - 2026-11-08

* **Fixed Poops stability**: A stability fix for Relapse in v0.7.0 was unintentionally affecting Poops, causing slower runs and more kernel panics.
* **Cleaned up Poops logging**: Poops now shows cleaner, less noisy output.

### Dependencies
* Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader) to v0.2.2

## [v0.7.0] - 2026-11-06

Most of this release is changes in [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader), the shared base this project builds on. Main changes:

* **Switched Relapse to [notmaj0r](https://github.com/notmaj0r)'s [Lua implementation](https://github.com/notmaj0r/remote_lua_loader)**: Adapted to run through the remote loader's new Lua runtime (LuaK1t)
* **Fixed freezes/hangs during loading**: Resolved several causes of the loader hanging or freezing mid-load in the shared exploit runner.
* **Modular AppCache loading**: Replaced the monolithic single-file HTML bundle (with payloads inlined as base64) with a modular architecture staged into AppCache, cutting build artifact sizes substantially (`host.py` ~11.9MB ÔåÆ ~3.7MB, installer `.elf` ~3.9MB ÔåÆ ~2.1MB).
* **Automatic exploit selection**: Automatically selects the best exploit based on firmware version and network status:
  - **FW > 12.00 and FW <= 13.60**: Relapse (Poops does not support > 12.00)
  - **FW == 9.05**: Poops (Relapse does not support 9.05)
  - **Active network connection**: Relapse
  - **Offline (FW <= 12.00)**: Poops (works without active network connection)

### Dependencies
* Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader) to v0.2.0
* Updated [ps5-unified-autoloader](https://github.com/itsPLK/ps5-unified-autoloader) to v0.1.7

## [v0.6.2] - 2026-10-28

- Updated [ps5-unified-autoloader](https://github.com/itsPLK/ps5-unified-autoloader) to v0.1.6
  - includes bundled [Payload Manager](https://github.com/itsPLK/ps5-payload-manager) v0.6.3
- Updated [ps5-elfldr](https://github.com/itsPLK/ps5-elfldr) to v0.27
- Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader) to v0.1.2
  - Added Relapse support for FW 11.40 (credit: [@tidewell](https://github.com/tidewell), [@notmaj0r](https://github.com/notmaj0r))
## [v0.6.1] - 2026-10-08

* **9.05, 11.40 & 11.60**: Added missing offsets to fix Poops support.
  *(Note: Relapse remains unsupported on 9.05 and 11.40)*

## [v0.6.0] - 2026-10-07

### Unified Architecture & Upstream Remote Loader Base
* **Single Shared Base**: WebKit Autoloader is now built on top of [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader), unifying the userland exploit runner, ROP primitives, and payload pipeline across both Poops and Relapse.
* **Developer Iteration & Contributions**: Developers looking to experiment with, test, or improve Poops or Relapse can now do so easily in [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader) by loading payloads over the network (port 9027). Any improvements made in that repo can be contributed upstream to directly benefit both projects.

### Dropped umtx2 (FW <= 5.50)
* **Dropped Legacy umtx2 Support**: Support for firmwares 1.00ÔÇô5.50 via umtx2 has been dropped in this release. That path was not receiving updates and was blocking development and architectural changes.
* **Future Lower Firmware Support**: Support for lower firmwares may be added back in the future if it is added to [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader). Contributions to bring lower firmware support to the new unified base are welcome!

### Exploit & Stability Improvements
* **Relapse Stability**: Stability and reliability improvements for the Relapse chain.

---
For changelogs of previous releases, see [GitHub Releases](https://github.com/itsPLK/ps5-webkit-autoloader/releases).
