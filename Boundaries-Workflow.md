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

###CartoDB Table: `master_boundaries`

####Field Names:

- `unit_name`: The simplest version of a park name with no designation. Example: Shenandoah, Grand Canyon, Crater Lake.

- `unit_designation_abbr`: The abbreviated designation for a park, capitalized. Example: NP, NHS, NRA

- `unit_designation_full`: The fully spelled-out designation for a park. National Park, National Historic Site, National Recreation Area.

- `unit_code`: The parks four-letter code, lowercase. Example: romo, yell, blri.

- `unit_area`: The area of the park that could be used for determining initial min zoom setting in a short SQL script run over newly entered park boundaries.

- `unit_rank`: A rank of relative cartographic prominence of parks that impacts labeling decisions. 1-5 with 1 being the highest ranking and 5 the lowest. (Perhaps unnecessary thanks to min_zoom_label. Maybe more to help us make decisions.)

- `unit_urban`: Either true or false. To help determine if a different set of rules should be applied for labeling and styling other features within the park.

- `unit_simplification`: Either "point" or "line". Should the simplified representation of this park be a point or a polygon?

- `ldir`: The label direction. Examples: N, S, E, W, NE, SE, SW, NW.

- `min_zoom_poly`: The minimum zoom at which a park's representation becomes it's full polygon (before this point, each park defaults to it's indicated simplified representation – either point or line). Note: At this point, a park's simplified representation becomes transparent, but remains in the vector tiles for labeling.

- `min_zoom_border`: The minimum zoom at which a park's darker green border is added.

- `min_zoom_tint_band`: The minimum zoom at which a park's lighter green tint band is added.

- `min_zoom_Label_abbr`: The minimum zoom at which a park's label is shown with an abbreviated designation.

- `min_zoom_Label_full`: The minimum zoom at which a park's label is shown with it's fully spelled-out designation.

- `min_zoom_label_center`: The minimum zoom at which a park's label is shown centered over it's point (must always be an equal or larger number than min_zoom_poly)

- `geom_poly`: The polygon geometry of the park boundary. Every park in our database must have one.

- `geom_point`: The point representation of the park, also used for labeling. SQL-generated (Point_On_Surface) from the polygon, but can be moved manually.

- `geom_line`: The line representation of the park, also used for labeling. SQL-generated from the polygon, btu can be adjusted manually.

- `date_created`: The date this park was added to our master_boundaries table (essentially, when NPMap started keeping track of the boundary).

- `last_updated`: The date when this park's polygon was last updated.

- `data_source`: The source for this park's GIS boundary data. Either Lands, Region, or Park. Should apply to the most recent update.

###Big Questions:

- Can we store more than one geometry field in the master table?
- Can a park have more than one label? If so, should this be handled by multiple park points?