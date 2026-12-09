# IMD PICKS — Stage 1 of 3: Statistics specialist report

Prepared 2026-12-09, data pulled 22:30–22:45 UTC. Covers three NHL games starting 2026-12-10 00:00–02:30 UTC.
Scope: statistics only, **before odds**. Nothing below is a price, an EV or a bet. The markets specialist (stage 2) and the final reviewer (stage 3) have **not run yet**. This report does not claim any work from them.

## Sources and access log (all UTC, 2026-12-09)

| # | Source | Time | Result |
|---|---|---|---|
| S1 | ESPN summary API `https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=4018928{91,92,93}` | 22:30 | **Blocked**: HTTP "Access Denied" (Akamai). Not bypassed. |
| S2 | NHL official schedule `https://api-web.nhle.com/v1/schedule/2026-12-09` | 22:31 | OK. NHL game ids 2026020496/97/98. Start times match the brief. |
| S3 | NHL official standings `https://api-web.nhle.com/v1/standings/2026-12-09` | 22:32 | OK |
| S4 | NHL gamecenter matchup `https://api-web.nhle.com/v1/gamecenter/{2026020496,2026020497,2026020498}/landing` | 22:34 | OK: season goalie lines, last-5 skater leaders |
| S5 | NHL club schedules `https://api-web.nhle.com/v1/club-schedule-season/{TEAM}/20262027` | 22:34 | OK: recent results, rest days |
| S6 | NHL stats team summary `https://api.nhle.com/stats/rest/en/team/summary?cayenneExp=seasonId=20262027 and gameTypeId=2` | 22:36 | OK: PP%, PK%, shots for/against per game |
| S7 | DailyFaceoff starting goalies `https://www.dailyfaceoff.com/starting-goalies` | 22:38 | **Blocked**: Cloudflare JS challenge. Not bypassed. |

S2–S6 are the official league fallback for the blocked ESPN source (S1). There was no second fallback, and the gaps are listed under each event.

**Not available from any source I reached:** confirmed starting goalies, injury/scratch reports, GSAx and 5v5 xG. The NHL API does not publish xG or GSAx, and I could not reach MoneyPuck or Natural Stat Trick in the time available. Because of that, the goalie analysis below uses save % and GAA, which are weaker than GSAx, and the scenarios use assumed goalie effects.

**Source oddity (fact, not explained):** S4 lists rosters that differ from older seasons. Examples: C. Hellebuyck with NJD, A. Panarin with LAK, S. Bobrovsky with TOR. I report the official feed as it stands. I did not independently check transactions.

## Method (inference)
- Team attack/defence ratings = season GF/GP and GA/GP from S3, divided by the league average of 3.189 goals per team-game (S3, 32 teams). Each rating is **shrunk toward 1.0** with weight GP/(GP+25), which pulls roughly 45% toward league average at about 30 GP.
- Expected goals: λ = 3.189 × own attack × opponent defence × home factor (1.04 home, 0.96 away). Scores are modelled as independent Poisson. A regulation tie goes 52/48 to the home team in OT/shootout.
- Scenario adjustments are assumptions, not measurements:
  - Goalie swap: ±5–6% on the opponent's λ.
  - Back-to-back: −4% on the tired team's λ and +4% on the opponent's.
- Known model limits:
  - Independent Poisson ignores score effects and empty-net goals, so it understates the chance of winning by 2+ by roughly 2–4 pp.
  - It also understates the variance of the total.
  - It uses no xG.
- Final probabilities are pulled about 20% further toward a 50–54% home baseline than the raw model, to reflect the missing goalie, injury and xG inputs.
- **Calibration note** (the settled record is used only for bias, never as evidence about these games):
  - The record is small: 2 value picks, 26 winner calls, Brier 0.212.
  - Its 17/26 = 65% hit rate on most-probable calls is close to typical NHL favourite rates.
  - Since that gives no clear evidence of over- or under-confidence, I made no extra calibration adjustment beyond the shrinkage above.
- Every p below is the **full-game result including OT/shootout** unless a line says otherwise.

## 1. Detroit Red Wings vs New Jersey Devils
(Detroit away at Prudential Center. Starts 2026-12-10T00:00Z. ESPN 401892891 = NHL 2026020496.)

**Confirmed facts (S2–S6, pulled 22:31–22:36 UTC 2026-12-09)**
- **NJD:** 23-8-0, 31 GP, .742 pts%, 4th in the league.
  - GF 127 / GA 90 (+37).
  - Home 13-3-0. Last 10: 8-2-0. Won 8 straight.
  - Last 6: W 5-3 CGY, W 2-1 WPG, W 5-2 SJS, W 5-1 @OTT, W 7-4 @PIT, W 9-2 @NYR (12-07).
- **DET:** 10-16-3, 29 GP, .397 pts%, 31st in the league.
  - GF 73 / GA 88 (−15). Road 5-6-2.
  - Last 10: 3-7-0. Lost 4 straight: 2-3 NSH, 1-3 CGY, 0-4 COL, 3-6 @BOS (12-05). DET scored 6 goals in its last 4 games.
- **Special teams:**

  | Team | PP% | PK% |
  |---|---|---|
  | NJD | 21.6 | 70.8 |
  | DET | 21.3 | 72.4 |

  Both penalty kills are weak, which supports scoring on both sides.
- **Shots per game:**

  | Team | For | Against |
  |---|---|---|
  | NJD | 32.6 | 26.0 |
  | DET | 28.1 | 25.3 |
- **Goalies (season):**

  | Team | Goalie | GP | Record | SV% | GAA |
  |---|---|---|---|---|---|
  | NJD | Hellebuyck | 15 | 13-1-0 | .911 | 2.31 |
  | NJD | Allen | 13 | 8-5-0 | .876 | 3.34 |
  | DET | Tarasov | 13 | 4-6-2 | .921 | 2.07 |
  | DET | Gibson | 17 | 5-10-1 | .862 | 3.39 |
- **Rest:**
  - DET last played 12-05, so it has 3 days off.
  - NJD last played 12-07, so it has 1 day off. Neither team is on a back-to-back.
- **Last-5 leaders:**
  - NJD: Hischier 11 pts, C. Brown 5 G, Evangelista 8 A.
  - DET: Raymond 4 pts, Copp 3 G.

**Unknown:** both starting goalies (S7 blocked) and all injuries and scratches (S1 blocked).

**Inference / model**
- Shrunk ratings:
  - NJD: attack 1.16, defence 0.95.
  - DET: attack 0.89, defence 0.97.
- Expected goals: DET 2.58, NJD 3.74.
- Model p(NJD wins, incl. OT) = 0.678.

**Goalie scenarios (key unknown)**

| Scenario | p(NJD incl. OT) | P(NJD by 2+) | Over 5.5 | Over 6.5 |
|---|---|---|---|---|
| Base | 0.68 | 0.44 | 0.60 | 0.45 |
| DET starts Gibson | 0.71 | 0.48 | 0.64 | — |
| NJD starts Allen | 0.65 | 0.42 | 0.63 | — |

The by-2+ figures are before the empty-net uplift. A Tarasov vs Hellebuyck matchup is the tighter, lower-scoring case.

**Statistical lean for stage 2 (no odds seen)**
- **Primary forecast: NJD moneyline (incl. OT).** p = **0.64**, range 0.57–0.71.
  - Evidence: the largest team-quality gap of the slate, NJD's 8-game win streak and 13-3-0 home record, and DET scoring 1.5 goals per game in its last 4.
- **Alternative: game total Over 5.5**, if that is the line. p ≈ **0.56**, range 0.50–0.63.
  - Evidence: NJD's attack plus both penalty kills near 71–72%.
- **Puck-line note:** NJD −1.5 has p ≈ 0.45 (0.40–0.50) after the empty-net uplift. It is a candidate only if the price is long enough.

**Key evidence:** NJD has season goal differential +37 vs DET −15, NJD's eight-game win streak, and DET's four-game losing streak in which it scored 6 goals.
**Limitation:** the starting goalies and injuries are unconfirmed, and Tarasov's .921 in 13 GP could narrow the gap considerably.

## 2. Toronto Maple Leafs vs Dallas Stars
(Toronto away at Dallas. Starts 2026-12-10T00:30Z. ESPN 401892892 = NHL 2026020497.)

**Confirmed facts (S2–S6, pulled 22:31–22:36 UTC 2026-12-09)**
- **DAL:** 18-9-2, 29 GP, .655 pts%, 9th in the league.
  - GF 88 / GA 76 (+12). Home 10-6-0. Last 10: 7-3-0.
  - Last 6: L 1-3 NSH, L 3-5 @STL, W 7-4 UTA, W 4-2 @SEA, L 3-4 @SEA, W 5-2 @VAN (12-05).
- **TOR:** 11-15-5, 31 GP, .435 pts%, 26th in the league.
  - GF 94 / GA 104 (−10). Road 6-4-3. Last 10: 3-4-3.
  - Last 6: W 4-2 @NYI, W 3-1 @BOS, OTL 2-3 @PIT, W 3-2 PHI, L 1-2 FLA, OTL 3-4 @CAR (12-05).
  - TOR's road record is clearly better than its home record (5-11-2). That is a small sample.
- **Special teams:**

  | Team | PP% | PK% |
  |---|---|---|
  | TOR | 28.0 | 81.7 |
  | DAL | 23.0 | 87.4 |

  TOR's PP is the best among these six teams, and DAL's PK is elite.
- **Shots per game:**

  | Team | For | Against |
  |---|---|---|
  | DAL | 26.4 | 23.7 |
  | TOR | 27.3 | 29.1 |
- **Goalies (season):**

  | Team | Goalie | GP | Record | SV% | GAA | Note |
  |---|---|---|---|---|---|---|
  | DAL | Oettinger | 23 | 16-5-1 | .908 | 2.10 | 5 SO |
  | DAL | DeSmith | 8 | 2-4-1 | .875 | 3.05 | |
  | TOR | Stolarz | 15 | 8-5-2 | .906 | 2.67 | |
  | TOR | Bobrovsky | 16 | 3-10-3 | .881 | 3.50 | |
- **Rest:** both teams last played 12-05, so each has 3 days off. Neither is on a back-to-back.
- **Last-5 leaders:**
  - DAL: J. Robertson 11 pts / 5 G.
  - TOR: Raddysh 4 pts.

**Unknown:** both starting goalies and all injuries.

**Inference / model**
- Shrunk ratings:
  - DAL: attack 0.97, defence 0.90.
  - TOR: attack 0.97, defence 1.03.
- Expected goals: TOR 2.69, DAL 3.32.
- Model p(DAL incl. OT) = 0.60.

**Goalie scenarios (key unknown)**

| Scenario | p(DAL incl. OT) | Over 5.5 |
|---|---|---|
| Base | 0.60 | 0.56 |
| Oettinger vs Bobrovsky | ≈0.63 | — |
| DAL starts DeSmith | 0.58 | 0.58 |
| DeSmith vs Stolarz | ≈0.55 | — |

The model's raw totals are likely too high for DAL. DAL is a low-event team at 50.1 total shots per game, its goals-against is 2.6, and Oettinger has 5 shutouts.

**Statistical lean**
- **Primary forecast: DAL moneyline (incl. OT).** p = **0.58**, range 0.52–0.64.
- **Alternative: Under 6.0/6.5 game total**, if offered.
  - p(Under 6.5) ≈ 0.58–0.62. This is an inference from DAL's shot suppression and goals against, which pull lower than the independent-Poisson output of 0.60.
  - **Disagreement logged:** the raw model gives Under 6.5 = 0.60. A pace-adjusted view says higher. Range 0.54–0.64.

**Key evidence:** DAL has the better goal differential (+12 vs −10), a 10-6-0 home record, and the best penalty kill here (87.4%) against TOR's 28% PP.
**Limitation:** the goalies are unconfirmed, and TOR's elite PP and better road form (6-4-3) make this the most uncertain favourite on the card.

## 3. San Jose Sharks vs Los Angeles Kings
(San Jose away at Crypto.com Arena. Starts 2026-12-10T02:30Z. ESPN 401892893 = NHL 2026020498.)

**Confirmed facts (S2–S6, pulled 22:31–22:36 UTC 2026-12-09)**
- **LAK:** 12-13-2, 27 GP, .481 pts%, 27th in the league.
  - GF 81 / GA 87 (−6). Home only 5-9-0. Last 10: 7-3-0.
  - Last 6: W 2-1 @MTL, W 5-3 @ANA, W 5-4 ANA, SOW 4-3 VGK, L 3-5 MIN, W 4-1 UTA (12-05).
- **SJS:** 14-17-3, 34 GP, .456 pts%, 21st in the league.
  - GF 93 / GA 132 (−39). Road 6-10-2. Last 10: 4-5-1.
  - Last 6: L 3-6 @COL, L 2-5 @NJD, L 3-10 @NYR, W 3-2 @NYI, OTL 2-3 @PIT, OTW 5-4 vs SEA (**2026-12-08**).
- **Rest:**
  - **SJS is on the second night of a back-to-back.** It played at home vs SEA on 12-08, which went to OT, and travels to LA.
  - LAK last played 12-05, so it has 3 days off.
  - The teams meet again on 12-11 in San Jose.
- **Special teams:**

  | Team | PP% | PK% |
  |---|---|---|
  | LAK | 22.6 | 71.8 |
  | SJS | 21.7 | 70.3 |

  Both penalty kills are weak.
- **Shots per game:**

  | Team | For | Against |
  |---|---|---|
  | LAK | 27.4 | 27.7 |
  | SJS | 27.9 | 30.2 |
- **Goalies (season):**

  | Team | Goalie | GP | Record | SV% | GAA |
  |---|---|---|---|---|---|
  | SJS | Askarov | 23 | 8-11-2 | .887 | 3.33 |
  | SJS | Nedeljkovic | 13 | 6-6-1 | .873 | 3.80 |
  | LAK | Kuemper | 17 | 10-6-1 | .889 | 3.09 |
  | LAK | Forsberg | 11 | 2-7-1 | .904 | 2.58 |
- **Last-5 leaders:**
  - SJS: Celebrini 9 pts / 3 G.
  - LAK: Panarin 8 pts / 3 G.

**Unknown:**
- Both starters. Who started for SJS on 12-08 was not retrieved. A back-to-back often means the backup starts, but that is **expected, not confirmed**.
- All injuries.

**Inference / model**
- Shrunk ratings:
  - LAK: attack 0.97, defence 1.01.
  - SJS: attack 0.92, defence 1.13. SJS's 3.88 GA/GP is the worst of the six teams.
- Expected goals: SJS 2.83, LAK 3.62.

**Back-to-back and goalie scenarios (key unknown)**

| Scenario | p(LAK incl. OT) | Over 5.5 | Over 6.5 |
|---|---|---|---|
| Base, no back-to-back adjustment | 0.62 | — | — |
| With back-to-back adjustment | 0.66 | 0.63 | 0.47 |
| Back-to-back + Askarov starts | 0.65 | — | — |
| Back-to-back + Nedeljkovic starts | 0.68 | 0.65 | — |

**Statistical lean**
- **Primary forecast: LAK moneyline (incl. OT).** p = **0.60**, range 0.53–0.67.
  - I shrank this harder than the model because LAK's home record (5-9-0) contradicts its overall form. Over 14 GP that home split is mostly noise, but it is still a warning.
- **Alternative: game total Over 5.5**, if that is the line. p ≈ **0.57**, range 0.51–0.64.
  - Evidence: SJS concedes 3.88 per game, both penalty kills are near 70–72%, and a tired SJS team may play its backup.
- **Disagreement logged:** the model says 0.66 for LAK, while the home split says lower. I recorded 0.60 as a compromise.

**Key evidence:** SJS's −39 goal differential (worst defence here), the SJS back-to-back after an OT game the night before, and LAK's 7-3-0 last 10.
**Limitation:** the goalies are unconfirmed, LAK's 5-9-0 home record is unexplained, and Celebrini-led SJS has scored 3.0 per game over its last 6.

## Ranking by statistical strength (not value: no prices seen)
1. **DET @ NJD: NJD ML, p 0.64.** Largest quality gap. Medium risk, from the goalie unknown (Tarasov).
2. **SJS @ LAK: LAK ML, p 0.60.** The back-to-back edge is real, but the conflicting home split puts this at medium-high risk.
3. **TOR @ DAL: DAL ML, p 0.58.** Medium-high risk because of TOR's PP and the goalie unknowns.

None of these probabilities reaches the HIGH PROBABILITY threshold (p ≥ 0.65) after shrinkage. Any tier depends on the stage-2 odds.

**Parlay note:** the three games are statistically independent apart from slate-wide factors. Each favourite is only 0.58–0.64, so a three-leg parlay of these is roughly 0.22 before vig. I make no parlay recommendation.

## Agent
- **Role:** statistics specialist (stage 1 of 3). Only this agent has run. The markets specialist and final reviewer have not run yet.
- **Model:** Claude Opus 5.5 (`claude-opus-5-5`), running as a single agent. No sub-agents were spawned.
- **Searches:** 7 sources accessed, listed in the access log. None were repeated.
- **Gaps for stage 2/3 to close before pricing:**
  1. Confirmed starting goalies for all six teams.
  2. Injury and scratch lists. ESPN was blocked, and I did not reach team sites in time.
  3. GSAx and 5v5 xG, for example from MoneyPuck or Natural Stat Trick. They were not retrieved.
  4. Who started in goal for SJS on 12-08.
  5. Player-prop baselines (shots, points), which I did not compute.
  6. The roster anomalies in the official feed, which were not independently verified.
- **No odds were observed:** every price is "not observed" at this stage.
