# IMD PICKS — Stage 2 of 3: Markets specialist report

Research began **2026-12-09 22:32:52 UTC**; quote pages observed **22:33–22:34 UTC**. Three NHL events, starting **2026-12-10 00:00–02:30 UTC**; customer scope: Tier 1, up to 14 events, paid 1 IMD.

**Event verdicts: NO BET for all three.** Keep one primary forecast and one distinct alternative per event below. These are research forecasts, with conditional value calculations, not executable offers. The final reviewer has not run in this assignment.

This report builds on [the accepted statistics report](specialist-stats.md), without altering it. The paired data checkpoint is [snapshot-2026-12-09T223418Z.json](markets-stage2/snapshot-2026-12-09T223418Z.json). Files are outside `artifacts/` because the final submission instruction excludes that directory.

## Sources and access log (all UTC, 2026-12-09)

| ID | Source | Observed | Result / evidence level |
|---|---|---|---|
| S0 | [Inherited statistics specialist](specialist-stats.md) | 22:32 | Reused probabilities, ranges and dated team observations; statistical collection was not rerun. |
| M1 | [ESPN NHL odds](https://www.espn.com/nhl/odds) | 22:33 | JavaScript/robot-verification wall; no prices observed, no bypass. This was the odds board, not the earlier blocked summary API. |
| M2 | [DraftKings NHL board](https://sportsbook.draftkings.com/leagues/hockey/nhl) | 22:33 | Public navigation/editorial content only; event prices not observed. |
| M3 | [Cypher Odds NHL batch](https://cypherodds.com/schedule/hockey-nhl) and event pages linked below | 22:33–22:34 | **One odds fallback source**. Paired same-book rows and first-to-last stored moneyline movement available. These are secondary quotes. |
| R1 | [Pinnacle house rules, Hockey section](https://www.pinnacle.com/en/future/betting-rules) | 22:33–22:34 | Primary rules text read successfully. |
| R2 | [DraftKings hockey rules](https://sportsbook.draftkings.com/es/help/sport-rules/hockey) | 22:33 | Official indexed text describes OT/shootout settlement; opening the page redirected to a shell without the rules body. Partial verification only. |
| M4 | [Pinnacle TOR–DAL event](https://www.pinnacle.com/en/hockey/nhl/toronto-maple-leafs-vs-dallas-stars/1641577078/) | 22:33 | Direct check of the named book returned no readable price. Search-index prices were not substituted. |

All three events were researched as one NHL batch. After the single odds fallback, no further comparison provider was tried. Search-result leads from other sites were not adopted as quotes. Additional views of M3 read its tables and movement; they were not new fallback searches.

**Timestamp distinction:** the M3 league overview labels its latest sportsbook batch **22:20 UTC**, but its event-level Pinnacle rows explicitly say **22:00 UTC**. All reference-book tables below use the older, row-specific **2026-12-09T22:00Z** timestamp; the separate DraftKings pair uses **22:20 UTC**. Their source observation time is later and does not refresh those quotes.

**Availability:** the specified markets are publicly displayed on M3. A customer-specific live ticket, stake limit, jurisdictional access and executable book price were **not observed**. No account, login, geo restriction or paywall was bypassed.

## Method (inference)

- Team, special-teams and rest facts below are inherited observations dated **2026-12-09**, with S0 claiming collection at **22:31–22:36 UTC**. This stage has not independently verified that collection window or those statistics.
- Primary forecasts and sensitivity ranges are inherited from S0: NJD 0.64 [0.57, 0.71], DAL 0.58 [0.52, 0.64], LAK 0.60 [0.53, 0.67]. Ranges are judgement/model sensitivity ranges, **not validated confidence intervals**.
- Alternative totals retain S0's exact thresholds. TOR–DAL Under 6.5 uses 0.60 as a representative point within S0's approximate 0.58–0.62 band, with its wider 0.54–0.64 uncertainty range.
- For binary opposite sides, p and its range are complemented: p(opposite)=1−p, range=[1−upper, 1−lower]. NJD −1.5 uses S0's separate candidate estimate 0.45 [0.40, 0.50]. No new probabilities are invented for other puck lines or mismatched totals.
- Decimal odds: positive American A → 1+A/100; negative A → 1+100/|A|. Implied probability is **1/decimal odds**, before removing margin; it is not our forecast. EV for a no-push market is **p×odds−1**, per unit staked. Calculations use unrounded odds; displayed decimals are rounded.
- For whole/quarter lines, the required vector is **(win, halfWin, push, halfLoss, loss)** and EV = win×(odds−1)+halfWin×(odds−1)/2−halfLoss/2−loss. For each whole-6 total below, it is **(not estimated, 0, not estimated, 0, not estimated)**, so **no EV and no BET**. Over 6 wins at 7+, pushes at 6 and loses at 0–5; Under 6 reverses win/loss. We do not transplant p(Over 5.5) or p(Under 6.5) onto these lines.
- **Tier gates:** HIGH PROBABILITY requires p≥0.65 and EV≥+1%; BEST VALUE requires EV≥+3% and p≥0.40. Evidence and availability must also pass. None of the six designated forecasts earns an actionable tier. Some other sides pass the numeric BEST VALUE filter, but insufficient verification keeps their tier and event verdict **NO BET**.
- Probability describes the outcome, confidence describes the evidence, risk includes loss/model/price uncertainty, and value compares p with price. A more probable winner can be a worse wager.
- **Calibration only:** the supplied settled record is 2 value wins, 0 losses, 93 void/no pick; mean stated p 73.2%, realized hit rate 100%; winner calls 17/26; Brier 0.212. Two settled value picks cannot justify raising probabilities or confidence. No calibration uplift is applied; this record is not evidence about these games.

**Settlement / period:** R1 says game-period hockey markets include overtime and shootouts unless specified otherwise; a shootout adds one goal to the winner, and match markets need at least 55 minutes for action. Thus the reference is **full game including OT/shootout**, not a regulation/three-way market. Whole totals return the stake on an exact line; half-goal totals/puck lines have no score-based push. Event-ticket headers and the full cancellation/postponement terms were not inspected; verify them before any future BET. R2's indexed text supports the separate DraftKings pair's OT/shootout convention, but its live rules body was unavailable. No player prop or NHL BTTS recommendation is made.

## 1. Detroit Red Wings vs New Jersey Devils

Detroit away; **starts 2026-12-10T00:00Z**; ESPN **401892891**, inherited NHL ID **2026020496**.

**Primary forecast: NJD moneyline, including OT/shootout.** p **0.64 [0.57–0.71]**; Pinnacle **1.5405 (−185)**, quote **2026-12-09 22:00 UTC**; implied **64.91%**; conditional EV **−1.41%**. Confidence **LOW**; risk **HIGH**; tier and verdict **NO BET**.

**Distinct runner-up: full-game Over 5.5.** p **0.56 [0.50–0.63]**; DraftKings (NJ), relayed via Action Network, **1.7692 (−130)**, quote **2026-12-09 22:20 UTC**; implied **56.52%**; conditional EV **−0.92%**. Confidence **LOW**; risk **HIGH**; tier **NO BET**.

**Key evidence:** S0 reports NJD's +37 season goal differential against DET's −15, while both penalty kills near 71–72% support the totals alternative.
**Limitation:** goalie and roster evidence is incompletely verified, and both designated forecasts have negative point-estimate EV at the displayed prices.

**Paired reference-book checkpoint:** all six rows are **Pinnacle, 2026-12-09 22:00 UTC, full game**. [Quote and movement URL: DET–NJD on Cypher Odds](https://cypherodds.com/game/detroit-red-wings-at-new-jersey-devils-2026-12-09).

| Outcome | American | Decimal | Implied 1/odds | p (range) | Conditional EV (range) |
|---|---:|---:|---:|---|---|
| DET ML | +165 | 2.6500 | 37.74% | 36.00% (29–43%) | -4.60% (-23.15% to 13.95%) |
| NJD ML | -185 | 1.5405 | 64.91% | 64.00% (57–71%) | -1.41% (-12.19% to 9.38%) |
| DET +1.5 | -150 | 1.6667 | 60.00% | 55.00% (50–60%) | -8.33% (-16.67% to 0.00%) |
| NJD -1.5 | +133 | 2.3300 | 42.92% | 45.00% (40–50%) | 4.85% (-6.80% to 16.50%) |
| Over 6 | +104 | 2.0400 | 49.02% | not estimated | not calculated |
| Under 6 | -116 | 1.8621 | 53.70% | not estimated | not calculated |

Separate matched **DraftKings (NJ) 22:20 UTC, full-game total 5.5** pair, at the same quote URL:

| Outcome | American | Decimal | Implied | p (range) | Conditional EV (range) |
|---|---:|---:|---:|---|---|
| Over 5.5 | −130 | 1.7692 | 56.52% | 56% (50–63%) | −0.92% (−11.54% to +11.46%) |
| Under 5.5 | +110 | 2.1000 | 47.62% | 44% (37–50%) | −7.60% (−22.30% to +5.00%) |

**Movement, attributed:** M3 records Pinnacle DET **+185 → +165**, NJD **−208 → −185**, with the latest change **2026-12-09 22:00 UTC**, in a window beginning **2026-12-08 00:00 UTC**. These are first-to-last stored prices, **not verified openers**. Direction: toward Detroit. Total and puck-line movement: **not observed**.

**Additional candidate / disagreement:** NJD −1.5 yields +4.85% conditional EV and numerically passes BEST VALUE, but its EV range spans −6.80% to +16.50%, and S0's empty-net adjustment is not independently validated. It remains **NO BET**, rather than displacing the better-supported primary probability forecast.

## 2. Toronto Maple Leafs vs Dallas Stars

Toronto away; **starts 2026-12-10T00:30Z**; ESPN **401892892**, inherited NHL ID **2026020497**.

**Primary forecast: DAL moneyline, including OT/shootout.** p **0.58 [0.52–0.64]**; Pinnacle **1.5464 (−183)**, quote **2026-12-09 22:00 UTC**; implied **64.66%**; conditional EV **−10.31%**. Confidence **LOW**; risk **HIGH**; tier and verdict **NO BET**.

**Distinct runner-up: full-game Under 6.5.** p **0.60 [0.54–0.64]**; decimal odds, book, quote time, quote URL and implied probability **not observed** for this exact selection. EV **not calculated**; confidence **LOW**; risk **HIGH**; tier **NO BET**. M3 displays Under 6 or Under 5.5 across its book rows; neither supplies the requested Under 6.5 quote.

**Key evidence:** S0 reports DAL's +12 goal differential versus TOR's −10 and 87.4% penalty kill, with Dallas's shot suppression supporting the under alternative.
**Limitation:** the price demands a substantially higher Dallas win probability than S0 provides, and the exact alternative line has no observed price.

**Paired reference-book checkpoint:** all six rows are **Pinnacle, 2026-12-09 22:00 UTC, full game**. [Quote and movement URL: TOR–DAL on Cypher Odds](https://cypherodds.com/game/toronto-maple-leafs-at-dallas-stars-2026-12-09).

| Outcome | American | Decimal | Implied 1/odds | p (range) | Conditional EV (range) |
|---|---:|---:|---:|---|---|
| TOR ML | +163 | 2.6300 | 38.02% | 42.00% (36–48%) | 10.46% (-5.32% to 26.24%) |
| DAL ML | -183 | 1.5464 | 64.66% | 58.00% (52–64%) | -10.31% (-19.58% to -1.03%) |
| TOR +1.5 | -155 | 1.6452 | 60.78% | not estimated | not calculated |
| DAL -1.5 | +136 | 2.3600 | 42.37% | not estimated | not calculated |
| Over 6 | -104 | 1.9615 | 50.98% | not estimated | not calculated |
| Under 6 | -108 | 1.9259 | 51.92% | not estimated | not calculated |

**Movement, attributed:** M3 records Pinnacle TOR **+160 → +163**, DAL **−179 → −183**, latest change **2026-12-09 22:00 UTC**, in a window beginning **2026-12-08 00:30 UTC**. First stored prices are not verified opening prices. Direction: modestly toward Dallas. Total and puck-line movement: **not observed**.

**Additional candidate / disagreement:** Toronto's complemented p=0.42 gives +10.46% conditional EV, numerically BEST VALUE, while Dallas remains more likely to win. The range crosses negative EV and the goalie-sensitive model has not been refreshed: **NO BET** for Toronto too. S0's raw-versus-pace-adjusted totals disagreement remains unresolved; no whole-6 settlement probabilities are available.

## 3. San Jose Sharks vs Los Angeles Kings

San Jose away; **starts 2026-12-10T02:30Z**; ESPN **401892893**, inherited NHL ID **2026020498**.

**Primary forecast: LAK moneyline, including OT/shootout.** p **0.60 [0.53–0.67]**; Pinnacle **1.4630 (−216)**, quote **2026-12-09 22:00 UTC**; implied **68.35%**; conditional EV **−12.22%**. Confidence **LOW**; risk **HIGH**; tier and verdict **NO BET**.

**Distinct runner-up: full-game Over 5.5.** p **0.57 [0.51–0.64]**; decimal odds, book, quote time, quote URL and implied probability **not observed** for this exact selection. EV **not calculated**; confidence **LOW**; risk **HIGH**; tier **NO BET**. The observed board is 6.5; its price cannot be paired with this p.

**Key evidence:** S0 reports SJS's −39 goal differential and a back-to-back after overtime, while both weak penalty kills support the totals alternative.
**Limitation:** LAK's 5–9 home record conflicts with its recent form, goalies remain uncertain, and the 5.5 alternative is unpriced.

**Paired reference-book checkpoint:** all six rows are **Pinnacle, 2026-12-09 22:00 UTC, full game**. [Quote and movement URL: SJS–LAK on Cypher Odds](https://cypherodds.com/game/san-jose-sharks-at-los-angeles-kings-2026-12-09).

| Outcome | American | Decimal | Implied 1/odds | p (range) | Conditional EV (range) |
|---|---:|---:|---:|---|---|
| SJS ML | +191 | 2.9100 | 34.36% | 40.00% (33–47%) | 16.40% (-3.97% to 36.77%) |
| LAK ML | -216 | 1.4630 | 68.35% | 60.00% (53–67%) | -12.22% (-22.46% to -1.98%) |
| SJS +1.5 | -128 | 1.7813 | 56.14% | not estimated | not calculated |
| LAK -1.5 | +113 | 2.1300 | 46.95% | not estimated | not calculated |
| Over 6.5 | +101 | 2.0100 | 49.75% | not estimated | not calculated |
| Under 6.5 | -113 | 1.8850 | 53.05% | not estimated | not calculated |

**Movement, attributed:** M3 records Pinnacle SJS **+181 → +191**, LAK **−204 → −216**, latest change **2026-12-09 21:00 UTC**, in a window beginning **2026-12-08 02:30 UTC**. The latest quote read is **22:00 UTC**, distinct from the last change time. First stored prices are not verified openers. Direction: toward Los Angeles. Total and puck-line movement: **not observed**.

**Additional candidate / disagreement:** San Jose's complemented p=0.40 gives +16.40% conditional EV, numerically BEST VALUE, but its range includes −3.97% EV and the point p sits exactly on the tier's 0.40 cutoff. It remains **NO BET**. S0's 0.66 raw LAK estimate versus 0.60 final estimate and weak home split is an unresolved model sensitivity. Its raw Over 6.5 scenario is not a finalized probability/range and is not promoted to a priced bet.

## Ranking by statistical strength (not validated value)

| Rank | Event | Primary p | Primary conditional EV | Confidence / overall risk | Event verdict |
|---|---|---:|---:|---|---|
| 1 | DET at NJD — NJD ML | 64% | −1.41% | LOW / HIGH | NO BET |
| 2 | SJS at LAK — LAK ML | 60% | −12.22% | LOW / HIGH | NO BET |
| 3 | TOR at DAL — DAL ML | 58% | −10.31% | LOW / HIGH | NO BET |

The order retains S0's forecast-strength ranking, not a recommendation to stake. **No designated forecast qualifies for HIGH PROBABILITY or BEST VALUE.** Positive numeric signals in other rows are review candidates only; direct prices, model inputs and exact availability still fail the evidence gate. Reprice and review the relevant inputs before changing a verdict.

**Parlay correlation and uncertainty:** same-game winner/total or winner/puck-line legs share scoring and goalie drivers and must not be multiplied as independent probabilities. Across these games there is no direct shared team, but common modelling errors and late information can correlate forecast errors; independence is an approximation. Under that approximation, the three primary p values multiply to **0.22272**, about **22.3%**; their individual range endpoints multiply to **15.7–30.4%**, which is sensitivity arithmetic, not a joint confidence interval. No single-book parlay ticket or price was observed, and the Pinnacle and DraftKings snapshots are not one executable cross-book combination. **No parlay is recommended.** Outcomes and profits are never guaranteed.

## Disagreements, uncertainty and unanswered questions

1. **Inherited provenance / timing:** S0's header claims pulls at 22:30–22:45 UTC and individual source calls through 22:38; this markets stage read the file at 22:32. Some stated access times therefore postdate this stage's start. This is an unresolved audit inconsistency, not a claim that those future calls were witnessed. Preserve S0 but ask the final reviewer to establish its actual collection window.
2. **Roster anomalies:** S0 itself flags unexpected team/goalie assignments and Panarin with LAK. This stage has not verified transactions; neither an odds listing nor a prop listing proves those assignments or a confirmed start.
3. **Secondary goalie updates from the same fallback:** M3 labels Tarasov confirmed and Hellebuyck likely, report time **16:46 UTC**; Bobrovsky and Oettinger confirmed, **17:26 UTC**; Nedeljkovic not confirmed and Kuemper likely, **19:11 UTC**. These are attributed secondary labels with underlying confirmation links not checked, not this stage's primary-source confirmations. They differ from S0's blanket unknown status; no probability update was made.
4. **Hockey gaps carried forward:** primary-source confirmed starters, injuries/scratches, GSAx, 5v5 xG, the SJS previous-game starter and player-prop baselines remain unverified here. PP/PK and back-to-back evidence is inherited from S0, not independently recollected.
5. **Price/rules gaps:** direct live prices and ticket acceptance remain unobserved; exact TOR Under 6.5 and SJS Over 5.5 quotes are missing; whole-6 win/push/loss distributions are missing; historical totals/puck-line movement is missing. One odds fallback was used, then these gaps were logged.
6. **Review decision required:** resolve data provenance and roster/goalie inputs before treating the Toronto, San Jose or NJD −1.5 numeric edges as actionable. Price movement itself is an observation, not proof of informed money or a causal injury effect.
7. **Totals settlement alignment:** S0 labels its probabilities full game but does not fully specify how its independent Poisson totals incorporate the extra OT/shootout goal after a regulation tie. That mapping, particularly a 3–3 tie becoming a settled total of 7, still requires statistical review; the inherited totals probabilities remain provisional.

## Agent

- **Role actually executed:** markets specialist, stage 2 of 3, by the current Codex assistant, as one agent. No subagents or independent reviewer were spawned.
- **Prior work:** an accepted statistics specialist artifact was supplied in the tree and reused by attribution. Its self-reported model/activity was not independently audited and is not claimed as activity of this agent.
- **Final reviewer:** has **not** run in this assignment; stage-3 review is outstanding.
- **Scope:** research, pricing arithmetic and handoff only. No presentation translation, PDF, bet placement, account action or Git commit.
- **Checkpoint and checks:** native Markdown plus a JSON snapshot, outside `artifacts/`; local checks cover content structure, paired quotes, timestamp conversions, probability complements, EV arithmetic and unchanged inherited files. They provide internal consistency evidence only, not independent source certification.

