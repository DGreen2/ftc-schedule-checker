# FTC Schedule Checker

Paste the generated qualification schedule from **FTC Live** (Match Maker) and see, at a glance, how far apart each
team's matches are. It flags teams that play back-to-back or closer than your minimum (default: at least 3 matches
apart) so you know when to **re-run Match Maker**.

Everything runs in your browser. Nothing is uploaded or stored: no login, no Google Sheet, no server.

## Use it
1. In FTC Live, open the generated schedule, select all, and copy it.
2. Open the page and paste it into the box (it checks automatically).
3. Read the verdict. Red = back-to-back, amber = closer than the minimum.
4. To share a report, click **Copy share link** and send the link. The schedule is stored in the link itself (nothing is uploaded).
5. To save a report, click **Export PDF** and choose "Save as PDF" in the print dialog.

Settings:
- **Minimum matches apart** - the gap you want (default 3). Playing in matches 15 and 18 is a gap of 3; 15 and 17 is a gap of 2.
- **Ignore gaps that span a lunch/break** - any non-match line between matches (such as `Lunch`) counts as a break, and
  close matches on either side of it are fine.

Note: with N teams and 4 teams per match, a team plays on average once every N/4 matches (16 teams = every 4). If your
minimum is higher than that, the page tells you it can't be met for everyone; if it is close to that, it warns that Match
Maker may need several tries.

## Run locally
Double-click `run-local.bat` (needs Python), or just open `docs/index.html` in a browser.

## Host on GitHub Pages
Push this folder to a GitHub repo, then Settings > Pages > deploy from branch, folder `/docs`.

## Files
- `docs/index.html` - the whole app (HTML + JavaScript)
- `run-local.bat` - local server and browser launcher
- `CHANGELOG.md`
