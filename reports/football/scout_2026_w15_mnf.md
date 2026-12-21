# Smackers Grid Iron — MNF lock

Season 2026, Week 15 | run 2026-12-21T19:21:51 | scope `mnf`

Thresholds: **priors (uncalibrated)**. Analysis only — no bets placed, no sportsbook touched.
Odds fetch: skipped: quota remaining 139 < required 150 (floor 150, ~8/game x 1 games)

## 🏈 Smackers Inside Info

_What the model has demonstrated it can project (Weeks 3–5 graded; records update as games finalize):_
- Rushing props: attempts 58/88 (65.9%) · yards 38/88 (43.2%)
- Mismatch moneyline leans (model ≥ 0.75): 10/12 (83.3%)
- Totals: mean error +2.13 pts, typical range ±12 (seed n=47)

_Bars: rushing at/above expected rate · leans ≥75% hit rate · totals within band. If a record slips below its bar it stays visible here — nothing is hidden._

### Totals — unbiased on average, noisy per game

- NE @ KC: projected total 31.3 (typical range 19.3-43.3)

## Soft-matchup targets (🎯) — scoring props vs bottom-10 defenses

None this slate — no carded scoring prop faces a bottom-10 defense.

_Opp Def is annotation only: it never changes fair_p, lights, or 🔥. Ranks are team-level and frozen as of this week; #10 vs #11 are near-identical defenses, hence the rank number._

## MNF — Monday night

### NE @ KC — Monday 20:15 ET [LOCKED]

Model: **KC +5.6** (p=0.66) | total **31.3** | 1H: KC +3.1 / 16.3

MIE battles (delta, + favors KC):
- pressure on QB: -0.168 (H +0.118 / A +0.285)
- pass EPA/dropback: +0.193 (H +0.055 / A -0.138)
- rush EPA/rush: -0.061 (H -0.070 / A -0.009)
- explosive pass rate: -0.021 (H +0.031 / A +0.052)
Defense tiers: KC: neutral/lockdown/neutral; NE: porous/tight/stonewall
Venue: GEHA Field at Arrowhead Stadium (Kansas City, MO)
- EPF: weather unavailable — venue layer only

Team DNA (scheme DNA: 2023-2025 pbp; personnel: trailing-4wk form):
- **KC offense** [pass-heavy, pass-happy-coach] — Andy Reid / OC Eric Bieniemy (Reid west-coast RPO/play-action innovator; calls plays)
  pass 63% | RZ pass 59% | top targets: T.Kelce, J.Downs, R.Rice
- **NE offense** [balanced] — Mike Vrabel / OC Josh McDaniels (Vrabel physical run-first; McDaniels Erhardt-Perkins)
  pass 59% | RZ pass 53% | top targets: M.Hollins, R.Stevenson, D.Douglas
- **KC defense** [neutral] — EPA/db allowed 0.004, EPA/rush allowed -0.025, RZ trip TD% allowed 54%
- **NE defense** [neutral] — EPA/db allowed 0.016, EPA/rush allowed -0.065, RZ trip TD% allowed 56%
Script: **coin-flip** (garbage-time risk 0.25)
  expected pass rate: KC 61% (lead 38% / neutral 46% / trail 16%)
  expected pass rate: NE 60% (lead 16% / neutral 46% / trail 38%)
DNA edges (mechanism-first):
- [moderate, z=-1.18] **KC run game** — favors NE defense (KC runs 37% of the time (pass rate 0.626, pass-heavy); opponent run D allows -0.065 EPA/rush (stout) — RB volume capped) | players: E.Johnson
- [moderate, z=-1.12] **KC deep passing** — favors NE defense (KC throws deep 9.8% (league 10.9%); opponent allows 7.1% explosive passes — chunk plays capped) | players: T.Kelce
- [moderate, z=-0.80] **NE pass protection** — favors KC defense (opponent generates pressure on 24.1% of dropbacks (average rush); vs a 59% pass team the QB efficiency drags and check-downs rise) | players: R.Stevenson
- [moderate, z=+0.73] **KC short-area passing** — favors KC offense (KC throws short 74% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: T.Kelce
- [moderate, z=+0.68] **KC pass protection** — favors KC offense (opponent generates pressure on 18.4% of dropbacks (average rush); vs a 63% pass team the QB efficiency drags and check-downs rise) | players: E.Johnson
- [mild, z=-0.42] **NE deep passing** — favors KC defense (NE throws deep 11.4% (league 10.9%); opponent allows 7.3% explosive passes — chunk plays capped) | players: M.Hollins
- [mild, z=-0.26] **NE pass game** — favors KC defense (NE passes 59% (balanced); opponent coverage allows +0.004 EPA/dropback (tight) — coverage edge blunts the volume) | players: M.Hollins, R.Stevenson
- [mild, z=+0.11] **NE short-area passing** — favors NE offense (NE throws short 71% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: R.Stevenson
Red-zone watch [KC]:
  - T.Kelce (-0.005 TD prob): KC throws 59% in the red zone; opponent allows TDs on 56% of RZ trips (league 58%)
  - J.Downs (-0.005 TD prob): KC throws 59% in the red zone; opponent allows TDs on 56% of RZ trips (league 58%)
  - E.Johnson (-0.014 TD prob): KC runs 39% at the goal line; E.Johnson owns the goal-line carries
Red-zone watch [NE]:
  - R.Stevenson (-0.012 TD prob): NE throws 53% in the red zone; opponent allows TDs on 54% of RZ trips (league 58%)
  - M.Hollins (-0.012 TD prob): NE throws 53% in the red zone; opponent allows TDs on 54% of RZ trips (league 58%)
  - R.Stevenson (-0.012 TD prob): NE runs 49% at the goal line; R.Stevenson owns the goal-line carries
_DNA reported separately; projections use MIE/EPF only (dna.blend_into_projections=false)_

Prop DNA — top set (QB x coach x team-DNA x defense-DNA x script):
- **KC QB: Patrick Mahomes** [mobile-creator]
  why: Patrick Mahomes QB (mobile-creator) vs NE coverage (+0.016 EPA/db, pressure 18%)
  TE **T.Kelce** [GREEN]: rec mean 7.2 vs 4.5 (fair_p 0.942); yds mean 83.3 vs 54.5 (fair_p 0.805)
    why: Patrick Mahomes targets TEs 27%; scheme dials 29%; NE allows +0.176 EPA on TE targets
  RB **K.Walker** [RED]: att mean 19.2 vs 13.5 (fair_p 0.907)
    why: K.Walker projects 19.2 carries (script 39% run); no goal-line role; NE run D allows -0.065 EPA/rush
  Defense grade: **NE 51/100** — NE grades 51/100 vs KC (pass-leaning offense): takeaways -1.1, pressure -1.1
- **NE QB: Tommy DeVito** [balanced] (REPLACEMENT PRIOR)
  why: Tommy DeVito QB (balanced) vs KC coverage (+0.004 EPA/db, pressure 24%)
  TE **H.Henry** [RED]: rec mean 4.5 vs 4.5 (fair_p 0.520)
    why: Tommy DeVito targets TEs 20%; scheme dials 19%; KC allows +0.214 EPA on TE targets
  RB **R.Stevenson** [RED]: att mean 14.5 vs 13.5 (fair_p 0.575); yds mean 65.3 vs 64.5 (fair_p 0.424)
    why: R.Stevenson projects 14.5 carries (script 40% run); has goal-line role; KC run D allows -0.025 EPA/rush
  Defense grade: **KC 58/100** — KC grades 58/100 vs NE (pass-leaning offense): pressure +1.4, red_zone +1.1
Top anytime-TD candidates:
- **T.Kelce** (KC rec_tds, fair_p 0.534): script coin-flip
- **K.Walker** (KC rush_tds, fair_p 0.414): script coin-flip
- **R.Stevenson** (NE rush_tds, fair_p 0.411) [🛡️#10]: goal-line back; script coin-flip
_Prop DNA reported separately; projections use MIE/EPF only (prop_dna.blend_into_projections=false)_

Inactives [NE]: out: Drake Maye, Caleb Lomu; questionable: Tommy DeVito, DeMario Douglas, TreVeyon Henderson. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)
Inactives [KC]: out: —; questionable: L'Jarius Sneed, Jaylon Moore, Jeffrey Bassa, Omarr Norman-Lott, Bryson Eason. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)

Props (lines are **reference lines**, not market lines):

| Player | Pos | Market | Line | Fair P(over) | Proj mean | Book | Flags | Opp Def |
|---|---|---|---|---|---|---|---|---|
| R.Stevenson | RB | rush_att | 13.5 | 0.575 | 14.5 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.575 (54-59% hit); mean/line 1.07; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 56.7% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| T.Kelce | TE | rec_tds | 0.5 | 0.534 | 0.8 | model-only (price-needed mode) | mean/line 1.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Walker | RB | rush_att | 13.5 | 0.907 | 19.2 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.42; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 79% >= 60%, +1.4 att re-allocated from capped RB2(s); concentration reliability: proj 85.4% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| T.Kelce | TE | receptions | 4.5 | 0.942 | 7.2 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.19; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 32.8% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| T.Kelce | TE | rec_yds | 54.5 | 0.805 | 83.3 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.13; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 32.8% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| R.Stevenson | RB | rush_yds | 64.5 | 0.424 | 65.3 | model-only (price-needed mode) | mean/line 1.01; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 56.7% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| T.DeVito | QB | pass_tds | 1.5 | 0.451 | 1.5 | model-only (price-needed mode) | mean/line 1.00; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| P.Mahomes | QB | pass_tds | 1.5 | 0.430 | 1.5 | model-only (price-needed mode) | mean/line 1.00 | — |
| K.Walker | RB | rush_tds | 0.5 | 0.414 | 0.5 | model-only (price-needed mode) | mean/line 1.00; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 79% >= 60%, +1.4 att re-allocated from capped RB2(s) | — |
| P.Mahomes | QB | pass_yds | 249.5 | 0.813 | 312.3 | model-only (price-needed mode) | GATE ALT-DOWN — R6 fair_p 0.813 >= 0.75 (bucket hits 53%, not 80%); mean/line 1.25 | — |
| R.Stevenson | RB | receptions | 4.5 | 0.867 | 5.9 | model-only (price-needed mode) | GATE ALT-DOWN — R6 fair_p 0.867 >= 0.75 (bucket hits 53%, not 80%); mean/line 1.05; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Stevenson | RB | rush_tds | 0.5 | 0.411 | 0.5 | model-only (price-needed mode) | GATE ALT-DOWN — R9 hard defense (🛡️) at fair_p 0.411 in 0.40-0.50 (15.9% hit); mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#10 |
| H.Henry | TE | receptions | 4.5 | 0.520 | 4.5 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.74 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.74; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| H.Henry | TE | rec_tds | 0.5 | 0.383 | 0.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.383 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#1 |
| K.Walker | RB | rush_yds | 64.5 | 0.398 | 62.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.398 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.97; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 79% >= 60%, +1.4 att re-allocated from capped RB2(s); concentration reliability: proj 85.4% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| M.Hollins | WR | receptions | 4.5 | 0.302 | 3.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.302 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.94; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| D.Douglas | WR | rec_yds | 54.5 | 0.289 | 43.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.289 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.89; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.DeVito | QB | pass_yds | 249.5 | 0.346 | 220.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.346 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.88; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| J.Downs | WR | receptions | 4.5 | 0.199 | 3.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.199 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.86; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Hollins | WR | rec_yds | 54.5 | 0.265 | 41.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.265 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.84; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Downs | WR | rec_yds | 54.5 | 0.263 | 41.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.263 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.84; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| R.Doubs | WR | rec_yds | 54.5 | 0.263 | 40.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.263 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.83; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| D.Douglas | WR | receptions | 4.5 | 0.098 | 3.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.098 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.77; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Rice | WR | receptions | 4.5 | 0.075 | 3.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.075 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.74; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| R.Stevenson | RB | rec_yds | 54.5 | 0.342 | 48.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.342 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.72; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Rice | WR | rec_yds | 54.5 | 0.197 | 34.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.197 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.71; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| R.Doubs | WR | receptions | 4.5 | 0.057 | 2.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.057 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.69; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| H.Henry | TE | rec_yds | 54.5 | 0.357 | 50.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.357 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.68; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| K.Walker | RB | receptions | 4.5 | 0.238 | 3.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.238 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.66; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Hollins | WR | rec_tds | 0.5 | 0.276 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.276 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#1 |
| C.Allen | WR | rec_tds | 0.5 | 0.242 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.242 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.Allen | WR | rec_yds | 54.5 | 0.113 | 23.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.113 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.47; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Walker | RB | rec_yds | 54.5 | 0.181 | 30.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.181 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.45; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| E.Johnson | RB | receptions | 4.5 | 0.000 | 2.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.44; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| R.Doubs | WR | rec_tds | 0.5 | 0.173 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.173 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#1 |
| E.Johnson | RB | rush_tds | 0.5 | 0.163 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.163 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 79% >= 60%, capped at 20% of team carries (5.8 -> 4.5 att) | — |
| D.Douglas | WR | rec_tds | 0.5 | 0.150 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.150 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#1 |
| J.Downs | WR | rec_tds | 0.5 | 0.148 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.148 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.Kiner | RB | rush_att | 13.5 | 0.001 | 5.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.001 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 21.2% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| C.Allen | WR | receptions | 4.5 | 0.000 | 1.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.37; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| E.Johnson | RB | rush_att | 13.5 | 0.000 | 4.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.33; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 79% >= 60%, capped at 20% of team carries (5.8 -> 4.5 att); concentration reliability: proj 20.1% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| C.Kiner | RB | rush_yds | 64.5 | 0.070 | 20.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.070 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.32; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 21.2% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| E.Johnson | RB | rec_yds | 54.5 | 0.096 | 19.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.096 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.29; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| E.Johnson | RB | rush_yds | 64.5 | 0.073 | 16.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.073 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.25; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 79% >= 60%, capped at 20% of team carries (5.8 -> 4.5 att); concentration reliability: proj 20.1% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| C.Kiner | RB | receptions | 4.5 | 0.000 | 1.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.23; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Rice | WR | rec_tds | 0.5 | 0.126 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.126 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.Kiner | RB | rush_tds | 0.5 | 0.091 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.091 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#10 |
| C.Kiner | RB | rec_yds | 54.5 | 0.042 | 8.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.042 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.12; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |

SSA slips:
- **NE @ KC** (joint fair p=0.600, fair 1.67): qualifies at >= **2.0 (100)**
  - R.Stevenson rush_att over 13.5 (fair p=0.575)
  - K.Walker rush_att over 13.5 (fair p=0.907)
  - Gate 1 flag: K.Walker rush_att over 13.5: clock-killing risk (market spread +10.5 via hardrockbet)
  - Gate 1 sourced to market spread +10.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 2.0 (100). Evaluate against your book at ticket time; books shade SGP prices for correlation.

## 🧪 Smackers Lab

_No Lab rows this window — no top-3 season leader or current streaker plays in this window's game(s). Closest on this slate: Pass yards #8 (P.Mahomes, 3,443 yds); Rush yards #8 (K.Walker, 991 yds); Rec yards #27 (T.Kelce, 773 yds)._

---
## Honest limitations

- **Script gate (feedback study, Dec 10, 2026):** the gate ran BEFORE form ranked legs — stale-team void, fair_p <0.30 floor, Q1-TD exclusion, wind on receptions. This slate: 0 stale-team rows voided, 35 stay-away, 4 alt-down, 1 alt-up, 24 de-shifted, 3 advisory (concentration-caution legs at fair_p >=0.75 kept at their carded line with a suggested step-down note — Fresh, Dec 11). Props are ranked by model-mean / book-line ratio first, fair_p second; fair_p is a ranker only, never a probability (the >=0.75 bucket hits 53%). Game script does NOT gate prop hit rates — it stays for slip correlation only.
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
