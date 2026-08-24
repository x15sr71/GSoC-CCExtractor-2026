# Weekly Work Log — GSoC 2026

Coding period: **June 1 – September 1, 2026** (weeks anchored to Mondays). Each entry lists the concrete PR activity plus a short note on the focus. Links resolve to the [README](./README.md) tables.

Repos: `cc` = CCExtractor/ccextractor · `sp` = CCExtractor/sample-platform · `ts` = CCExtractor/ccx_testsuite

---

### Community bonding (late May)
Release-pipeline groundwork (Stage 6), landed before coding officially opened:
- [cc#2274](https://github.com/CCExtractor/ccextractor/pull/2274) — macOS release artifact *(created May 29, merged May 31)*
- [cc#2275](https://github.com/CCExtractor/ccextractor/pull/2275) — align `release.yml` trigger `created→published` *(May 30 → 31)*
- [cc#2276](https://github.com/CCExtractor/ccextractor/pull/2276) — snap version from git tag *(May 31)*

### Week 1 · Jun 1–7
Kicked off Stage 1 (CI reliability) and finished the release-checksums piece.
- [cc#2277](https://github.com/CCExtractor/ccextractor/pull/2277) — manual SHA256 checksum workflow *(created Jun 5)*
- [sp#1118](https://github.com/CCExtractor/sample-platform/pull/1118) — `get_test_results()` lazy-load crashes + missing-result guard *(created Jun 6)*
- [ts#14](https://github.com/CCExtractor/ccx_testsuite/pull/14) — guard empty output path in `ServerComparer` *(created Jun 7)*

### Week 2 · Jun 8–14
Traced and fixed the false-positive attribution chain across the platform.
- [sp#1119](https://github.com/CCExtractor/sample-platform/pull/1119) — false-positive SUCCESS on missing comparison rows *(created Jun 8)*
- [sp#1120](https://github.com/CCExtractor/sample-platform/pull/1120) — `python`→`python3` cleanup *(created + merged Jun 9)*
- [cc#2279](https://github.com/CCExtractor/ccextractor/pull/2279) — CI trigger / tracking PR *(created Jun 8)*
- [cc#2277](https://github.com/CCExtractor/ccextractor/pull/2277) — merged *(Jun 13)*
- [sp#1122](https://github.com/CCExtractor/sample-platform/pull/1122) — restore CEA-708 output via full-Rust artifact matching *(created Jun 14)*

### Week 3 · Jun 15–21
False-positive fixes reviewed and merged.
- [sp#1118](https://github.com/CCExtractor/sample-platform/pull/1118) — merged *(Jun 15)*
- [sp#1119](https://github.com/CCExtractor/sample-platform/pull/1119) — merged *(Jun 15)*

### Week 4 · Jun 22–28
Deploy-stability and reporting-accuracy fixes; started the systemd migration.
- [sp#1129](https://github.com/CCExtractor/sample-platform/pull/1129) — unblock deploy (PEP 668 on Python 3.12) *(created + merged Jun 23–24)*
- [sp#1136](https://github.com/CCExtractor/sample-platform/pull/1136) — stop rendering "Pass" with no result row *(created + merged Jun 24)*
- [sp#1122](https://github.com/CCExtractor/sample-platform/pull/1122) — merged *(Jun 24)*
- [sp#1139](https://github.com/CCExtractor/sample-platform/pull/1139) — SysV→systemd, gunicorn duplicate-master race *(created Jun 28)*

### Week 5 · Jun 29 – Jul 5
Moved to Stage 2 (real regressions). Root-caused the CEA-608 pop-on→roll-up start-time bug.
- [cc#2290](https://github.com/CCExtractor/ccextractor/pull/2290) — anchor transition start time to first char; RT84 byte-exact *(created Jul 2)*
- [cc#2291](https://github.com/CCExtractor/ccextractor/pull/2291) — EOF-fallback scoping experiment *(created Jul 5)*

### Week 6 · Jul 6–12
Deeper RT11/RT84 timing analysis and cross-checking against stored references. (Partly slowed by illness.)

### Week 7 · Jul 13–19 *(midterm)*
Consolidated the #2290 vs #2291 comparison — confirmed #2290 is the correct fix and #2291 reproduces pre-#2268 behavior; verified RT84 byte-for-byte and characterized RT11's residual sub-frame diffs.

### Week 8 · Jul 20–26
Landed remaining Stage 1 items; began the report-accuracy decoder fix.
- [ts#14](https://github.com/CCExtractor/ccx_testsuite/pull/14) — merged *(Jul 20)*
- [ts#15](https://github.com/CCExtractor/ccx_testsuite/pull/15) — Windows runner-retirement CI fix *(created + merged Jul 20)*
- [sp#1139](https://github.com/CCExtractor/sample-platform/pull/1139) — merged *(Jul 25)*
- [cc#2298](https://github.com/CCExtractor/ccextractor/pull/2298) — `--out report` probe both 608 fields (CC3/CC4) *(created Jul 24)*

### Week 9 · Jul 27 – Aug 2
Two long-standing decoder/build bugs surfaced and fixed.
- [cc#2301](https://github.com/CCExtractor/ccextractor/pull/2301) — SCC/CCD special/extended EIA-608 char encoding *(created Jul 31)*
- [cc#2302](https://github.com/CCExtractor/ccextractor/pull/2302) — libpng ARM NEON CMake break on AArch64 *(created Aug 2)*

### Week 10 · Aug 3–9
Decoder fixes reviewed and merged.
- [cc#2298](https://github.com/CCExtractor/ccextractor/pull/2298) — merged *(Aug 7)*
- [cc#2301](https://github.com/CCExtractor/ccextractor/pull/2301) — merged *(Aug 8)*

### Week 11 · Aug 10–16
Transcript regression work + start of Stage 3 (dead-code) investigation.
- [cc#2302](https://github.com/CCExtractor/ccextractor/pull/2302) — merged *(Aug 10)*
- [cc#2324](https://github.com/CCExtractor/ccextractor/pull/2324) — suppress spurious transcript blank lines (from #2105); fixes RT41/RT11/RT29/RT30 *(created Aug 13)*
- Provisioned a VM holding all Sample Platform samples + references (Mac out of storage) to validate transcript fixes against the full sample set.
- Pushed [`cleanup/es-functions-dead-code`](https://github.com/CCExtractor/ccextractor/compare/master...x15sr71:ccextractor:cleanup/es-functions-dead-code) to fork — `es_functions.c` ~800 LOC pure deletion, byte-identical regression output.

### Week 12 · Aug 17–23
- Split [cc#2290](https://github.com/CCExtractor/ccextractor/pull/2290) into two separate commits (608 timing fix + transcript blank-line fix) per review.
- Completed the tiered C→Rust redundancy audit (17 confirmed redundancies) and the Flutter GUI ↔ core sync verification (4 stacked branches, live exit-7 / `flutter pub get` bugs found).

---

*Ongoing past the official period: Stage 2 regression fixes (reference refreshes) and Stage 4 coverage expansion.*
