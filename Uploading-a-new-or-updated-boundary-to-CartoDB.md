## Uploading a new/updated park boundary to CartoDB

1. Upload the boundary file as a new table in CartoDB
 - Select `NEW DATASET` and drag and drop file to upload
 - Typically we receive boundaries from parks in shapefile format. Make sure the shapefile is in the appropriate format for upload to CartoDB, requirements [here](http://docs.cartodb.com/tutorials/import_shapefile_in_cartodb.html) (zipped, all files prefixed with same name).
1. Update the `parks` table with `the_geom` from the new boundary table using the following `UPDATE` statement:
```sql
UPDATE parks SET poly_source = "unit_code", the_geom = (SELECT the_geom FROM new_boundary_table) WHERE unit_code = 'unit_code'
```
or, if there are multiple parcels to the boundary:
```sql
UPDATE parks SET poly_source = "unit_code", the_geom = (SELECT ST_Union(the_geom) FROM new_boundary_table) WHERE unit_code = 'unit_code'
```

*Note: replace `'unit_code'` with the appropriate code, but leave `"unit_code"` as this pulls the unit_code directly from the row. Replace `new_boundary_table` with the name of the table created with the uploaded boundary*.

If successful, the `updated_at` field should display the current day and time. Delete the `new_boundary_table` was complete.