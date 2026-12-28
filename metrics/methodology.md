# How the ledger is measured

[Metrics](../METRICS.md) · [Monthly data](history.csv) · [Snapshot](summary.json)

- **Scope.** Selected Kotlin, Java, Swift, JavaScript, TypeScript, C++ and Python source in independent projects. No employer work. Implementation includes prototypes and tooling, not only production code. Human and AI-assisted contributions are counted together.
- **Prayojan.** Selected viewing clients, supporting services, review tools and their checks. Excludes the separate site, trainers, task planner, game and standalone research projects. The studio total includes Prayojan.
- **Lines.** Nonblank physical lines after language-aware comment removal using Pygments. C++ preprocessor directives count. Approximate: multiline strings, embedded data and unusual syntax can affect the result. Excludes markup, styling, SQL, build configuration, documents and media.
- **Selection.** One selected development history per project, not all worktrees. Only reviewed source areas are eligible. Known third-party engines, generated datasets, outputs, dependency trees and backup folders are excluded. Identical whole files after line-ending and UTF-8 BOM normalisation count once per scope. Similar files and shared fragments can still overlap.
- **Validation.** Includes tests, related helpers, regression tooling and benchmarks. Test markers count common declaration patterns such as JUnit annotations and JavaScript test calls. Parameterisation, helper functions and custom runners can change the number of actual checks. This is not coverage or pass rate.
- **History.** Month-end snapshots use the latest eligible first-parent revision by local Git committer date, through the snapshot date for the current month. All reachable non-merge commit dates are combined, counting a date once across histories. No commits means no recorded activity, not necessarily no work. New histories, merges or changing scope can cause large jumps.
- **Supplemental sources.** Some desktop, early audio, utility and simulation work is represented by local source snapshots only. These contribute to today's totals but are not backdated into monthly history or activity. The simulation's partially committed development history would understate its current scope.

The ledger is a curated snapshot, not a live integration. Aggregate results are published here; the underlying source inventory is not distributed.
