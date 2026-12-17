# Smackers Grid Iron — TNF lock

Season 2026, Week 15 | run 2026-12-17T20:53:35 | scope `tnf`

Thresholds: **priors (uncalibrated)**. Analysis only — no bets placed, no sportsbook touched.
Odds fetch: skipped by flag

## 🏈 Smackers Inside Info

_What the model has demonstrated it can project (Weeks 3–5 graded; records update as games finalize):_
- Rushing props: attempts 58/88 (65.9%) · yards 38/88 (43.2%)
- Mismatch moneyline leans (model ≥ 0.75): 10/12 (83.3%)
- Totals: mean error +2.13 pts, typical range ±12 (seed n=47)

_Bars: rushing at/above expected rate · leans ≥75% hit rate · totals within band. If a record slips below its bar it stays visible here — nothing is hidden._

### Rushing — the demonstrated edge

- **O.Hampton (LAC) rush attempts over 13.5** — fair_p 0.737 [GREEN] | SF @ LAC
- **C.McCaffrey (SF) rush attempts over 13.5** — fair_p 0.430 [YELLOW] | SF @ LAC
- **O.Hampton (LAC) rush yards over 64.5** — fair_p 0.443 [GREEN] | SF @ LAC

### Mismatch moneyline leans (model ≥ 0.75)

- **SF** over LAC — model p=0.81 | SF @ LAC

### Totals — unbiased on average, noisy per game

- SF @ LAC: projected total 57.2 (typical range 45.2-69.2)

## Soft-matchup targets (🎯) — scoring props vs bottom-10 defenses

- **K.Black** (SF) rush_tds over 0.5 — vs LAC 🎯#24 (fair_p 0.226, rush defense)
- **C.McCaffrey** (SF) rush_tds over 0.5 — vs LAC 🎯#24 (fair_p 0.215, rush defense)

_Opp Def is annotation only: it never changes fair_p, lights, or 🔥. Ranks are team-level and frozen as of this week; #10 vs #11 are near-identical defenses, hence the rank number._

## TNF — Thursday

### SF @ LAC — Thursday 20:15 ET [LOCKED]

Model: **SF +11.8** (p=0.19) | total **57.2** | 1H: LAC -6.5 / 29.8

🚨 MODEL INPUT FLAG [LAC]: pipeline QB D.Uiagalelei -> verified starter Justin Herbert; QB1 volume share applied

MIE battles (delta, + favors LAC):
- pressure on QB: +0.106 (H +0.266 / A +0.160)
- pass EPA/dropback: -0.295 (H +0.054 / A +0.349)
- rush EPA/rush: +0.012 (H +0.041 / A +0.030)
- explosive pass rate: -0.003 (H +0.067 / A +0.070)
Defense tiers: LAC: porous/leaky/neutral; SF: ferocious/tight/neutral
Venue: SoFi Stadium (Inglewood, CA)
- EPF: indoor (SoFi Stadium) — weather layer skipped

Team DNA (scheme DNA: 2023-2025 pbp; personnel: trailing-4wk form):
- **LAC offense** [balanced, conservative-4th] — Jim Harbaugh / OC Mike McDaniel (Harbaugh physical run-first; McDaniel motion/shanahan-tree)
  pass 60% | RZ pass 54% | top targets: L.McConkey, Q.Johnston, D.Njoku
- **SF offense** [balanced, conservative-4th] — Kyle Shanahan / OC Klay Kubiak (Shanahan-tree outside-zone + play-action; calls plays)
  pass 56% | RZ pass 49% | top targets: M.Evans, C.McCaffrey, G.Kittle
- **LAC defense** [neutral] — EPA/db allowed -0.007, EPA/rush allowed -0.046, RZ trip TD% allowed 49%
- **SF defense** [neutral] — EPA/db allowed 0.033, EPA/rush allowed 0.019, RZ trip TD% allowed 61%
Script: **SF-controlled** (garbage-time risk 0.37; GARBAGE-TIME FLAG)
  expected pass rate: LAC 66% (lead 8% / neutral 39% / trail 53%)
  expected pass rate: SF 52% (lead 53% / neutral 39% / trail 8%)
DNA edges (mechanism-first):
- [moderate, z=-1.09] **SF short-area passing** — favors LAC defense (SF throws short 66% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: G.Kittle
- [moderate, z=-0.76] **SF pass game** — favors LAC defense (SF passes 56% (balanced); opponent coverage allows -0.007 EPA/dropback (tight) — passing game muted) | players: M.Evans, G.Kittle
- [moderate, z=+0.71] **LAC pass protection** — favors LAC offense (opponent generates pressure on 18.2% of dropbacks (average rush); vs a 60% pass team the QB efficiency drags and check-downs rise) | players: O.Hampton
- [mild, z=-0.56] **LAC deep passing** — favors SF defense (LAC throws deep 11.8% (league 10.9%); opponent allows 6.9% explosive passes — chunk plays capped) | players: L.McConkey
- [mild, z=+0.46] **LAC game script** — favors LAC offense (anticipated script moves LAC to 66% pass (DNA 60%): trailing script -> volume for pass-catchers) | players: L.McConkey, O.Hampton
- [mild, z=-0.43] **SF deep passing** — favors LAC defense (SF throws deep 9.8% (league 10.9%); opponent allows 8.1% explosive passes — chunk plays capped) | players: M.Evans
- [mild, z=-0.38] **SF game script** — favors LAC defense (anticipated script moves SF to 52% pass (DNA 56%): leading script -> clock-killing run volume) | players: C.McCaffrey
- [mild, z=+0.24] **LAC pass game** — favors LAC offense (LAC passes 60% (balanced); opponent coverage allows +0.033 EPA/dropback (neutral) — dropback volume offsets coverage) | players: L.McConkey, D.Njoku
Red-zone watch [LAC]:
  - D.Njoku (+0.008 TD prob): LAC throws 54% in the red zone; opponent allows TDs on 61% of RZ trips (league 58%)
  - L.McConkey (+0.008 TD prob): LAC throws 54% in the red zone; opponent allows TDs on 61% of RZ trips (league 58%)
  - O.Hampton (+0.016 TD prob): LAC runs 53% at the goal line; O.Hampton owns the goal-line carries
Red-zone watch [SF]:
  - G.Kittle (-0.022 TD prob): SF throws 49% in the red zone; opponent allows TDs on 49% of RZ trips (league 58%)
  - C.McCaffrey (-0.022 TD prob): SF throws 49% in the red zone; opponent allows TDs on 49% of RZ trips (league 58%)
  - C.McCaffrey (-0.029 TD prob): SF runs 56% at the goal line; C.McCaffrey owns the goal-line carries
_DNA reported separately; projections use MIE/EPF only (dna.blend_into_projections=false)_

Prop DNA — top set (QB x coach x team-DNA x defense-DNA x script):
- **LAC QB: Justin Herbert** [mobile-creator]
  why: Justin Herbert QB (mobile-creator) vs SF coverage (+0.033 EPA/db, pressure 18%)
  WR1 **L.McConkey** (tgt share 25%): rec mean 4.9 vs 4.5 (fair_p 0.620); yds mean 62.2 vs 54.5 (fair_p 0.533)
    why: L.McConkey target share 25%; SF coverage allows +0.033 EPA/db
  RB **O.Hampton** [GREEN]: att mean 16.1 vs 13.5 (fair_p 0.737); yds mean 64.8 vs 64.5 (fair_p 0.443)
    why: O.Hampton projects 16.1 carries (script 34% run); has goal-line role; SF run D allows +0.019 EPA/rush
  Defense grade: **SF 43/100** — SF grades 43/100 vs LAC (pass-leaning offense): pressure -1.2, run_d -0.9
- **SF QB: Brock Purdy** [balanced] (REPLACEMENT PRIOR)
  why: Brock Purdy QB (balanced) vs LAC coverage (-0.007 EPA/db, pressure 21%)
  WR1 **D.Samuel** (tgt share 0%): rec mean 4.5 vs 4.5 (fair_p 0.505); yds mean 62.6 vs 54.5 (fair_p 0.524)
    why: D.Samuel target share 0%; LAC coverage allows -0.007 EPA/db
  RB **C.McCaffrey** [YELLOW]: att mean 13.1 vs 13.5 (fair_p 0.430)
    why: C.McCaffrey projects 13.1 carries (script 48% run); has goal-line role; LAC run D allows -0.046 EPA/rush
  Defense grade: **LAC 59/100** — LAC grades 59/100 vs SF (balanced-leaning offense): red_zone +2.1, coverage +0.7
Top anytime-TD candidates:
- **G.Kittle** (SF rec_tds, fair_p 0.633): script SF-controlled
- **L.McConkey** (LAC rec_tds, fair_p 0.422): soft RZ defense (61% TD allowed); script SF-controlled
- **O.Hampton** (LAC rush_tds, fair_p 0.417) [🛡️#3]: goal-line back; soft RZ defense (61% TD allowed); script SF-controlled
_Prop DNA reported separately; projections use MIE/EPF only (prop_dna.blend_into_projections=false)_


Props (lines are **reference lines**, not market lines):

| Player | Pos | Market | Line | Fair P(over) | Proj mean | Book | Flags | Opp Def |
|---|---|---|---|---|---|---|---|---|
| O.Hampton | RB | rush_att | 13.5 | 0.737 | 16.1 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.737 (54-59% hit); mean/line 1.19; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 64% >= 60%, +0.5 att re-allocated from capped RB2(s); concentration reliability: proj 66.0% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| G.Kittle | TE | rec_tds | 0.5 | 0.633 | 1.0 | model-only (price-needed mode) | mean/line 2.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Herbert | QB | pass_tds | 1.5 | 0.669 | 2.3 | model-only (price-needed mode) | mean/line 1.53 | — |
| B.Purdy | QB | pass_tds | 1.5 | 0.636 | 2.2 | model-only (price-needed mode) | mean/line 1.47 | — |
| D.Samuel | WR | rec_yds | 54.5 | 0.524 | 62.6 | model-only (price-needed mode) | mean/line 1.28; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| L.McConkey | WR | rec_yds | 54.5 | 0.533 | 62.2 | model-only (price-needed mode) | mean/line 1.27; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 28.2% >= 28%, rec/rec_yds x0.95 | — |
| L.McConkey | WR | receptions | 4.5 | 0.620 | 4.9 | model-only (price-needed mode) | mean/line 1.21; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 28.2% >= 28%, rec/rec_yds x0.95 | — |
| D.Samuel | WR | receptions | 4.5 | 0.505 | 4.5 | model-only (price-needed mode) | mean/line 1.11; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| O.Hampton | RB | rush_yds | 64.5 | 0.443 | 64.8 | model-only (price-needed mode) | mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 64% >= 60%, +0.5 att re-allocated from capped RB2(s); concentration reliability: proj 66.0% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| L.McConkey | WR | rec_tds | 0.5 | 0.422 | 0.5 | model-only (price-needed mode) | mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 28.2% >= 28%, rec/rec_yds x0.95 | — |
| B.Purdy | QB | pass_yds | 249.5 | 0.820 | 299.8 | model-only (price-needed mode) | GATE ALT-DOWN — R6 fair_p 0.820 >= 0.75 (bucket hits 53%, not 80%); mean/line 1.20 | — |
| O.Hampton | RB | rush_tds | 0.5 | 0.417 | 0.5 | model-only (price-needed mode) | GATE ALT-DOWN — R9 hard defense (🛡️) at fair_p 0.417 in 0.40-0.50 (15.9% hit); mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 64% >= 60%, +0.5 att re-allocated from capped RB2(s) | 🛡️#3 |
| C.McCaffrey | RB | rush_att | 13.5 | 0.430 | 13.1 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.97 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.97; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 51.0% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Herbert | QB | pass_yds | 249.5 | 0.421 | 236.0 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.95 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.95 | — |
| C.McCaffrey | RB | receptions | 4.5 | 0.640 | 4.9 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.87 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.87; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| G.Kittle | TE | rec_yds | 54.5 | 0.445 | 55.5 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.75 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.75; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| Q.Johnston | WR | rec_yds | 54.5 | 0.384 | 57.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.384 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 1.17; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.McCaffrey | RB | rush_yds | 64.5 | 0.359 | 58.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.359 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.91; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 51.0% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| M.Evans | WR | rec_yds | 54.5 | 0.278 | 42.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.278 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.87; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Allen | WR | rec_yds | 54.5 | 0.265 | 41.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.265 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.84; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| Q.Johnston | WR | receptions | 4.5 | 0.170 | 3.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.170 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.81; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| Q.Johnston | WR | rec_tds | 0.5 | 0.326 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.326 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.Harris | WR | receptions | 4.5 | 0.107 | 3.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.107 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.79; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.Harris | WR | rec_yds | 54.5 | 0.201 | 35.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.201 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.72; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Allen | WR | receptions | 4.5 | 0.000 | 2.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.72; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| G.Kittle | TE | receptions | 4.5 | 0.383 | 4.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.383 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.67; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Vidal | RB | receptions | 4.5 | 0.228 | 3.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.228 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.66; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Njoku | TE | receptions | 4.5 | 0.329 | 3.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.329 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.64; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.McCaffrey | RB | rec_yds | 54.5 | 0.285 | 43.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.285 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.64; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Evans | WR | receptions | 4.5 | 0.040 | 2.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.040 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.64; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Allen | WR | rec_tds | 0.5 | 0.228 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.228 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Black | RB | rush_tds | 0.5 | 0.226 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.226 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#24 |
| D.Njoku | TE | rec_yds | 54.5 | 0.218 | 37.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.218 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.51; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Vidal | RB | rec_yds | 54.5 | 0.189 | 31.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.189 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.47; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.McCaffrey | RB | rush_tds | 0.5 | 0.215 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.215 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#24 |
| D.Samuel | WR | rec_tds | 0.5 | 0.186 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.186 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Evans | WR | rec_tds | 0.5 | 0.169 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.169 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Njoku | TE | rec_tds | 0.5 | 0.152 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.152 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.Harris | WR | rec_tds | 0.5 | 0.142 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.142 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Black | RB | rush_yds | 64.5 | 0.081 | 23.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.081 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.37; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Vidal | RB | rush_att | 13.5 | 0.000 | 4.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.36; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 64% >= 60%, capped at 20% of team carries (5.4 -> 4.9 att); concentration reliability: proj 20.1% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| K.Black | RB | rush_att | 13.5 | 0.000 | 4.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.36; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Vidal | RB | rush_yds | 64.5 | 0.083 | 21.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.083 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.33; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 64% >= 60%, capped at 20% of team carries (5.4 -> 4.9 att); concentration reliability: proj 20.1% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| K.Vidal | RB | rush_tds | 0.5 | 0.097 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.097 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 64% >= 60%, capped at 20% of team carries (5.4 -> 4.9 att) | 🛡️#3 |
| O.Hampton | RB | rec_yds | 54.5 | 0.051 | 9.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.051 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.15; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| O.Hampton | RB | receptions | 4.5 | 0.000 | 0.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.14; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Black | RB | receptions | 4.5 | 0.000 | 0.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.12; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Black | RB | rec_yds | 54.5 | 0.036 | 7.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.036 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.10; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |

SSA slips:
- **SF @ LAC** (joint fair p=0.536, fair 1.86): qualifies at >= **2.24 (124)**
  - O.Hampton rush_att over 13.5 (fair p=0.737)
  - G.Kittle rec_tds over 0.5 (fair p=0.633)
  - Gate 1 sourced to market spread -10.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 2.24 (124). Evaluate against your book at ticket time; books shade SGP prices for correlation.

## 🧪 Smackers Lab

_No Lab rows this window — no top-3 season leader or current streaker plays in this window's game(s). Closest on this slate: Pass yards #9 (B.Purdy, 3,153 yds); Rush yards #13 (C.McCaffrey, 787 yds); Rec yards #26 (G.Kittle, 724 yds)._

---
## Honest limitations

- **Script gate (feedback study, Dec 10, 2026):** the gate ran BEFORE form ranked legs — stale-team void, fair_p <0.30 floor, Q1-TD exclusion, wind on receptions. This slate: 0 stale-team rows voided, 32 stay-away, 6 alt-down, 1 alt-up, 24 de-shifted, 0 advisory (concentration-caution legs at fair_p >=0.75 kept at their carded line with a suggested step-down note — Fresh, Dec 11). Props are ranked by model-mean / book-line ratio first, fair_p second; fair_p is a ranker only, never a probability (the >=0.75 bucket hits 53%). Game script does NOT gate prop hit rates — it stays for slip correlation only.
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
