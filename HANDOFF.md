# Game Script — Handoff Notes

This file is for whoever (human or Claude session) picks this project up next.
It captures the state, the decisions already made, the known bugs, and the
open questions — so you don't have to re-derive any of it from scratch.

Read this *before* touching `build_data.py` or `index.html`.

## Live site (2026-10-20)

- https://drilium.github.io/game-script/ — repo `Drilium/game-script`, Pages source "GitHub Actions".
- First refresh and publish runs succeeded 2026-10-20 (~1:10am ET). Data commits come from `nfl-data-bot`.

## Product vision and design rules (from Dre, keep these)

- **What makes this app different:** comparison, and ease of access. Anyone
  can come, learn and understand more. Give as much data AND context as
  possible. Most apps hide the data behind hit rates and trends and leave out
  matchup differences, weather and injuries, and how those change player and
  team matchups. This app shows them.
- **Design rule:** data sits in its own raised boxes, a different color from
  the page background (matte stone page, white boxes in light mode; graphite
  boxes on near-black in dark mode), so it pops off the page. Apply this to
  every new table, chart, list and comparison (CSS: `.scroll`, `.tugs`,
  `.viz`, `.tiles`, `.kp`, `.ldr>div`, `.lines`, `.gterm`).
- **Whole picture:** every game since 2024 plus the next matchup's context,
  not "last 5 / last 8" windows.
- **Props and fantasy are separate (2026-10-20, later):** prop research and
  fantasy help both stay, but each lives in its own labeled section (dark
  "Player props" / "Fantasy (PPR)" / "Context for both" bands on This week and
  player pages, plus a dedicated Fantasy page). Props first, fantasy second.
- **Contrast:** data boxes must stand well apart from the page (light: white
  boxes, `--edge` border and `--lift` shadow on a #C7C2B6 page; dark: #202725
  boxes on #050606).
- **Props research first, fantasy second (2026-10-20):** player-prop research
  is the main focus. Fantasy stays, but it always comes after the prop data:
  last in stat lists, tiles, charts, the home page and the glossary.
- **Everything links:** stat titles go to the glossary; every "defense
  allows" number goes to the games and players behind it; players and teams
  link to their pages, so you can move around the data by clicking.

## What this project is

"Game Script" is an all-in-one, free, real-data NFL analysis web app. The
founding principle, stated explicitly by the owner (Dre) and still the
north star: **analysis first, odds second.** The app should be able to say
things like "Troy Franklin's reception prop is mispriced relative to his
real usage" based on real averages — not built around betting, built
around understanding matchups, usage, and game script, with odds layered
on top later only to flag under/overpriced players.

A second original idea — a "fake news detector" that compares crowd
narrative/pre-game buzz against what the data actually says — was part of
the original pitch and has **not been built yet**. It's still a good
differentiator if there's appetite to pursue it (would need a news/injury
feed — see Roadmap below).

## Architecture (as simple as it gets, on purpose)

- **`index.html`** — a single-file vanilla-JS SPA, hash-routed
  (`#/game`, `#/players`, `#/compare`, `#/props`, `#/player/<id>`). No
  framework, no build step.
- **`nfl_data.json`** — the entire dataset, fetched at page load via
  `fetch('nfl_data.json', {cache:'no-store'})`. This is why opening
  `index.html` directly as a `file://` URL does NOT work — browsers block
  `fetch()` of local files. It must be served over real HTTP (Netlify in
  prod, `python3 -m http.server` locally).
- **`build_data.py`** — the entire data pipeline. Pulls from nflverse's
  free public GitHub release assets (rosters, weekly player stats, snap
  counts, schedule w/ closing lines, FTN charting, Next Gen Stats,
  play-by-play), reshapes it, and writes `nfl_data.json`.
- **`.github/workflows/refresh-data.yml`** — GitHub Actions: runs after
  every game window (Fri, Sun x3, Mon x2, Tue x2 in UTC cron) plus manual
  `workflow_dispatch`; reruns `build_data.py`, commits the four JSON files,
  then publishes to GitHub Pages (Pages source must be "GitHub Actions").
  Code pushes to `main` republish without rebuilding data. No server, no
  database, anywhere in this stack.
- **`netlify.toml`** — `publish = "."`, no build command. Pure static
  hosting.

This repo folder now has the `.github/workflows/refresh-data.yml` file
placed correctly (it was previously lost on a prior drag-and-drop upload
to GitHub's web UI — `.github` is a hidden folder and drag-and-drop can
silently skip it). **When pushing this repo to GitHub, do not drag-and-drop
the whole folder through the web UI** — either `git push` from a real git
client, or use "Add file → Create new file" and type the full path
(`.github/workflows/refresh-data.yml`) so GitHub creates the folder itself.

## Data sourcing — what's free and already wired up

All of it comes from `nflverse/nflverse-data` on GitHub (public release
assets, CSV/CSV.GZ). No paid API is involved in anything currently built.

- Rosters, weekly player stats, snap counts, full schedule (incl. closing
  betting lines) — plain CSV.
- FTN charting data (`stats_player_week` + a separate FTN file) — joined
  into play-by-play via `(game_id, play_id)` ⇄
  `(nflverse_game_id, nflverse_play_id)`. Covers ~97% of all plays, 100% of
  pass/dropback plays. Gives: `n_defense_box`, `n_blitzers`,
  `n_pass_rushers`, `is_play_action`, `is_rpo`, `is_motion`,
  `is_screen_pass`, `is_no_huddle`, `is_drop`, `is_catchable_ball`,
  `is_contested_ball`, `is_interception_worthy`, `is_throw_away`,
  `is_qb_fault_sack`.
  - **FTN does NOT include man/zone coverage shell, personnel groupings
    (11/12/21 personnel), or alignment (slot vs. wide).** This was
    confirmed by directly inspecting the CSV header — don't assume it's in
    there under a different field name.
- Next Gen Stats — `ngs_receiving.csv.gz`, `ngs_rushing.csv.gz`,
  `ngs_passing.csv.gz`. These are single combined files spanning *all*
  seasons, not per-season files — don't re-fetch per season.
  - `avg_separation`, `avg_cushion`, `avg_intended_air_yards`,
    `avg_yac_above_expectation` (receiving)
  - `efficiency`, `rush_yards_over_expected_per_att`,
    `percent_attempts_gte_eight_defenders` (rushing)
  - `avg_time_to_throw`, `aggressiveness`,
    `completion_percentage_above_expectation` (passing)
  - **The `week==0` "season aggregate" row is NOT reliably published
    early in a season.** Don't rely on it — average the `week>0` rows
    yourself instead. (Confirmed empirically: Puka Nacua had zero
    `week==0` rows checked early in 2026.)
- Red zone trip/TD rate — computed directly from play-by-play, no FTN
  needed: group by `(game_id, posteam/defteam, fixed_drive)`, a drive is a
  "trip" if any play has `yardline_100<=20`, a "TD" if
  `fixed_drive_result=='Touchdown'`.

**Gotchas that will burn you if forgotten:**
- Every nflverse fetch **must** send a `User-Agent` header, or GitHub
  returns empty/blocked content with no obvious error.
- Play-by-play and NGS files are gzip — use `gzip.decompress()`.

## What's explicitly NOT free / NOT solvable without a vendor contract

This was researched thoroughly — don't re-research it, the answer won't
have changed:
- **Man/zone coverage shell, personnel groupings, alignment data** — not
  published free anywhere *live*. (Correction 2026-10-26: nflverse's
  `pbp_participation` files do carry man/zone, coverage shell and routes
  for completed seasons, 2024 and 2025 — now used. The current season
  still isn't available.) PFF, Sports Info Solutions, and Pro
  Football Reference all have it, but **all three prohibit automated
  scraping in their terms of service** — don't build a scraper against
  them. A real subscription/API contract is the only compliant path.
- **NFL Big Data Bowl (Kaggle)** has real, human-verified coverage labels
  tied to real player-tracking data — but it's released once a year as a
  historical slice of *past* seasons. It can never be "live for the
  current season," no matter how good a model built on it is, because the
  raw tracking data for current games isn't released in real time. Good
  for an offline research/portfolio project; not a fix for weekly
  auto-update.
- **NFL Pro** ($14.99/mo or $99.99/yr) — human-only dashboard + film, no
  API/export. Useful for personal film study, not automatable.
- **Sportradar** — genuine 30-day free trial exists, production-equivalent
  data at throttled rate limits, but note some products (likely including
  NGS/tracking-specific ones) are sales-gated even inside a trial account,
  per their own docs. Worth trying for odds/injury data; don't expect
  coverage-shell data to be included.
- **"Build a bot that watches the game and calls coverages"** — technically
  a real field of research (that's literally what Big Data Bowl entrants
  do), but needs live broadcast-feed computer vision or real-time
  tracking-data access neither of which is available to an indie builder
  today. Flagged as a hard, multi-month ML project, not a weekend feature.

## Position-attribution bug — FIXED (2026-10-19)

**Was:** the multi-season history / defense-allowed loop in `build_data.py`
joined every stat row to the **current roster** (`roster.get(pid)`). That
silently dropped every row for a player no longer on an active roster
(13,212 of 43,087 REG rows across 2024-26 — 31%) and misfiled anyone who
changed position. Dallas looked ~13th in pass yds allowed; really 27th
(250 yds/g) and 32nd in pass TDs allowed. CIN and WAS were even further off.

**Fix as shipped:** defense-allowed now uses each row's own
**`position_group`** column — NOT `position`, as the earlier note
suggested. In `stats_player_week_*.csv`, `position` is granular (CB, SAF,
DT, DE, FB, OT...) while the app/roster vocabulary is grouped (QB, RB, WR,
TE, DB, LB, DL, OL, SPEC). `position_group` matches; raw `position` would
have dropped fullbacks from "allowed to RBs". Per-player history (`hist`)
is still limited to current-roster players and uses their *current*
position's columns so the table on their page lines up.

`build_scheme()` was checked: it does not have this bug. Team tendencies
come from `posteam`/`defteam` per play; the roster is only used to limit
grades to current players, which is intended.

Keep the string-matching discipline: a loose substring match like
`if fn in nm or nm in fn` matches an **empty** `player_display_name` to
everything (`"" in nm` is always true). Use exact equality.

## Front-end fixes (2026-10-19)

- The top banner said "refreshed undefined": `NOTE` was a string built at
  parse time, before `nfl_data.json` loaded. It is now a function.
- Props verdict badges used `.flag.ok/.d/.q` classes with no CSS, so they
  had no color. Green, red and neutral styles were added.

## UI redesign + Compare (2026-10-19)

`index.html` was rewritten (still one file, vanilla JS, hash routes, no build):
- Routes: `#/` this week, `#/game/<id>` matchup, `#/teams`, `#/team/<ABBR>`,
  `#/players`, `#/player/<gsis_id>`, `#/compare/players/<a>/<b>`,
  `#/compare/teams/<A>/<B>`, `#/props`. Old `#/compare/<a>/<b>` links still work.
- Global search box in the header (press `/`), keyboard-navigable combobox.
- Compare: "tug of war" rows. A = blue, B = orange (a CVD-checked pair).
  Bar length = percentile at the position (players, among players with a real
  role: `qualifies()`) or league rank (teams). Yellow tick = league median.
  Style metrics (pass rate, motion %, aDOT, etc.) show rank but never pick a
  winner. Season / last-3-games toggle for players.
- The yellow line is the one visual signature: league median on bars, the
  user's line on player game charts and Props strips.
- Matchup page: tale of the tape, each offense vs the opposing defense,
  defense-allowed by position, key players with matchup notes, head to head.
- Defense-allowed ranks: 1 = allows the least. On player-facing views it is
  shown from the player's side (a high rank = friendly matchup, green).

`build_data.py` additions that power this:
- `team_stats[team]`: record, points, ATS and over/under vs closing lines,
  per-game offense and defense (yards, EPA/play, EPA/dropback, EPA/rush, TDs,
  turnovers, sacks, pass rate, plays), and a weekly `log`. Built from every
  stat row by its own `team` / `opponent_team`, never the current roster.
  Note nflverse `spread_line` is the expected HOME margin (positive = home favored).
- `past_games`: prior-season results for head-to-head.
- `wk[].fp`: PPR fantasy points per game in each player's game log.

## Player vs defense, team colors, full-sample stats (2026-10-19, later)

Owner asked for: (1) comparing a skill player against the opposing team's
individual defenders, (2) three team colors instead of one, (3) no
"last N games" windows: show the whole picture plus the next matchup.

**Defenders, data side (`build_data.py`):**
- Roster `depth_chart_position` is kept as `pp` (CB, FS, SS, ILB, OLB, DE,
  DT, NT). The UI groups these into roles CB / S / LB / DL and computes
  percentiles within the role, so corners rank against corners.
- Defender season stats now include QB hits, tackles for loss, forced
  fumbles; weekly logs include them too. Season splits `sz` for prior
  seasons exist for every player (offense per game; defense tackles per
  game, splash plays as season totals).
- `build_h2h()` streams 3 seasons of play-by-play (2024-26, ~45 MB
  compressed total) and records, for every offensive player vs every
  defender, the plays where the defender was CREDITED: tackler, pass
  defensed, interception, sack/half sack, QB hit. Output goes to
  `nfl_h2h.json` (~0.9 MB) as
  `pairs[offense_id][defender_id] = [plays, yards, td, pd, int, sacks, qb_hits, seasons_bitmask]`.
  The site loads it lazily.
- **Honest limit, keep it in the UI:** free data does not record coverage
  assignments. A credited play means the defender was around the ball
  (made the tackle / broke it up), not that he was in coverage. The UI says
  this wherever the numbers appear (`CREDIT_NOTE`).
- `dv` on each defender (this season): plays vs WR/TE/RB, catches he
  tackled and yards on them, run tackles, yards on them, stuffs (runs
  tackled at or behind the line).
- `teams` meta: name + 3 colors from nflverse `teams_colors_logos.csv`,
  near-duplicate colors removed, with `TEAM_COLOR_OVERRIDES` for teams whose
  file colors are short or are logo accents rather than uniform colors.

**UI:**
- New `#/compare/defense/<player_id>/<TEAM>` ("Player vs defense" tab):
  what that defense allows to his position (every stat, ranked), team
  defensive tendencies, every defender at the spots that matter for his
  position (WR: CB/S/LB; TE: LB/S/CB; RB: LB/DL/S; QB: DL/LB/CB/S) with
  percentiles and their credited plays against him, a side-by-side card
  for any defender, every credited play against him by current defenders
  league-wide, and his games against that team.
- Defender player pages: role percentiles, every season, game log, the
  next opponent's players he'll see with head-to-head, and everyone he has
  made plays against.
- Matchup and team pages list every defender who has played.
- Team mark everywhere = three equal color bands (`flag()`), bigger.
- Removed: the "last 3 games" toggle and the 300-row cap on Players.
  Added: "Every season" tables (2024 on, plus an all-seasons row), game
  charts covering every game since 2024 with a season filter, compare
  toggle "This season / Every game since 2024", and Props showing both
  this season and since-2024 averages and hit rates. When those disagree,
  the read says so instead of picking one.

## Schedule ahead + Compare tab carry-over (2026-10-19, later)

- `games[]` now carries everything nflverse publishes in advance for every
  game of the season, including future ones: `time` (kickoff, ET), `gt`
  (game type; playoff games appear automatically once scheduled), `loc`
  (`Neutral` = international/neutral site), `stad`, `roof`, `surf`, `ar`/`hr`
  (away/home rest days), `div`, `aqb`/`hqb` (listed starting QBs).
- Shown on: game tiles and the matchup page (kickoff, venue, rest, listed
  QBs); team pages (full 18-week schedule with bye, opponent record and
  O/D EPA ranks, venue, rest edge, remaining strength of schedule); teams
  list (next game, combined record of opponents left); players list (next
  game); player pages ("Schedule ahead": every remaining game rated for
  him, from defense-allowed rank for skill players or opponent offense EPA
  rank for defenders); Compare players and Compare teams (both schedules
  week by week, side by side).
- Compare carry-over (owner's rule): the player last picked on Players
  (player A) carries into "Player vs defense" on the next tab switch, set
  against his next opponent; the player last picked on "Player vs defense"
  carries back to Players as A. After that first switch, choices made
  inside a tab stay independent until a new player is searched. A
  defender picked as A can't carry into "Player vs defense" (offense only),
  so that tab keeps its own player. State lives in `CARRY` in index.html.

## Outlook, player vs player, longest plays (2026-10-20)

**Data (`build_data.py`, inside the play-by-play scan):**
- Longest reception `lr` and longest run `lru` for every player-game since
  2024 (not in the weekly stats file), attached to `hist` and `wk` lines.
- Defense-allowed now also has `lr` (average longest catch allowed per game
  to that position), `x20` (20+ yard catches allowed per game), and `lru`
  for RBs.

**Projection model (`project()` in index.html), deliberately simple and
explained in the UI ("How the projection works"):**
1. Base = per-game average, blending this season with every game since
   2024. This season's weight = min(games, 6)/12, so at most half.
2. Defense factor = 1 + half of (opp allowed to his position / league avg
   - 1), capped 0.8 to 1.2.
3. Game-script factor = implied team total (from closing/current spread and
   total) vs his team's points per game; volume stats move 30% of the gap,
   TDs 60%, capped 0.9 to 1.1. No lines posted means factor 1.
4. Range = 25th to 75th percentile of his games since 2024 times the same
   factors.
It is not a betting model; the UI says so. Good next steps if it's
extended: weight defense allowed toward this season, use team pass/run rate
for volume, and backtest projections against actual results.

**Likely one-on-ones (`likelyPairs()`):** WR1-3 by targets vs CB1-3 by
snap %, top TE vs top safety (or LB), lead RB vs top LB, starting QB vs top
pass rusher (2 x sacks + QB hits). This is a role-based pairing, not
charted coverage, and the UI says that everywhere it appears.

**UI:**
- New `#/outlook` page: every player's projection for any remaining week
  (defaults to the next full week), by position, sortable, with the likely
  one-on-one and a link to the player-vs-defense view.
- New Compare tab "Player vs player" (`#/compare/duel/<offense>/<defender>`):
  defaults to his likely one-on-one in his next game; head to head, how the
  defender handles that position, both players' seasons, the game outlook,
  other likely one-on-ones in that game.
- Matchup page has a "Player vs player" section for both sides.
- Every player-context matchup link now opens that player's stats against
  that defense: the player page "Next" button, the Players list "Next game"
  column, Schedule ahead, key player lists, Outlook "Details".
- Player pages and the player-vs-defense view show the outlook table.
- Props shows the next-game projection for the stat.
- Compare carry-over now spans Players, Player vs defense and Player vs
  player (`PICK`/`SEEN` in index.html): the most recently searched player
  carries into the tab you switch to, once.

## Design overhaul (2026-10-20)

Goal from the owner: tighter, cleaner, data-first; less "cartoony"; team
marks as circles; aligned city/team names; charts that keep every value
readable when one game is an outlier.

- Type: Archivo at normal width. Page titles 34px (28 on phones), section
  heads 19px, body 15px, tables 14px with 12px headers, stat figures 24px
  with tabular numbers. The giant condensed display type is gone.
- Chrome: hairline rules (1px) instead of 2px ink rules; 6-8px radii;
  smaller buttons and controls.
- Team mark: three overlapping circles in the club's colors (`flag()`;
  sizes `sm`, default, `mid`, `lg`). The mark sits inline with the full team
  name everywhere (team header, scoreboard), which fixes the misalignment.
- Percentiles: Baseball Savant-style slider (`pctBar()`): track, fill,
  yellow median tick, and a circle with the percentile number, on a 5-step
  red-to-green scale (`--p0`..`--p4`). Tables use the small circle `pcDot()`.
- Charts (`gameBars`, `lineChart`, `marginChart`):
  - `capScale()` finds outliers (beyond Q3 + max(2 x IQR, 0.6 x Q3)). When
    one exists, the scale fits the normal games and the outlier runs past
    the top into an overflow band with a cut mark and its real value
    ("break the frame", PolicyViz). A note under the chart explains it.
  - Every bar is value-labeled when there are 20 or fewer games; labels are
    drawn after the yellow line with a halo so the line never hides a value.
  - Negative values (e.g. -8 receiving yards) draw below zero.
  - Line charts carry a compact data table underneath; the higher value
    each week is bold.
  - The canvas is 980 units wide so chart text renders at normal size on
    desktop; on phones charts scroll sideways at a readable size.

## Glossary, linked titles, team-color fix (2026-10-20)

- **Bug fixed:** team marks showed one color three times because a rebuild
  hit a temporary network error fetching `teams_colors_logos.csv` and wrote
  an empty `teams` block. Now every download retries (`_get`, 4 tries with
  backoff), `build_data.py` carries `DEFAULT_TEAM_COLORS` for all 32 clubs
  as a backstop, and `index.html` starts `TC` from the same table, so marks
  can't fall back to a single color again.
- **Category titles** (tile labels, comparison row labels, line labels such
  as Spread/Total) are bold in their own indigo `--title` color (#4B3FB0
  light, #B1A9F7 dark), kept distinct from green/red status colors and the
  blue/orange A/B identity colors. Each title links to its definition.
- **Glossary page** `#/glossary` (also in the nav): ~80 entries in 13
  groups, each with a plain-language definition, "how to read it", and the
  source. Data lives in `GLOSS` in index.html:
  `[id, group, term, definition, how to read it, source, stat keys]`.
  `glab(text, key, id)` renders a linked title; `GLK` maps stat keys to
  entries, `lblId()` maps comparison-row labels. Add a stat? Add its key to
  the matching entry's key list and the title links automatically.
  `#/glossary/<id>` scrolls to and briefly highlights the entry.
- **Scroll memory:** the site remembers where you were on each page. The
  glossary's "Back to the page you were on" button and the browser back
  button both return to the same scroll position.

## Drill-down behind every defense number + boxed design (2026-10-20)

- New data file `nfl_allowed.json` (~0.5 MB, loaded only on drill-down pages,
  committed by the weekly workflow): for every defense, every regular-season
  game since 2024 with each opposing QB/RB/WR/TE's line, including players no
  longer on a roster (names kept), plus weather (temp, wind, roof), home/away,
  and 20+ yard catches allowed. Built by `build_allowed_log()` from the same
  rows as `defense_allowed`, so the averages match exactly (checked: NE allows
  215.6 pass yds/g to QBs in both).
- New page `#/allowed/<TEAM>/<POS>/<stat>`: allowed per game with rank, league
  average, most and fewest in a game, games above league average; a chart of
  every game against the league average (yellow line); every game with the
  opposing players and their numbers (hover for the full line); biggest
  individual games against them; who faces them next. Season filter, position
  and stat chips, and a defense picker, so pages link into each other.
- Every "allows" number on the site (matchup page table, team page table,
  player-page matchup tiles, team compare, outlook) is a dotted-underline link
  into that page. Back returns to the same scroll spot.
- **Free injury reports exist:** nflverse publishes `injuries/injuries_<season>.csv`
  (weekly report status and practice participation), including 2026. The
  earlier note that injuries need a paid feed was wrong for the official
  report. Next step: show report status on player, matchup and outlook pages.

## Best props page + game script (2026-10-25)

- `#/best` (`vBest`): the strongest over/under spots per game for the next
  full week. For each qualifying QB/RB/WR/TE and main prop stats (`BP_KEYS`):
  reference line = his median this season (4+ games, else since 2024) to the
  nearest .5 (`halfLine`; whole-number medians lean toward the mean). Projection
  = `project()` x `scriptFactor()`. His whole spread of games since 2024 is
  centered on the projection (scaled by projection / career average) and
  checked against the line; projection and that hit rate must agree. Signal
  = distance from 50% with at most 16 games counted: Strong >= 2, Solid >= 1.4,
  Lean >= 1. Minimum lines (`BP_MIN`) drop tiny roles. Top 10 and each game
  show one pick per player; the full table shows all.
- Game script (`build_script_model` in build_data.py, `data.script`): within
  each team-season, pass rate vs how much more or less favored than usual,
  every REG game since 2024. Slope about -0.25 pass-rate points per point of
  spread (r about -0.13, n about 1,300). `gameScript()` turns this week's spread
  into an expected pass rate; pass stats x exp/usual, rush stats x the
  complement, capped at 10%.
- `project()` is now role-aware (`roleChanged`: new team, or usage changed by
  more than a third): this season's weight rises to full at 5 games.
- This week's Player props band opens with the top 4 Best props.
- Known limits: no real sportsbook lines (books already price matchups), no
  injury status. Glossary entries `best-props`, `game-script`.

## Fantasy page + props/fantasy separation + higher contrast (2026-10-20)

- `#/fantasy` (`vFantasy`): week picker, QB/RB/WR/TE/FLEX. Projected PPR
  points (`fpProj`: his blended PPR average scaled by the prop model's
  defense + market adjustments applied to the scoring stats, factor capped
  0.75-1.25), typical range, starter-level weeks (cut = per-game PPR of the
  12th QB/TE, 24th RB/WR this season, `fpCut`), opportunity, and PPR points
  the opponent allows to his position. Then a 32-team table of PPR points
  allowed to QB/RB/WR/TE, each linked to the drill-down.
- Data: `defense_allowed[team][pos].fp` (PPR allowed per game) and `fp` in
  every allowed-log player line; drill-down accepts `#/allowed/TEAM/POS/fp`.
- Player pages (offense): Player props band (outlook + hit-rate chart),
  Context band (season, how he wins, defenders, schedule), Fantasy band
  (`fantasySection`: PPR/g with percentile and position rank, since 2024,
  next-game projection, opponent PPR allowed, starter weeks, opportunity,
  best/worst game, PPR chart vs the starter line, PPR by season). Fantasy
  points no longer appear in the prop tiles, game chart or season table.
- This week: Player props band, Fantasy band (top projected PPR per
  position), Context band (stat leaders, best units).

## Stat leaders + props-first order (2026-10-20)

- **Leaders page** (`#/leaders`, `#/leaders/<group>`, `#/leaders/<group>/<stat>`):
  Passing, Rushing, Receiving, Scrimmage, Defense, Fantasy. Season totals or
  per game (`LD.mode`), position chips (`LD.pos`). Totals are summed from each
  player's weekly log (`ldTot`), so they agree with per-game numbers exactly;
  defender sacks/PD/QB hits/TFL/FF/INT use the season totals. Also: longest run
  and catch, 100-yard rushing/receiving games, 300-yard passing games, yards
  from scrimmage, rushing plus receiving TDs. Ties share a rank.
- Qualifying: per game needs half of the team's games; rates need 14 pass
  attempts, 6.25 carries or 3.5 targets per team game (`LD_MIN`).
- **Full list** for each stat shows every qualifier with every other stat in
  the group, plus the next game and what that defense allows to his position
  for that stat (linked to the drill-down); defenders get the opposing
  offense's EPA rank.
- **Props first:** nav is This week, Props, Outlook, Leaders, Players, Teams,
  Compare, Glossary. This week shows Prop research (top projections per
  position plus the matchups moving numbers most, `propResearch`), then stat
  leaders, best units, and fantasy leaders last. The Props page shows the same
  research under the watchlist. Player pages open with the next-game prop
  outlook and the hit-rate chart; fantasy points moved to the end of every
  stat list, and the default chart stat is the main prop stat. Key players
  show pass/rush/rec yards instead of fantasy points; the Players list "All"
  view sorts by yards from scrimmage.

## Game simulator + game-state data + injuries + coverage (2026-10-26)

Built because Dre wants the model to read play-by-play the way a game is
actually played: score state, penalties, where throws go, and lines that
look impossible but are just what a team has to do to win.

- **`build_script.py` (new)** — called from `build_data.py`, writes
  **`nfl_script.json`** (~400 KB, lazy-loaded by the simulator, player and
  team pages). From pbp 2024–2026 it builds:
  - Score state for every snap, offense view, before the play: trailing 9+,
    trailing 1–8, tied, leading 1–8, leading 9+.
  - Team pass rate per state (shrunk toward the league and the team's own
    2024–25 identity, prior strength 40), plays per game, targets and
    carries per dropback/run, average depth of target.
  - Every player's share of targets and carries per state. Denominators are
    every game he played offensive snaps in (snap counts keyed by name +
    team), not just games where he touched the ball. That fix took the sim
    from ~0.77 to ~0.9–0.96 of season averages.
  - Targets by field zone (short/deep × left/middle/right) for offenses and
    for defenses, against the league.
  - Penalties by team and season: offensive/defensive flags and yards,
    flags drawn, most common types. Defensive pass interference is credited
    to the targeted receiver (PI yards are not receiving yards).
  - Coverage from **`pbp_participation_<season>.csv`** (nflverse release
    `pbp_participation`): `defense_man_zone_type`, `defense_coverage_type`,
    `route`. **This is free, but only for completed seasons (2024 and 2025
    exist; 2026 isn't published).** It powers team man-coverage rate and
    shells, and each receiver's yards per target against man vs zone.
  - A "bank" of ~1,300 real team-games with final margin and share of plays
    in each state.
- **Simulator (`#/sim`, `#/sim/<gid>`, `#/sim/<gid>/<pid>`)** — 8,000 games
  per matchup. Home margin = spread + 13.5·N(0,1); a real team-game with a
  similar margin from the bank sets how many plays happen in each score
  state; play count blends team pace, the bank game and the total. Each
  state's dropbacks use the team's pass rate there; targets and carries go
  to players by their share in that state. Every target or carry is a real
  play from that player's history (thin samples mixed with a position
  pool), scaled by the opponent's per-opportunity defense and the QB's
  yards per attempt (both capped). Players' shares are normalized to what
  the whole roster normally takes, so an injury redistributes volume
  rather than losing it. The page shows how the game goes (margin buckets,
  dropbacks, carries, passing yards with ranges), lets you sit/put in any
  player and type any share, and gives the chance of any line plus a
  histogram for any player and stat.
- **Injuries:** `injuries/injuries_<season>.csv` (free nflverse). Latest
  week's status per player goes in `nfl_data.json` as `inj`. Out/Doubtful
  for that game's week sits him out automatically in the sim; Best props
  skips Out/Doubtful players and badges Questionable ones; player headers
  and game pages show the report.
- **Player pages:** "How his role changes with the score" (target/carry
  share by state), depth, field zones, red-zone looks, vs man/zone.
- **Team pages:** "Play calling by game state", "Where passes beat their
  defense", "Penalties", "Coverage".
- **Best props:** each card now also shows the simulated chance.
- Calibration check (week 8 slate): team targets, carries and attempts land
  within ~3–8% of season rates; player yardage means ~0.92–0.96 of season
  averages (some of that is intentional regression toward 2024–25 roles).
  **Not backtested yet** — the next real improvement is replaying past weeks
  and scoring the sim's probabilities.
- Limits: no live odds (lines come from the schedule file), coverage stops
  at 2025, in-game injuries and weather aren't modeled.

## Projections with schematic matchups + "last game: anything unusual?" (2026-11-02)

- **Projections page** (`#/outlook`, alias `#/proj`, `#/outlook/<gid>` for one
  game; nav label "Projections") now runs on the simulator instead of the
  old average-based model. Games are simulated one per tick (`olWarm`) so
  the page never freezes; progress text shows while it runs.
- **Schematic matchup factors** (`covFx`, `zoneFx`, `funnelFx`,
  `passFunnelFx`, `pressFx`, `rzFx`) are applied inside `simSide`, so the
  simulator, projections and Best-props "Simulated" % all agree:
  - Man/zone: defense's man rate (latest charted season, shrunk 25% to
    league) × receiver's yds/target vs man and vs zone (shrunk with 40
    targets). Cap ±8%.
  - Field zones: his target map (left/middle/right × short/deep) against
    the defense's yds/target allowed per zone since 2024, divided by the
    same for a league-average target map so it's an interaction only. Half
    weight, cap ±7%.
  - Target funnel: share of WR/TE/RB targets the defense allows vs league
    tilts each position's target share (renormalized; user-typed shares
    untouched). Half weight, cap ±12%.
  - Pass/run funnel: opponents' pass rate vs league shifts the team's pass
    rate in every score state by 35% of the gap (max ±3.5 pts).
  - Pass rush: defense pressure rate → QB yards per throw (−12% of the gap,
    cap ±5%) and interceptions.
  - Red zone: TD rate allowed on red-zone trips (shrunk with 15 trips) →
    TD chances, cap ±15%.
  - Defense vs position and QB quality as before. Each is an interaction
    on top of overall defense quality to avoid double counting.
- **Player pages:** "Next game projection" (sim average + middle-60% range
  per stat, anytime TD %, and a "What moves the projection" table with a
  plain-language reason for every factor) replaces the old outlook table.
  Compare pages use the same section.
- **Last game: anything unusual?** (`gameNotes`, `lastGameBox`): flags key
  teammates who didn't play or played <55% of their usual snaps, his own
  snap share (early exit / bigger role), QB change vs the season's most
  common starter, blowouts of 17+, wind ≥15 mph or ≤25°F, and top-3 /
  bottom-3 defenses vs his position. Usage spike/dip = targets (touches for
  RBs, attempts for QBs) ≥1/3 above/below his other games and by 3+. Then
  checks whether the reason carries into next week via the injury report.
  The full game log gets "Snaps" and "What was different" columns for this
  season, and the Projections table shows the last-game tags.
- `build_data.py` now adds per-game snap share (`sp`) to each weekly line
  and `temp`/`wind` to games (nflverse fills weather for about a third of
  games).
- Best props, Prop research and Fantasy still use the quicker
  average-based `project()`; the glossary explains both.

## Retractable roofs and the weather factor (2026-11-29)

The schedule leaves `roof` blank for upcoming games at retractable-roof
stadiums (Houston, Indianapolis, Arizona; Atlanta and Dallas when not listed
as dome/closed) until the team decides. The board used to fetch the outdoor
forecast for them, so week 12 BAL@HOU took a 20 mph wind penalty (-9% on
every passing prop) for a game those teams play with the roof closed in bad
weather. `RETRACTABLE` in build_board.py now treats a blank roof there as
indoors (no forecast, cached forecasts dropped), and the game page says
"retractable roof, closed in bad weather". Past games are unaffected: their
roof is filled in after the game. No METHOD bump (backtests never used
forecasts).

## Players returning from injured reserve (2026-11-23)

Dre noticed Jacory Croskey-Merritt (WAS) missing before Monday's CIN game,
though he practiced in full all week. It had happened with other returns too.

- **Cause:** `build_data.py` kept only `status == "ACT"` rows from
  `roster_<season>.csv`. Players designated to return stay `RES` (or `INA`) until
  they're activated, often the day before the game, so they vanished from the
  site entirely. That week it was 33 players, including Brock Bowers, Michael
  Pittman Jr. and Tyjae Spears.
- **Fix (pipeline):** `RES`/`INA` players are now kept when they're on the latest
  week's injury report without an Out designation and with Full or Limited
  practice. They're flagged `ret: 1`, and the build log lists them.
- **Board:** a new `own_status()` (live week only, so backtests are unchanged and
  METHOD isn't bumped) scales the injury factor by practice:
  - Questionable + full practice: ×0.98;
  - Questionable + limited: ×0.95;
  - Questionable + DNP or unknown: ×0.92 (it was ×0.94 for every Questionable);
  - back from IR + full practice: ×0.97;
  - back from IR otherwise: ×0.93.
  The reason text names the injury, games missed and the last game played.
- **Site:**
  - A "Back from IR" badge (`retB`) appears on the player header, game preview
    tables, backfield split, projections, board cards, simulator roster and best
    props.
  - The projection factor table gets a "Back from injured reserve" row.
  - The backfield split shows "out" instead of 0% for a returning back's last 3.
- **Backfield split (`bfWeights`):** when the active backs have played 2+ games
  together, their split in those games (recency-weighted) decides the
  re-division of carries; 3+ such games count fully, 2 count half. Teammates'
  shares while someone was hurt overstate their healthy role. Merritt / White /
  Ekeler came out 39 / 31 / 24% of RB carries (White was 50-88% while Merritt was
  out).

## Easier navigation: section bar, folding, compact cards (2026-11-20)

Dre found the long top-down scroll tedious and easy to get lost in. He wants
easy access to the data and insights.

- **Section bar (`pageNav`, runs after every render):** builds a sticky "Sections
  on this page" bar under the header from the page's own top-level `h2`s and
  `.gp` card headers. New sections join automatically.
  - An `h2` group runs to the next `h2`; the first `.gp` right after an `h2`
    joins that group; other `.gp` cards are their own group.
  - It needs 3+ groups. Skipped on the glossary, which has its own table of
    contents.
  - The current section is highlighted as you scroll (`pnSpy`). Clicking a chip
    opens that section if it's folded, smooth-scrolls (respecting
    prefers-reduced-motion) and focuses its heading.
- **Folding:** every section heading is a button (keyboard Enter/Space,
  aria-expanded).
  - Folded sections stay folded per page type and title before any colon
    (localStorage `gs_fold`), so "Next matchup: X" folds the same on every player
    page.
  - "Collapse all / Expand all" sits in the bar.
- **Keys:** `j` / `k` jump to the next / previous section. `/` still focuses search.
- **Small screens:** the 130 px header slides away on scroll down and returns on
  scroll up (`hdr-hid`). The section bar then sits at the top.
- **Compact cards (Board, Ladders):** `body.dense`, on by default, toggled with
  "Compact view" (localStorage `gs_dense`).
  - Cards keep the pick and numbers; the reasons (`.xmore`) open per card with
    "Why ▸".
  - Board height: 10.6 → 4.9 screens on desktop and 29.5 → 14.9 on mobile.
- **Accessibility:** a "Skip to main content" link is the first Tab stop, with
  focus outlines on the new controls.
- **Every page (2026-11-22):**
  - The section bar now appears from 2 sections, so Fantasy gets it too. Headings
    can set `data-label` for a cleaner chip.
  - Board, Ladders and Projections have a "Best first / By game" switch (`grpBtns`,
    localStorage `gs_grp`). By game gives one heading per game in kickoff order,
    so the bar jumps between games.
  - Ladders by game shows the best 6 per game, with an "All N in this game" button
    that sets the game filter.
  - The board's change log uses one heading per day.
  - The Players directory shows 60 at a time ("Show 60 more" / "Show all"); it
    was 76 screens and is now about 3.
  - The glossary keeps its own table of contents, which now sits at the top when
    the mobile header hides.
  - Short pages (Teams, report card, simulator, number lookup) stay as they are.

## Post-game recaps on game pages (2026-11-20)

Dre asked for a recap on each game page after the game. It shows:
- how projections matched what happened;
- how teams started drives;
- where each offense made plays, even small gains.

The goal is to see which data keeps holding up as teams settle in.

- **Pipeline:** `build_recap.py`, called from `build_data.py` after the board. It
  streams this season's play-by-play again; build_script drops the cached copy
  before then.
  - Output: `recaps/<game_id>.json` per finished game (~19 KB, about 150 files,
    ~3 MB) and a small index, `nfl_recap.json`.
  - The index holds each game's line results and a per-team, per-game projection
    accuracy series.
  - Runtime is about 2 s.
- **Honesty rules:**
  - Projections are the board's candidates frozen at kickoff, from `nfl_learn.json`:
    live weeks keep the last pre-kickoff copy; backtest weeks were built from
    earlier games only. They are compared with the official weekly box score.
  - The board starts in week 3, so weeks 1-2 show a note instead.
  - Simulator ranges aren't saved before games, so they aren't graded here.
  - "Expected" in played-to-form = the offense's season before this game plus the
    opponent defense's before-this-game gap from league average:
    `off_pre + def_pre - league_pre`.
  - Neutral pass rate uses the offense only.
  - Tolerances: EPA .10, success 6 pts, YPC .8, yards per dropback 1.2, sack and
    explosive rates 4 pts, neutral pass rate 8 pts.
  - Thin samples are skipped: under 8 carries, or under 10 dropbacks or neutral plays.
- **Page:** a finished game's `#/game/<id>` opens on the Recap tab;
  `#/game/<id>/preview` keeps the old pregame page. Recap sections (`rcView`):
  1. result vs the spread and total, scoring by quarter, a team box (yards,
     EPA, success, 3rd down, red zone, drives to the opponent's 40, average
     start, points per drive, turnovers, sacks, penalties, time of possession);
  2. projections vs actual per team: our line, projection, lean, chance, actual,
     difference, ✓/✗, with leans right, typical % miss and bias;
  3. played to form? (Held / Better / Worse);
  4. a drive chart: SVG bars from start to end yard line, colored by result, with
     the start transition and plays/yards;
  5. where they made plays:
     - 7 run lanes (end/tackle/guard each side, plus middle) with carries, YPC,
       success and EPA color, plus the offense's season-before YPC and the
       defense's allowed YPC;
     - a 3×3 pass grid (deep 20+, intermediate 10-19, short under 10; by
       left/middle/right) with completions/attempts, yards and TD/INT, the
       offense's before-game share of throws and the defense's before-game EPA
       allowed;
  6. flow by quarter (plays, pass rate, yards, EPA, success) and big plays (20+
     passes, 12+ runs, TDs; play descriptions);
  7. player lines from play-by-play: inside-run share, aDOT, L/M/R targets;
  8. our read on these teams this season: per-game bars of leans right and
     typical miss, linking to each recap, with a last-3 vs earlier verdict
     ("settling in" or "drifting") and recent bias.
- **Workflow:** commits and publishes `nfl_recap.json` and `recaps/`.

## Futures page, password-locked (2026-11-14)

Dre asked for a hidden, password-protected page for NFL futures:
- awards: MVP, OPOY, DPOY, OROY, DROY, CPOY, Coach of the Year;
- stat leaders and milestones;
- Super Bowl, conference and division winners;
- win totals and to-make-the-playoffs.

It should run on data, future matchups and player projections, plus trends
(an efficient offense with a defense that has bad days; harder schedules early).

- **Route:** `#/futures/<tab>`. It is not in the nav on purpose.
  - Tabs: overview, teams, divisions, wins, playoffs, awards, leaders, method.
- **Password:** never stored in the site or repo.
  - `build_futures.py` runs only when the `FUTURES_PASS` environment variable
    (a GitHub Actions secret) is set.
  - It writes `nfl_futures.json` as an envelope:
    `{v, kdf, it, salt, nonce, ct, tag, gen}`.
  - Encryption:
    - PBKDF2-HMAC-SHA256 at 600k iterations gives 64 bytes, split into an
      encryption key and a MAC key;
    - the gzipped JSON is XORed with an HMAC-SHA256 counter keystream
      (block i = HMAC(k_enc, nonce ‖ i as 8-byte big-endian));
    - the tag is HMAC(k_mac, salt ‖ nonce ‖ ct).
  - Why this scheme: Python's standard library has no AES, and this decrypts with
    WebCrypto alone (PBKDF2 + HMAC + DecompressionStream).
  - The salt is kept between builds while the password is unchanged, so "keep
    unlocked on this device" (the derived key in local/sessionStorage) keeps working.
  - Changing the secret invalidates saved keys.
  - Without the secret, the page shows setup instructions.
- **Team ratings:** points vs an average team on a neutral field.
  - A weighted ridge fit on margins capped at ±24.
  - Settings: decay .95/week, last season as prior weight .25, lam 8.
  - Ratings built from past spreads predicted worse (game-level log loss 0.647 vs
    0.637; the closing line itself is 0.599). Season backtest: a market weight of
    0 beat .2, .5 and .8. So `mkt_w = 0`, and the market rating is shown for
    comparison only.
  - Posted spreads are used directly for the games they cover.
  - HFA is estimated: about 0.7 points in 2025-26 data.
- **Season sim:** 10,000 seasons.
  - Each season draws per-team rating errors: SD = 1.4 × 13.5/√(games + 12),
    about 4 points at midseason. The 1.4 multiplier was set by the backtest.
  - Tiebreakers: win %, then head-to-head among the tied, then division %, then
    conference %, then a coin flip. Common games and strength of victory are not
    modeled.
  - Seeding: 7 per conference, then the full bracket with home field to the better
    seed and a neutral Super Bowl.
- **Backtest** (in the payload, shown on the method tab; rerun only when
  `RATING` or `RATING_SD_MULT` changes):
  - Brier score of playoff and division odds at weeks 6/10/14 of 2020-2025, vs a
    record-only coin-flip baseline.
  - Playoffs 0.126 vs 0.130; division 0.116 vs 0.123. Modest.
  - 2025 was worse than the baseline (CAR, CHI and JAX made it; DET and KC
    missed). This is stated on the page.
- **Players:** `player_projections` uses the recent-form rule (this season + last
  season counted as 3 games).
  - Thin samples are shrunk toward a typical starter: 2 pseudo-games on offense,
    4 on defense, which has no history in the data.
  - Each remaining game gets an opponent factor: half the defense-allowed ratio,
    clamped .8-1.2. For defenders, the opponent's sacks and turnovers per game.
  - Only the listed or depth-chart starting QB is projected.
  - `PlayerSim` plays injury events (rate per game by position, about 3 games
    lost each) and treats players absent from the last 2 team games as likely
    still out.
  - Each player's stats share one correlated draw.
- **Awards** are scored inside each simulated season, so they move with that
  season's team wins and seeds. There is voter-noise softmax per award.
  - The weights are hand-set from voting habits, since there is no free voting
    data. They are not backtested, and the page says so.
  - Coach of the Year = wins above a preseason proxy (last season's ridge
    ratings × .67) plus playoff, division and 1-seed bonuses.
- **Trends** (`team_notes`): ranked, signed notes per team.
  - Pythagorean (2.37) vs actual wins, one-score record, turnover margin.
  - Offense vs defense EPA ranks, with "offense carries them", "defense carries
    them", "balanced", "struggling".
  - Game-to-game points volatility and 30+ allowed games.
  - Schedule played vs remaining (rank by current ratings), and model wins vs
    current pace.
- **Betting tools:**
  - Every market row has a "Book odds" input (localStorage `gs_fut_odds`)
    showing implied %, edge in points, EV per $1 and ¼ Kelly.
  - The overview ranks every bet priced.
  - Win totals take a line plus over and under prices.
  - With `ODDS_API_KEY`, Super Bowl outright prices are fetched at most once per
    UTC day and prefill that column.
  - Daily snapshots (`hist`, up to 200) drive the movers and sparklines.
- **Workflow:** passes `FUTURES_PASS`, commits and publishes `nfl_futures.json`
  if it exists. It adds about 40-55 s per run.
- `build_data.py` now also keeps QB rush TDs (`rtd`) and defensive forced
  fumbles (`ff`) in each weekly line.

## Backfield split on game and RB pages (2026-11-14)

Dre asked for split backfields to show up on game pages and player pages, with
the percentages from previous games, so projections account for both backs
(e.g. ARI allows 103.8 RB rush yds a game: how much goes to Kyren Williams vs
Blake Corum, and who is the more explosive runner).

- **Data:** `build_script.py` now writes `ex` per player: this season's
  designed runs as `[carries, 10+, 20+, stuffed at/behind the line]`. The site
  falls back to this season's slice of `cy` if `ex` is missing.
- **`bfData(t)`** (index.html) builds every team game this season and each RB's
  line in it. Rows are matched by week + opponent, so backs who were traded or
  released still count and the shares add to 100%. Per back it computes:
  - season share of RB carries, the share when active, and the last-3-games share;
  - RB target share, snap %, the longest run and red-zone carries;
  - the projection weight `w` = half his share in games he played + half a
    recency-weighted share (each game back counts 60%, `BF_DECAY`).
- **Simulator change:** `simRoster` keeps the running backs' combined carry
  share from `baseShare`, but re-divides it among the active RBs by
  `bfWeights` (normalized `w`).
  - User-fixed shares in the simulator are untouched, and an injured back's
    carries still flow to the others.
  - Reason: `baseShare` blends toward the since-2024 share, which under-rated
    backs whose role grew this season (Corum went from about 33% to 39% of LA's
    RB carries).
  - Backtest on this season's games (306 back-games, predicting each back's
    share of RB carries from prior weeks only, given who played): average miss
    was 13.1 share points with season-to-date shares and 12.9 with this blend.
    That is a small gain; game-to-game noise dominates. Steeper decay was about
    the same.
  - The matchup board (Python) is unchanged; METHOD not bumped.
- **Game page:** `bfCard(g)` sits between the preview and the cheat sheet. For each team:
  - role pill: Workhorse ≥75%, Lead back ≥55%, Committee below that;
  - season and last-3 stacked bars;
  - a table with share, last 3 (with ▲/▼ for 6+ point moves), car/g, YPC,
    10+ / 20+ / stuffed rates, longest run, RZ carries, RB target share, snap %;
  - a game-by-game heat grid (share %, carries/yards);
  - an explosiveness verdict (needs 20+ carries per back);
  - for upcoming games, the projected split: the sim's carry share, rush yards
    and range, carries, "slice" = opponent RB rush yds allowed (linked) × share,
    rec yds and TD %, plus the backfield total vs the allowance.
- **Player page (RBs):** `bfPlayer(p, ng)` follows the projection with the same
  block, his rows highlighted. The projection's factor table gains a
  "Backfield split" row (effect = new carry share vs the old `baseShare`).

## Ladders page (2026-11-07)

`#/ladders` (nav "Ladders") and a "Ladders" section on every offensive
player's page. Rungs per stat (`LDR`: pass yds, pass TDs, rush yds, rec
yds, receptions, touchdowns) priced from the simulator's 8,000 games for
the player's next game; each rung shows chance, fair American odds (no
vig) and how many of his games this season cleared it. Ranked by ceiling
(85th percentile of simulated outcomes) x a small lift factor (sim chance
of his ladder top vs his own hit rate, capped). Reasons (`ldWhy`):
projected volume vs season (teammates out), trades (`tradeInfo` infers a
player's former team from his game logs; `departed` lists teammates who
left), explosive plays allowed (DA `x20`, `lru`), his deep-target share and
25+ yard plays, man/zone and field-zone fit, game total, forecast wind,
Questionable status. Tags: Under the radar (not on the board or in any game's best five), Sneaky hit last week (report card), Trade, More volume,
Shootout, Risk. Games are simulated progressively (`olWarm`).

## Props page: best 5 props in every game (2026-11-07)

`per_game_top()` in build_board.py keeps the five best props per game for
the live week from the full candidate set (same score as the board,
edge >= 0, chance >= 50%, max two per player) in `weeks[cur].per_game`;
games already under way keep their pre-kickoff list. Grading adds
`per_game_record` / `per_game` to each week's report. The Props page shows
one card per game (filterable), each pick with side, line, projection,
chance vs line alone, edge, this-season hit count, the reasons, and an "On
the board" tag. The watchlist tool now sits under it.

**Starting QBs (same day):** the schedule's listed starter, then depth-chart
QB1 (`depth_charts_{season}.csv`, players carry `dc`/`dcs`), decide the
starter everywhere (`expQB`/`benchQB` in index.html, `exp_qb` in
build_board.py). "Most attempts" had 7 teams wrong after trades/injuries.

## Props on recent form (2026-11-06; the chatter bot from that day was removed 2026-11-07)

**Recent form (Dre: "only helpful to look at general data from 2024; base
props on more recent data").** Everything prop-related now runs on this
season, steadied by last season counted as a few games; two seasons back
is out. General history views (season tables, head-to-head, game logs,
"every game since 2024" options) are unchanged.
- Players: baseline = (this-season games x this-season mean + 3 x last
  season mean) / (games + 3); 1 instead of 3 if team or role changed.
  `recentGames`, `recentMean`, `RECENT` in index.html; `PRIOR_GAMES` in
  build_board.py. Hit rates on the game preview are this season; the
  prop-research chart defaults to this season.
- Defenses: `defense_allowed` = this season + last season as 4 games
  (`DEF_PRIOR_GAMES` in build_data.py; `gl`/`g` = games used, `ga` = all
  games for long-catch rates). The allowed drill-down has a matching
  "Recent form (props)" span (default) next to every game since 2024.
- Simulator samples (build_script.py): this season's plays, padded from
  last season only up to `RECENT_MIN`; target maps and team identity use
  this season + last. Coverage/route charting still uses every charted
  season (it only exists for completed seasons).
- Board: `METHOD = "recent-1"` - a method bump rebuilds backtests and the
  learned model and logs the switch as the reason for the live week's
  changes. The estimated line is the *weighted* median (same weights as the
  projection) - an unweighted one was stale and faked a +21-hit edge.
  Scoring average and pass-funnel rate are now point-in-time in backtests
  (the funnel was leaking). Backtest weeks 3-8: 104 hits vs 89.6 expected
  over 180 picks; this-season defense numbers carry most of it; pressure
  and red-zone rates are still full-season, so treat it as suggestive.

**Chatter bot:** built 2026-11-06 (X recent search with a budget cap, Bluesky public search, prop-mention filter) and removed on 2026-11-07 at Dre's request. It lives in git history (`build_buzz.py`, commit "Props on recent form; chatter bot for X and Bluesky") if it comes back. Note for later: X has no free read tier, and Bluesky's anonymous search works from GitHub only via api.bsky.app.

## Broadcast skin across the whole site (2026-11-03)

Dre asked every page to match the StatTree-style screenshots. Dark
"broadcast" is now the default theme (tokens on `:root`), light is the
toggle (`:root[data-theme="light"]`, remembered in localStorage `gs_theme`).
Accent green #3DDC84 (good ranks), red #FF6B6B (bad), heavy 900-weight
uppercase page titles, h2 with a green left bar, h3 as green tracked
micro-labels, uppercase tracked table headers and tile labels, dark raised
cards, green pill chips, two-row header (brand + search, then section nav).
The overrides live in the "Broadcast skin" block at the end of the
stylesheet; the game preview / cheat sheet cards stay dark in both themes.

## Matchup board, daily change log, report card and self-learning (2026-11-03)

Dre's brief: StatTree-level visuals, a weekly list of the best schematic
matchups (matchup, weather, injuries) updated daily with an archive of why
each player was added or removed, the props each player should move, and a
system that grades last week (right, wrong, near misses, sneaky looks) and
learns from it before the next week. Every section carries its reasoning.

- **`build_board.py`** (called at the end of `build_data.py`; stdlib only)
  writes **`nfl_board.json`** (published; loaded by the Board page, the home
  teaser and game-page conditions) and **`nfl_learn.json`** (committed, not
  published: each week's full candidate set frozen at kickoff, the training
  data). Both are *stateful*: each run reads the committed copy and diffs.
  - Props: QB pass yds / pass TDs / rush yds, RB rush yds / rec / rec yds,
    WR+TE rec / rec yds. Qualify: 2+ games this season with his current
    team, 5+ since 2024, real role; QB starts only (10+ attempts).
  - Projection = matchup-neutral baseline (this season blended with every
    game since 2024, QB games with 10+ attempts) x exp(sum of learned
    weight x log factor, capped at +/-0.3) x exp(learned bias per prop).
  - Factors (each an interaction vs league): defense vs position (from the
    nfl_allowed game log, so backtests are point-in-time), game script
    (implied points relative to the week's league-wide ratio, plus the
    spread's pass-rate shift), pass/run funnel, target funnel, man/zone
    fit, field zones, pass rush, red zone (TDs only; def-vs-pos dropped for
    TDs to avoid triple counting), weather (Open-Meteo forecast for
    outdoor games within 7 days; no key needed), teammates out (only the
    part of his sample where they played together), QB change, his own
    Questionable tag.
  - Lines: The Odds API when the `ODDS_API_KEY` repo secret is set (free
    tier, 500 credits/month; 4 markets x ~14 games, at most 2 pulls a week).
    Otherwise an **estimated line = his matchup-neutral expectation** (median
    of his games rescaled to the debiased baseline). Edges are measured
    against what that side wins *with no matchup* plus the house cut, so the
    board measures the matchup, not rounding or hot starts. Early versions
    that used his raw median as the line produced fake 70-80% backtests;
    don't go back to that.
  - Board = top 30 by edge x sample confidence, edge >= 3%, chance >= 52%,
    max 5 per game, 2 per player. Each run logs adds/removes/updates with
    reasons (injury report, factor that changed most, line move, bumped by
    stronger plays). Picks lock at kickoff; started games keep their last
    pre-kickoff candidates (that's what gets graded).
  - Live week = earliest week with unplayed games, skipping to the next
    week once only Monday night (or nothing) is left.
  - Grading (when every game is final and stats are in): hit / miss / near
    miss / push / DNP for board picks and removed picks; sneaky looks
    (below the cut, cleared by 25%+); blind spots (confident lean, badly
    wrong); a diagnosis for each (volume vs efficiency, snaps, blowout, QB
    change, teammates, wind). "Expected hits" = sum of break-evens.
  - Learning: Bayesian ridge on log((actual+c)/(baseline+c)) over every
    graded candidate: factor weights (prior 1, tau 0.35), bias per prop
    (prior 0, tau 0.08), calibration slope per prop (prior 0.85); older
    weeks decay 0.9/week. Lessons = the six biggest changes, in words.
  - Weeks 3-7 were backfilled as labeled backtests. Result: 78 hits vs 77.5
    expected over 150 picks, i.e. no proven edge yet. The report card says
    so; the real test is live weeks from week 9 on.
- **Front end:** `#/board[/wk[/picks|log|report]]` (nav "Board"; Best props
  left the nav but its page and home section remain), home-page teaser,
  game pages open with a **Game preview** card (lines, implied totals,
  forecast, head-to-head team ranks, QB/RB/pass-catcher tables with line,
  hit rate and opponent rank) and a **Matchup cheat sheet** (schedule-
  adjusted script funnel, allowed-per-game cells with HARD/SOFT tags and
  what each offense gets). Glossary: `board`, `report-card`.
- **Schedule:** the workflow now also runs daily ~9-10am ET and Wed-Sat
  ~5-6pm ET (after practice reports).

## Feature inventory (what's actually built and shipped)

- Game-day view, full player pages (bio, season stats, per-week game log,
  fantasy ppg), head-to-head player comparison, multi-season
  opponent-matchup history per player.
- Scheme/tendency blocks per team (pressure/blitz rate, PA/RPO/motion %),
  "grade" blocks derived from FTN data (catchable/contested/drop % for
  pass-catchers; turnover-worthy/throwaway/fault-sack % for QBs), NGS
  advanced metrics shown per position.
- Real defense-allowed-by-position numbers per team (attribution bug fixed
  2026-10-19).
- Search via `<datalist>` (deliberately chosen over giant `<select>`
  lists — far less HTML payload) and improved list navigation.
- **Props & Edges** — compares a player's real season average against a
  given over/under line to flag mispriced props (built from the
  Troy Franklin / Adam Trautman 0.5-reception example, where real averages
  were far above the line). Has a `localStorage`-backed watchlist
  (wrapped in try/catch, as it should be).

## Open threads — pick one of these up next

1. ~~Port the position-attribution bug fix~~ — done 2026-10-19 (see above).
2. **Confirm the GitHub Actions workflow actually runs green.** Last known
   status: the workflow file had gone missing from the live repo (hidden
   `.github` folder dropped on upload) and was being recreated via GitHub's
   web UI. It is now also bundled correctly in this repo folder structure.
   Still unverified as of 2026-10-19 (no GitHub access from that session).
   The pipeline itself was run end to end then and completed in ~7s with
   only the standard library, so a failure would be in git/permissions,
   not Python. Whoever continues should verify in GitHub's Actions tab that the
   workflow (a) appears at all, and (b) a manual `workflow_dispatch` run
   completes successfully end-to-end (checkout → python → commit → push).
3. **Refresh cadence — DECIDED (2026-10-20):** after every game window plus
   Tuesday morning, published to GitHub Pages. Old notes kept below.
   **Decide the refresh cadence properly.** Dre asked to make the refresh
   "automatic based on lineups," which was never pinned down. Options on
   the table, none chosen:
   - Keep the current weekly Tuesday-morning cadence (simplest, already
     built).
   - Refresh multiple times a week around the NFL calendar (e.g., also
     right after Thursday/Sunday/Monday games finish).
   - Wait for a live injury/news feed and refresh right before kickoff —
     this requires solving the odds/news-API roadmap item below first, so
     it's a bigger lift than it sounds.
4. **An unanswered live football question** was left mid-analysis for a
   TB@DAL Thursday-night game: whether a George Pickens "revenge game"
   storyline and a CeeDee Lamb double-team were live possibilities given
   Tampa's run-funnel/pass-funnel profile, and whether Javonte Williams'
   receptions prop should be set at 3 or 4. Partial numbers were computed
   (avg targets 4.25/g, avg receptions 3.75/g, hit rate at 3+ receptions =
   3/4 games this season, at 4+ = 2/4, overall catch rate 88.2%) but no
   conclusion was ever written up. That game has likely already been
   played by the time anyone reads this, so it's really a worked example
   of the kind of question the app should be able to answer well — not a
   live TODO.

## Roadmap (researched but not started)

- **Live odds/props API** for actual current lines, to power Props & Edges
  with real market prices instead of hypothetical lines: The Odds API
  (~$25/mo) or SportsGameOdds (~$99-499/mo) are the realistic entry points;
  OddsJam/OpticOdds are enterprise/sales-gated.
- **Injury reports:** the official weekly report is free in nflverse (see above). A paid feed is only needed for real-time news.
- **Live injury/news feed** for the original "fake news detector" concept:
  ESPN's injury feed via Apify (~$0.10/1000 rows) is the cheap option;
  PFF Pro has a "coming soon" consumer API tier (~$199.99/yr) that may be
  worth checking on by the time this is picked up.
- **Backtest the simulator** — replay weeks 1–7 with only prior data and
  score its probabilities (Brier score / calibration buckets).
- **Coverage-shell/personnel data** — past seasons now wired in (see the
  simulator section); live current-season data still needs a vendor. Only
  real paths are a paid PFF/SIS contract, or a from-scratch ML project on
  Big Data Bowl historical data (understood going in that it can never be
  live for the current season).

## A note on tooling

Dre asked whether paying for a Claude subscription + Opus would meaningfully
improve the build. Current answer researched at the time: the Opus vs.
Sonnet coding-benchmark gap is narrow (within ~1-2 points on SWE-bench),
and the Pro plan ($20/mo) bundles both Claude Code and Opus access. Worth
re-checking if pricing/plans have changed by the time this is read, but the
practical takeaway was: either model is capable of carrying this project
forward — the bottleneck has been scope and data-source research, not raw
coding ability.
