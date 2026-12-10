# Smackers Grid Iron — TNF lock

Season 2026, Week 14 | run 2026-12-10T23:30:24 | scope `tnf`

Thresholds: **priors (uncalibrated)**. Analysis only — no bets placed, no sportsbook touched.
Odds fetch: skipped: quota remaining 139 < required 150 (floor 150, ~8/game x 1 games)

## 🏈 Smackers Inside Info

_What the model has demonstrated it can project (Weeks 3–5 graded; records update as games finalize):_
- Rushing props: attempts 58/88 (65.9%) · yards 38/88 (43.2%)
- Mismatch moneyline leans (model ≥ 0.75): 10/12 (83.3%)
- Totals: mean error +2.13 pts, typical range ±12 (seed n=47)

_Bars: rushing at/above expected rate · leans ≥75% hit rate · totals within band. If a record slips below its bar it stays visible here — nothing is hidden._

### Totals — unbiased on average, noisy per game

- MIN @ NE: projected total 53.0 (typical range 41.0-65.0)

## Soft-matchup targets (🎯) — scoring props vs bottom-10 defenses

None this slate — no carded scoring prop faces a bottom-10 defense.

_Opp Def is annotation only: it never changes fair_p, lights, or 🔥. Ranks are team-level and frozen as of this week; #10 vs #11 are near-identical defenses, hence the rank number._

## TNF — Thursday

### MIN @ NE — Thursday 20:15 ET [LOCKED]

Model: **NE +2.3** (p=0.57) | total **53.0** | 1H: NE +1.3 / 27.6

MIE battles (delta, + favors NE):
- pressure on QB: +0.159 (H +0.311 / A +0.152)
- pass EPA/dropback: -0.009 (H +0.066 / A +0.075)
- rush EPA/rush: +0.023 (H +0.105 / A +0.082)
- explosive pass rate: +0.002 (H +0.084 / A +0.082)
Defense tiers: NE: porous/neutral/neutral; MIN: disruptive/neutral/soft
Venue: Gillette Stadium (Foxborough, MA)
- EPF: wind 5 mph forecast x 1.00 exposure = 5 eff (neutral)

Team DNA (scheme DNA: 2023-2025 pbp; personnel: trailing-4wk form):
- **NE offense** [balanced] — Mike Vrabel / OC Josh McDaniels (Vrabel physical run-first; McDaniels Erhardt-Perkins)
  pass 59% | RZ pass 53% | top targets: M.Hollins, D.Douglas, R.Stevenson
- **MIN offense** [balanced, pass-happy-coach] — Kevin O'Connell / OC Wes Phillips (O'Connell McVay-tree play-action)
  pass 61% | RZ pass 63% | top targets: J.Jefferson, T.Felton, T.Hockenson
- **NE defense** [neutral] — EPA/db allowed 0.016, EPA/rush allowed -0.065, RZ trip TD% allowed 56%
- **MIN defense** [neutral] — EPA/db allowed -0.042, EPA/rush allowed -0.088, RZ trip TD% allowed 53%
Script: **coin-flip** (garbage-time risk 0.21)
  expected pass rate: NE 57% (lead 30% / neutral 48% / trail 21%)
  expected pass rate: MIN 63% (lead 21% / neutral 48% / trail 30%)
DNA edges (mechanism-first):
- [moderate, z=-0.96] **MIN run game** — favors NE defense (MIN runs 39% of the time (pass rate 0.613, balanced); opponent run D allows -0.065 EPA/rush (stout) — RB volume capped) | players: A.Jones
- [moderate, z=-0.82] **NE run game** — favors MIN defense (NE runs 41% of the time (pass rate 0.589, balanced); opponent run D allows -0.088 EPA/rush (stout) — RB volume capped) | players: R.Stevenson
- [moderate, z=-0.67] **NE pass game** — favors MIN defense (NE passes 59% (balanced); opponent coverage allows -0.042 EPA/dropback (tight) — coverage edge blunts the volume) | players: M.Hollins, R.Stevenson
- [moderate, z=+0.67] **MIN pass protection** — favors MIN offense (opponent generates pressure on 18.4% of dropbacks (average rush); vs a 61% pass team the QB efficiency drags and check-downs rise) | players: A.Jones
- [moderate, z=-0.66] **MIN deep passing** — favors NE defense (MIN throws deep 11.1% (league 10.9%); opponent allows 7.1% explosive passes — chunk plays capped) | players: J.Jefferson
- [mild, z=-0.56] **NE deep passing** — favors MIN defense (NE throws deep 11.4% (league 10.9%); opponent allows 7.1% explosive passes — chunk plays capped) | players: M.Hollins
- [mild, z=-0.47] **NE pass protection** — favors MIN defense (opponent generates pressure on 22.8% of dropbacks (average rush); vs a 59% pass team the QB efficiency drags and check-downs rise) | players: R.Stevenson
- [mild, z=-0.45] **MIN short-area passing** — favors NE defense (MIN throws short 68% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: J.Jefferson
Red-zone watch [NE]:
  - R.Stevenson (-0.013 TD prob): NE throws 53% in the red zone; opponent allows TDs on 53% of RZ trips (league 58%)
  - M.Hollins (-0.013 TD prob): NE throws 53% in the red zone; opponent allows TDs on 53% of RZ trips (league 58%)
  - R.Stevenson (-0.028 TD prob): NE runs 49% at the goal line; R.Stevenson owns the goal-line carries
Red-zone watch [MIN]:
  - J.Jefferson (-0.006 TD prob): MIN throws 63% in the red zone; opponent allows TDs on 56% of RZ trips (league 58%)
  - A.Jones (-0.006 TD prob): MIN throws 63% in the red zone; opponent allows TDs on 56% of RZ trips (league 58%)
  - A.Jones (-0.014 TD prob): MIN runs 38% at the goal line; A.Jones owns the goal-line carries
_DNA reported separately; projections use MIE/EPF only (dna.blend_into_projections=false)_

Prop DNA — top set (QB x coach x team-DNA x defense-DNA x script):
- **NE QB: Tommy DeVito** [balanced] (REPLACEMENT PRIOR)
  why: Tommy DeVito QB (balanced) vs MIN coverage (-0.042 EPA/db, pressure 23%)
  WR1 **D.Douglas** (tgt share 15%): rec mean 5.3 vs 4.5 (fair_p 0.703); yds mean 73.5 vs 54.5 (fair_p 0.581)
    why: D.Douglas target share 15%; MIN coverage allows -0.042 EPA/db
  WR2 **M.Hollins** (tgt share 16%): rec mean 4.2 vs 4.5 (fair_p 0.440); yds mean 46.0 vs 54.5 (fair_p 0.313)
    why: M.Hollins target share 16%; MIN coverage allows -0.042 EPA/db
  TE **H.Henry** [RED]: rec mean 4.4 vs 4.5 (fair_p 0.512); yds mean 47.6 vs 54.5 (fair_p 0.329)
    why: Tommy DeVito targets TEs 20%; scheme dials 19%; MIN allows +0.203 EPA on TE targets
  RB **R.Stevenson** [RED]: att mean 14.1 vs 13.5 (fair_p 0.539); yds mean 71.9 vs 64.5 (fair_p 0.445)
    why: R.Stevenson projects 14.1 carries (script 43% run); has goal-line role; MIN run D allows -0.088 EPA/rush
  Defense grade: **MIN 65/100** — MIN grades 65/100 vs NE (pass-leaning offense): run_d +1.6, coverage +1.4
- **MIN QB: Kirk Cousins** [balanced] (REPLACEMENT PRIOR)
  why: Kirk Cousins QB (balanced) vs NE coverage (+0.016 EPA/db, pressure 18%)
  WR1 **J.Jefferson** (tgt share 36%): rec mean 6.6 vs 4.5 (fair_p 0.750); yds mean 94.9 vs 54.5 (fair_p 0.705)
    why: J.Jefferson target share 36%; NE coverage allows +0.016 EPA/db
  WR2 **T.Felton** (tgt share 14%): rec mean 2.3 vs 4.5 (fair_p 0.000); yds mean 26.9 vs 54.5 (fair_p 0.136)
    why: T.Felton target share 14%; NE coverage allows +0.016 EPA/db
  TE **T.Hockenson** [YELLOW]: rec mean 5.1 vs 4.5 (fair_p 0.705); yds mean 64.9 vs 54.5 (fair_p 0.598)
    why: Kirk Cousins targets TEs 20%; scheme dials 24%; NE allows +0.176 EPA on TE targets
  RB **J.Mason** [RED]: att mean 11.0 vs 13.5 (fair_p 0.222); yds mean 44.6 vs 64.5 (fair_p 0.204)
    why: J.Mason projects 11.0 carries (script 37% run); no goal-line role; NE run D allows -0.065 EPA/rush
  Defense grade: **NE 51/100** — NE grades 51/100 vs MIN (pass-leaning offense): takeaways -1.1, pressure -1.1
Top anytime-TD candidates:
- **R.Stevenson** (NE rush_tds, fair_p 0.490) [🛡️#9]: goal-line back; script coin-flip
- **H.Henry** (NE rec_tds, fair_p 0.426) [🛡️#6]: script coin-flip
- **E.Raridon** (NE rec_tds, fair_p 0.404) [🛡️#6]: script coin-flip
_Prop DNA reported separately; projections use MIE/EPF only (prop_dna.blend_into_projections=false)_

Inactives [MIN]: out: Andrew Van Ginkel, Isaiah Rodgers, Myles Price, Jamal Adams, Josh Oliver, Nick Samac, Bo Richter, Tyler Batty, Donovan Jackson, Demond Claiborne; questionable: Blake Cashman. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)
Inactives [NE]: out: Drake Maye, Harold Landry III, A.J. Brown, Mike Onwenu, Julian Hill, Dell Pettus, TreVeyon Henderson, Khalil Jacobs, Myles Montgomery, Quintayvious Hutchins; questionable: —. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)

Props (lines are **reference lines**, not market lines):

| Player | Pos | Market | Line | Fair P(over) | Proj mean | Book | Flags | Opp Def |
|---|---|---|---|---|---|---|---|---|
| J.Jefferson | WR | receptions | 4.5 | 0.750 | 6.6 | model-only (price-needed mode) | PROJECTED next-man-up: +4% targets share (inactive: M.Price); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 41.0% >= 28%, rec/rec_yds x0.95; concentration guard: proj 30.7% of team targets >= 25% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| R.Stevenson | RB | receptions | 4.5 | 0.730 | 5.2 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Jefferson | WR | rec_yds | 54.5 | 0.705 | 94.9 | model-only (price-needed mode) | PROJECTED next-man-up: +4% targets share (inactive: M.Price); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 41.0% >= 28%, rec/rec_yds x0.95; concentration guard: proj 30.7% of team targets >= 25% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| T.Hockenson | TE | receptions | 4.5 | 0.705 | 5.1 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Douglas | WR | receptions | 4.5 | 0.703 | 5.3 | model-only (price-needed mode) | PROJECTED next-man-up: +15% targets share (inactive: A.Brown); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration guard: proj 27.7% of team targets >= 25% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| K.Cousins | QB | pass_yds | 249.5 | 0.642 | 281.1 | model-only (price-needed mode) |  | — |
| T.Hockenson | TE | rec_yds | 54.5 | 0.598 | 64.9 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Douglas | WR | rec_yds | 54.5 | 0.581 | 73.5 | model-only (price-needed mode) | PROJECTED next-man-up: +15% targets share (inactive: A.Brown); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration guard: proj 27.7% of team targets >= 25% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| T.DeVito | QB | pass_tds | 1.5 | 0.544 | 1.8 | model-only (price-needed mode) | PROJECTED next-man-up: +10% attempts share (inactive: D.Maye); explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| R.Stevenson | RB | rush_att | 13.5 | 0.539 | 14.1 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration guard: proj 51.7% of team carries >= 20% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| H.Henry | TE | receptions | 4.5 | 0.512 | 4.4 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Stevenson | RB | rush_tds | 0.5 | 0.490 | 0.7 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#9 |
| T.DeVito | QB | pass_yds | 249.5 | 0.446 | 233.0 | model-only (price-needed mode) | PROJECTED next-man-up: +10% attempts share (inactive: D.Maye); explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| R.Stevenson | RB | rush_yds | 64.5 | 0.445 | 71.9 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration guard: proj 51.7% of team carries >= 20% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| M.Hollins | WR | receptions | 4.5 | 0.440 | 4.2 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| H.Henry | TE | rec_tds | 0.5 | 0.426 | 0.5 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#6 |
| E.Raridon | TE | rec_yds | 54.5 | 0.420 | 57.2 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| K.Cousins | QB | pass_tds | 1.5 | 0.418 | 1.4 | model-only (price-needed mode) |  | — |
| E.Raridon | TE | rec_tds | 0.5 | 0.404 | 0.5 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#6 |
| J.Mason | RB | rush_tds | 0.5 | 0.387 | 0.5 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Jefferson | WR | rec_tds | 0.5 | 0.375 | 0.5 | model-only (price-needed mode) | PROJECTED next-man-up: +4% targets share (inactive: M.Price); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; WR1/WR2 redistribution prior (WEAK, n=1 injury-contaminated): WR1 trailing share 41.0% >= 28%, rec/rec_yds x0.95 | — |
| T.Hockenson | TE | rec_tds | 0.5 | 0.351 | 0.4 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Jones | RB | rush_tds | 0.5 | 0.330 | 0.4 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| H.Henry | TE | rec_yds | 54.5 | 0.329 | 47.6 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| M.Hollins | WR | rec_yds | 54.5 | 0.313 | 46.0 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Stevenson | RB | rec_yds | 54.5 | 0.296 | 44.4 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| M.Hollins | WR | rec_tds | 0.5 | 0.289 | 0.3 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#6 |
| D.Douglas | WR | rec_tds | 0.5 | 0.228 | 0.3 | model-only (price-needed mode) | PROJECTED next-man-up: +15% targets share (inactive: A.Brown); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#6 |
| J.Mason | RB | rush_att | 13.5 | 0.222 | 11.0 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration guard: proj 46.1% of team carries >= 20% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| J.Mason | RB | rush_yds | 64.5 | 0.204 | 44.6 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration guard: proj 46.1% of team carries >= 20% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| J.Addison | WR | rec_yds | 54.5 | 0.178 | 32.8 | model-only (price-needed mode) | short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| E.Raridon | TE | receptions | 4.5 | 0.165 | 3.5 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Addison | WR | rec_tds | 0.5 | 0.165 | 0.2 | model-only (price-needed mode) | short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Jones | RB | rush_yds | 64.5 | 0.141 | 35.9 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration guard: proj 34.8% of team carries >= 20% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| T.Felton | WR | rec_yds | 54.5 | 0.136 | 26.9 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.Kiner | RB | rush_tds | 0.5 | 0.121 | 0.1 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | 🛡️#9 |
| C.Kiner | RB | rush_yds | 64.5 | 0.100 | 28.2 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration guard: proj 25.1% of team carries >= 20% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| T.Felton | WR | rec_tds | 0.5 | 0.096 | 0.1 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Jones | RB | rec_yds | 54.5 | 0.093 | 19.3 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Addison | WR | receptions | 4.5 | 0.081 | 3.0 | model-only (price-needed mode) | short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| C.Kiner | RB | rec_yds | 54.5 | 0.042 | 8.5 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Mason | RB | rec_yds | 54.5 | 0.042 | 8.1 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Jones | RB | rush_att | 13.5 | 0.042 | 8.3 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; concentration guard: proj 34.8% of team carries >= 20% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| C.Kiner | RB | rush_att | 13.5 | 0.010 | 6.9 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration guard: proj 25.1% of team carries >= 20% (fair_p capped 0.75, barred as shared slip leg); SHARED-LEG BARRED (concentration guard) | — |
| C.Kiner | RB | receptions | 4.5 | 0.000 | 1.3 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Mason | RB | receptions | 4.5 | 0.000 | 1.1 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| A.Jones | RB | receptions | 4.5 | 0.000 | 2.3 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| T.Felton | WR | receptions | 4.5 | 0.000 | 2.3 | model-only (price-needed mode) | replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |

SSA slips:
- **MIN @ NE** (joint fair p=0.630, fair 1.59): qualifies at >= **1.91 (-110)**
  - J.Jefferson receptions over 4.5 (fair p=0.750)
  - R.Stevenson receptions over 4.5 (fair p=0.730)
  - Gate 1 sourced to market spread -4.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 1.91 (-110). Evaluate against your book at ticket time; books shade SGP prices for correlation.

## 🧪 Smackers Lab

_No Lab rows this window — no top-3 season leader or current streaker plays in this window's game(s). Closest on this slate: Pass yards #18 (D.Maye, 2,332 yds); Rush yards #19 (A.Jones, 647 yds); Rec yards #14 (J.Jefferson, 848 yds)._

---
## Honest limitations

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
