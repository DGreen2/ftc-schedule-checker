# Changelog

## v1.5.0 (2026-12-18)
- New **Copy share link** button: copies a link that opens the same report (schedule and settings are packed into the address, compressed). Nothing is uploaded or stored; anyone with the link sees the report and can Export PDF.

## v1.4.0 (2026-12-18)
- New **Export PDF** button: opens the browser print dialog laid out as a landscape report (event name, settings, verdict, statistics, flagged teams, per-team table, grid). Choose "Save as PDF" as the destination. All sections are included, even collapsed ones.
- Statistics averages now always show one decimal place (4.0, not 4).

## v1.3.0 (2026-12-18)
- New **Statistics** section: average gap for the event (also with break-spanning gaps excluded), smallest/largest gap, lowest/highest team average, and the share of gaps that meet the minimum.
- New **Average gap** column in Spacing by team.

## v1.2.0 (2026-12-18)
- Click a section heading (Paste, Flagged teams, Spacing by team, Schedule grid) to collapse or expand it. Collapsed sections stay collapsed when you paste a new schedule or change a setting.

## v1.1.0 (2026-12-18)
- Default minimum is now 3 matches apart (was 4).
- The page header shows the version number. Keep it in sync with this changelog.

## v1.0.0 (2026-12-18)
- First version. Paste a qualification schedule from FTC Live Match Maker and get a report of how far apart each team's matches are.
- Flags back-to-back matches and any gap smaller than the minimum (default 4 matches). Gaps that span a lunch/break line are ignored by default.
- Per-team table (matches, gaps, smallest gap) and a color-coded grid of the whole schedule.
- Warns when the minimum is mathematically impossible for the number of teams, and when a team plays twice in one match.
