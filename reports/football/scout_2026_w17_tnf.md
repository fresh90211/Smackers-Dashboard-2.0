# Smackers Grid Iron — TNF lock

Season 2026, Week 17 | run 2026-12-31T23:21:37 | scope `tnf`

Thresholds: **priors (uncalibrated)**. Analysis only — no bets placed, no sportsbook touched.
Odds fetch: skipped: quota remaining 139 < required 150 (floor 150, ~8/game x 1 games)

## 🏈 Smackers Inside Info

_What the model has demonstrated it can project (Weeks 3–5 graded; records update as games finalize):_
- Rushing props: attempts 58/88 (65.9%) · yards 38/88 (43.2%)
- Mismatch moneyline leans (model ≥ 0.75): 10/12 (83.3%)
- Totals: mean error +2.13 pts, typical range ±12 (seed n=47)

_Bars: rushing at/above expected rate · leans ≥75% hit rate · totals within band. If a record slips below its bar it stays visible here — nothing is hidden._

### Totals — unbiased on average, noisy per game

- BAL @ CIN: projected total 40.0 (typical range 28.0-52.0)

## Soft-matchup targets (🎯) — scoring props vs bottom-10 defenses

None this slate — no carded scoring prop faces a bottom-10 defense.

_Opp Def is annotation only: it never changes fair_p, lights, or 🔥. Ranks are team-level and frozen as of this week; #10 vs #11 are near-identical defenses, hence the rank number._

## TNF — Thursday

### BAL @ CIN — Thursday 20:15 ET [LOCKED]

Model: **CIN +4.4** (p=0.63) | total **40.0** | 1H: CIN +2.4 / 20.8

MIE battles (delta, + favors CIN):
- pressure on QB: -0.065 (H +0.200 / A +0.265)
- pass EPA/dropback: +0.090 (H +0.013 / A -0.077)
- rush EPA/rush: +0.111 (H +0.011 / A -0.100)
- explosive pass rate: +0.041 (H +0.074 / A +0.033)
Defense tiers: CIN: porous/leaky/soft; BAL: ferocious/tight/neutral
Venue: Paycor Stadium (Cincinnati, OH)
- EPF: wind 2 mph forecast x 0.65 exposure = 1 eff (neutral)

Team DNA (scheme DNA: 2023-2025 pbp; personnel: trailing-4wk form):
- **CIN offense** [pass-heavy, conservative-4th, pass-happy-coach] — Zac Taylor / OC Dan Pitcher (Taylor McVay-tree shotgun spread)
  pass 66% | RZ pass 61% | top targets: J.Chase, T.Higgins, C.Brown
- **BAL offense** [run-heavy, conservative-4th, run-committed-coach] — Jesse Minter / OC Declan Doyle (defensive HC, first-time; first-time playcaller at OC)
  pass 51% | RZ pass 45% | top targets: Z.Flowers, J.Lane, M.Andrews
- **CIN defense** [neutral] — EPA/db allowed 0.101, EPA/rush allowed 0.046, RZ trip TD% allowed 64%
- **BAL defense** [neutral] — EPA/db allowed -0.032, EPA/rush allowed -0.081, RZ trip TD% allowed 51%
Script: **coin-flip** (garbage-time risk 0.23)
  expected pass rate: CIN 62% (lead 35% / neutral 47% / trail 18%)
  expected pass rate: BAL 55% (lead 18% / neutral 47% / trail 35%)
DNA edges (mechanism-first):
- [strong, z=+2.04] **BAL run game** — favors BAL offense (BAL runs 49% of the time (pass rate 0.513, run-heavy); opponent run D allows +0.046 EPA/rush (soft) — expect RB volume) | players: D.Henry
- [strong, z=-1.87] **CIN run game** — favors BAL defense (CIN runs 34% of the time (pass rate 0.656, pass-heavy); opponent run D allows -0.081 EPA/rush (stout) — RB volume capped) | players: S.Perine
- [moderate, z=+1.03] **BAL deep passing** — favors BAL offense (BAL throws deep 11.8% (league 10.9%); opponent allows 9.2% explosive passes — chunk-play window) | players: Z.Flowers
- [moderate, z=-0.79] **CIN deep passing** — favors BAL defense (CIN throws deep 8.8% (league 10.9%); opponent allows 8.1% explosive passes — chunk plays capped) | players: J.Chase
- [moderate, z=-0.66] **BAL pass game** — favors CIN defense (BAL passes 51% (run-heavy); opponent coverage allows +0.101 EPA/dropback (leaky) — passing game muted) | players: Z.Flowers, J.Cuevas
- [mild, z=+0.55] **CIN pass game** — favors CIN offense (CIN passes 66% (pass-heavy); opponent coverage allows -0.032 EPA/dropback (tight) — dropback volume offsets coverage) | players: J.Chase
- [mild, z=-0.28] **CIN game script** — favors BAL defense (anticipated script moves CIN to 62% pass (DNA 66%): leading script -> clock-killing run volume) | players: S.Perine
- [mild, z=+0.26] **BAL game script** — favors BAL offense (anticipated script moves BAL to 55% pass (DNA 51%): trailing script -> volume for pass-catchers) | players: Z.Flowers, D.Henry
Red-zone watch [CIN]:
  - J.Chase (-0.022 TD prob): CIN throws 61% in the red zone; opponent allows TDs on 51% of RZ trips (league 58%)
  - T.Higgins (-0.022 TD prob): CIN throws 61% in the red zone; opponent allows TDs on 51% of RZ trips (league 58%)
  - S.Perine (-0.028 TD prob): CIN runs 40% at the goal line; S.Perine owns the goal-line carries
Red-zone watch [BAL]:
  - J.Cuevas (+0.014 TD prob): BAL throws 45% in the red zone; opponent allows TDs on 64% of RZ trips (league 58%)
  - E.Sarratt (+0.014 TD prob): BAL throws 45% in the red zone; opponent allows TDs on 64% of RZ trips (league 58%)
  - D.Henry (+0.033 TD prob): BAL runs 58% at the goal line; D.Henry owns the goal-line carries
_DNA reported separately; projections use MIE/EPF only (dna.blend_into_projections=false)_

Prop DNA — top set (QB x coach x team-DNA x defense-DNA x script):
- **CIN QB: Joe Burrow** [balanced]
  why: Joe Burrow QB (balanced) vs BAL coverage (-0.032 EPA/db, pressure 22%)
  WR1 **J.Chase** (tgt share 34%): rec mean 6.2 vs 4.5 (fair_p 0.858); yds mean 67.9 vs 54.5 (fair_p 0.496)
    why: J.Chase target share 34%; BAL coverage allows -0.032 EPA/db
  Defense grade: **BAL 63/100** — BAL grades 63/100 vs CIN (pass-leaning offense): red_zone +1.6, run_d +1.4
- **BAL QB: Jacoby Brissett** [balanced] (REPLACEMENT PRIOR)
  why: Jacoby Brissett QB (balanced) vs CIN coverage (+0.101 EPA/db, pressure 21%)
  WR1 **Z.Flowers** (tgt share 26%): rec mean 5.0 vs 4.5 (fair_p 0.618); yds mean 68.0 vs 54.5 (fair_p 0.651)
    why: Z.Flowers target share 26%; CIN coverage allows +0.101 EPA/db
  WR2 **J.Lane** (tgt share 16%): rec mean 4.3 vs 4.5 (fair_p 0.443); yds mean 64.4 vs 54.5 (fair_p 0.588)
    why: J.Lane target share 16%; CIN coverage allows +0.101 EPA/db
  TE **M.Andrews** [YELLOW]: rec mean 4.9 vs 4.5 (fair_p 0.630)
    why: Jacoby Brissett targets TEs 20%; scheme dials 28%; CIN allows +0.361 EPA on TE targets
  Defense grade: **CIN 39/100** — CIN grades 39/100 vs BAL (balanced-leaning offense): run_d -1.6, red_zone -1.5
Top anytime-TD candidates:
- **J.Cuevas** (BAL rec_tds, fair_p 0.556): soft RZ defense (64% TD allowed); script coin-flip
- **J.Chase** (CIN rec_tds, fair_p 0.456): script coin-flip
- **T.Higgins** (CIN rec_tds, fair_p 0.408): script coin-flip
_Prop DNA reported separately; projections use MIE/EPF only (prop_dna.blend_into_projections=false)_

Inactives [BAL]: out: Ronnie Stanley, Marlon Humphrey, Chidobe Awuzie, Kyle Hamilton; questionable: —. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)
Inactives [CIN]: out: Dalton Risner, Daxton Hill, Swayze Bozeman, Cedric Johnson, Shemar Stewart; questionable: —. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)

Props (lines are **reference lines**, not market lines):

| Player | Pos | Market | Line | Fair P(over) | Proj mean | Book | Flags | Opp Def |
|---|---|---|---|---|---|---|---|---|
| J.Cuevas | TE | rec_tds | 0.5 | 0.556 | 0.8 | model-only (price-needed mode) | mean/line 1.60; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Chase | WR | receptions | 4.5 | 0.858 | 6.2 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.53; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 34.7% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 27.8% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| Z.Flowers | WR | rec_yds | 54.5 | 0.651 | 68.0 | model-only (price-needed mode) | mean/line 1.39; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 30.3% >= 28%, rec/rec_yds x0.95 | — |
| J.Chase | WR | rec_yds | 54.5 | 0.496 | 67.9 | model-only (price-needed mode) | mean/line 1.38; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 34.7% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 27.8% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Burrow | QB | pass_tds | 1.5 | 0.593 | 2.0 | model-only (price-needed mode) | mean/line 1.33 | — |
| J.Lane | WR | rec_yds | 54.5 | 0.588 | 64.4 | model-only (price-needed mode) | mean/line 1.31; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| Z.Flowers | WR | receptions | 4.5 | 0.618 | 5.0 | model-only (price-needed mode) | mean/line 1.23; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 30.3% >= 28%, rec/rec_yds x0.95 | — |
| J.Chase | WR | rec_tds | 0.5 | 0.456 | 0.6 | model-only (price-needed mode) | mean/line 1.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 34.7% >= 28%, rec/rec_yds x0.95 | — |
| J.Lane | WR | receptions | 4.5 | 0.443 | 4.3 | model-only (price-needed mode) | mean/line 1.06; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Brissett | QB | pass_yds | 249.5 | 0.559 | 258.7 | model-only (price-needed mode) | mean/line 1.04 | — |
| J.Brissett | QB | pass_tds | 1.5 | 0.441 | 1.5 | model-only (price-needed mode) | mean/line 1.00 | — |
| T.Higgins | WR | rec_tds | 0.5 | 0.408 | 0.5 | model-only (price-needed mode) | mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.Brown | RB | rush_yds | 64.5 | 0.405 | 62.7 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.97 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.97; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 45.0% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| M.Andrews | TE | receptions | 4.5 | 0.630 | 4.9 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.81 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.81; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Hill | RB | receptions | 4.5 | 0.498 | 4.4 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.78 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.78; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.Brown | RB | receptions | 4.5 | 0.462 | 4.3 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.76 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.76; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Cuevas | TE | receptions | 4.5 | 0.417 | 4.2 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.69 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.69; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Henry | RB | rush_att | 13.5 | 0.394 | 12.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.394 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.94; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 49.2% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| C.Brown | RB | rush_att | 13.5 | 0.350 | 12.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.350 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.91; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 45.0% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Burrow | QB | pass_yds | 249.5 | 0.347 | 218.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.347 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.88 | — |
| S.Perine | RB | rush_yds | 64.5 | 0.310 | 55.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.310 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.87; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 39.4% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| T.Higgins | WR | rec_yds | 54.5 | 0.260 | 39.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.260 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.81; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Henry | RB | rush_tds | 0.5 | 0.348 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.348 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| S.Perine | RB | rush_tds | 0.5 | 0.339 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.339 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Gesicki | TE | rec_tds | 0.5 | 0.335 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.335 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| Z.Flowers | WR | rec_tds | 0.5 | 0.325 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.325 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 30.3% >= 28%, rec/rec_yds x0.95 | — |
| S.Perine | RB | rush_att | 13.5 | 0.201 | 10.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.201 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 39.4% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Hill | RB | rush_yds | 64.5 | 0.275 | 50.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.275 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.78; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 35.8% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| T.Higgins | WR | receptions | 4.5 | 0.076 | 3.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.076 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.74; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Hill | RB | rush_att | 13.5 | 0.088 | 9.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.088 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.68; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 35.8% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| M.Andrews | TE | rec_yds | 54.5 | 0.339 | 48.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.339 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.65; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Henry | RB | rush_yds | 64.5 | 0.165 | 39.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.165 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.61; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 49.2% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| C.Brown | RB | rush_tds | 0.5 | 0.292 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.292 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Hill | RB | rush_tds | 0.5 | 0.279 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.279 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Cuevas | TE | rec_yds | 54.5 | 0.281 | 43.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.281 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.59; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Iosivas | WR | rec_yds | 54.5 | 0.160 | 27.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.160 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.56; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.Brown | RB | rec_yds | 54.5 | 0.211 | 36.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.211 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.54; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Iosivas | WR | receptions | 4.5 | 0.000 | 2.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.54; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Hill | RB | rec_yds | 54.5 | 0.200 | 35.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.200 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.52; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| S.Perine | RB | receptions | 4.5 | 0.000 | 2.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.41; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Lane | WR | rec_tds | 0.5 | 0.186 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.186 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| S.Perine | RB | rec_yds | 54.5 | 0.110 | 22.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.110 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.33; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Gesicki | TE | rec_yds | 54.5 | 0.114 | 23.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.114 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.32; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Gesicki | TE | receptions | 4.5 | 0.000 | 1.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.31; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Henry | RB | receptions | 4.5 | 0.000 | 1.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.23; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Andrews | TE | rec_tds | 0.5 | 0.138 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.138 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Iosivas | WR | rec_tds | 0.5 | 0.134 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.134 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Henry | RB | rec_yds | 54.5 | 0.065 | 12.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.065 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.19; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |

SSA slips:
- **BAL @ CIN** (joint fair p=0.549, fair 1.82): qualifies at >= **2.19 (119)**
  - J.Cuevas rec_tds over 0.5 (fair p=0.556)
  - J.Chase receptions over 4.5 (fair p=0.858)
  - Gate 1 flag: J.Chase receptions over 4.5: clock-killing risk (market spread +11.5 via hardrockbet)
  - Gate 1 sourced to market spread +11.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 2.19 (119). Evaluate against your book at ticket time; books shade SGP prices for correlation.
- **BAL @ CIN** (joint fair p=0.416, fair 2.4): qualifies at >= **2.88 (188)**
  - J.Cuevas rec_tds over 0.5 (fair p=0.556)
  - Z.Flowers rec_yds over 54.5 (fair p=0.651)
  - Gate 1 sourced to market spread +11.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 2.88 (188). Evaluate against your book at ticket time; books shade SGP prices for correlation.

## 🧪 Smackers Lab

_No Lab rows this window — no top-3 season leader or current streaker plays in this window's game(s). Closest on this slate: Pass yards #2 (J.Burrow, 4,133 yds); Rush yards #11 (D.Henry, 968 yds); Rec yards #4 (J.Chase, 1,327 yds)._

---
## Honest limitations

- **Script gate (feedback study, Dec 10, 2026):** the gate ran BEFORE form ranked legs — stale-team void, fair_p <0.30 floor, Q1-TD exclusion, wind on receptions. This slate: 0 stale-team rows voided, 31 stay-away, 5 alt-down, 0 alt-up, 24 de-shifted, 1 advisory (concentration-caution legs at fair_p >=0.75 kept at their carded line with a suggested step-down note — Fresh, Dec 11). Props are ranked by model-mean / book-line ratio first, fair_p second; fair_p is a ranker only, never a probability (the >=0.75 bucket hits 53%). Game script does NOT gate prop hit rates — it stays for slip correlation only.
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
