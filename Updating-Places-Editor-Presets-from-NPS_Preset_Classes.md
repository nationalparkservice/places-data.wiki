Updating Places Editor presets from the [NPS_Preset_Classes](https://docs.google.com/spreadsheets/d/1XFqkmIYMEp73q9flgNto9QJim6N5hbacgkUAgdf0rhE/edit#gid=0) spreadsheet. Changes should be reflected in Editor in only a few minutes after pushing to Github.

Code blocks between steps are included simply as examples for reference.

**Step-by-step:**

- `~/dev/places-data (gh-pages) ▶ git pull`
- `~/dev/places-data/tools (gh-pages) ▶ rm -r ./data/presets`
- `~/dev/places-data (gh-pages) ▶ cd tools/`
- Download presets as `.csv` from spreadsheet, rename `original.csv` and replace file in `tools` directory
- `~/dev/places-data/tools (gh-pages) ▶ ../updatePresets.sh ./tools/original.csv`

- `~/dev/places-data/tools (gh-pages) ▶ node compileRenderSql.js`
- `~/dev/places-data/tools (gh-pages) ▶ git add ../data/presets/`
- `~/dev/places-data/tools (gh-pages) ▶ git add presets.sql`
- `~/dev/places-data/tools (gh-pages) ▶ git commit -m 'changed point defaultOrder'`
- `~/dev/places-data/tools (gh-pages) ▶ git push`