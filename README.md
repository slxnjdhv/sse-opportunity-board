# SSE Opportunity Board

Internships, research assistant posts, fellowships and graduate roles that M.Sc. Economics (Data Science) students at Symbiosis School of Economics, Pune, can apply to directly.

## Files
- **index.html** is the board. It has filters (category, year, status, skill, location, fit), search, and deadline countdowns from today's date. It also has calendar buttons, WhatsApp sharing and a "New this week" badge.
- **data.json** is the main list. `make.py` builds it, so don't edit it by hand.
- **make.py** rebuilds data.json: `python make.py data.json`. It merges:
  - the rows written in make.py (15 fields each);
  - **extras.json**: skills, location and "how to prepare" for those rows;
  - **new_rows.json**: listings added after launch, with all fields.
- **new.json** is written by the daily cloud search (7:00 IST). The page merges it with data.json, so its finds appear without a rebuild. Remove anything wrong from it by hand.

## Updating the list
Edit make.py, extras.json or new_rows.json, run `python make.py data.json`, and commit. GitHub Pages republishes in a minute or two.

## Data notes
Dates come from official pages where they could be reached, otherwise from secondary sources. Rows marked "Check official site" need confirming before students are told.

Student application records are not kept here. This repo is public, so they live in a private Google Sheet.
