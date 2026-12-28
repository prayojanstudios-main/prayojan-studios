# Engineering record

[Studio](../README.md) / [Source ledger](../METRICS.md) / [Case studies](../case-studies/README.md)

## What was verified?

| Scope | Evidence | Limit |
|---|---|---|
| Android stability review, December 2026 | 593 JVM and Robolectric tests across 49 suites, no failures, errors or skips in the recorded run | Historical checkpoint, not a live CI badge. Does not certify device playback or purchases. |
| Build validation | Built a second application variant and an optimised release-like package alongside the JVM checks | Compilation cannot prove that every screen works at runtime. |
| Cost regression suite | 34 core scenarios compared against resource budgets | A scenario model is not an invoice. |
| Cached reopen | 7 requests before, 2 after, in a controlled emulator scenario | Not a measurement of every session, total cost or latency. |
| Chess review | 20 targeted Android unit tests passed in a recorded check of engine interaction and line detection | Not a rating of teaching quality. |
| [Smoke Simulation](../research/smoke.md) | 100 C++ tests passed in a Linux release build on 28 December 2026 | Tests the software, not agreement with physical measurements. |

## The questions behind the checks

**Will the user's action survive a slow response?** A person who dismisses a search has made a decision. A slow response should not reverse it. [Investigation](../case-studies/reliability.md)

**Can an optimisation be reversed safely?** I want a repeatable workload and an observable result before changing a costly path. I also check that a missing response does not erase a useful screen. [Measurement](../case-studies/efficiency.md)

**Will a test turn red?** A test that always passes is more reassuring than useful. I check failure behaviour and build variants, particularly when an agent wrote the first draft. [Review practice](../case-studies/review.md)

**Does the same idea belong on every platform?** Chess notation, a phrase boundary and a queue are meaningful across devices. Keyboard entry, background audio and interruptions behave differently. I judge parity by the task someone can complete, not identical layouts.
