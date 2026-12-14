# Smackers Grid Iron — MNF lock

Season 2026, Week 14 | run 2026-12-14T23:21:18 | scope `mnf`

Thresholds: **priors (uncalibrated)**. Analysis only — no bets placed, no sportsbook touched.
Odds fetch: skipped: quota remaining 139 < required 150 (floor 150, ~8/game x 1 games)

## 🏈 Smackers Inside Info

_What the model has demonstrated it can project (Weeks 3–5 graded; records update as games finalize):_
- Rushing props: attempts 58/88 (65.9%) · yards 38/88 (43.2%)
- Mismatch moneyline leans (model ≥ 0.75): 10/12 (83.3%)
- Totals: mean error +2.13 pts, typical range ±12 (seed n=47)

_Bars: rushing at/above expected rate · leans ≥75% hit rate · totals within band. If a record slips below its bar it stays visible here — nothing is hidden._

### Rushing — the demonstrated edge

- **B.Tuten (JAX) rush attempts over 13.5** — fair_p 0.940 [YELLOW] | PIT @ JAX
- **J.Warren (PIT) rush attempts over 13.5** — fair_p 0.765 [YELLOW] | PIT @ JAX
- **B.Tuten (JAX) rush yards over 64.5** — fair_p 0.602 [YELLOW] | PIT @ JAX

### Totals — unbiased on average, noisy per game

- PIT @ JAX: projected total 31.6 (typical range 19.6-43.6)

## Soft-matchup targets (🎯) — scoring props vs bottom-10 defenses

None this slate — no carded scoring prop faces a bottom-10 defense.

_Opp Def is annotation only: it never changes fair_p, lights, or 🔥. Ranks are team-level and frozen as of this week; #10 vs #11 are near-identical defenses, hence the rank number._

## MNF — Monday night

### PIT @ JAX — Monday 20:15 ET [LOCKED]

Model: **PIT +3.1** (p=0.41) | total **31.6** | 1H: JAX -1.7 / 16.4

🚨 MODEL INPUT FLAG [PIT]: pipeline QB A.Rodgers -> verified starter Mason Rudolph; QB1 volume share applied

MIE battles (delta, + favors JAX):
- pressure on QB: +0.026 (H +0.149 / A +0.123)
- pass EPA/dropback: -0.287 (H -0.125 / A +0.162)
- rush EPA/rush: +0.245 (H +0.057 / A -0.187)
- explosive pass rate: +0.003 (H +0.055 / A +0.052)
Defense tiers: JAX: porous/neutral/stout; PIT: porous/lockdown/stout
Venue: EverBank Stadium (Jacksonville, FL)
- EPF: wind 5 mph forecast x 0.65 exposure = 3 eff (neutral)
- EPF: rain likely (p=80%) — run-lean shift, catch-rate dip

Team DNA (scheme DNA: 2023-2025 pbp; personnel: trailing-4wk form):
- **JAX offense** [balanced] — Liam Coen / OC Grant Udinski (Coen McVay-tree play-action)
  pass 60% | RZ pass 51% | top targets: J.Meyers, J.Cameron
- **PIT offense** [balanced, up-tempo, conservative-4th] — Mike McCarthy / OC Brian Angelichio (McCarthy west-coast; first year PIT)
  pass 56% | RZ pass 48% | top targets: D.Metcalf, G.Bernard, P.Freiermuth
- **JAX defense** [neutral] — EPA/db allowed 0.031, EPA/rush allowed 0.006, RZ trip TD% allowed 60%
- **PIT defense** [neutral] — EPA/db allowed 0.017, EPA/rush allowed -0.02, RZ trip TD% allowed 54%
Script: **coin-flip** (garbage-time risk 0.22)
  expected pass rate: JAX 62% (lead 20% / neutral 48% / trail 32%)
  expected pass rate: PIT 55% (lead 32% / neutral 48% / trail 20%)
DNA edges (mechanism-first):
- [moderate, z=+0.81] **PIT pass protection** — favors PIT offense (opponent generates pressure on 17.6% of dropbacks (average rush); vs a 56% pass team the QB efficiency drags and check-downs rise) | players: J.Warren
- [moderate, z=-0.80] **JAX short-area passing** — favors PIT defense (JAX throws short 67% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: J.Meyers
- [moderate, z=+0.75] **PIT short-area passing** — favors PIT offense (PIT throws short 73% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: P.Freiermuth
- [moderate, z=+0.69] **PIT run game** — favors PIT offense (PIT runs 44% of the time (pass rate 0.565, balanced); opponent run D allows +0.006 EPA/rush (soft) — expect RB volume) | players: J.Warren, M.Rudolph
- [mild, z=+0.59] **JAX deep passing** — favors JAX offense (JAX throws deep 11.9% (league 10.9%); opponent allows 8.5% explosive passes — chunk-play window) | players: J.Meyers
- [mild, z=-0.42] **PIT pass game** — favors JAX defense (PIT passes 56% (balanced); opponent coverage allows +0.031 EPA/dropback (neutral) — passing game muted) | players: D.Metcalf, P.Freiermuth
- [mild, z=-0.35] **JAX pass protection** — favors PIT defense (opponent generates pressure on 22.3% of dropbacks (average rush); vs a 60% pass team the QB efficiency drags and check-downs rise) | players: B.Tuten
- [mild, z=-0.19] **JAX run game** — favors PIT defense (JAX runs 40% of the time (pass rate 0.599, balanced); opponent run D allows -0.020 EPA/rush (neutral) — neutral run outlook) | players: B.Tuten
Red-zone watch [JAX]:
  - J.Meyers (-0.011 TD prob): JAX throws 51% in the red zone; opponent allows TDs on 54% of RZ trips (league 58%)
  - B.Tuten (-0.011 TD prob): JAX runs 50% at the goal line; B.Tuten owns the goal-line carries
Red-zone watch [PIT]:
  - P.Freiermuth (+0.005 TD prob): PIT throws 48% in the red zone; opponent allows TDs on 60% of RZ trips (league 58%)
  - G.Bernard (+0.005 TD prob): PIT throws 48% in the red zone; opponent allows TDs on 60% of RZ trips (league 58%)
  - M.Rudolph (+0.012 TD prob): PIT runs 57% at the goal line; M.Rudolph owns the goal-line carries
_DNA reported separately; projections use MIE/EPF only (dna.blend_into_projections=false)_

Prop DNA — top set (QB x coach x team-DNA x defense-DNA x script):
- **JAX QB: Trevor Lawrence** [deep-ball-hunter]
  why: Trevor Lawrence QB (deep-ball-hunter) vs PIT coverage (+0.017 EPA/db, pressure 22%)
  WR1 **J.Meyers** (tgt share 25%): rec mean 7.1 vs 4.5 (fair_p 0.924); yds mean 86.0 vs 54.5 (fair_p 0.807)
    why: J.Meyers target share 25%; PIT coverage allows +0.017 EPA/db
  RB **B.Tuten** [YELLOW]: att mean 20.3 vs 13.5 (fair_p 0.940); yds mean 92.8 vs 64.5 (fair_p 0.602)
    why: B.Tuten projects 20.3 carries (script 38% run); has goal-line role; PIT run D allows -0.020 EPA/rush
  Defense grade: **PIT 56/100** — PIT grades 56/100 vs JAX (pass-leaning offense): takeaways +1.7, red_zone +1.0
- **PIT QB: Mason Rudolph** [balanced] (REPLACEMENT PRIOR)
  why: Mason Rudolph QB (balanced) vs JAX coverage (+0.031 EPA/db, pressure 18%)
  RB **J.Warren** [YELLOW]: att mean 16.5 vs 13.5 (fair_p 0.765)
    why: J.Warren projects 16.5 carries (script 46% run); no goal-line role; JAX run D allows +0.006 EPA/rush
  Defense grade: **JAX 44/100** — JAX grades 44/100 vs PIT (balanced-leaning offense): pressure -1.4, run_d -0.6
Top anytime-TD candidates:
- **B.Tuten** (JAX rush_tds, fair_p 0.458) [🛡️#3]: goal-line back; script coin-flip
- **P.Freiermuth** (PIT rec_tds, fair_p 0.438): soft RZ defense (60% TD allowed); script coin-flip
_Prop DNA reported separately; projections use MIE/EPF only (prop_dna.blend_into_projections=false)_

Inactives [PIT]: out: Brandin Echols, Jack Sawyer, Donte Kent; questionable: Rico Dowdle. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)
Inactives [JAX]: out: Parker Washington; questionable: Bhayshul Tuten. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)

Props (lines are **reference lines**, not market lines):

| Player | Pos | Market | Line | Fair P(over) | Proj mean | Book | Flags | Opp Def |
|---|---|---|---|---|---|---|---|---|
| B.Tuten | RB | rush_yds | 64.5 | 0.602 | 92.8 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.602 (54-59% hit); mean/line 1.44; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); RB2 share cap (W10 TNF prior, n=1): lead share 70% >= 60%, +5.0 att re-allocated from capped RB2(s); concentration reliability: proj 93.0% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Meyers | WR | receptions | 4.5 | 0.924 | 7.1 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.75; PROJECTED next-man-up: +22% targets share (inactive: P.Washington); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 30.1% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 34.8% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Meyers | WR | rec_yds | 54.5 | 0.807 | 86.0 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.75; PROJECTED next-man-up: +22% targets share (inactive: P.Washington); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 30.1% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 34.8% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| B.Tuten | RB | rush_att | 13.5 | 0.940 | 20.3 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.50; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); RB2 share cap (W10 TNF prior, n=1): lead share 70% >= 60%, +5.0 att re-allocated from capped RB2(s); concentration reliability: proj 93.0% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Warren | RB | rush_att | 13.5 | 0.765 | 16.5 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.22; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 58.6% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| M.Rudolph | QB | pass_tds | 1.5 | 0.546 | 1.8 | model-only (price-needed mode) | mean/line 1.20 | — |
| P.Freiermuth | TE | rec_tds | 0.5 | 0.438 | 0.6 | model-only (price-needed mode) | mean/line 1.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Rudolph | QB | pass_yds | 249.5 | 0.881 | 416.1 | model-only (price-needed mode) | GATE ALT-DOWN — R6 fair_p 0.881 >= 0.75 (bucket hits 53%, not 80%); mean/line 1.67 | — |
| B.Tuten | RB | rush_tds | 0.5 | 0.458 | 0.6 | model-only (price-needed mode) | GATE ALT-DOWN — R9 hard defense (🛡️) at fair_p 0.458 in 0.40-0.50 (15.9% hit); mean/line 1.20; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); RB2 share cap (W10 TNF prior, n=1): lead share 70% >= 60%, +5.0 att re-allocated from capped RB2(s) | 🛡️#3 |
| T.Lawrence | QB | pass_yds | 249.5 | 0.408 | 223.3 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.89 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.89; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| M.Hurleman | WR | rec_yds | 54.5 | 0.307 | 45.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.307 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.93; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Metcalf | WR | rec_yds | 54.5 | 0.275 | 42.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.275 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.87; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Metcalf | WR | rec_tds | 0.5 | 0.302 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.302 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Metcalf | WR | receptions | 4.5 | 0.125 | 3.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.125 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.77; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Cameron | WR | receptions | 4.5 | 0.123 | 3.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.123 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.77; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Cameron | WR | rec_yds | 54.5 | 0.231 | 36.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.231 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.74; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| M.Hurleman | WR | receptions | 4.5 | 0.082 | 3.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.082 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.74; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.Lawrence | QB | pass_tds | 1.5 | 0.298 | 1.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.298 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.73; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| J.Warren | RB | rush_yds | 64.5 | 0.215 | 46.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.215 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.71; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 58.6% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| P.Freiermuth | TE | receptions | 4.5 | 0.350 | 4.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.350 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.66; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Meyers | WR | rec_tds | 0.5 | 0.289 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.289 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; PROJECTED next-man-up: +22% targets share (inactive: P.Washington); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 30.1% >= 28%, rec/rec_yds x0.95 | 🛡️#5 |
| M.Hurleman | WR | rec_tds | 0.5 | 0.270 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.270 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| B.Strange | TE | rec_tds | 0.5 | 0.264 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.264 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#5 |
| J.Warren | RB | rush_tds | 0.5 | 0.236 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.236 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#6 |
| G.Bernard | WR | rec_yds | 54.5 | 0.155 | 29.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.155 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| B.Strange | TE | receptions | 4.5 | 0.197 | 3.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.197 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.59; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| P.Freiermuth | TE | rec_yds | 54.5 | 0.225 | 38.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.225 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.52; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| B.Tuten | RB | receptions | 4.5 | 0.000 | 2.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.52; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Warren | RB | receptions | 4.5 | 0.000 | 2.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.52; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| B.Strange | TE | rec_yds | 54.5 | 0.231 | 36.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.231 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.49; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| G.Bernard | WR | receptions | 4.5 | 0.000 | 2.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.49; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| R.Dowdle | RB | rush_att | 13.5 | 0.002 | 5.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.002 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.44; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 20.9% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| B.Tuten | RB | rec_yds | 54.5 | 0.167 | 28.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.167 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.41; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| A.Abdullah | RB | receptions | 4.5 | 0.000 | 2.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.41; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Dowdle | RB | receptions | 4.5 | 0.000 | 2.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.41; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Cameron | WR | rec_tds | 0.5 | 0.170 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.170 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#5 |
| Bri.Thomas | WR | rec_tds | 0.5 | 0.148 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.148 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#5 |
| J.Warren | RB | rec_yds | 54.5 | 0.140 | 27.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.140 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| R.Dowdle | RB | rush_yds | 64.5 | 0.082 | 21.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.082 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.34; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 20.9% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| A.Abdullah | RB | rush_yds | 64.5 | 0.024 | 21.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.024 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.34; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); RB2 share cap (W10 TNF prior, n=1): lead share 70% >= 60%, capped at 20% of team carries (9.3 -> 4.3 att) | — |
| A.Abdullah | RB | rush_att | 13.5 | 0.000 | 4.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.33; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); RB2 share cap (W10 TNF prior, n=1): lead share 70% >= 60%, capped at 20% of team carries (9.3 -> 4.3 att) | — |
| Bri.Thomas | WR | receptions | 4.5 | 0.000 | 1.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.30; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Dowdle | RB | rec_yds | 54.5 | 0.089 | 18.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.089 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.27; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| Bri.Thomas | WR | rec_yds | 54.5 | 0.071 | 13.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.071 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.27; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| A.Abdullah | RB | rec_yds | 54.5 | 0.092 | 17.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.092 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.26; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Dowdle | RB | rush_tds | 0.5 | 0.093 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.093 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#6 |
| G.Bernard | WR | rec_tds | 0.5 | 0.092 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.092 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Abdullah | RB | rush_tds | 0.5 | 0.091 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.091 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); RB2 share cap (W10 TNF prior, n=1): lead share 70% >= 60%, capped at 20% of team carries (9.3 -> 4.3 att) | 🛡️#3 |

SSA slips:
- **PIT @ JAX** (joint fair p=0.445, fair 2.25): qualifies at >= **2.7 (170)**
  - B.Tuten rush_yds over 64.5 (fair p=0.602)
  - J.Meyers receptions over 4.5 (fair p=0.924)
  - Gate 1 sourced to market spread +6.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 2.7 (170). Evaluate against your book at ticket time; books shade SGP prices for correlation.

## 🧪 Smackers Lab

_No Lab rows this window — no top-3 season leader or current streaker plays in this window's game(s). Closest on this slate: Pass yards #11 (T.Lawrence, 2,992 yds); Rush yards #11 (J.Warren, 856 yds); Rec yards #23 (P.Washington, 748 yds)._

---
## Honest limitations

- **Script gate (feedback study, Dec 10, 2026):** the gate ran BEFORE form ranked legs — stale-team void, fair_p <0.30 floor, Q1-TD exclusion, wind on receptions. This slate: 0 stale-team rows voided, 38 stay-away, 3 alt-down, 1 alt-up, 24 de-shifted, 4 advisory (concentration-caution legs at fair_p >=0.75 kept at their carded line with a suggested step-down note — Fresh, Dec 11). Props are ranked by model-mean / book-line ratio first, fair_p second; fair_p is a ranker only, never a probability (the >=0.75 bucket hits 53%). Game script does NOT gate prop hit rates — it stays for slip correlation only.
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
