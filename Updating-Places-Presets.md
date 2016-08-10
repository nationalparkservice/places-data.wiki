
Updating Places Editor presets from the [NPS_Preset_Classes](https://docs.google.com/spreadsheets/d/1XFqkmIYMEp73q9flgNto9QJim6N5hbacgkUAgdf0rhE/edit#gid=0) spreadsheet. Changes should be reflected in Editor immediately after pushing to Github.

### First, on Github

- `~/dev/places-data (gh-pages) ▶ git pull`
- `~/dev/places-data (gh-pages) ▶ rm -r ./data/presets/`
- Download presets as `.csv` from spreadsheet, rename `original.csv` and replace file in `tools` directory
- `~/dev/places-data (gh-pages) ▶ ./updatePresets.sh ./tools/original.csv`
- `~/dev/places-data (gh-pages) ▶ node ./tools/compileRenderSql.js`
- `~/dev/places-data (gh-pages) ▶ git add ./data/presets/`
- `~/dev/places-data (gh-pages) ▶ git add ./tools/original.csv`
- `~/dev/places-data (gh-pages) ▶ git add ./tools/presets.sql`
- `~/dev/places-data (gh-pages) ▶ git add npmapPresets.js`
- `~/dev/places-data (gh-pages) ▶ git commit -m 'update presets'`
- `~/dev/places-data (gh-pages) ▶ git push`

### Next, on the server

**Replace `nps_presets` table with updated presets**

- Wipe the `nps_presets` table in `places_pgs` database on Places server `10.147.153.193`:
 - In Terminal, tunnel into 193
 - In pgAdmin, open server 193 and database `places_pgs` and run in SQL Editor: `TRUNCATE nps_presets`
- Run the `presets.sql` file in the `nps_presets` table, which will insert presets in new form:
 - In pgAdmin, from SQL Editor: open `presets.sql` file and run

**Update existing data with updated preset schema**

- Run [`update_tags.sql`](https://github.com/nationalparkservice/places-api/blob/master/scripts/cleanup/update_tags.sql) on the `places_pgs` database on the server, through psql
 - In Terminal, navigate to `~/dev/places-api/scripts/cleanup`
 - Tunnel into 193 and `sudo -u postgres psql \places_pgs` to enter psql in `places_pgs` database as user `postgres`
 - Run cleanup script: *ping Jim about how to run this SQL file in a psql terminal*
 - Can also run this locally, in pgAdmin, but computer will have to maintain connection to 193 while the script takes ~1 hour to complete

### Optional fields

- The standard list from iD: https://github.com/nationalparkservice/places-editor/tree/master/data/presets/fields.
- Added custom for NPS: https://github.com/nationalparkservice/places-editor/tree/master/data/presets/fields/nps
- Adding new fields requires re-compiling iD, which is a bit of a complex process
- Any existing standard or custom NPS field can be activated for a given preset through the `JSON_Fields` field in the preset spreadsheet