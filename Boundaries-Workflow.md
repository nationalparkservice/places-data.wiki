#Boundaries Workflow Notes
Through a series of three meetings in September, NPMap will build and test and updated workflow for publishing the latest park boundaries to Park Tiles. Our process should ensure that boundary errors can be corrected within 24 hours of notification.

##Meeting 1: Master Boundaries Table

###Discussion: Points vs. Lines

Each park polygon should have a simplified representation for smaller scales. For most parks, this is a point, but for some parks it should be a line. Currently, we only show the Appalachian Trail as a line, but a handful of other parkways and national rivers could be shown as lines at small scales. The HFC national map of parks does this and we should too. 

Admittedly, this may only work for a few parks, but we should set it up so it's easy to try a park out as a line change our mind if needed. As such, perhaps every park should have a point, line, and polygon representation and we'll simply control when (if at all) a particular representation is used.

###Questions to be answered in our table:

- Is a park's simplified representation a point or line?
- At which zoom to we switch from a parks simplified representation (point or line) to it's full representation (polygon).
- At which zoom do we add a park's border?
- At which zoom do we add a park's tint band?
- At which zoom does a park's label appear?
- At which zoom does a park's label switch from abbreviated to full?
- What is a park's relative importance for prioritizing?
- Is a park urban? (Is the measure we care about urban or just general park crowdedness? Perhaps at small scales, the issue is simple park crowdedness, but at larger scales, it's an issue of urbanness).

###CartoDB Table: `parks_master`

####Field Names:
- `cartodb_id`  
Data Type: (number)  
Description: mandatory.

- `unit_name_short`  
Data Type: (string)  
Description: The simplest version of a park name with no designation. Example: Shenandoah, Grand Canyon, Crater Lake.

- `unit_name_long`  
Data Type: (string)  
Description: The simplest version of a park name with no designation. Example: Shenandoah, Grand Canyon, Crater Lake.

- `unit_desig_short`  
Data Type: (string)  
Description: The abbreviated designation for a park, capitalized. Example: NP, NHS, NRA

- `unit_desig_long`  
Data Type: (string)   
Description: The fully spelled-out designation for a park. National Park, National Historic Site, National Recreation Area.

- `unit_code`  
Data Type: (string)  
Description: The parks four-letter code, lowercase. Example: romo, yell, blri.

- `unit_area`  
Data Type: (number)  
Description: The area of the park that could be used for determining initial min zoom setting in a short SQL script run over newly entered park boundaries.  
SQL: ...for initial generation...

- `unit_visitors`  
Data Type: (number)  
Description: The average number of visitors a park receives per year that could be used for determining initial min zoom setting in a short SQL script run over newly entered park boundaries. 
SQL: ...for initial generation...

- `unit_rank`  
Data Type: (number)  
Description: A rank of relative cartographic prominence of parks that impacts labeling decisions. 1-5 with 1 being the highest ranking and 5 the lowest. (Perhaps unnecessary thanks to min_zoom_label. Maybe more to help us make decisions.)  
SQL: ...for initial generation...

- `unit_urban`  
Data Type: (boolean)  
Description: Either true or false. To help determine if a different set of rules should be applied for labeling and styling other features within the park.

- `unit_simplification`  
Data Type: (string)  
Description: Either "point" or "line". Should the simplified representation of this park be a point or a polygon?

- `ldir`  
Data Type: (string)  
Description: The label direction. Examples: N, S, E, W, NE, SE, SW, NW.  
SQL: ...for initial generation...

- `min_zoom_poly`  
Data Type: (number)  
Description: The minimum zoom at which a park's representation becomes it's full polygon (before this point, each park defaults to it's indicated simplified representation – either point or line). Note: At this point, a park's simplified representation becomes transparent, but remains in the vector tiles for labeling.  
SQL: ...for initial generation...

- `min_zoom_border`  
Data Type: (number)  
Description: The minimum zoom at which a park's darker green border is added.  
SQL: ...for initial generation...

- `min_zoom_tint_band`  
Data Type: (number)  
Description: The minimum zoom at which a park's lighter green tint band is added.  
SQL: ...for initial generation...

- `min_zoom_label_short`  
Data Type: (number)  
Description: The minimum zoom at which a park's label is shown with an abbreviated designation.  
SQL: ...for initial generation...

- `min_zoom_label_long`  
Data Type: (number)  
Description: The minimum zoom at which a park's label is shown with it's fully spelled-out designation.  
SQL: ...for initial generation...

- `min_zoom_label_center`  
Data Type: (number)  
Description: The minimum zoom at which a park's label is shown centered over it's point (must always be an equal or larger number than min_zoom_poly)  
SQL: ...for initial generation...

- `geom_poly`
Data Type: (geometry)  
Description: The polygon geometry of the park boundary. Every park in our database must have one.

- `geom_point`  
Data Type: (geometry)  
Description: The point representation of the park, also used for labeling. SQL-generated (Point_On_Surface) from the polygon, but can be moved manually.  
**Note**: We know that CartoDB doesn't like us to store multiple geometries in a table. We just wanted to add this to show our interest.  
SQL: ...for initial generation...

- `geom_line`  
Data Type: (string)  
Description: The line representation of the park, also used for labeling. SQL-generated from the polygon, btu can be adjusted manually.  
**Note**: We know that CartoDB doesn't like us to store multiple geometries in a table. We just wanted to add this to show our interest.  
SQL: ...for initial generation...

- `date_created`  
Data Type: (date)  
Description: The date this park was added to our master_boundaries table (essentially, when NPMap started keeping track of the boundary).

- `last_updated`  
Data Type: (date)  
Description: The date when this park's polygon was last updated.

- `data_source`  
Data Type: (string)  
Description: The source for this park's GIS boundary data. Either Lands, Region, or Park. Should apply to the most recent update.

###Mapbox Data Source Names
I propose we rename our two core data sources we publish to Mapbox:   

1. `#nps_parks` - Contains park boundaries and eventually hydro features as well. Geared towards data that doesn't update very often and cannot be edited in the Places Editor.   
2. `#nps_places` - Contains all our data from Places (trails, roads, buildings, poi's, etc) that gets updated on an ongoing basis.

###SQL
In case we need to manage this table from our own PostGIS database, here's some CREATE TABLE script for what I'm imagining:
```sql
CREATE TABLE boundaries (
  unit_id smallint,
  unit_name_short text, --need in MB studio
  unit_name_long text, --need in MB studio
  unit_desig_abbr text, --need in MB studio
  unit_desig_full text, --need in MB studio
  unit_code text, --need in MB studio
  unit_area numeric,
  unit_visitors numeric,
  unit_rank smallint,
  unit_urban smallint, --need in MB studio
  unit_simplification text, 
  ldir text, --need in MB studio
  min_zoom_poly smallint, --need in MB studio
  min_zoom_border smallint, --need in MB studio
  min_zoom_tint_band smallint, --need in MB studio
  min_zoom_label_short smallint, --need in MB studio
  min_zoom_label_long smallint, --need in MB studio
  min_zoom_label_center smallint, --need in MB studio
  geom_poly geometry,
  geom_point geometry,
  geom_line geometry
  date_created date,
  last_updated date,
  data_source text),
);
```

###SQL
Used to create the above table from the existing tables we have:
```sql
SELECT
       render_park_labels.tm2_key                                          AS "unit_id", 
       render_park_labels.short_name                                       AS "unit_name_short", 
       render_park_labels.long_name                                        AS "unit_name_long", 
       Regexp_replace(label_points.display_name, '.+\s(\w+?)$', '\1', 'g') AS "unit_desig_abbr", 
       label_points.designation                                            AS "unit_desig_full", 
       Lower(render_park_labels.unit_code)                                 AS "unit_code", 
       render_park_labels.area                                             AS "unit_area", 
       label_points.visitors                                               AS "unit_visitors", 
       0                                                                   AS "unit_rank", 
       render_park_labels.urban_area                                       AS "unit_urban", 
       CASE 
         WHEN render_park_lines.line_geom IS NULL THEN 'point' 
         ELSE 'line' 
       end                                                                 AS "unit_simplification", 
       render_park_labels.ldir                                             AS "ldir", 
       render_park_labels.minzoompoly                                      AS "min_zoom_poly", 
       label_points.minzoompoly + 5                                        AS "min_zoom_border", 
       label_points.minzoompoly + 6                                        AS "min_zoom_tint_band", 
       render_park_labels.show_label_zoom                                  AS "min_zoom_label_short", 
       label_points.minzoompoly + 5                                        AS "min_zoom_label_long", 
       CASE 
         WHEN render_park_labels.minzoompoly <= 9 THEN 
         render_park_labels.minzoompoly + 3 
         ELSE 100 
       end                                                                 AS "min_zoom_label_center", 
       label_points.poly_geom                                              AS "geom_poly", 
       render_park_labels.point_geom                                       AS "geom_point", 
       render_park_lines.line_geom                                         AS "geom_line", 
       cartodb_parks.created_at                                            AS "date_created", 
       cartodb_parks.updated_at                                            AS "last_updated", 
       label_points.poly_source                                            AS "data_source" 
FROM   render_park_labels 
       JOIN label_points 
         ON Lower(render_park_labels.unit_code) = Lower(label_points.unit_code) 
       JOIN cartodb_parks 
         ON Lower(render_park_labels.unit_code) = Lower(cartodb_parks.unit_code) 
       FULL OUTER JOIN render_park_lines 
                    ON Lower(render_park_labels.unit_code) = Lower( 
                       render_park_lines.unit_code);
```

###Big Questions:

- Can we store more than one geometry field in the master table?
- Can a park have more than one label? If so, should this be handled by multiple park points?