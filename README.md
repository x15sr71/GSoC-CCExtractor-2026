# GSoC 2026 — CCExtractor

**Contributor:** Chandragupt Singh ([@x15sr71](https://github.com/x15sr71))
**Organization:** [CCExtractor Development](https://github.com/CCExtractor)
**Project:** Sample Platform reliability, regression-testing infrastructure, and CCExtractor caption-decoding correctness
**Mentor:** Carlos Fernandez (cfsmp3)

This repository is my GSoC 2026 code-submission index. It collects every pull request from the project — merged, open, draft, and planned — and a [week-by-week work log](./WEEKLY-LOG.md).

---

## Project goals

The project makes CCExtractor's development pipeline reliable so future changes can be made with confidence. Work is structured in six stages (proposal §3), each building on the previous:

| Stage | Area | Status |
|-------|------|--------|
| 1 | Fix CI reliability (Sample Platform false-positive chain) | Done |
| 6 | Improve release pipeline | Done |
| 2 | Validate & fix real regressions | In progress |
| 3 | Remove redundant C→Rust code paths | PR Open |
| 5 | Synchronize Flutter GUI with core CLI | In progress |
| 4 | Expand regression test coverage | Planned (after Stage 2 is green) |

---
 
## Merged (GSoC coding period)

### `CCExtractor/ccextractor`
| PR | Stage | Summary |
|----|-------|---------|
| [#2302](https://github.com/CCExtractor/ccextractor/pull/2302) | 6 | Fix libpng ARM NEON source inclusion breaking CMake builds on Linux AArch64 |
| [#2301](https://github.com/CCExtractor/ccextractor/pull/2301) | — | SCC/CCD writer corrupting special/extended EIA-608 characters (apostrophes, accents, music note) |
| [#2298](https://github.com/CCExtractor/ccextractor/pull/2298) | — | `--out report` failing to detect CC3/CC4 captions carried on EIA-608 field 2 |
| [#2277](https://github.com/CCExtractor/ccextractor/pull/2277) | 6 | Manual CI workflow to generate and attach release SHA256 checksums |
| [#2276](https://github.com/CCExtractor/ccextractor/pull/2276) | 6 | Derive Snap package version from git release tag at build time |
| [#2275](https://github.com/CCExtractor/ccextractor/pull/2275) | 6 | Align release workflow trigger (`created` → `published`) with other packaging workflows |
| [#2274](https://github.com/CCExtractor/ccextractor/pull/2274) | 6 | Add signed macOS binary distribution to GitHub Releases |
| [#2266](https://github.com/CCExtractor/ccextractor/pull/2266) | 6 | Preserve git commit hash in Homebrew and tarball-based builds |
| [#2262](https://github.com/CCExtractor/ccextractor/pull/2262) | 6 | Remove Homebrew bump workflow (superseded by BrewTestBot) |

*(#2301 and #2298 are long-standing decoder bugs fixed during the period, not tied to a proposal stage.)*

### `CCExtractor/sample-platform`
| PR | Stage | Summary |
|----|-------|---------|
| [#1139](https://github.com/CCExtractor/sample-platform/pull/1139) | 1 | Replace SysV init with native systemd unit — fixes gunicorn duplicate-master race causing intermittent outages |
| [#1136](https://github.com/CCExtractor/sample-platform/pull/1136) | 1 | Stop UI rendering false "Pass" for regression tests with no recorded result row |
| [#1129](https://github.com/CCExtractor/sample-platform/pull/1129) | 1 | Unblock deploy pipeline broken by PEP 668 on Python 3.12 |
| [#1122](https://github.com/CCExtractor/sample-platform/pull/1122) | 1 | Restore CEA-708 test output by pointing artifact matching at full-Rust builds |
| [#1120](https://github.com/CCExtractor/sample-platform/pull/1120) | 1 | Standardize `python` → `python3` across install scripts and shebangs |
| [#1119](https://github.com/CCExtractor/sample-platform/pull/1119) | 1 | Fix false-positive SUCCESS GitHub status for commit tests with missing comparison rows |
| [#1118](https://github.com/CCExtractor/sample-platform/pull/1118) | 1 | Fix `get_test_results()` lazy-load crashes (3,087 confirmed HTTP 500s) and missing-result guard |
| [#1092](https://github.com/CCExtractor/sample-platform/pull/1092) | 1 | Fix `test_start_ci_empty_token` flaking under CI rate limiting (missing request mock) |
| [#1074](https://github.com/CCExtractor/sample-platform/pull/1074) | 1 | Define `tempFolder` in Windows CI to prevent empty-path false-positive test results |

### `CCExtractor/ccx_testsuite`
| PR | Stage | Summary |
|----|-------|---------|
| [#15](https://github.com/CCExtractor/ccx_testsuite/pull/15) | 1 | Fix Windows Actions workflows broken by `windows-2019` runner retirement |
| [#14](https://github.com/CCExtractor/ccx_testsuite/pull/14) | 1 | Guard against empty output file path in `ServerComparer` causing silent test-result loss |

---

## Open (under review)

| PR | Stage | Summary |
|----|-------|---------|
| [ccextractor#2324](https://github.com/CCExtractor/ccextractor/pull/2324) | 2 | Suppress spurious blank lines in transcript output on pop-on→roll-up transitions (regression from [#2105](https://github.com/CCExtractor/ccextractor/pull/2105)); fixes RT41/RT11/RT29/RT30 |
| [ccextractor#2290](https://github.com/CCExtractor/ccextractor/pull/2290) | 2 | Anchor pop-on→roll-up transition start time to first character, not CR; fixes RT84 byte-for-byte, improves RT11 |
| [ccextractor#2279](https://github.com/CCExtractor/ccextractor/pull/2279) | 1 | Live tracking/verification PR for Sample Platform CI reliability runs |
| [sample-platform#1003](https://github.com/CCExtractor/sample-platform/pull/1003) | 4 | Add ATSC XMLTV regression coverage via Alembic migration |

---

## Draft

| PR | Stage | Reason still draft |
|----|-------|--------------------|
| [ccextractor#2291](https://github.com/CCExtractor/ccextractor/pull/2291) | 2 | Scopes the pop-on→roll-up EOF fallback; output is identical to a pre-[#2268](https://github.com/CCExtractor/ccextractor/pull/2268) build, so it reinstates old behavior rather than guarding the new path — likely to be dropped in favor of #2290 |

---

## Planned / remaining

| Item | Stage | State |
|------|-------|-------|
| **ES-module dead-code removal** — [`cleanup/es-functions-dead-code`](https://github.com/CCExtractor/ccextractor/compare/master...x15sr71:ccextractor:cleanup/es-functions-dead-code) | 3 | Built & verified on fork (~800 LOC pure deletion, byte-identical regression output); PR raising in the upcoming week |
| **DISABLE_RUST fallback removal** (Tier 1/2) + min-Rust Windows zero-708 bug write-up | 3 | Diff-verified; queued after the ES deletion lands |
| **Flutter GUI ↔ core sync** — 4 stacked branches (dead dev-deps, binary refresh + exit-7 fix, GUI/CLI flag-parity CI test, SCC input) | 5 | Verified locally, 17/17 tests green; PRs raising in the upcoming week |
| **Regression fixing (continued)** | 2 | Ongoing; some fixes need reference-file refreshes — continues past the official GSoC period |
| **Coverage expansion** — mass-upload trimmed samples from the existing library, add RT entries, fix new failures | 4 | Planned once Stage 2 is green and the signal can be trusted |

---

## Before GSoC

I discovered CCExtractor in October 2025 and contributed heavily across the ecosystem before the coding period began. Selected merged work:

**Packaging & build:** [#1907](https://github.com/CCExtractor/ccextractor/pull/1907) (`-system-libs` flag), [#1922](https://github.com/CCExtractor/ccextractor/pull/1922) (utf8proc include path), [#1998](https://github.com/CCExtractor/ccextractor/pull/1998) (Snap packaging), [#1985](https://github.com/CCExtractor/ccextractor/pull/1985) (Homebrew docs), [#1756](https://github.com/CCExtractor/ccextractor/pull/1756) (ARM64 `c_char` build fix)

**Features & decoding:** [#2020](https://github.com/CCExtractor/ccextractor/pull/2020) (JSON `-out=report`), [#1773](https://github.com/CCExtractor/ccextractor/pull/1773) (XMLTV for ATSC EIT/VCT), [#1837](https://github.com/CCExtractor/ccextractor/pull/1837) (ATSC VCT channels/call signs), [#1885](https://github.com/CCExtractor/ccextractor/pull/1885) (ASS/SSA `\pos` positioning), [#2100](https://github.com/CCExtractor/ccextractor/pull/2100) (DVB EIT BCD start times)

**Stability & error handling:** [#2134](https://github.com/CCExtractor/ccextractor/pull/2134) (SPUPNG indexing/determinism), [#1769](https://github.com/CCExtractor/ccextractor/pull/1769) (HEVC/H.265 stream type), [#2138](https://github.com/CCExtractor/ccextractor/pull/2138) (Rust timestamp panic guards), [#2151](https://github.com/CCExtractor/ccextractor/pull/2151) (lazy CEA-708 allocation / OOM on 32-bit Windows)

---

## Post-GSoC updates (added Dec 2026)

Follow-ups to the items listed above as open/planned:

| Item | Result |
|------|--------|
| Stage 2 — blank-line regression fix | [#2324](https://github.com/CCExtractor/ccextractor/pull/2324) merged |
| Stage 3 — ES-module dead-code removal | [#2327](https://github.com/CCExtractor/ccextractor/pull/2327) merged |
| Stage 4 — ATSC XMLTV regression coverage | [sample-platform#1003](https://github.com/CCExtractor/sample-platform/pull/1003) merged |
| Stage 2 — pop-on→roll-up timing | [#2290](https://github.com/CCExtractor/ccextractor/pull/2290) still under review |
| #2279 (tracking PR), #2291 (draft) | Closed as intended |

Further merged contributions after the program:
[#2335](https://github.com/CCExtractor/ccextractor/pull/2335) (pin Rust toolchain),
[#2357](https://github.com/CCExtractor/ccextractor/pull/2357) / [#2423](https://github.com/CCExtractor/ccextractor/pull/2423) (AppImage hardsubx vs FFmpeg 7),
[#2424](https://github.com/CCExtractor/ccextractor/pull/2424) (mp4 c608 loop spin),
[#2428](https://github.com/CCExtractor/ccextractor/pull/2428) (pin CI runners),
[sample-platform#1244](https://github.com/CCExtractor/sample-platform/pull/1244) / [#1247](https://github.com/CCExtractor/sample-platform/pull/1247) (CI cron queue fixes).

---

See [WEEKLY-LOG.md](./WEEKLY-LOG.md) for the week-by-week breakdown.
