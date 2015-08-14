---
layout: support
section: places
title: Seeding Data in Places
level: advanced
---

**Under construction**

This document covers both administrative tasks and technical procedures. The administrative tasks help us keep track of our progress and keep our data providers informed of the process. The technical procedures cover the preparation and loading large amounts of GIS data into Places that are at least minimally compliant with our tagging guidelines and topology/geometry standards. It is intended for NPMap staff with firm knowledge of QGIS, JOSM, and other tools used internally by the team.

1. [Get ready: tools you'll be using](#get-ready-tools)
2. [Data received: initiate tracking and communication](#data-received)
3. [Review and prepare data in QGIS](#review-data-in-qgis)
4. [Working with the data in JOSM](#working-with-josm)
  1. [Determining to what extent you'll need to conflate new and existing data](#determine-conflation)
  2. [Direct upload without conflation](#direct-upload)
  3. [Partial conflation](#partial-conflation)
  4. [Places capture](#places-capture)
  5. [Full conflation](#full-conflation)
  6. [Spatial join procedure](#spatial-join)
  7. [Updating tags](#updating-tags)
5. [Wrap up](#wrap-up)

<h2 id="get-ready-tools">Get ready: tools you'll be using</h2>

- An [overview of Places](http://www.nps.gov/npmap/tools/places) and the [data call](http://insidemaps.nps.gov/places/data-call/)
- Familiarize yourself with Places data geometry and tagging standards/best practices. You'll be making potentially big updates to Places, so this is important.
- [Github issue tracking](https://github.com/nationalparkservice/places-data/issues)
- "Metadata" spreadsheets
  - [Data Seed Tracking](https://docs.google.com/a/doi.gov/spreadsheets/d/1VJs5-jZqEQiNgjzU3F914Dwo4K743dPjwSEEEHjPLNI/edit?usp=sharing)
  - [Places Data Sources](https://docs.google.com/a/doi.gov/spreadsheets/d/1dXwwszQbF1hBOJZ2BCH37LAGY-VgpO8vOBN2XzQc6EQ/edit?usp=sharing)
- QGIS, available for download [here,](http://qgis.org/en/site/) and recommended plugins to install through the plugin manager:
  - OpenLayers
  - QuickOSM
  - Table Manager
  - Open geodatabases directly in QGIS: Add vector layer -> Select Source Type: Directory -> Select OpenFileGDB -> Browse to the geodatabase
- JOSM, available [here](https://josm.openstreetmap.de/wiki/Download)
  - Learn key features of JOSM:
    - Managing layers
    - Saving a work-in-progress as a .osm file
    - Selecting and filtering features
    - Selecting and drawing features, panning and zooming in the interface
    - Validating data
    - Editing tags
    - Simplifying ways
    - Combining, splitting, and ungluing ways
  - Learn more about setting up JOSM specifically to work with Places [here](https://github.com/nationalparkservice/npmap-scratch/wiki/Uploading-data-to-Places-using-JOSM). Included in this how-to is information about the plugins you'll need to read shapefiles into JOSM.
- [Places Editor](http://insidemaps.nps.gov/places/editor/) and [Tracing Guide](http://www.nps.gov/npmap/tools/places/tracing-guide/)
  - [Places Preset tags]()
  - [nps: tags]()

<h2 id="data-received">Data received: initiate tracking and communication</h2>

We'll be using our email accounts, Github, and spreadsheets stored in Google Drive to complete this procedure. The goal is to seed data sent to us by NPS staff in a timely fashion, and keep track of everything we're receiving and adding to Places.

Emails with data should come into the npmap@nps.gov inbox. If data contributors follow the instructions outlined in the [Data Call support page,](http://insidemaps.nps.gov/places/data-call/) emails should arrive with the subject line, "NPMap Data Call Submission". This won't always be the case though.

1. Email comes in
2. Create an issue on the [places-data Github repository](https://github.com/nationalparkservice/places-data/issues), include the park unit and the the data theme (ex., "BLRI trails")
3. Label the new issue "data-seed-request"
4. Assign yourself to the issue if you plan to work on it right away
5. In the body of the issue, add any relevant details from the contributor's email *(do not disclose contact information),* and add a link to this issue in the Data Seed Tracking spreadsheet
3. Add a row to our internal tracking spreadsheet, [Data Seed Tracking](https://docs.google.com/a/doi.gov/spreadsheets/d/1VJs5-jZqEQiNgjzU3F914Dwo4K743dPjwSEEEHjPLNI/edit?usp=sharing); as this isn't public-facing, you can add the contributor's contact info here
4. Place a copy of the data in the [Places Data Dump](https://drive.google.com/open?id=0B9Ygi7kxEFrBfmUzU2NBdHhVUnFtdlpPdzE3dFB5MHVRTktURUhkc3k3U1BmSlRaa0lTb2s) directory in our Google Drive.

<h2 id="review-data-in-qgis">Review and prepare data in QGIS</h2>

1. Download data to local drive
2. Open in QGIS
3. **Review the attributes.**
  - Which attributes can be converted to tags to fit our standard, which can safely be discarded? Can you identify the primary key the provider specified in the email?
4. **Bulk operrations.**
  - Some operations, like deleting unnecessary features well outside of park boundaries or deleting unnecessary attribute columns, may be easier to complete inside QGIS. It depends on your preference.
5. **Review the projection.**
  - What projection is the data in? Data may need to be reprojected in order to load in JOSM; save as a shapefile when doing so (see next). Geographic coordinate systems, like WGS 84 and NAD 83, will not work.  Trial and error might be required to find a suitable projected coordinate system (PCS). One that has consistently worked for me is USA_Contiguous_Albers_Equal_Area_Conic, EPSG 102003. It uses NAD 83, which doesn't create problems when working with data using WGS 84. Strangely, Web Mercator, EPSG 3857, has caused problems upon opening in JOSM.
4. **Convert data format.**
  - With [the appropriate plugin](https://github.com/nationalparkservice/npmap-scratch/wiki/Uploading-data-to-Places-using-JOSM#2-open-josm-and-install-plugins-for-reading-shapefiles-into-josm) installed, JOSM can load shapefiles but not geodatabases; **save** other formats (geodatabase feature classes, ect.) as shapefiles, with an appropriate projection (see above).

<h2 id="#working-with-josm">Work with the data in JOSM</h2>

<h3 id="determine-conflation"> Determine to what extent you'll need to conflate new and existing data</h3>

1. In JOSM, open the shapefile created above (File -> Open / Cmd+O on a Mac)
2. Turn on imagery and verify features are in their proper locations (refer back to your QGIS view, using imagery from OpenLayers as necessary). If features are really off, you'll need to go back and save shapefiles using a different projection.
3. Download data from Places *as a new layer.* The extent of the features downloaded will be based on the new data you opened in the previous step.
4. Does Places have existing data of any kind in the area covered by the new data?
  - No: You may proceed without conflating data; see [Direct upload without conflation.](#direct-upload)
  - Yes: We'll need to integrate new and existing datasets, continue...
5. Does Places have existing data for the particular theme (trails, points of interest, ect.) in the new dataset?
  - No:
    - When combining roads and trails, create proper topological relationships between new and existing data; see [Partial conflation.](#partial-conflation)
    - For points of interest, parking lots, and buildings, topology is less important at this stage; see [Direct upload without conflation.](#direct-upload)
  - Yes: New data will need to be conflated with existing data. Assess both new and existing data for suitability based on:
    - Geometry: are the features well-traced without being overly precise, resulting in efficient and geographically accurate data?
    - Attributes: Do the data carry useful descriptive information, including unique ids and attributes that can be mapped to tags in the Places schema?
5. Based on the criteria above, is the new dataset an improvement over the existing data?
  - No: Notify contributor that we cannot accept submitted data in its current form. This will seldom occur, but could be more prevalent in the future as Places data matures.
  - Yes: continue...
6. Does the new data replace every feature in the existing dataset?
  - No: identify and maintain those features in Places that will not be replaced by a corresponding feature in the new data see [this](#places-capture);
  - Yes: We will replace the existing data with the new data; proceed to next step.
7. Will we lose important tags in Places by replacing the existing data with the new data? For example, the new dataset provides superior building geometries but little attribute information, and the existing buildings in Places have crucial primary key values associated with them.
  - No: See [Full conflation](#full-conflation)
  - Yes: Follow the [spatial join procedure.](#spatial-join-procedure)

<h3 id="direct-upload">Direct upload without conflation</h3>

1. Continue to prepare the data in its own layer. (If you want to save your edits as you progress, you can save it on your local drive as a .osm file)
2. Update tags according to standards established in NPS_Places_presets and nps: tags spreadsheets (see [Updating Tags](#updating-tags) section).
3. Under the Validation Results tab, select Validate. Correct errors, and attend to warnings as time permits. Correcting topological errors and warnings is the highest priority; these include:
  - Duplicate nodes
  - Self-intersecting ways
  - Overlapping ways
  - Ways that end near other ways
  - Ways that cross without an intersecting node
4. When editing ways, beware of "broken" paths. Overly complex paths in the GIS data, often created by GPS tracks, will be broken into many small segments when imported into JOSM. Short, two-node paths without tags are often a symptom of this problem. Clean up excess segments and recombine broken ways in order to preserve the tags that should be associated with each path.
5. Simplify all ways using the Simplify tool to remove excess vertices/nodes.
6. Copy your clean, tagged, and validated data from your source data and paste it into the layer downloaded from Places.
7. Optionally, validate this layer to attend to fixes for all data (new and existing) in the area.
8. Upload to Places.
  1. Under the Settings tab, provide a brief comment to describe the upload. Consider including the park and the theme. For example: "upload of FOMR parking lots".
  2. Also under the Settings tab, indicate "knowledge" as the data source for changes.
  3. You can review your input under the Tags of new changeset tab.
  4. Under the Changesets tab, select "Upload to a new changeset" and "Close changeset after upload".
  5. Under the Advanced tab, select "Upload data in chunks of objects" and set the chunk size to 750.
  6. Click Upload Changes.
9. Navigate to the area in Places Editor and review upload for quality. (You may need to reload the page.)
10. If you're satisfied with the outcome, proceed to [Wrap up.](#wrap-up)

<h3 id="partial-conflation">Partial conflation</h3>

*Follow this procedure when adding new roads to an area with existing trails, or vice-versa.*

1. Continue to prepare the data in its own layer. (If you want to save your edits as you progress, you can save it on your local drive as a .osm file)
2. Update tags according to standards established in NPS_Places_presets and nps: tags spreadsheets (see [Updating Tags](#updating-tags) section).
3. Copy the new data and paste it into the downloaded Places layer.
4. Under the Validation Results tab, select Validate. Correct errors, and attend to warnings as time permits. Correcting topological errors and warnings is the highest priority; these include:
  - Duplicate nodes
  - Self-intersecting ways
  - Overlapping ways
  - Ways that end near other ways
  - Ways that cross without an intersecting node
5. When editing ways, beware of "broken" paths. Overly complex paths in the GIS data, often created by GPS tracks, will be broken into many small segments when imported into JOSM. Short, two-node paths without tags are often a symptom of this problem. Clean up excess segments and recombine broken ways in order to preserve the tags that should be associated with each path.
6. Simplify all ways using the Simplify tool to remove excess vertices/nodes.
7. Under the Validation Results tab, select Validate. Correct errors, and attend to warnings as time permits. Correcting topological errors and warnings is the highest priority; these include:
  - Duplicate nodes
  - Self-intersecting ways
  - Overlapping ways
  - Ways that end near other ways
  - Ways that cross without an intersecting node
8. Upload to Places.
  1. Under the Settings tab, provide a brief comment to describe the upload. Consider including the park and the theme. For example: "upload of FOMR parking lots".
  2. Also under the Settings tab, indicate "knowledge" as the data source for changes.
  3. You can review your input under the Tags of new changeset tab.
  4. Under the Changesets tab, select "Upload to a new changeset" and "Close changeset after upload".
  5. Under the Advanced tab, select "Upload data in chunks of objects" and set the chunk size to 750.
  6. Click Upload Changes.
9. Navigate to the area in Places Editor and review upload for quality. (You may need to reload the page.)
10. If you're satisfied with the outcome, proceed to [Wrap up.](#wrap-up)

<h3 id="places-capture">Places capture</h3>
Copying them from the existing data and pasting them into the new data layer is one way to handle this. With these features captured, we can replace existing data with the new data; proceed to next step. Can you really do this manually?
**What if the contributor intends for those features to be deleted? (Purposeful vs. errant omission.)**
Options:
- Ask the contributor if these should be captured or deleted.
- The other option is to perform partial capture and have the contributor inform us that those features need to be deleted.

<h3 id="full-conflation">Full conflation</h3>

*Follow this procedure when replacing existing data (for example, trails) with new data of the same kind.*

1. Continue to prepare the data in its own layer. (If you want to save your edits as you progress, you can save it on your local drive as a .osm file)
2. Update tags according to standards established in NPS_Places_presets and nps: tags spreadsheets (see [Updating Tags](#updating-tags) section).
3. Select and delete from the downloaded layer the existing data you'll be replacing with the new data.
4. Copy the new data and paste it into the downloaded Places layer.
5. Under the Validation Results tab, select Validate. Correct errors, and attend to warnings as time permits. Correcting topological errors and warnings is the highest priority; these include:
  - Duplicate nodes
  - Self-intersecting ways
  - Overlapping ways
  - Ways that end near other ways
  - Ways that cross without an intersecting node
6. When editing ways, beware of "broken" paths. Overly complex paths in the GIS data, often created by GPS tracks, will be broken into many small segments when imported into JOSM. Short, two-node paths without tags are often a symptom of this problem. Clean up excess segments and recombine broken ways in order to preserve the tags that should be associated with each path.
7. Simplify all ways using the Simplify tool to remove excess vertices/nodes.
8. Under the Validation Results tab, select Validate. Correct errors, and attend to warnings as time permits. Correcting topological errors and warnings is the highest priority; these include:
  - Duplicate nodes
  - Self-intersecting ways
  - Overlapping ways
  - Ways that end near other ways
  - Ways that cross without an intersecting node
9. Upload to Places.
  1. Under the Settings tab, provide a brief comment to describe the upload. Consider including the park and the theme. For example: "upload of FOMR parking lots".
  2. Also under the Settings tab, indicate "knowledge" as the data source for changes.
  3. You can review your input under the Tags of new changeset tab.
  4. Under the Changesets tab, select "Upload to a new changeset" and "Close changeset after upload".
  5. Under the Advanced tab, select "Upload data in chunks of objects" and set the chunk size to 750.
  6. Click Upload Changes.
10. Navigate to the area in Places Editor and review upload for quality. (You may need to reload the page.)
11. If you're satisfied with the outcome, proceed to [Wrap up.](#wrap-up)

<!--
### Manual Conflation
Follow the procedure below to seed data in an area where similar data already exists. (For example, seeding new trails data where some trails data already exist.)

1. Save data set(s) as shapefile(s) with an appropriate projection applied.
2. Open data set(s) in JOSM.
3. Turn on imagery and verify features are in their proper locations (refer back to your QGIS document, using imagery from OpenLayers as necessary).
4. Click the Download Map Data button (green down arrow). Select "Download as a new layer."  
This new layer will contain the existing data that you will either replace or add to using data loaded from the new shapefile-based layer.
5. Update tags in the shapefile-based layer according to standards established in NPS_Places_presets and nps: tags spreadsheets (see Updating Tags section).
-->
6. Toggle between the existing data layer and shapefile-based layer.
  - Determine which features can be added from the shapefile-based layer to the existing layer without creating duplicate features.
  - Where the shapefile-based layer introduces duplicate features, determine if the existing feature should be maintained or replaced with the shapefile-based feature. This, in a nutshell, is manual conflation. An old uploaded feature that has not been updated by a Places Editor user is a good candidate to be replaced by more precise GIS data in the shapefile-based layer. Conversely, a well-traced feature in Places Editor should not be replaced by a less precise feature from the shapefile. You can call up user/edit history and related information on individual features in Places Editor by selecting the feature and clicking "View in Places" (found in the lower left-hand section of the interface).
  - In some cases, the attribute data in the shapefile-based feature will be superior to the existing data, but the geometry of the existing feature in Places will be superior to to the shapefile-based feature. One option is to edit the tags in the existing feature to match the shapefile-based feature, but there is no automated way to do this. I've developed a workflow for performing a spatial join in QGIS to transfer tags from one dataset to another; if interested speak to me (Jake).


<h3 id="spatial-join">Spatial join procedure</h3>
*Below is a diagram outlining the steps in this procedure. This is the most labor-intensive conflation procedure designed to apply existing tags to new features.*
<img src="https://raw.githubusercontent.com/jakecoolidge/working-images/master/spatial-join-procedure-diagram.png" alt="Spatial join procedure diagram">


<h3 id="updating-tags">Updating Tags</h3>

####Minimum tagging requirements, all features
- Source system: typically the name of the geodatabase or shapefile the data is derived. Capture using the `nps:source_system` tag. Example: `NPS Buildings`
- Source system primary key: the name of the contributor's primary key/unique id. Capture using the `nps:source_system_key`. Example: `OBJECTID`
- Source system primary key value: if the primary key is GeometryID, capture using `nps:geometry_id`; otherwise capture using `nps:source_system_key_value`.
- Name: capture using the `name` tag.

####Minimum tagging requirements for specific geometry/feature types
**More specificity is always welcome if the source attributes can support it.**
- Non-motorized trails: tagged `highway:path`
- Motorized trails: tagged `highway:track`
- Roads: tagged `highway:unclassified`
- Parking lots: tagged `amenity:parking`
- Buildings: tagged `building:yes`
- Points of interest use a combination of amenity, tourism, and other tags.
  - Use the Tracing Guide to determine appropriate tags.
  - If a point of interest does not fit one of the types specified in the Guide or in the Presets list, determine if that feature has established tags in OSM.
  - If tags have been established for that feature in OSM, add the tags and procede to add the feature to Places.
  - Open an issue on the Places Data repository to request adding the tag to the standard.

####Things to avoid
- Uploading data with tags that are not part of our accepted list of tags, ex. `Shape_Leng`. See this (will link to a clean nps:tags resource that Chad is considering developing).
- NPS-specific tags that not are tagged with the prefix `nps:`.
- Roads tagged `highway:road`

(incomplete list, in progress)

<h2 id="wrap-up">Wrap up</h2>
1. Close the issue on Github
2. Notify the contributor/submitter that the data has been added to Places and request s/he review the data in Places Editor for accuracy and completeness
3. Update Data Seed Tracking and the [Places Data Sources](https://docs.google.com/a/doi.gov/spreadsheets/d/1dXwwszQbF1hBOJZ2BCH37LAGY-VgpO8vOBN2XzQc6EQ/edit?usp=sharing) spreadsheet
4. Attend to follow-ups as necessary. For complex fixes, consider opening a new issue on Github.