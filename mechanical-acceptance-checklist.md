# Mechanical Acceptance Checklist

For verifying agent-produced work before it ships. Acceptance is mechanical wherever possible: counts, reconciliation, and source tracing — not vibes.

## Counts and coverage

- [ ] Every numbered element in the source appears exactly once in the output (paragraphs, figures, tables, references). Report as `n/n`, never "looks complete".
- [ ] Numbering is continuous; no dangling references to sections, figures or tables that do not exist.
- [ ] Cross-references resolve after restructuring (renumbering breaks references silently — re-check every pointer).

## Figures and claims

- [ ] Every figure in the output matches the source figure, digit for digit. Recompute derived values (percentages, totals, rates) independently; do not trust the executor's arithmetic.
- [ ] A figure that is impossible (out of range, inconsistent with its own inputs) stops the line. Never record it and fix it later.
- [ ] Prices, dates, eligibility and terms are verified against the primary source at decision time, not against search snippets or a vendor's summary. Note the verification date and the exact conditions checked.
- [ ] Distinguish what a source *claims* from what was *verified*. Label unverified claims as such.

## Artifacts

- [ ] The deliverable opens, renders, and survives its real consumption environment (player controls, app previewers, print layout) — check the rendered result, not just the file.
- [ ] File identity recorded (path, size, hash where it matters) so later versions can be told apart.
- [ ] Corrections propagate: when a source fact changes, every derived artifact and summary is updated, not just the first one found.

## Process

- [ ] The acceptance report states: what was checked, how, what passed, what failed, what remains unverified.
- [ ] Failures are reported with the failed step and the next available action — not silently retried through another route.
- [ ] Rate limits, locks and denials from a provider are terminal for that attempt: report partial progress, stop, do not route around them.
