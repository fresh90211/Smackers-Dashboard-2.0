# Smackers Grid Iron — TNF lock

Season 2026, Week 16 | run 2026-12-24T23:22:18 | scope `tnf`

Thresholds: **priors (uncalibrated)**. Analysis only — no bets placed, no sportsbook touched.
Odds fetch: skipped: quota remaining 139 < required 150 (floor 150, ~8/game x 1 games)

## 🏈 Smackers Inside Info

_What the model has demonstrated it can project (Weeks 3–5 graded; records update as games finalize):_
- Rushing props: attempts 58/88 (65.9%) · yards 38/88 (43.2%)
- Mismatch moneyline leans (model ≥ 0.75): 10/12 (83.3%)
- Totals: mean error +2.13 pts, typical range ±12 (seed n=47)

_Bars: rushing at/above expected rate · leans ≥75% hit rate · totals within band. If a record slips below its bar it stays visible here — nothing is hidden._

### Totals — unbiased on average, noisy per game

- HOU @ PHI: projected total 37.7 (typical range 25.7-49.7)

## Soft-matchup targets (🎯) — scoring props vs bottom-10 defenses

- **M.Harrison** (HOU) rec_tds over 0.5 — vs PHI 🎯#23 (fair_p 0.335, pass defense)
- **X.Hutchinson** (HOU) rec_tds over 0.5 — vs PHI 🎯#23 (fair_p 0.287, pass defense)
- **D.Schultz** (HOU) rec_tds over 0.5 — vs PHI 🎯#23 (fair_p 0.232, pass defense)
- **N.Collins** (HOU) rec_tds over 0.5 — vs PHI 🎯#23 (fair_p 0.219, pass defense)

_Opp Def is annotation only: it never changes fair_p, lights, or 🔥. Ranks are team-level and frozen as of this week; #10 vs #11 are near-identical defenses, hence the rank number._

## TNF — Thursday

### HOU @ PHI — Thursday 20:15 ET [LOCKED]

Model: **HOU +1.9** (p=0.44) | total **37.7** | 1H: PHI -1.0 / 19.6

MIE battles (delta, + favors PHI):
- pressure on QB: +0.057 (H +0.243 / A +0.186)
- pass EPA/dropback: -0.073 (H -0.062 / A +0.011)
- rush EPA/rush: +0.158 (H -0.055 / A -0.213)
- explosive pass rate: +0.006 (H +0.054 / A +0.048)
Defense tiers: PHI: neutral/leaky/soft; HOU: porous/lockdown/neutral
Venue: Lincoln Financial Field (Philadelphia, PA)
- EPF: wind 10 mph forecast x 0.65 exposure = 7 eff (neutral)
- EPF: rain likely (p=90%) — run-lean shift, catch-rate dip

Team DNA (scheme DNA: 2023-2025 pbp; personnel: trailing-4wk form):
- **PHI offense** [run-heavy, up-tempo, run-committed-coach] — Nick Sirianni / OC Sean Mannion (Sirianni RPO/QB-run roots; first-time playcaller at OC)
  pass 53% | RZ pass 38% | top targets: D.Smith, M.Lemon, E.Stowers
- **HOU offense** [balanced, conservative-4th] — DeMeco Ryans / OC Nick Caley (defensive HC)
  pass 60% | RZ pass 53% | top targets: N.Collins, X.Hutchinson, M.Harrison
- **PHI defense** [neutral] — EPA/db allowed -0.011, EPA/rush allowed -0.034, RZ trip TD% allowed 57%
- **HOU defense** [neutral] — EPA/db allowed -0.061, EPA/rush allowed -0.081, RZ trip TD% allowed 59%
Script: **coin-flip** (garbage-time risk 0.21)
  expected pass rate: PHI 55% (lead 22% / neutral 49% / trail 29%)
  expected pass rate: HOU 60% (lead 29% / neutral 49% / trail 22%)
DNA edges (mechanism-first):
- [strong, z=-1.91] **PHI pass game** — favors HOU defense (PHI passes 53% (run-heavy); opponent coverage allows -0.061 EPA/dropback (tight) — passing game muted) | players: D.Smith, Z.Ertz
- [moderate, z=-1.07] **HOU short-area passing** — favors PHI defense (HOU throws short 66% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: N.Collins
- [moderate, z=-0.68] **PHI short-area passing** — favors HOU defense (PHI throws short 70% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: Z.Ertz
- [moderate, z=-0.67] **HOU deep passing** — favors PHI defense (HOU throws deep 10.5% (league 10.9%); opponent allows 7.4% explosive passes — chunk plays capped) | players: N.Collins
- [mild, z=-0.56] **PHI pass protection** — favors HOU defense (opponent generates pressure on 23.4% of dropbacks (average rush); vs a 53% pass team the QB efficiency drags and check-downs rise)
- [mild, z=-0.34] **HOU run game** — favors PHI defense (HOU runs 40% of the time (pass rate 0.598, balanced); opponent run D allows -0.034 EPA/rush (neutral) — RB volume capped) | players: W.Marks
- [mild, z=+0.32] **PHI run game** — favors PHI offense (PHI runs 47% of the time (pass rate 0.526, run-heavy); opponent run D allows -0.081 EPA/rush (stout) — expect RB volume)
- [mild, z=-0.24] **HOU pass game** — favors PHI defense (HOU passes 60% (balanced); opponent coverage allows -0.011 EPA/dropback (tight) — coverage edge blunts the volume) | players: N.Collins
Red-zone watch [PHI]:
  - Z.Ertz (+0.002 TD prob): PHI throws 38% in the red zone; opponent allows TDs on 59% of RZ trips (league 58%)
  - E.Stowers (+0.002 TD prob): PHI throws 38% in the red zone; opponent allows TDs on 59% of RZ trips (league 58%)
Red-zone watch [HOU]:
  - N.Collins (-0.004 TD prob): HOU throws 53% in the red zone; opponent allows TDs on 57% of RZ trips (league 58%)
  - X.Hutchinson (-0.004 TD prob): HOU throws 53% in the red zone; opponent allows TDs on 57% of RZ trips (league 58%)
  - W.Marks (-0.007 TD prob): HOU runs 46% at the goal line; W.Marks owns the goal-line carries
_DNA reported separately; projections use MIE/EPF only (dna.blend_into_projections=false)_

Prop DNA — top set (QB x coach x team-DNA x defense-DNA x script):
- **PHI QB: Tanner McKee** [balanced] (REPLACEMENT PRIOR)
  why: Tanner McKee QB (balanced) vs HOU coverage (-0.061 EPA/db, pressure 23%)
  WR1 **D.Smith** (tgt share 26%): rec mean 5.2 vs 4.5 (fair_p 0.662); yds mean 82.0 vs 54.5 (fair_p 0.440)
    why: D.Smith target share 26%; HOU coverage allows -0.061 EPA/db
  TE **E.Stowers** [RED]: rec mean 4.2 vs 4.5 (fair_p 0.438)
    why: Tanner McKee targets TEs 20%; scheme dials 21%; HOU allows +0.062 EPA on TE targets
  RB **T.Bigsby** [RED]: att mean 14.1 vs 13.5 (fair_p 0.541)
    why: T.Bigsby projects 14.1 carries (script 45% run); no goal-line role; HOU run D allows -0.081 EPA/rush
  Defense grade: **HOU 65/100** — HOU grades 65/100 vs PHI (pass-leaning offense): coverage +1.7, takeaways +1.7
- **HOU QB: C.J. Stroud** [balanced]
  why: C.J. Stroud QB (balanced) vs PHI coverage (-0.011 EPA/db, pressure 20%)
  WR1 **N.Collins** (tgt share 17%): rec mean 4.8 vs 4.5 (fair_p 0.598); yds mean 65.1 vs 54.5 (fair_p 0.539)
    why: N.Collins target share 17%; PHI coverage allows -0.011 EPA/db
  TE **D.Schultz** [GREEN]: rec mean 5.0 vs 4.5 (fair_p 0.639)
    why: C.J. Stroud targets TEs 26%; scheme dials 23%; PHI allows +0.132 EPA on TE targets
  Defense grade: **PHI 55/100** — PHI grades 55/100 vs HOU (pass-leaning offense): coverage +0.8, takeaways +0.6
Top anytime-TD candidates:
- **D.Smith** (PHI rec_tds, fair_p 0.580) [🛡️#3]: soft RZ defense (59% TD allowed); script coin-flip
_Prop DNA reported separately; projections use MIE/EPF only (prop_dna.blend_into_projections=false)_

Inactives [HOU]: out: Tommy Togiai, Ed Ingram, Henry To'oTo'o, Marlin Klein; questionable: Tank Dell. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)
Inactives [PHI]: out: Saquon Barkley, Riq Woolen, Byron Young, Joe Milton III, Will Shipley, Darius Cooper; questionable: Jonathan Jones, Jalen Carter, Kelee Ringo. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)

Props (lines are **reference lines**, not market lines):

| Player | Pos | Market | Line | Fair P(over) | Proj mean | Book | Flags | Opp Def |
|---|---|---|---|---|---|---|---|---|
| D.Smith | WR | receptions | 4.5 | 0.662 | 5.2 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.662 (54-59% hit); mean/line 1.28; PROJECTED next-man-up: +8% targets share (inactive: D.Cooper); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 27.4% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| T.Bigsby | RB | rush_att | 13.5 | 0.541 | 14.1 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.541 (54-59% hit); mean/line 1.04; short form window (2 games) — high variance; blended to replacement; PROJECTED next-man-up: +29% carries share (inactive: S.Barkley) PROJECTED next-man-up: +18% carries share (inactive: W.Shipley); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 61.9% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| D.Smith | WR | rec_tds | 0.5 | 0.580 | 0.9 | model-only (price-needed mode) | mean/line 1.80; PROJECTED next-man-up: +8% targets share (inactive: D.Cooper); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#3 |
| D.Smith | WR | rec_yds | 54.5 | 0.440 | 82.0 | model-only (price-needed mode) | mean/line 1.67; PROJECTED next-man-up: +8% targets share (inactive: D.Cooper); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 27.4% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| N.Collins | WR | rec_yds | 54.5 | 0.539 | 65.1 | model-only (price-needed mode) | mean/line 1.33; PROJECTED next-man-up: +3% targets share (inactive: M.Klein); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| N.Collins | WR | receptions | 4.5 | 0.598 | 4.8 | model-only (price-needed mode) | mean/line 1.19; PROJECTED next-man-up: +3% targets share (inactive: M.Klein); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.Stroud | QB | pass_tds | 1.5 | 0.463 | 1.6 | model-only (price-needed mode) | mean/line 1.07 | — |
| C.Stroud | QB | pass_yds | 249.5 | 0.780 | 291.8 | model-only (price-needed mode) | GATE ALT-DOWN — R6 fair_p 0.780 >= 0.75 (bucket hits 53%, not 80%); mean/line 1.17 | — |
| D.Schultz | TE | receptions | 4.5 | 0.639 | 5.0 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.82 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.82; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| E.Stowers | TE | receptions | 4.5 | 0.438 | 4.2 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.69 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.69; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| M.Lemon | WR | rec_yds | 54.5 | 0.345 | 49.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.345 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| X.Hutchinson | WR | receptions | 4.5 | 0.352 | 4.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.352 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.99; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| X.Hutchinson | WR | rec_yds | 54.5 | 0.336 | 47.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.336 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.97; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Harrison | WR | rec_yds | 54.5 | 0.333 | 47.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.333 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.97; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.Bigsby | RB | rush_yds | 64.5 | 0.392 | 61.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.392 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.96; short form window (2 games) — high variance; blended to replacement; PROJECTED next-man-up: +29% carries share (inactive: S.Barkley) PROJECTED next-man-up: +18% carries share (inactive: W.Shipley); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 61.9% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| M.Lemon | WR | receptions | 4.5 | 0.313 | 3.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.313 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.96; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| M.Harrison | WR | receptions | 4.5 | 0.259 | 3.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.259 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.91; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.McKee | QB | pass_yds | 249.5 | 0.342 | 212.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.342 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.85; short form window (2 games) — high variance; blended to replacement; PROJECTED next-man-up: +51% attempts share (inactive: J.Milton); explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| M.Harrison | WR | rec_tds | 0.5 | 0.335 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.335 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#23 |
| D.Schultz | TE | rec_yds | 54.5 | 0.374 | 50.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.374 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.69; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| W.Marks | RB | receptions | 4.5 | 0.285 | 3.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.285 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.68; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.McKee | QB | pass_tds | 1.5 | 0.257 | 1.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.257 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.67; short form window (2 games) — high variance; blended to replacement; PROJECTED next-man-up: +51% attempts share (inactive: J.Milton); explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| Z.Ertz | TE | receptions | 4.5 | 0.370 | 4.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.370 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.66; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| D.Montgomery | RB | receptions | 4.5 | 0.171 | 3.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.171 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.62; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| X.Hutchinson | WR | rec_tds | 0.5 | 0.287 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.287 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#23 |
| T.Bigsby | RB | rush_tds | 0.5 | 0.252 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.252 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; short form window (2 games) — high variance; blended to replacement; PROJECTED next-man-up: +29% carries share (inactive: S.Barkley) PROJECTED next-man-up: +18% carries share (inactive: W.Shipley); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| D.Schultz | TE | rec_tds | 0.5 | 0.232 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.232 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#23 |
| D.Montgomery | RB | rush_att | 13.5 | 0.038 | 8.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.038 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 49.6% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| E.Stowers | TE | rec_yds | 54.5 | 0.248 | 39.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.248 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.54; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| W.Marks | RB | rush_att | 13.5 | 0.009 | 6.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.009 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.51; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 42.5% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| W.Marks | RB | rec_yds | 54.5 | 0.190 | 33.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.190 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.50; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Montgomery | RB | rec_yds | 54.5 | 0.199 | 33.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.199 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.48; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| Z.Ertz | TE | rec_yds | 54.5 | 0.187 | 31.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.187 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.42; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| D.Montgomery | RB | rush_yds | 64.5 | 0.116 | 27.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.116 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.42; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 49.6% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| M.Lemon | WR | rec_tds | 0.5 | 0.219 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.219 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#3 |
| N.Collins | WR | rec_tds | 0.5 | 0.219 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.219 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; PROJECTED next-man-up: +3% targets share (inactive: M.Klein); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#23 |
| E.Stowers | TE | rec_tds | 0.5 | 0.166 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.166 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#3 |
| D.Montgomery | RB | rush_tds | 0.5 | 0.154 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.154 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| W.Marks | RB | rush_yds | 64.5 | 0.082 | 24.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.082 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.38; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 42.5% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| A.Dillon | RB | receptions | 4.5 | 0.000 | 2.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.36; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| A.Dillon | RB | rec_yds | 54.5 | 0.110 | 19.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.110 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.29; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| Z.Ertz | TE | rec_tds | 0.5 | 0.138 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.138 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#3 |
| W.Marks | RB | rush_tds | 0.5 | 0.102 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.102 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.Bigsby | RB | receptions | 4.5 | 0.000 | 0.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.09; short form window (2 games) — high variance; blended to replacement; PROJECTED next-man-up: +29% carries share (inactive: S.Barkley) PROJECTED next-man-up: +18% carries share (inactive: W.Shipley); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Bigsby | RB | rec_yds | 54.5 | 0.014 | 4.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.014 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.06; short form window (2 games) — high variance; blended to replacement; PROJECTED next-man-up: +29% carries share (inactive: S.Barkley) PROJECTED next-man-up: +18% carries share (inactive: W.Shipley); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| A.Dillon | RB | rush_att | 13.5 | 0.000 | 0.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.05; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| A.Dillon | RB | rush_yds | 64.5 | 0.011 | 2.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.011 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.04; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| A.Dillon | RB | rush_tds | 0.5 | 0.015 | 0.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.015 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.00; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |

SSA slips:
- **HOU @ PHI** (joint fair p=0.455, fair 2.2): qualifies at >= **2.64 (164)**
  - D.Smith receptions over 4.5 (fair p=0.662)
  - N.Collins receptions over 4.5 (fair p=0.598)
  - Gate 1 sourced to market spread -6.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 2.64 (164). Evaluate against your book at ticket time; books shade SGP prices for correlation.
- **HOU @ PHI** (joint fair p=0.399, fair 2.51): qualifies at >= **3.01 (201)**
  - D.Smith rec_tds over 0.5 (fair p=0.580)
  - N.Collins receptions over 4.5 (fair p=0.598)
  - Gate 1 sourced to market spread -6.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 3.01 (201). Evaluate against your book at ticket time; books shade SGP prices for correlation.

## 🧪 Smackers Lab

_No Lab rows this window — no top-3 season leader or current streaker plays in this window's game(s). Closest on this slate: Pass yards #4 (C.Stroud, 3,731 yds); Rush yards #27 (S.Barkley, 558 yds); Rec yards #28 (N.Collins, 773 yds)._

---
## Honest limitations

- **Script gate (feedback study, Dec 10, 2026):** the gate ran BEFORE form ranked legs — stale-team void, fair_p <0.30 floor, Q1-TD exclusion, wind on receptions. This slate: 0 stale-team rows voided, 38 stay-away, 3 alt-down, 2 alt-up, 24 de-shifted, 0 advisory (concentration-caution legs at fair_p >=0.75 kept at their carded line with a suggested step-down note — Fresh, Dec 11). Props are ranked by model-mean / book-line ratio first, fair_p second; fair_p is a ranker only, never a probability (the >=0.75 bucket hits 53%). Game script does NOT gate prop hit rates — it stays for slip correlation only.
- All config thresholds are **priors**, not calibrated findings, until the backtest harness says otherwise.
- Prop lines are fixed **reference lines**, not market lines; fair probabilities are model-only until an odds feed is attached.
- Never presented as +EV: without a no-vig market comparison the engine reports the **price needed** for a +20% edge.
- Inactives come from **weekly practice reports**, not official gameday inactives (released 90 min before kickoff); next-man-up redistribution is a **projection**, flagged per player.
- Retractable-roof venues are assumed **closed** unless verified at the lock pass; dome games skip the weather layer.
- Pressure is proxied from pbp events (sacks + QB hits)/dropbacks — no Next Gen Stats or PFF data.
- Stadium table is hand-built; venues marked "verify" (new/renovated) should be re-checked.
- Kicker props are not modeled in v1 (no attempt/distance-mix model yet).
- **Opp Def (v1)** is annotation only: 🛡️ = opponent defense top-10, 🎯 = bottom-10, rank #1 = fewest points allowed; it never changes fair_p, lights, or 🔥. Blended rate = 50% season + 50% last-7-games points allowed per game, split pass vs rush (pass props vs pass defense, rush props vs rush defense), frozen as of this week from games before this week. Scoring props only (rush_tds/rec_tds); yardage props carry no modifier in v1. The rank is team-level only — it does NOT capture a star defender being out that day; lock/availability flags still do that job. #10 vs #11 are near-identical defenses, hence the rank number.
- **Analysis only.** This system never places bets, never touches a sportsbook.
