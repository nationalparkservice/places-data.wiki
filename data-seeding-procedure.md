This document covers both the administrative tasks that will help us keep track of our progress and our data providers informed of the process, and the technical aspects loading large amounts of GIS data into Places that are at least minimally compliant with our tagging guidelines and topology/geometry standards.

1. [Get ready: tools you'll be using](#get-ready-tools)
2. [Data received: initiate tracking and communication](#data-received)
3. [Review and prepare data in QGIS](#review-data-in-qgis)
4. [Working with the data in JOSM](#working-with-josm)
5. [Updating tags](#updating-tags)
6. [Wrap up](#wrap-up)

<h2 id="get-ready-tools">Get ready: tools you'll be using</h2>
- [Github issue tracking](https://github.com/nationalparkservice/places-data/issues)
- "Metadata" spreadsheets
  - [Data Seed Tracking](https://docs.google.com/a/doi.gov/spreadsheets/d/1VJs5-jZqEQiNgjzU3F914Dwo4K743dPjwSEEEHjPLNI/edit?usp=sharing)
  - [Places Data Sources](https://docs.google.com/a/doi.gov/spreadsheets/d/1dXwwszQbF1hBOJZ2BCH37LAGY-VgpO8vOBN2XzQc6EQ/edit?usp=sharing)
- QGIS, available for download [here](http://qgis.org/en/site/) and recommended plugins to install through the plugin manager:
  - OpenLayers
  - QuickOSM
  - Table Manager
- JOSM, available [here](https://josm.openstreetmap.de/wiki/Download)
  - Learn more about setting up JOSM specifically to work with Places [here](https://github.com/nationalparkservice/npmap-scratch/wiki/Uploading-data-to-Places-using-JOSM).
  - Included in this how-to are the plugins you'll need to read shapefiles into JOSM
- [Places Editor](http://insidemaps.nps.gov/places/editor/) and [Tracing Guide](http://www.nps.gov/npmap/tools/places/tracing-guide/)
  - [Places Preset tags]()
  - [nps: tags]()

<h2 id="data-received">Data received: initiate tracking and communication</h2>
We'll be using our email accounts, Github, and spreadsheets stored in Google Drive to complete this procedure. The goal is to seed data NPS staff send to us in a timely fashion, and keep track of everything we're receiving and adding to Places.

Emails with data should come into the npmap@nps.gov inbox. If data contributors follow the instructions outlined in the Data Call support page, emails should arrive with the subject line, "NPMap Data Call Submission". This won't always be the case though.

1. Email comes in
2. Create an issue on the [places-data Github repository](https://github.com/nationalparkservice/places-data/issues), include the park unit and the the data theme (ex., "BLRI trails")
3. Label the new issue "data-seed-request"
4. Assign yourself to the issue if you plan to work on it right away
5. In the body of the issue, add any relevant details from the contributor's email *(do not disclose contact information),* and add a link to this issue in the Data Seed Tracking spreadsheet
3. Add a row to our internal tracking spreadsheet, [Data Seed Tracking](https://docs.google.com/a/doi.gov/spreadsheets/d/1VJs5-jZqEQiNgjzU3F914Dwo4K743dPjwSEEEHjPLNI/edit?usp=sharing); as this isn't public-facing, you can add the contributor's contact info here
4. Place a copy of the data in the [Places Data Dump](https://drive.google.com/open?id=0B9Ygi7kxEFrBfmUzU2NBdHhVUnFtdlpPdzE3dFB5MHVRTktURUhkc3k3U1BmSlRaa0lTb2s) directory in our Google Drive.

<h2 id="review-data-in-qgis">Review and prepare data in QGIS</h2>
1. Download data to local drive
2. Open in QGIS and review the following:
  - **Projection.** What projection is the data in? Data may need to be reprojected in order to load in JOSM; save as a shapefile when doing so (see next). Geographic coordinate systems, like WGS 84 and NAD 83, will not work.  Trial and error might be required to find a suitable projected coordinate system (PCS). One that has consistently worked for me is USA_Contiguous_Albers_Equal_Area_Conic, EPSG 102003. It uses NAD 83, which doesn't create problems when working with data using WGS 84. Strangely, Web Mercator, EPSG 3857, has caused problems. 
  - **Data format.** With [the appropriate plugin](https://github.com/nationalparkservice/npmap-scratch/wiki/Uploading-data-to-Places-using-JOSM#2-open-josm-and-install-plugins-for-reading-shapefiles-into-josm) installed, JOSM can load shapefiles but not geodatabases; save feature classes of interest as shapefiles, with an appropriate projection (see above).
  - Attributes: which can be converted to tags to fit our standard, which can safely be discarded? Can you identify the primary key the provider specified in the email?
  - Some operations, like deleting unnecessary features outside of park boundaries or deleting unnecessary attribute columns, may be easier to complete inside QGIS. It depends on your preference.
3. Navigate to the park in Places Editor. 
  - Do we already have data in this park that the new dataset possibly replicates? If so, manual conflation of the two datasets may be necessary&mdash;see Manual Conflation below. If not, proceed to Seeding a Blank Section of the Map

### Seeding a Blank Section of the Map
1. Save data set(s) as shapefile(s) with an appropriate projection applied.
2. Open data set(s) in JOSM.
3. Turn on imagery and verify features are in their proper locations (refer back to your QGIS document, using imagery from OpenLayers as necessary). 
4. Update tags according to standards established in NPS_Places_presets and nps: tags spreadsheets (see Updating Tags section).
5. Under the Validation Results tab, select Validate. Correct errors, and attend to warnings as time permits. Correcting topological errors and warnings is the highest priority; these include:
  - Self-intersecting ways
  - Overlapping ways
  - Ways that end near other ways
  - Ways that cross without an intersecting node
6. Optionally, you can save your edits locally by right-clicking the layer and selecting Save As. JOSM will save your work as a .osm file, which can be opened in JOSM later.
7. Upload to Places.
  - Under the Settings tab, provide a brief comment to describe the upload. Consider including the park and the theme. For example: "upload of FOMR parking lots".
  - Also under the Settings tab, indicate "knowledge" as the data source for changes.
  - You can review your input under the Tags of new changeset tab.
  - Under the Changesets tab, select "Upload to a new changeset" and "Close changeset after upload".
  - Under the Advanced tab, select "Upload data in chunks of objects" and set the chunk size to 750.
  - Click Upload Changes.
8. Return to Places Editor and refresh the browser to see your features appear; review for quality.

### Manual Conflation
Follow the procedure below to seed data in an area where similar data already exists. (For example, seeding new trails data where some trails data already exist.)

1. Save data set(s) as shapefile(s) with an appropriate projection applied.
2. Open data set(s) in JOSM.
3. Turn on imagery and verify features are in their proper locations (refer back to your QGIS document, using imagery from OpenLayers as necessary). 
4. Click the Download Map Data button (green down arrow). Select "Download as a new layer."  
This new layer will contain the existing data that you will either replace or add to using data loaded from the new shapefile-based layer.
5. Update tags in the shapefile-based layer according to standards established in NPS_Places_presets and nps: tags spreadsheets (see Updating Tags section).
6. Toggle between the existing data layer and shapefile-based layer. 
  - Determine which features can be added from the shapefile-based layer to the existing layer without creating duplicate features.
  - Where the shapefile-based layer introduces duplicate features, determine if the existing feature should be maintained or replaced with the shapefile-based feature. This, in a nutshell, is manual conflation. An old uploaded feature that has not been updated by a Places Editor user is a good candidate to be replaced by more precise GIS data in the shapefile-based layer. Conversely, a well-traced feature in Places Editor should not be replaced by a less precise feature from the shapefile. You can call up user/edit history and related information on individual features in Places Editor by selecting the feature and clicking "View in Places" (found in the lower left-hand section of the interface). 
  - In some cases, the attribute data in the shapefile-based feature will be superior to the existing data, but the geometry of the existing feature in Places will be superior to to the shapefile-based feature. One option is to edit the tags in the existing feature to match the shapefile-based feature, but there is no automated way to do this. I've developed a workflow for performing a spatial join in QGIS to transfer tags from one dataset to another; if interested speak to me (Jake).

<h2 id="updating-tags">Updating Tags</h2>

Minimum tagging requirements, all features:
- Source system: typically the name of the geodatabase or shapefile the data is derived. Capture using the `nps:source_system` tag. Example: `NPS Buildings`
- Source system primary key: the name of the contributor's primary key/unique id. Capture using the `nps:source_system_key`. Example: `OBJECTID`
- Source system primary key value: if the primary key is GeometryID, capture using `nps:geometry_id`; otherwise capture using `nps:source_system_key_value`.
- Name: capture using the `name` tag.

Minimum tagging requirements for specific geometry/feature types:
- Trails: tagged `highway:path`
- Roads: tagged `highway:unclassified`
- Parking lots: tagged `amenity:parking`
- Buildings: tagged `building:yes`
- Points of interest use a combination of amenity, tourism, and other tags.

Things to avoid: 
- Uploading data with tags that are not part of our accepted list of tags, ex. `Shape_Leng`. See this (will link to a clean nps:tags resource that Chad is considering developing).
- NPS-specific tags that not are tagged with the prefix `nps:`.
- Roads tagged `highway:road`
(incomplete list, in progress)

<h2 id="wrap-up">Wrap up</h2>
1. Close the issue on Github
2. Notify the contributor/submitter that the data has been added to Places and request s/he review the data in Places Editor for accuracy and completeness
3. Update Data Seed Tracking and the [Places Data Sources](https://docs.google.com/a/doi.gov/spreadsheets/d/1dXwwszQbF1hBOJZ2BCH37LAGY-VgpO8vOBN2XzQc6EQ/edit?usp=sharing) spreadsheet
4. Attend to follow-ups as necessary. For complex fixes, consider opening a new issue on Github.