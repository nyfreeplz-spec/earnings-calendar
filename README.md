# earnings-calendar

Template + instructions for a scheduled Claude Code remote agent that generates a weekly KR/US earnings calendar every Saturday 6am KST.

## Files

- `template.html` — design/CSS/JS reference (the agent copies its CSS/JS verbatim).
- `instructions.md` — the agent's mission, data sources, output rules.

## How it runs

Routine fires Friday 21:00 UTC (= Saturday 6am KST). Agent clones this repo, follows `instructions.md`, generates `earnings_calendar_YYYY_MM_DD.html` for the upcoming Mon–Fri, and uploads to Google Drive.
