# Smackers Grid Iron — SNF lock

Season 2026, Week 15 | run 2026-12-20T02:00:02 | scope `snf`

Thresholds: **priors (uncalibrated)**. Analysis only — no bets placed, no sportsbook touched.
Odds fetch: skipped: quota remaining 139 < required 150 (floor 150, ~8/game x 1 games)

## 🏈 Smackers Inside Info

_What the model has demonstrated it can project (Weeks 3–5 graded; records update as games finalize):_
- Rushing props: attempts 58/88 (65.9%) · yards 38/88 (43.2%)
- Mismatch moneyline leans (model ≥ 0.75): 10/12 (83.3%)
- Totals: mean error +2.13 pts, typical range ±12 (seed n=47)

_Bars: rushing at/above expected rate · leans ≥75% hit rate · totals within band. If a record slips below its bar it stays visible here — nothing is hidden._

### Rushing — the demonstrated edge

- **J.Gibbs (DET) rush attempts over 13.5** — fair_p 1.000 [YELLOW] | DET @ MIN
- **J.Gibbs (DET) rush yards over 64.5** — fair_p 0.858 [YELLOW] | DET @ MIN

### Totals — unbiased on average, noisy per game

- DET @ MIN: projected total 45.2 (typical range 33.2-57.2)

## Soft-matchup targets (🎯) — scoring props vs bottom-10 defenses

- **J.Jefferson** (MIN) rec_tds over 0.5 — vs DET 🎯#23 (fair_p 0.358, pass defense)
- **T.Hockenson** (MIN) rec_tds over 0.5 — vs DET 🎯#23 (fair_p 0.328, pass defense)
- **J.Addison** (MIN) rec_tds over 0.5 — vs DET 🎯#23 (fair_p 0.156, pass defense)
- **T.Felton** (MIN) rec_tds over 0.5 — vs DET 🎯#23 (fair_p 0.118, pass defense)

_Opp Def is annotation only: it never changes fair_p, lights, or 🔥. Ranks are team-level and frozen as of this week; #10 vs #11 are near-identical defenses, hence the rank number._

## SNF — Sunday night

### DET @ MIN — Sunday 20:20 ET [LOCKED]

Model: **DET +0.2** (p=0.49) | total **45.2** | 1H: MIN -0.1 / 23.5

MIE battles (delta, + favors MIN):
- pressure on QB: +0.039 (H +0.217 / A +0.178)
- pass EPA/dropback: -0.089 (H +0.012 / A +0.101)
- rush EPA/rush: -0.052 (H -0.042 / A +0.010)
- explosive pass rate: +0.019 (H +0.062 / A +0.042)
Defense tiers: MIN: disruptive/lockdown/neutral; DET: porous/neutral/soft
Venue: U.S. Bank Stadium (Minneapolis, MN)
- EPF: indoor (U.S. Bank Stadium) — weather layer skipped

Team DNA (scheme DNA: 2023-2025 pbp; personnel: trailing-4wk form):
- **MIN offense** [balanced, pass-happy-coach] — Kevin O'Connell / OC Wes Phillips (O'Connell McVay-tree play-action)
  pass 61% | RZ pass 63% | top targets: J.Jefferson, T.Hockenson, T.Felton
- **DET offense** [balanced, aggressive-4th] — Dan Campbell / OC Drew Petzing (Campbell physical run-first; aggressive 4th downs)
  pass 57% | RZ pass 49% | top targets: A.St. Brown, J.Williams, S.LaPorta
- **MIN defense** [neutral] — EPA/db allowed -0.042, EPA/rush allowed -0.088, RZ trip TD% allowed 53%
- **DET defense** [neutral] — EPA/db allowed 0.026, EPA/rush allowed -0.038, RZ trip TD% allowed 60%
Script: **coin-flip** (garbage-time risk 0.21)
  expected pass rate: MIN 62% (lead 25% / neutral 49% / trail 26%)
  expected pass rate: DET 58% (lead 26% / neutral 49% / trail 25%)
DNA edges (mechanism-first):
- [strong, z=-1.90] **DET deep passing** — favors MIN defense (DET throws deep 7.6% (league 10.9%); opponent allows 7.1% explosive passes — chunk plays capped) | players: A.St. Brown
- [strong, z=+1.41] **MIN deep passing** — favors MIN offense (MIN throws deep 11.1% (league 10.9%); opponent allows 10.1% explosive passes — chunk-play window) | players: J.Jefferson
- [moderate, z=-0.98] **DET pass game** — favors MIN defense (DET passes 57% (balanced); opponent coverage allows -0.042 EPA/dropback (tight) — passing game muted) | players: A.St. Brown
- [moderate, z=-0.64] **MIN run game** — favors DET defense (MIN runs 39% of the time (pass rate 0.613, balanced); opponent run D allows -0.038 EPA/rush (neutral) — RB volume capped) | players: J.Mason
- [mild, z=-0.52] **DET run game** — favors MIN defense (DET runs 43% of the time (pass rate 0.571, balanced); opponent run D allows -0.088 EPA/rush (stout) — RB volume capped) | players: J.Gibbs
- [mild, z=-0.46] **DET pass protection** — favors MIN defense (opponent generates pressure on 22.8% of dropbacks (average rush); vs a 57% pass team the QB efficiency drags and check-downs rise) | players: J.Gibbs
- [mild, z=-0.38] **MIN short-area passing** — favors DET defense (MIN throws short 68% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: T.Hockenson
- [mild, z=+0.35] **MIN pass game** — favors MIN offense (MIN passes 61% (balanced); opponent coverage allows +0.026 EPA/dropback (neutral) — dropback volume offsets coverage) | players: J.Jefferson, T.Hockenson
Red-zone watch [MIN]:
  - T.Hockenson (+0.006 TD prob): MIN throws 63% in the red zone; opponent allows TDs on 60% of RZ trips (league 58%)
  - A.Jones (+0.006 TD prob): MIN throws 63% in the red zone; opponent allows TDs on 60% of RZ trips (league 58%)
  - J.Mason (-0.001 TD prob): MIN runs 38% at the goal line; J.Mason owns the goal-line carries
Red-zone watch [DET]:
  - A.St. Brown (-0.013 TD prob): DET throws 49% in the red zone; opponent allows TDs on 53% of RZ trips (league 58%)
  - I.TeSlaa (-0.013 TD prob): DET throws 49% in the red zone; opponent allows TDs on 53% of RZ trips (league 58%)
  - J.Gibbs (-0.029 TD prob): DET runs 56% at the goal line; J.Gibbs owns the goal-line carries
_DNA reported separately; projections use MIE/EPF only (dna.blend_into_projections=false)_

Prop DNA — top set (QB x coach x team-DNA x defense-DNA x script):
- **MIN QB: Kirk Cousins** [balanced] (REPLACEMENT PRIOR)
  why: Kirk Cousins QB (balanced) vs DET coverage (+0.026 EPA/db, pressure 22%)
  WR1 **J.Jefferson** (tgt share 35%): rec mean 6.4 vs 4.5 (fair_p 0.869); yds mean 90.0 vs 54.5 (fair_p 0.569)
    why: J.Jefferson target share 35%; DET coverage allows +0.026 EPA/db
  TE **T.Hockenson** [RED]: rec mean 6.1 vs 4.5 (fair_p 0.863); yds mean 70.8 vs 54.5 (fair_p 0.614)
    why: Kirk Cousins targets TEs 20%; scheme dials 24%; DET allows +0.058 EPA on TE targets
  Defense grade: **DET 53/100** — DET grades 53/100 vs MIN (pass-leaning offense): pressure +0.5, takeaways +0.5
- **DET QB: Jared Goff** [check-down-artist]
  why: Jared Goff QB (check-down-artist) vs MIN coverage (-0.042 EPA/db, pressure 23%)
  WR1 **A.St. Brown** (tgt share 29%): rec mean 5.7 vs 4.5 (fair_p 0.804); yds mean 64.5 vs 54.5 (fair_p 0.506)
    why: A.St. Brown target share 29%; MIN coverage allows -0.042 EPA/db
  WR2 **J.Williams** (tgt share 19%): rec mean 4.1 vs 4.5 (fair_p 0.406); yds mean 59.7 vs 54.5 (fair_p 0.455)
    why: J.Williams target share 19%; MIN coverage allows -0.042 EPA/db
  TE **S.LaPorta** [YELLOW]: rec mean 4.8 vs 4.5 (fair_p 0.593)
    why: Jared Goff targets TEs 18%; scheme dials 29%; MIN allows +0.203 EPA on TE targets
  RB **J.Gibbs** [YELLOW]: att mean 30.8 vs 13.5 (fair_p 1.000); yds mean 149.1 vs 64.5 (fair_p 0.858)
    why: J.Gibbs projects 30.8 carries (script 42% run); has goal-line role; MIN run D allows -0.088 EPA/rush
  Defense grade: **MIN 65/100** — MIN grades 65/100 vs DET (pass-leaning offense): run_d +1.6, coverage +1.4
Top anytime-TD candidates:
- **J.Gibbs** (DET rush_tds, fair_p 0.835) [🛡️#7]: goal-line back; script coin-flip
- **J.Mason** (MIN rush_tds, fair_p 0.451): soft RZ defense (60% TD allowed); script coin-flip
_Prop DNA reported separately; projections use MIE/EPF only (prop_dna.blend_into_projections=false)_

Inactives [DET]: out: Isiah Pacheco, Devin Cochran, Tyler Lacy, Giovanni Manu, Sione Vaki, Thomas Harper, Blake Miller; questionable: DeAndre Carter, Ennis Rakestraw Jr.. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)
Inactives [MIN]: out: —; questionable: T.J. Hockenson. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)

Props (lines are **reference lines**, not market lines):

| Player | Pos | Market | Line | Fair P(over) | Proj mean | Book | Flags | Opp Def |
|---|---|---|---|---|---|---|---|---|
| J.Jefferson | WR | rec_yds | 54.5 | 0.569 | 90.0 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.569 (54-59% hit); mean/line 1.83; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 40.7% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 28.3% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| A.St. Brown | WR | rec_yds | 54.5 | 0.506 | 64.5 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.506 (54-59% hit); mean/line 1.31; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 33.5% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 26.2% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Gibbs | RB | rush_yds | 64.5 | 0.858 | 149.1 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 2.31; PROJECTED next-man-up: +29% carries share (inactive: I.Pacheco) PROJECTED next-man-up: +13% carries share (inactive: S.Vaki); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 105.6% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Gibbs | RB | rush_att | 13.5 | 1.000 | 30.8 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 2.28; PROJECTED next-man-up: +29% carries share (inactive: I.Pacheco) PROJECTED next-man-up: +13% carries share (inactive: S.Vaki); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration reliability: proj 105.6% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Jefferson | WR | receptions | 4.5 | 0.869 | 6.4 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.58; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 40.7% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 28.3% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| A.St. Brown | WR | receptions | 4.5 | 0.804 | 5.7 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.41; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 33.5% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 26.2% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Williams | WR | rec_yds | 54.5 | 0.455 | 59.7 | model-only (price-needed mode) | mean/line 1.22; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Mason | RB | rush_tds | 0.5 | 0.451 | 0.6 | model-only (price-needed mode) | mean/line 1.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| K.Cousins | QB | pass_yds | 249.5 | 0.646 | 290.5 | model-only (price-needed mode) | mean/line 1.16; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| J.Goff | QB | pass_tds | 1.5 | 0.496 | 1.7 | model-only (price-needed mode) | mean/line 1.13 | — |
| J.Goff | QB | pass_yds | 249.5 | 0.695 | 276.9 | model-only (price-needed mode) | mean/line 1.11 | — |
| J.Williams | WR | receptions | 4.5 | 0.406 | 4.1 | model-only (price-needed mode) | mean/line 1.01; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Gibbs | RB | rush_tds | 0.5 | 0.835 | 1.8 | model-only (price-needed mode) | GATE ALT-DOWN — R6 fair_p 0.835 >= 0.75 (bucket hits 53%, not 80%); mean/line 3.60; PROJECTED next-man-up: +29% carries share (inactive: I.Pacheco) PROJECTED next-man-up: +13% carries share (inactive: S.Vaki); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#7 |
| T.Hockenson | TE | receptions | 4.5 | 0.863 | 6.1 | model-only (price-needed mode) | GATE ALT-DOWN — R6 fair_p 0.863 >= 0.75 (bucket hits 53%, not 80%); mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Gibbs | RB | receptions | 4.5 | 0.851 | 5.6 | model-only (price-needed mode) | GATE ALT-DOWN — R6 fair_p 0.851 >= 0.75 (bucket hits 53%, not 80%); mean/line 1.00; PROJECTED next-man-up: +29% carries share (inactive: I.Pacheco) PROJECTED next-man-up: +13% carries share (inactive: S.Vaki); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.Hockenson | TE | rec_yds | 54.5 | 0.614 | 70.8 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.96 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.96; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| S.LaPorta | TE | receptions | 4.5 | 0.593 | 4.8 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.79 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.79; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.St. Brown | WR | rec_tds | 0.5 | 0.380 | 0.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.380 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 33.5% >= 28%, rec/rec_yds x0.95 | 🛡️#5 |
| K.Cousins | QB | pass_tds | 1.5 | 0.395 | 1.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.395 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.93; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| J.Mason | RB | rush_att | 13.5 | 0.257 | 11.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.257 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.84; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 46.1% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Jefferson | WR | rec_tds | 0.5 | 0.358 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.358 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 40.7% >= 28%, rec/rec_yds x0.95 | 🎯#23 |
| J.Williams | WR | rec_tds | 0.5 | 0.352 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.352 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#5 |
| T.Hockenson | TE | rec_tds | 0.5 | 0.328 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.328 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🎯#23 |
| S.LaPorta | TE | rec_tds | 0.5 | 0.309 | 0.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.309 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#5 |
| J.Addison | WR | rec_yds | 54.5 | 0.248 | 38.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.248 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.79; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Addison | WR | receptions | 4.5 | 0.110 | 3.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.110 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.79; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Mason | RB | rush_yds | 64.5 | 0.223 | 47.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.223 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.73; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 46.1% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Gibbs | RB | rec_yds | 54.5 | 0.323 | 46.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.323 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.69; PROJECTED next-man-up: +29% carries share (inactive: I.Pacheco) PROJECTED next-man-up: +13% carries share (inactive: S.Vaki); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Jones | RB | rush_att | 13.5 | 0.076 | 9.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.076 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.67; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 36.5% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| S.LaPorta | TE | rec_yds | 54.5 | 0.305 | 45.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.305 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.62; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Jones | RB | rush_yds | 64.5 | 0.165 | 39.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.165 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.61; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 36.5% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| A.Jones | RB | rush_tds | 0.5 | 0.245 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.245 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Felton | WR | rec_yds | 54.5 | 0.166 | 28.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.166 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.58; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Felton | WR | receptions | 4.5 | 0.000 | 2.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.57; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| A.Jones | RB | receptions | 4.5 | 0.000 | 2.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.52; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Addison | WR | rec_tds | 0.5 | 0.156 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.156 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🎯#23 |
| A.Jones | RB | rec_yds | 54.5 | 0.154 | 26.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.154 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.39; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Mason | RB | receptions | 4.5 | 0.000 | 1.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.21; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| B.Wright | TE | receptions | 4.5 | 0.000 | 1.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.21; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.Felton | WR | rec_tds | 0.5 | 0.118 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.118 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🎯#23 |
| B.Wright | TE | rec_tds | 0.5 | 0.052 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.052 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#5 |
| B.Wright | TE | rec_yds | 54.5 | 0.060 | 12.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.060 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.16; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Saylors | RB | rec_yds | 54.5 | 0.048 | 9.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.048 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.14; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Mason | RB | rec_yds | 54.5 | 0.047 | 9.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.047 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.14; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Saylors | RB | receptions | 4.5 | 0.000 | 0.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.14; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Saylors | RB | rush_att | 13.5 | 0.000 | 0.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.07; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Saylors | RB | rush_yds | 64.5 | 0.015 | 3.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.015 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.06; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Saylors | RB | rush_tds | 0.5 | 0.020 | 0.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.020 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.00; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#7 |

SSA slips:
- **DET @ MIN** (joint fair p=0.561, fair 1.78): qualifies at >= **2.14 (114)**
  - J.Jefferson rec_yds over 54.5 (fair p=0.569)
  - J.Gibbs rush_yds over 64.5 (fair p=0.858)
  - Gate 1 sourced to market spread +4.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 2.14 (114). Evaluate against your book at ticket time; books shade SGP prices for correlation.

## 🧪 Smackers Lab

_Leaders (season-to-date through Week 15) and streaking players with their model props — the special-slip pool. Annotation only: the 🧪/⭐ marks never change fair_p, lights, or 🔥. Price-needed is the +20% edge price, not a +EV claim. Only players on this slate; confirmed outs excluded; a leader with no model row is omitted, never priced by analogy._

### Leaders — season-to-date (top 3)

- 🧪 J.Gibbs (DET) — DET @ MIN — Rush yards leader #1 (1,337 yds) — Rush yds o64.5: 0.858, -251, 🟢 — Opp Def 🛡️#7 (rush)
- 🧪 J.Goff (DET) — DET @ MIN — Pass yards leader #3 (3,558 yds) — Pass yds o249.5: 0.695, -138, 🟢 — Opp Def 🛡️#5 (pass)

### Streaks — last 3 games

- 🧪 J.Goff (DET) — DET @ MIN — QB: 250+ yds in each of last 3 (298, 258, 286) — Pass yds o249.5: 0.695, -138, 🟢 — Opp Def 🛡️#5 (pass)

---
## Honest limitations

- **Script gate (feedback study, Dec 10, 2026):** the gate ran BEFORE form ranked legs — stale-team void, fair_p <0.30 floor, Q1-TD exclusion, wind on receptions. This slate: 0 stale-team rows voided, 31 stay-away, 5 alt-down, 2 alt-up, 24 de-shifted, 4 advisory (concentration-caution legs at fair_p >=0.75 kept at their carded line with a suggested step-down note — Fresh, Dec 11). Props are ranked by model-mean / book-line ratio first, fair_p second; fair_p is a ranker only, never a probability (the >=0.75 bucket hits 53%). Game script does NOT gate prop hit rates — it stays for slip correlation only.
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
