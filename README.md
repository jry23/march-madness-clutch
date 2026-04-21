# Is Clutch Real? A Bayesian Look at NCAA Tournament Shooting

An RMarkdown analysis asking: how much of apparent "clutch" shooting in the
NCAA tournament survives a reasonable Bayesian shrinkage model?

**Short version of the answer:** most of it doesn't.

## Method

- Pulled play-by-play for the 2024 men's NCAA tournament via `hoopR`.
- Defined clutch as the final 5 minutes of the 2nd half or any OT, margin ≤ 5.
- Fit an empirical Bayes Beta(α, β) prior to the distribution of non-clutch
  FG% across tournament players (method of moments on mean and variance).
- Computed Beta-Binomial posteriors for each player's clutch FG%.
- Compared raw clutch FG% to posterior mean; ran sensitivity analysis on the
  clutch definition.

## Reproduce

```r
install.packages(c("hoopR", "dplyr", "tidyr", "ggplot2", "knitr", "rmarkdown", "stringr"))
rmarkdown::render("clutch_analysis.Rmd")
```

Output goes to `clutch_analysis.html`. Takes ~2 minutes the first run
(PBP download is cached afterward via `knitr` caching).

## Parameters

All tunable in the setup chunk at the top of the RMD:

- `TOURNEY_YEAR` — change to run on a different season
- `CLUTCH_SECS_LEFT` — time-remaining threshold in seconds
- `CLUTCH_MARGIN` — max absolute score margin
- `MIN_CLUTCH_ATT` — min clutch FGA for a player to appear in the main plot

## Files

- `clutch_analysis.Rmd` — the analysis
- `clutch_analysis.html` — rendered report (generated)
- `README.md` — this file

## Known issues / things to check when running

**hoopR API drift.** Function names in hoopR have changed across versions.
If `load_mbb_pbp` errors, check the current equivalent — `espn_mbb_pbp()` or
`load_mbb_team_box()` may be what you need depending on the package version.

**Tournament game filter.** ESPN's schedule metadata for "which games are the
NCAA tournament" isn't perfectly consistent year to year. The RMD uses three
fallback filters (season_type, notes_headline, date window). Eyeball the
`length(tourney_game_ids)` output — you expect 67 games (63 regular + 4 First
Four) for a standard bracket.

**Shot event filtering.** ESPN includes free throws as `shooting_play == TRUE`
in some seasons. The code filters them out via `type_text`, but spot-check the
`shot_types` table in section 3 to confirm.

## Extending

The natural next step is pooling multiple seasons and fitting a full hierarchical
model (via `rstanarm::stan_glmer` with a player random effect) rather than
empirical Bayes per tournament. That's a week of work, not a weekend.
