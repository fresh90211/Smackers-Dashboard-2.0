# Smackers Grid Iron — SNF lock

Season 2026, Week 14 | run 2026-12-13T01:59:42 | scope `snf`

Thresholds: **priors (uncalibrated)**. Analysis only — no bets placed, no sportsbook touched.
Odds fetch: skipped: quota remaining 139 < required 150 (floor 150, ~8/game x 1 games)

## 🏈 Smackers Inside Info

_What the model has demonstrated it can project (Weeks 3–5 graded; records update as games finalize):_
- Rushing props: attempts 58/88 (65.9%) · yards 38/88 (43.2%)
- Mismatch moneyline leans (model ≥ 0.75): 10/12 (83.3%)
- Totals: mean error +2.13 pts, typical range ±12 (seed n=47)

_Bars: rushing at/above expected rate · leans ≥75% hit rate · totals within band. If a record slips below its bar it stays visible here — nothing is hidden._

### Rushing — the demonstrated edge

- **J.Jacobs (GB) rush attempts over 13.5** — fair_p 0.979 [YELLOW] | BUF @ GB
- **J.Cook (BUF) rush attempts over 13.5** — fair_p 0.902 [GREEN] | BUF @ GB
- **J.Jacobs (GB) rush yards over 64.5** — fair_p 0.684 [YELLOW] | BUF @ GB
- **J.Cook (BUF) rush yards over 64.5** — fair_p 0.711 [GREEN] | BUF @ GB

### Totals — unbiased on average, noisy per game

- BUF @ GB: projected total 38.8 (typical range 26.8-50.8)

## Soft-matchup targets (🎯) — scoring props vs bottom-10 defenses

None this slate — no carded scoring prop faces a bottom-10 defense.

_Opp Def is annotation only: it never changes fair_p, lights, or 🔥. Ranks are team-level and frozen as of this week; #10 vs #11 are near-identical defenses, hence the rank number._

## SNF — Sunday night

### BUF @ GB — Sunday 20:20 ET [LOCKED]

Model: **BUF +5.7** (p=0.34) | total **38.8** | 1H: GB -3.1 / 20.2

MIE battles (delta, + favors GB):
- pressure on QB: +0.184 (H +0.307 / A +0.122)
- pass EPA/dropback: +0.002 (H -0.036 / A -0.038)
- rush EPA/rush: -0.241 (H -0.140 / A +0.101)
- explosive pass rate: -0.011 (H +0.054 / A +0.065)
Defense tiers: GB: neutral/tight/neutral; BUF: disruptive/tight/soft
Venue: Lambeau Field (Green Bay, WI)
- EPF: wind 6 mph forecast x 0.65 exposure = 4 eff (neutral)

Team DNA (scheme DNA: 2023-2025 pbp; personnel: trailing-4wk form):
- **GB offense** [run-heavy, deep-shot] — Matt LaFleur / OC Adam Stenavich (LaFleur Shanahan-tree play-action)
  pass 55% | RZ pass 50% | top targets: M.Golden, C.Watson, T.Kraft
- **BUF offense** [run-heavy, aggressive-4th, deep-shot] — Joe Brady / OC Pete Carmichael Jr. (Brady playcaller HC; Allen-centric spread)
  pass 55% | RZ pass 45% | top targets: D.Moore, K.Shakir, T.Johnson
- **GB defense** [neutral] — EPA/db allowed 0.041, EPA/rush allowed -0.026, RZ trip TD% allowed 59%
- **BUF defense** [neutral] — EPA/db allowed -0.004, EPA/rush allowed 0.001, RZ trip TD% allowed 59%
Script: **coin-flip** (garbage-time risk 0.25)
  expected pass rate: GB 58% (lead 16% / neutral 46% / trail 38%)
  expected pass rate: BUF 53% (lead 38% / neutral 46% / trail 16%)
DNA edges (mechanism-first):
- [moderate, z=-1.02] **GB short-area passing** — favors BUF defense (GB throws short 66% of attempts; vs a tight coverage unit the TE/slot eats underneath) | players: B.Melton
- [moderate, z=-1.00] **GB pass game** — favors BUF defense (GB passes 55% (run-heavy); opponent coverage allows -0.004 EPA/dropback (tight) — passing game muted) | players: M.Golden, B.Melton
- [moderate, z=+0.90] **GB run game** — favors GB offense (GB runs 45% of the time (pass rate 0.549, run-heavy); opponent run D allows +0.001 EPA/rush (neutral) — expect RB volume) | players: K.Johnson
- [moderate, z=-0.63] **BUF pass game** — favors GB defense (BUF passes 55% (run-heavy); opponent coverage allows +0.041 EPA/dropback (neutral) — passing game muted) | players: D.Moore
- [moderate, z=+0.63] **BUF deep passing** — favors BUF offense (BUF throws deep 12.8% (league 10.9%); opponent allows 8.1% explosive passes — chunk-play window) | players: D.Moore
- [moderate, z=+0.62] **BUF run game** — favors BUF offense (BUF runs 45% of the time (pass rate 0.547, run-heavy); opponent run D allows -0.026 EPA/rush (neutral) — expect RB volume) | players: J.Cook
- [mild, z=+0.53] **GB deep passing** — favors GB offense (GB throws deep 14.1% (league 10.9%); opponent allows 7.3% explosive passes — chunk-play window) | players: M.Golden
- [mild, z=-0.45] **BUF short-area passing** — favors GB defense (BUF throws short 68% of attempts; vs a leaky coverage unit the TE/slot eats underneath) | players: D.Moore
Red-zone watch [GB]:
  - B.Melton (+0.002 TD prob): GB throws 50% in the red zone; opponent allows TDs on 59% of RZ trips (league 58%)
  - M.Golden (+0.002 TD prob): GB throws 50% in the red zone; opponent allows TDs on 59% of RZ trips (league 58%)
  - K.Johnson (+0.007 TD prob): GB runs 60% at the goal line; K.Johnson owns the goal-line carries
Red-zone watch [BUF]:
  - D.Moore (+0.001 TD prob): BUF throws 45% in the red zone; opponent allows TDs on 59% of RZ trips (league 58%)
  - D.Knox (+0.001 TD prob): BUF throws 45% in the red zone; opponent allows TDs on 59% of RZ trips (league 58%)
  - J.Cook (+0.000 TD prob): BUF runs 63% at the goal line; J.Cook owns the goal-line carries
_DNA reported separately; projections use MIE/EPF only (dna.blend_into_projections=false)_

Prop DNA — top set (QB x coach x team-DNA x defense-DNA x script):
- **GB QB: Jordan Love** [deep-ball-hunter]
  why: Jordan Love QB (deep-ball-hunter) vs BUF coverage (-0.004 EPA/db, pressure 22%)
  WR1 **M.Golden** (tgt share 23%): rec mean 4.9 vs 4.5 (fair_p 0.595); yds mean 79.8 vs 54.5 (fair_p 0.662)
    why: M.Golden target share 23%; BUF coverage allows -0.004 EPA/db
  RB **J.Jacobs** [YELLOW]: att mean 22.6 vs 13.5 (fair_p 0.979); yds mean 82.8 vs 64.5 (fair_p 0.684)
    why: J.Jacobs projects 22.6 carries (script 42% run); no goal-line role; BUF run D allows +0.001 EPA/rush
  Defense grade: **BUF 54/100** — BUF grades 54/100 vs GB (pass-leaning offense): takeaways +2.1, coverage +0.7
- **BUF QB: Josh Allen** [mobile-creator]
  why: Josh Allen QB (mobile-creator) vs GB coverage (+0.041 EPA/db, pressure 22%)
  RB **J.Cook** [GREEN]: att mean 19.1 vs 13.5 (fair_p 0.902); yds mean 92.5 vs 64.5 (fair_p 0.711)
    why: J.Cook projects 19.1 carries (script 47% run); has goal-line role; GB run D allows -0.026 EPA/rush
  Defense grade: **GB 51/100** — GB grades 51/100 vs BUF (balanced-leaning offense): pressure +0.4, takeaways -0.2
Top anytime-TD candidates:
- **J.Cook** (BUF rush_tds, fair_p 0.528): goal-line back; soft RZ defense (59% TD allowed); script coin-flip
- **J.Jacobs** (GB rush_tds, fair_p 0.444) [🛡️#5]: soft RZ defense (59% TD allowed); script coin-flip
- **C.Watson** (GB rec_tds, fair_p 0.433) [🛡️#4]: soft RZ defense (59% TD allowed); script coin-flip
_Prop DNA reported separately; projections use MIE/EPF only (prop_dna.blend_into_projections=false)_

Inactives [BUF]: out: Greg Rousseau; questionable: —. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)
Inactives [GB]: out: Skyy Moore, Collin Oliver; questionable: Josh Jacobs, Aaron Banks, Sean Rhyan, Jonathan Ford, Jacob Monk. (weekly practice report + weekly roster reserve list — NOT official gameday inactives)

Props (lines are **reference lines**, not market lines):

| Player | Pos | Market | Line | Fair P(over) | Proj mean | Book | Flags | Opp Def |
|---|---|---|---|---|---|---|---|---|
| J.Cook | RB | rush_yds | 64.5 | 0.711 | 92.5 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.711 (54-59% hit); mean/line 1.43; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 68.3% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Jacobs | RB | rush_yds | 64.5 | 0.684 | 82.8 | model-only (price-needed mode) | GATE ALT-UP — R10 concentration reliability: caution leg at fair_p 0.684 (54-59% hit); mean/line 1.28; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 90% >= 60%, +3.3 att re-allocated from capped RB2(s); concentration reliability: proj 105.4% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Jacobs | RB | rush_att | 13.5 | 0.979 | 22.6 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.67; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 90% >= 60%, +3.3 att re-allocated from capped RB2(s); concentration reliability: proj 105.4% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| M.Golden | WR | rec_yds | 54.5 | 0.662 | 79.8 | model-only (price-needed mode) | mean/line 1.63; PROJECTED next-man-up: +2% targets share (inactive: S.Moore); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Cook | RB | rush_att | 13.5 | 0.902 | 19.1 | model-only (price-needed mode) | GATE ADVISORY — suggest step down: fair_p 0.75+ bucket hits 53%, not 80%; mean/line 1.41; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives); concentration reliability: proj 68.3% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Cook | RB | rush_tds | 0.5 | 0.528 | 0.7 | model-only (price-needed mode) | mean/line 1.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Love | QB | pass_tds | 1.5 | 0.571 | 1.9 | model-only (price-needed mode) | mean/line 1.27 | — |
| C.Watson | WR | rec_yds | 54.5 | 0.524 | 61.3 | model-only (price-needed mode) | mean/line 1.25; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| M.Golden | WR | receptions | 4.5 | 0.595 | 4.9 | model-only (price-needed mode) | mean/line 1.21; PROJECTED next-man-up: +2% targets share (inactive: S.Moore); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| J.Love | QB | pass_yds | 249.5 | 0.658 | 280.6 | model-only (price-needed mode) | mean/line 1.12 | — |
| J.Jacobs | RB | rush_tds | 0.5 | 0.444 | 0.6 | model-only (price-needed mode) | GATE ALT-DOWN — R9 hard defense (🛡️) at fair_p 0.444 in 0.40-0.50 (15.9% hit); mean/line 1.20; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 90% >= 60%, +3.3 att re-allocated from capped RB2(s) | 🛡️#5 |
| C.Watson | WR | rec_tds | 0.5 | 0.433 | 0.6 | model-only (price-needed mode) | GATE ALT-DOWN — R9 hard defense (🛡️) at fair_p 0.433 in 0.40-0.50 (15.9% hit); mean/line 1.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#4 |
| J.Jacobs | RB | receptions | 4.5 | 0.460 | 4.3 | model-only (price-needed mode) | GATE ALT-DOWN — R15 mean/line 0.76 < 1.00 floor (ratio <1.00 band hits 31.6% among kept rows); mean/line 0.76; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Shakir | WR | rec_yds | 54.5 | 0.364 | 53.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.364 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 1.08; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| M.Golden | WR | rec_tds | 0.5 | 0.383 | 0.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.383 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 1.00; PROJECTED next-man-up: +2% targets share (inactive: S.Moore); replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#4 |
| D.Kincaid | TE | rec_tds | 0.5 | 0.376 | 0.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.376 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 1.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| C.Watson | WR | receptions | 4.5 | 0.230 | 3.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.230 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.89; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| D.Moore | WR | rec_yds | 54.5 | 0.278 | 42.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.278 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.87; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| D.Moore | WR | receptions | 4.5 | 0.222 | 3.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.222 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.86; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| K.Shakir | WR | receptions | 4.5 | 0.189 | 3.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.189 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.84; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Allen | QB | pass_yds | 249.5 | 0.357 | 205.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.357 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.82; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| J.Allen | QB | pass_tds | 1.5 | 0.346 | 1.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.346 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.80; explosive-variance x1.35 on pass_yds (EPA mute, neutral explosives) | — |
| D.Kincaid | TE | receptions | 4.5 | 0.280 | 3.8 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.280 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.63; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Kraft | TE | receptions | 4.5 | 0.254 | 3.7 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.254 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.61; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Shakir | WR | rec_tds | 0.5 | 0.289 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.289 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| B.Melton | WR | rec_tds | 0.5 | 0.283 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.283 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#4 |
| D.Moore | WR | rec_tds | 0.5 | 0.251 | 0.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.251 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.60; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| D.Kincaid | TE | rec_yds | 54.5 | 0.278 | 42.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.278 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.58; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Jacobs | RB | rec_yds | 54.5 | 0.225 | 38.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.225 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.56; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Latu | TE | receptions | 4.5 | 0.173 | 3.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.173 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.56; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| K.Latu | TE | rec_yds | 54.5 | 0.240 | 37.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.240 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.51; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Kraft | TE | rec_yds | 54.5 | 0.201 | 35.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.201 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.48; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| B.Melton | WR | rec_yds | 54.5 | 0.131 | 23.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.131 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.48; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Latu | TE | rec_tds | 0.5 | 0.215 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.215 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; short form window (1 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| T.Kraft | TE | rec_tds | 0.5 | 0.169 | 0.2 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.169 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | 🛡️#4 |
| B.Melton | WR | receptions | 4.5 | 0.000 | 1.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.40; short form window (2 games) — high variance; blended to replacement; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| K.Johnson | RB | rush_att | 13.5 | 0.000 | 4.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.32; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 90% >= 60%, capped at 20% of team carries (7.6 -> 4.3 att); concentration reliability: proj 20.1% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| J.Cook | RB | receptions | 4.5 | 0.000 | 1.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.28; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| J.Cook | RB | rec_yds | 54.5 | 0.079 | 14.3 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.079 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.21; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| K.Johnson | RB | rush_tds | 0.5 | 0.076 | 0.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.076 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 90% >= 60%, capped at 20% of team carries (7.6 -> 4.3 att) | 🛡️#5 |
| K.Johnson | RB | rush_yds | 64.5 | 0.016 | 13.1 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.016 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.20; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; RB2 share cap (W10 TNF prior, n=1): lead share 90% >= 60%, capped at 20% of team carries (7.6 -> 4.3 att); concentration reliability: proj 20.1% of team carries >= 20% (bell-cow usage — feedback study: caution legs hit 42.1% vs 23.9% pool; shared-slip bar still applies, max 1 slip/game); SHARED-LEG BAR (max 1 slip/game — concentration reliability) | — |
| R.Davis | RB | rush_att | 13.5 | 0.000 | 2.4 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.18; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Davis | RB | rush_yds | 64.5 | 0.042 | 9.9 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.042 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.15; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| R.Davis | RB | rec_yds | 54.5 | 0.030 | 6.6 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.030 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.10; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| K.Johnson | RB | receptions | 4.5 | 0.000 | 0.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.09; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| R.Davis | RB | receptions | 4.5 | 0.000 | 0.5 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.000 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.09; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |
| K.Johnson | RB | rec_yds | 54.5 | 0.025 | 5.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.025 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.07; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR | — |
| R.Davis | RB | rush_tds | 0.5 | 0.041 | 0.0 | model-only (price-needed mode) | GATE STAY-AWAY — R14 fair_p 0.041 < 0.40 floor (fair_p <0.40 bucket hits 18.6%); mean/line 0.00; replacement-prior QB check-down shift (W10 TNF prior, n=1): targets x1.35 TE / x1.25 RB / x0.90 WR; explosive-variance x1.35 on rec_yds (EPA mute, neutral explosives) | — |

SSA slips:
- **BUF @ GB** (joint fair p=0.559, fair 1.79): qualifies at >= **2.15 (115)**
  - J.Cook rush_yds over 64.5 (fair p=0.711)
  - J.Jacobs rush_yds over 64.5 (fair p=0.684)
  - Gate 1 sourced to market spread -2.5 via hardrockbet
  - Rule 3: slip is +EV (20% edge) at book price >= 2.15 (115). Evaluate against your book at ticket time; books shade SGP prices for correlation.

## 🧪 Smackers Lab

_Leaders (season-to-date through Week 14) and streaking players with their model props — the special-slip pool. Annotation only: the 🧪/⭐ marks never change fair_p, lights, or 🔥. Price-needed is the +20% edge price, not a +EV claim. Only players on this slate; confirmed outs excluded; a leader with no model row is omitted, never priced by analogy._

### Leaders — season-to-date (top 3)

- 🧪 J.Cook (BUF) — BUF @ GB — Rush yards leader #2 (1,230 yds) — Rush yds o64.5: 0.711, -145, 🟢 — Opp Def #21 (rush)
- 🧪 J.Love (GB) — BUF @ GB — Pass yards leader #3 (3,382 yds) — Pass yds o249.5: 0.658, -121, 🟡 — Opp Def 🛡️#4 (pass)

### Streaks — last 3 games

_No streak qualifies this slate (no QB 250+ pass yds ×3, no RB 100+ rush yds ×3, no WR/TE 100+ rec yds ×3)._

---
## Honest limitations

- **Script gate (feedback study, Dec 10, 2026):** the gate ran BEFORE form ranked legs — stale-team void, fair_p <0.30 floor, Q1-TD exclusion, wind on receptions. This slate: 0 stale-team rows voided, 35 stay-away, 3 alt-down, 2 alt-up, 24 de-shifted, 2 advisory (concentration-caution legs at fair_p >=0.75 kept at their carded line with a suggested step-down note — Fresh, Dec 11). Props are ranked by model-mean / book-line ratio first, fair_p second; fair_p is a ranker only, never a probability (the >=0.75 bucket hits 53%). Game script does NOT gate prop hit rates — it stays for slip correlation only.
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
