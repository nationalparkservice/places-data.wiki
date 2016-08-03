
Updating Places Editor presets from the [NPS_Preset_Classes](https://docs.google.com/spreadsheets/d/1XFqkmIYMEp73q9flgNto9QJim6N5hbacgkUAgdf0rhE/edit#gid=0) spreadsheet. Changes should be reflected in Editor immediately after pushing to Github.

**Step-by-step:**

- `~/dev/places-data (gh-pages) ▶ git pull`
- `~/dev/places-data (gh-pages) ▶ rm -r ./data/presets`
- Download presets as `.csv` from spreadsheet, rename `original.csv` and replace file in `tools` directory
- `~/dev/places-data (gh-pages) ▶ ./updatePresets.sh ./tools/original.csv`
- `~/dev/places-data (gh-pages) ▶ node ./tools/compileRenderSql.js`
- `~/dev/places-data (gh-pages) ▶ git add ./data/presets/`
- `~/dev/places-data (gh-pages) ▶ git add ./tools/presets.sql`
- `~/dev/places-data (gh-pages) ▶ git commit -m 'added new presets'`
- `~/dev/places-data (gh-pages) ▶ git push`