# Smackers Grid Iron — MNF lock

Season 2026, Week 16 | run 2026-12-28T23:22:23 | scope `mnf`

Thresholds: **priors (uncalibrated)**. Analysis only — no bets placed, no sportsbook touched.
Odds fetch: skipped: quota remaining 139 < required 150 (floor 150, ~8/game x 1 games)

## 🏈 Smackers Inside Info

_What the model has demonstrated it can project (Weeks 3–5 graded; records update as games finalize):_
- Rushing props: attempts 58/88 (65.9%) · yards 38/88 (43.2%)
- Mismatch moneyline leans (model ≥ 0.75): 10/12 (83.3%)
- Totals: mean error +2.13 pts, typical range ±12 (seed n=47)

_Bars: rushing at/above expected rate · leans ≥75% hit rate · totals within band. If a record slips below its bar it stays visible here — nothing is hidden._

### Rushing — the demonstrated edge

- **J.Gibbs (DET) rush attempts over 13.5** — fair_p 1.000 [GREEN] | NYG @ DET
- **J.Gibbs (DET) rush yards over 64.5** — fair_p 0.593 [GREEN] | NYG @ DET

### Mismatch moneyline leans (model ≥ 0.75)

- **DET** over NYG — model p=0.77 | NYG @ DET

### Totals — unbiased on average, noisy per game

- NYG @ DET: projected total 55.4 (typical range 43.4-67.4)

## Soft-matchup targets (🎯) — scoring props vs bottom-10 defenses

- **I.Likely** (NYG) rec_tds over 0.5 — vs DET 🎯#26 (fair_p 0.567, pass defense)
- **M.Nabers** (NYG) rec_tds over 0.5 — vs DET 🎯#26 (fair_p 0.406, pass defense)
- **A.St. Brown** (DET) rec_tds over 0.5 — vs NYG 🎯#28 (fair_p 0.297, pass defense)
- **J.Williams** (DET) rec_tds over 0.5 — vs NYG 🎯#28 (fair_p 0.295, pass defense)
- **S.LaPorta** (DET) rec_tds over 0.5 — vs NYG 🎯#28 (fair_p 0.237, pass defense)
- **M.Fields** (NYG) rec_tds over 0.5 — vs DET 🎯#26 (fair_p 0.205, pass defense)
- **I.TeSlaa** (DET) rec_tds over 0.5 — vs NYG 🎯#28 (fair_p 0.128, pass defense)
- **T.Fidone** (NYG) rec_tds over 0.5 — vs DET 🎯#26 (fair_p 0.079, pass defense)

_Opp Def is annotation only: it never changes fair_p, lights, or 🔥. Ranks are team-level and frozen as of this week; #10 vs #11 are near-identical defenses, hence the rank number._

## MNF — Monday night

### NYG @ DET — Monday 20:15 ET [LOCKED]

Model: **DET +9.9** (p=0.77) | total **55.4** | 1H: DET +5.4 / 28.8

MIE battles (delta, + favors DET):
- pressure on QB: -0.147 (H +0.237 / A +0.384)
- pass EPA/dropback: +0.176 (H +0.230 / A +0.054)
- rush EPA/rush: -0.093 (H -0.017 / A +0.076)
- explosive pass rate: -0.013 (H +0.047 / A +0.060)
Defense tiers: DET: disruptive/tight/neutral; NYG: ferocious/leaky/neutral
Venue: Ford Field (Detroit, MI)
- EPF: indoor (Ford Field) — weather layer skipped

Team DNA (scheme DNA: 2023-2025 pbp; personnel: trailing-4wk form):
- **DET offense** [balanced, aggressive-4th] — Dan Campbell / OC Drew Petzing (Campbell physical run-first; aggressive 4th downs)
  pass 57% | RZ pass 49% | top targets: A.St. Brown, J.Williams, S.LaPorta
- **NYG offense** [balanced, up-tempo, aggressive-4th] — John Harbaugh / OC Matt Nagy (Harbaugh veteran program coach; first year NYG)
  pass 59% | RZ pass 50% | top targets: I.Likely, M.Nabers, M.Fields
- **DET defense** [neutral] — EPA/db allowed 0.026, EPA/rush allowed -0.038, RZ trip TD% allowed 60%
- **NYG defense** [neutral] — EPA/db allowed 0.062, EPA/rush allowed 0.067, RZ trip TD% allowed 61%
Script: **DET-controlled** (garbage-time risk 0.32; GARBAGE-TIME FLAG)
  _garbage-time bump: NYG pass rate -> 62% (RZ TD% allowed 61%%, margin +9.9)_
  expected pass rate: DET 55% (lead 48% / neutral 42% / trail 10%)
  expected pass rate: NYG 61% (lead 10% / neutral 42% / trail 48%)
DNA edges (mechanism-first):
- [strong, z=+1.31] **DET run game** — favors DET offense (DET runs 43% of the time (pass rate 0.571, balanced); opponent run D allows +0.067 EPA/rush (soft) — expect RB volume) | players: J.Gibbs
- [moderate, z=-1.14] **DET deep passing** — favors NYG defense (DET throws deep 7.6% (league 10.9%); opponent allows 8.2% explosive passes — chunk plays capped) | players: A.St. Brown
- [moderate, z=+1.09] **NYG deep passing** — favors NYG offense (NYG throws deep 10.2% (league 10.9%); opponent allows 10.1% explosive passes — chunk-play window) | players: I.Likely
- [moderate, z=+1.04] **DET short-area passing** — favors DET offense (DET throws short 74% of attempts; vs a leaky coverage unit the TE/slot eats underneath) | players: A.St. Brown
- [moderate, z=+0.67] **NYG short-area passing** — favors NYG offense (NYG throws short 73% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: I.Likely
- [mild, z=-0.29] **NYG pass protection** — favors DET defense (opponent generates pressure on 22.1% of dropbacks (average rush); vs a 59% pass team the QB efficiency drags and check-downs rise) | players: C.Skattebo
- [mild, z=-0.25] **NYG run game** — favors DET defense (NYG runs 41% of the time (pass rate 0.590, balanced); opponent run D allows -0.038 EPA/rush (neutral) — RB volume capped) | players: C.Skattebo, D.Singletary
- [mild, z=+0.13] **DET pass protection** — favors DET offense (opponent generates pressure on 20.4% of dropbacks (average rush); vs a 57% pass team the QB efficiency drags and check-downs rise) | players: J.Gibbs
Red-zone watch [DET]:
  - A.St. Brown (+0.006 TD prob): DET throws 49% in the red zone; opponent allows TDs on 61% of RZ trips (league 58%)
  - I.TeSlaa (+0.006 TD prob): DET throws 49% in the red zone; opponent allows TDs on 61% of RZ trips (league 58%)
  - J.Gibbs (+0.027 TD prob): DET runs 56% at the goal line; J.Gibbs owns the goal-line carries
Red-zone watch [NYG]:
  - I.Likely (+0.005 TD prob): NYG throws 50% in the red zone; opponent allows TDs on 60% of RZ trips (league 58%)
  - D.Singletary (+0.005 TD prob): NYG throws 50% in the red zone; opponent allows TDs on 60% of RZ trips (league 58%)
  - D.Singletary (+0.000 TD prob): NYG runs 51% at the goal line; D.Singletary owns the goal-line carries
_DNA reported separately; projections use MIE/EPF only (dna.blend_into_projections=false)_

Prop DNA — top set (QB x coach x team-DNA x defense-DNA x script):
- **DET QB: Jared Goff** [check-down-artist]
  why: Jared Goff QB (check-down-artist) vs NYG coverage (+0.062 EPA/db, pressure 20%)
  WR1 **A.St. Brown** (tgt share 27%): rec mean 4.6 vs 4.5 (fair_p 0.556); yds mean 62.1 vs 54.5 (fair_p 0.466)
    why: A.St. Brown target share 27%; NYG coverage allows +0.062 EPA/db
  WR2 **J.Williams** (tgt share 22%): rec mean 4.3 vs 4.5 (fair_p 0.451); yds mean 68.1 vs 54.5 (fair_p 0.561)
    why: J.Williams target share 22%; NYG coverage allows +0.062 EPA/db
  TE **S.LaPorta** [YELLOW]: rec mean 5.5 vs 4.5 (fair_p 0.750)
    why: Jared Goff targets TEs 18%; scheme dials 29%; NYG allows +0.183 EPA on TE targets
  RB **J.Gibbs** [GREEN]: att mean 28.1 vs 13.5 (fair_p 1.000); yds mean 122.1 vs 64.5 (fair_p 0.593)
    why: J.Gibbs projects 28.1 carries (script 46% run); has goal-line role; NYG run D allows +0.067 EPA/rush
  Defense grade: **NYG 41/100** — NYG grades 41/100 vs DET (balanced-leaning offense): run_d -2.0, red_zone -0.6
- **NYG QB: J.J. McCarthy** [balanced] (REPLACEMENT PRIOR)
  why: J.J. McCarthy QB (balanced) vs DET coverage (+0.026 EPA/db, pressure 22%)
  WR1 **M.Nabers** (tgt share 25%): rec mean 5.6 vs 4.5 (fair_p 0.775); yds mean 69.9 vs 54.5 (fair_p 0.614)
    why: M.Nabers target share 25%; DET coverage allows +0.026 EPA/db
  TE **I.Likely** [RED]: rec mean 9.2 vs 4.5 (fair_p 0.750); yds mean 88.6 vs 54.5 (fair_p 0.750)
    why: J.J. McCarthy targets TEs 20%; scheme dials 29%; DET allows +0.058 EPA on TE targets
  Defense grade: **DET 53/100** — DET grades 53/100 vs NYG (pass-leaning offense): pressure +0.5, takeaways +0.5
Top anytime-TD candidates:
- **J.Gibbs** (DET rush_tds, fair_p 0.784) [🛡️#10]: goal-line back; soft RZ defense (61% TD allowed); script DET-controlled
- **I.Likely** (NYG rec_tds, fair_p 0.567) [🎯#26]: soft RZ defense (60% TD allowed); script DET-controlled
- **M.Nabers** (NYG rec_tds, fair_p 0.406) [🎯#26]: soft RZ defense (60% TD allowed); script DET-controlled
_Prop DNA reported separately; projections use MIE/EPF only (prop_dna.blend_into_projections=false)_

Inactives [NYG]: out: Jon Runyan, Darnell Mooney, Paulson Adebo, Deonte Banks; questionable: —. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)
Inactives [DET]: out: Giovanni Manu, Thomas Harper, Blake Miller; questionable: Amon-Ra St. Brown, Isiah Pacheco, Devin Cochran, Trevor Nowaske, Tyler Lacy. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)

Props (lines are **reference lines**, not market lines):

| Player | Pos | Market | Line | Fair P(over) | Proj mean | Book | Flags | Opp Def |
|---|---|---|---|---|---|---|---|---|
| J.Gibbs | RB | rush_yds | 64.5 | 0.593 | 122.1 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.593 (54-59% hit); mean/line 1.89; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 72% >= 60%, +8.1 att re-allocated from capped RB2(s); concentration reliability: proj 101.7% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| I.Likely | TE | rec_tds | 0.5 | 0.567 | 0.8 | model-only (price-needed mode) | GATE ALT-UP — R11 mean/line 1.60 > 1.25 + soft defense (🎯); mean/line 1.60; PROJECTED next-man-up: +6% targets share (inactive: D.Mooney); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🎯#26 |
| M.Nabers | WR | rec_yds | 54.5 | 0.614 | 69.9 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.614 (54-59% hit); mean/line 1.43; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 30.6% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 25.2% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Gibbs | RB | rush_att | 13.5 | 1.000 | 28.1 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 2.08; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 72% >= 60%, +8.1 att re-allocated from capped RB2(s); concentration reliability: proj 101.7% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| I.Likely | TE | receptions | 4.5 | 0.750 | 9.2 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.51; PROJECTED next-man-up: +6% targets share (inactive: D.Mooney); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); target-share guard: proj 44.8% >= 1.5x QB TE-group 20.0%; concentration reliability: proj 44.8% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BARRED (target-share guard); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Williams | WR | rec_yds | 54.5 | 0.561 | 68.1 | model-only (price-needed mode) | mean/line 1.39; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Nabers | WR | receptions | 4.5 | 0.775 | 5.6 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.38; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 30.6% >= 28%, rec/rec_yds x0.95; concentration reliability: proj 25.2% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| A.St. Brown | WR | rec_yds | 54.5 | 0.466 | 62.1 | model-only (price-needed mode) | mean/line 1.27; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| I.Likely | TE | rec_yds | 54.5 | 0.750 | 88.6 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.20; PROJECTED next-man-up: +6% targets share (inactive: D.Mooney); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); target-share guard: proj 44.8% >= 1.5x QB TE-group 20.0%; concentration reliability: proj 44.8% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BARRED (target-share guard); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| A.St. Brown | WR | receptions | 4.5 | 0.556 | 4.6 | model-only (price-needed mode) | mean/line 1.14; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.McCarthy | QB | pass_tds | 1.5 | 0.511 | 1.7 | model-only (price-needed mode) | mean/line 1.13; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| J.Williams | WR | receptions | 4.5 | 0.451 | 4.3 | model-only (price-needed mode) | mean/line 1.06; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Nabers | WR | rec_tds | 0.5 | 0.406 | 0.5 | model-only (price-needed mode) | mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 30.6% >= 28%, rec/rec_yds x0.95 | 🎯#26 |
| J.Gibbs | RB | rush_tds | 0.5 | 0.784 | 1.5 | model-only (price-needed mode) | GATE ALT-DOWN — R6 fair_p 0.784 >= 0.75 (bucket hits 53%, not 80%); mean/line 3.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 72% >= 60%, +8.1 att re-allocated from capped RB2(s) | 🛡️#10 |
| S.LaPorta | TE | receptions | 4.5 | 0.750 | 5.5 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.91 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 0.91; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; target-share guard: proj 29.9% >= 1.5x QB TE-group 17.9%; concentration reliability: proj 29.9% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BARRED (target-share guard); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Gibbs | RB | receptions | 4.5 | 0.607 | 4.7 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.84 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.84; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Goff | QB | pass_yds | 249.5 | 0.330 | 224.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.330 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.90 | — |
| J.McCarthy | QB | pass_yds | 249.5 | 0.365 | 221.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.365 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.89; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| C.Skattebo | RB | rush_yds | 64.5 | 0.304 | 53.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.304 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.83; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 49.5% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| C.Skattebo | RB | rush_att | 13.5 | 0.209 | 10.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.209 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.81; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 49.5% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Goff | QB | pass_tds | 1.5 | 0.324 | 1.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.324 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80 | — |
| M.Fields | WR | rec_yds | 54.5 | 0.164 | 33.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.164 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.69; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| S.LaPorta | TE | rec_yds | 54.5 | 0.334 | 47.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.334 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.65; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; target-share guard: proj 29.9% >= 1.5x QB TE-group 17.9%; concentration reliability: proj 29.9% of team targets >= 25% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BARRED (target-share guard); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| A.St. Brown | WR | rec_tds | 0.5 | 0.297 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.297 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#28 |
| J.Williams | WR | rec_tds | 0.5 | 0.295 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.295 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#28 |
| C.Skattebo | RB | rush_tds | 0.5 | 0.286 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.286 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#9 |
| T.Tracy | RB | rush_tds | 0.5 | 0.245 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.245 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#9 |
| S.LaPorta | TE | rec_tds | 0.5 | 0.237 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.237 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#28 |
| J.Gibbs | RB | rec_yds | 54.5 | 0.243 | 39.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.243 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.57; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Fields | WR | receptions | 4.5 | 0.013 | 2.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.013 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.54; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Tracy | RB | rush_att | 13.5 | 0.006 | 6.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.006 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.47; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 29.2% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| T.Tracy | RB | rush_yds | 64.5 | 0.127 | 27.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.127 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.42; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 29.2% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| I.Pacheco | RB | rush_att | 13.5 | 0.001 | 5.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.001 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.41; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 72% >= 60%, capped at 20% of team carries (13.6 -> 5.5 att) | — |
| M.Fields | WR | rec_tds | 0.5 | 0.205 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.205 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🎯#26 |
| I.Pacheco | RB | rush_yds | 64.5 | 0.003 | 20.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.003 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.32; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 72% >= 60%, capped at 20% of team carries (13.6 -> 5.5 att) | — |
| C.Skattebo | RB | receptions | 4.5 | 0.000 | 1.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.28; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Tracy | RB | receptions | 4.5 | 0.000 | 1.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.28; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Fidone | TE | receptions | 4.5 | 0.000 | 1.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.26; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| I.TeSlaa | WR | rec_yds | 54.5 | 0.056 | 11.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.056 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.23; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| I.Pacheco | RB | rush_tds | 0.5 | 0.129 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.129 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 72% >= 60%, capped at 20% of team carries (13.6 -> 5.5 att) | 🛡️#10 |
| I.TeSlaa | WR | rec_tds | 0.5 | 0.128 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.128 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🎯#28 |
| T.Fidone | TE | rec_tds | 0.5 | 0.079 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.079 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🎯#26 |
| T.Fidone | TE | rec_yds | 54.5 | 0.072 | 14.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.072 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.19; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| C.Skattebo | RB | rec_yds | 54.5 | 0.067 | 12.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.067 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.19; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Tracy | RB | rec_yds | 54.5 | 0.060 | 12.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.060 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.19; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| I.TeSlaa | WR | receptions | 4.5 | 0.000 | 0.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.15; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| I.Pacheco | RB | receptions | 4.5 | 0.000 | 0.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.14; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| I.Pacheco | RB | rec_yds | 54.5 | 0.045 | 8.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.045 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.12; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |

SSA slips:
- **NYG @ DET** (joint fair p=0.387, fair 2.59): qualifies at >= **3.1 (210)**
  - J.Gibbs rush_yds over 64.5 (fair p=0.593)
  - I.Likely rec_tds over 0.5 (fair p=0.567)
  - Gate 1 sourced to market spread +6.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 3.1 (210). Evaluate against your book at ticket time; books shade SGP prices for correlation.

## 🧪 Smackers Lab

_Leaders (season-to-date through Week 16) and streaking players with their model props — the special-slip pool. Annotation only: the 🧪/⭐ marks never change fair_p, lights, or 🔥. Price-needed is the +20% edge price, not a +EV claim. Only players on this slate; confirmed outs excluded; a leader with no model row is omitted, never priced by analogy._

### Leaders — season-to-date (top 3)

- 🧪 J.Gibbs (DET) — NYG @ DET — Rush yards leader #3 (1,470 yds) — Rush yds o64.5: 0.593, +102, 🟡 — Opp Def 🛡️#10 (rush)

### Streaks — last 3 games

_No streak qualifies this slate (no QB 250+ pass yds ×3, no RB 100+ rush yds ×3, no WR/TE 100+ rec yds ×3)._

---
## Honest limitations

- **Script gate (feedback study, Dec 10, 2026):** the gate ran BEFORE form ranked legs — stale-team void, fair_p <0.30 floor, Q1-TD exclusion, wind on receptions. This slate: 0 stale-team rows voided, 32 stay-away, 3 alt-down, 3 alt-up, 24 de-shifted, 5 advisory (concentration-caution legs at fair_p >=0.75 kept at their carded line with a suggested step-down note — Fresh, Dec 11). Props are ranked by model-mean / book-line ratio first, fair_p second; fair_p is a ranker only, never a probability (the >=0.75 bucket hits 53%). Game script does NOT gate prop hit rates — it stays for slip correlation only.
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
