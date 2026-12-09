# IMD PICKS stage 2 — markets handoff

Question: for DET at NJD, TOR at DAL and SJS at LAK starting 2026-12-10 UTC, what do attributable market prices imply for the inherited forecasts and distinct alternatives?

Deliverables: [markets specialist report](../specialist-markets.md) and [paired market snapshot](snapshot-2026-12-09T223418Z.json). These new paths preserve the earlier statistics report and README. The final task instruction excludes artifacts/ from submission, so no deliverable is placed there. No Git commit was made.

The snapshot distinguishes the assistant's observation time from the source's quote time. Its market_rows are one Pinnacle batch; paired_supplementary_market is a separate DraftKings total at a separate timestamp, not a combined executable ticket. Null p/EV fields mean not estimated or not calculated, never zero. Forecast prices without a quote use the literal "not observed".

Limits: all displayed prices are secondary quotes; direct executable prices were not observed. Statistics and probabilities are inherited and have unresolved timestamp/roster provenance issues. Exact alternative lines, goalie confirmations, xG/GSAx and some settlement inputs remain missing. All three event verdicts are NO BET; a final reviewer has not run.

Validation: the local check in test/scratch/check_markets.py checks JSON/Markdown consistency, all paired prices, EV and implied-probability arithmetic, complements, time conversions, six forecasts and preserved upstream file hashes. Scratch checks are not submitted. Their results establish internal consistency only, not current sportsbook availability or independent forecast accuracy.
