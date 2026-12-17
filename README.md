# دفتر جني الزيتون — Olive harvest logbook

Mobile, Arabic (RTL) single-page app to log each olive-picking day: workers and wages, kilos, sacks (شكاير), mill fee and oil yield, the day's bulk oil price (سوم الباز), food/fuel/other costs, and olive or oil sales. Shows season totals, stored oil value at the latest bulk price, and expected profit. Month calendar, day list, CSV export.

**Live:** https://ghf-git.github.io/olive-harvest/

## Notes
- Single file: `index.html`, no build step.
- On GitHub Pages, data is saved only in the browser on that device (localStorage). Export CSV regularly as a backup.
- The Claude-hosted version of the same page syncs data to the Claude account instead.
