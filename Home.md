# WHO Global Ebola Response Monitoring and Mapping System User Guide
## System Overview

In order to support the required products, several custom JavaScript applications have been developed.  All info products can be accessed in their most up to date instances through the ArcGIS GitHub team, Ebola Response (https://github.com/orgs/ArcGIS/teams/ebola-response/repositories). 

Any current member of the team can grant access to others in these repositories.

## Release Cycle

**QA Lead:** Patrick Manyika

**Managed Services Lead:** Shridar Karra

### Phase 1 – Daily / Bi-weekly Releases (Current Phase)
1.	Every day or twice a week, release tags are created on any app with an update in GitHub
2.	Releases are emailed to QA, who will test applications in the following browsers

*  IE 9+

*  Firefox

*  Chrome

*  Safari

3. Releases are marked as either pass or fail

* Pass: Email releases to managed services for immediate release

* Fail: Return release to development; return to step one

### Phase 2 – Weekly Releases
* Same release process as Phase One.
* A more formal schedule for releases, QA, and deployments should be established 
  * E.g. Release Friday; QA and Bug Fixes by Wednesday; Deployment the following Friday

### Phase 3 – Semi-automated Deployment
* Release tags occur automatically within GitHub at a regular interval.
* Tags trigger an automatic build and deployment to test server
* QA reviews applications (with regression checks)
* Release name is passed into script for automated deployment
* Final Manual QA Review

## Production URL Mappings
In production, there will be two endpoints to be maintained:
* ebolamaps.who.int: for UNMEER release only
* maps.who.int: for release to the general public

When ready for deployment, each application should be deployed to the following URLs:

|Application  	      |GitHub Name                |URLs                                             |
|:--------------------|:--------------------------|:------------------------------------------------|
|Map Gallery          |WHO-MapGallery             |http://maps.who.int/MapGallery                   |
|Simple Template      |WHO-simple-viewer-template |http://maps.who.int/SimpleViewer_WHO             |
|Time Enabled Template|WHO-timeaware-template     |http://ebolamaps.who.int/time-aware-template_WHO |
|Map Journal Template |WHO-MapJournal             |http://ebolamaps.who.int/MapJournal              |
|Network Analysis Tool|WHO-network-analysis       |http://ebolamaps.who.int/NetworkAnalysis         |
|Summary Counts	      |WHO-EpiLine-map-template   |http://ebolamaps.who.int/SummaryCounts           |



##Map Gallery

[https://github.com/ArcGIS/WHO-MapGallery]

*Note: This application contains the only proxy for the suite, which is shared across applications.

![User Framework](https://ago-item-storage.s3.amazonaws.com/7d1cd9afea48484299b86727076e5611/WHO_Ebola_Response_User_Manual_Framework.JPG?AWSAccessKeyId=AKIAJS2Y2E72HYCOE7BA&Expires=1416954345&Signature=P2u7SjCTbNjxS%2Fx3Uf6iQB3XMYU%3D0)

A central portal to display information to UNMEER personnel as well as the general public.  Based off of the ArcGIS Web App Builder with the following custom widgets and changes:

* Browse Maps (widgets/WebMapLoader)
  * Displays a list of web maps, applications, documents, and images from portal organized by group name

  * Web Maps can be loaded through the application with layers propagating to all relevant application widget 

  * Groups are filtered by permission level and organization id (search query is configurable)

  * Can also display Dijit Widgets in place of AGOL item tiles (self-service mapping)

  * Designed to load on application load
* Self Service Mapping (widgets/MapRequestForm)
  * Uses a GPTool tp allow the user to request maps(PNG)  to be emailed to their account 
  * Users can filter by map name
  * Maps are organized by a pre-configured spec
* Layer Loader (widgets/LayerLoader)
  * Displays layers that can be added to the map one at a time
  * Allows feature, dynamic, and tiled services, as well as groups of tiled services to be displayed as one layer
* Layer List
  * Modified to keep track of layers added beyond the initial web map
  * Added listeners to keep track of layer visibility
* Attribute Table
  * Modified to allow table view for layers added after initial web map
  * Adjusts to larger percentage of application height on smaller resolutions
* Coordinate
  * Was modified to show Lat, Lon coordinates regardless of base map projection.
* Splash
  * Repurposed to handle initial user login prompt
  * Allows users to either sign-in or continue as a guest
* Header Controller
  * Now allows configurable sizing and positioning of widget panes
* Request Access Page
  * Provides a form for users to request access beyond the initial guest offerings
  * Populates a blank email message to ebolamaps@who.int with form details
* Application has been themed and styled with custom WHO graphics and layout

##Configuration Files

### Proxy.config
XML File containing security settings for the product suite’s proxy page.  For more details see: 
https://github.com/Esri/resource-proxy/blob/master/DotNet/README.md

### Config.json
|Property	Description
|theme	Description of theme object (should not be changed)
|portalUrl	URL for the AGOL Organization being used
|title	Main application title
|appId	AGOL Application ID
|logo	Path to header logo image
|geometryService	URL for any widgets that may use a geometry service
|links	A list of link objects to be displayed in the upper right header
|•	label: Text to be displayed
|•	url: Link to be used
|•	restricted: If true, the link will only be displayed to registered users
|widgetOnScreen	
	panel: Object describing the main panel object (should not be changed)
	widgets: Array of widget objects controlling which widgets will be placed in the application:
•	uri: Path to the widget class
•	positionRelativeTo: map | browser
•	position: left, top, right, bottom, height, and width parameters for widget layout
•	id: Widget ID
•	name: Widget Name
•	isThemeWidget: should only be true for HeaderController
•	label: Text to be displayed on widget toggle button
•	visible: Controls whether a widget is active on application load
•	config: Allows a separate configuration file or objectto be used (other than the widget folder’s config.json)
map	Options to control the map:
•	3D: If true, the application can use 3D Maps (not supported)
•	2D: If true, the application can use 2D Maps
•	position: Map layout within the application
•	itemId: WebMap to load initially
•	mapOptions: Object to be passed into the esri.Map constructor function.  For more details, see: https://developers.arcgis.com/javascript/jsapi/map-amd.html#map1
•	id: Map Widget ID
•	portalUrl: URL to use when connecting to AGOL
widgetPool	Options to control widgets being displayed using the application’s paneling system:
•	panel: Main Panel Widget Object (should not be changed)
•	widgets: An array of widgets to be contained within panels.  For more details see the widgetOnScreen.widgets array configuration.
isWebTier	If this is true, appid and AGOL authentication controls will not be used.
httpProxy	Options to control proxy usage:
•	useProxy: If true, the application will use a proxy page if CORS fails
•	url: Proxy Page URL

URL Parameters
Property	Description
webmap	Web Map to be loaded

Widget Configuration
Attribute Table
Property	Description
layerInfos	Array of layerInfos to be loaded by default
table	Table Configuration Options:
•	pageSizeOptions: Choices for items per page to display to the user
hideExportButton	If true, the attribute table will not have an export to CSV button.

Basemap Gallery
Property	Description
basemapGallery	
	basemaps: An array of basemap objects to be offered as choices in the widget:
•	layers: Array of layerInfos to be used in the base map
•	title: Text to be displayed under thumbnail
•	thumbnailUrl: URL of a thumbnail the widget will use
•	spatialReference: Spatial Reference of the required layers

Layer List
Property	Description
showLegend	When true, a legend will be available in the TOC

Layer Loader
Property	Description
groupToLoad	AGOL Group ID to pull layers from
priorityTag	Items with this tag will be moved to the top of the list
adittionalGroups	Array of object containing AGOL groups of tiled layers to be added as one layer:
•	title: Determines how the group will be labeled
•	id: AGOL group id

Legend
Property	Description
legend	esri/dijit/Legend constructor properties.  For more details, see https://developers.arcgis.com/javascript/jsapi/legend-amd.html#legend1


Map Request Form
Property	Description
gpToolUrl	URL of a GPTool used to export map images
mapParam	GPTool map input parameter name
emailParam	GPTool email input parameter name
maps	A list of map group objects to be offered for export to the user:
•	title: Group Name
•	id: a unique identifier to be used for the group
•	maps: A list of mxd file name to label pairs to be included in this group
ex: 

"maps": {
   "GLOBAL_CASECOUNT_MAP_REPORT_V1.mxd": "Global case count map (Report/Web)",
   "GLOBAL_EBOLA_DISTRIBUTION_V1.mxd": "Global Response Status (Print)",
   "GLOBAL_EBOLA_DISTRIBUTION_V1_REPORT.mxd": "Global Response Status (Report/Web)",   
   "EBC_infected_districts.mxd": "Ebola Outbreak Response : Infected Districts",
   "EBC_CON_PRO_AD2_LAST_6MONTH.mxd": "Global case count confirmed and probable last six months",
   "EBC_CON_PRO_AD2_LAST_6WEEKS.mxd": "Global case count confirmed and probable last six weeeks",
   "EBOLACASECOUNT_AD2_R21D_S1D.mxd": "Global case count confirmed and probable rolling 21 days"            
}

Print
Property	Description
serivceURL	Print Service URL
defaultTitle	Title to be used on print jobs
defaultAuthor	Author to be used on print jobs
defaultCopyright	Copyright text to be used on print jobs
defaultFormat	Format to be used by default (e.g. PDF,PNG,etc.)
defaultLayout	MAP_ONLY or page size to be printed by default

Scalebar
Property	Description
scalebar	esri/dijit/Scalebar constructor parameters. For more details see: https://developers.arcgis.com/javascript/jsapi/scalebar-amd.html#scalebar1


Splash
Property	Description
splashContent	Logo and loginPrompt HTML (change with caution)
requireConfirm	When true, Continue as Guest must be selected
confirmText	Text to display on Continue as Guest button

Web Map Loader (Browse Maps)
Property	Description
groupList	Query Object to fetch groups from AGOL:
•	keyword: Standard AGOL q parameter.  For more details see: http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#/Search/02r3000000mp000000/
•	groups: list of group objects (owner and title) to be added to the widget
priorityTag	Groups and items with this tag will be moved to the front of their respective pane areas
widgets	Array of widget objects to be added as a group:
•	title: Label to be used when selecting the widget
•	uri: Location of the widget
•	restricted: If true, the widget link will only be displayed when the user is signed in

Templates
Simple Template
https://github.com/ArcGIS/WHO-simple-viewer-template
Based off of the ESRI Simple Map Viewer Template (https://github.com/Esri/simple-map-viewer-template), but with custom theming for WHO.
Configuration Files
Config/defaults.js -> defaults
Property	Description
appid	AGOL app id to use if no URL parameter is provided
webmap	AGOL webmap id to use if no URL parameter is provided
oauthappid	Controls authentication via AGOL OAuth login
proxyurl	Proxy URL (currently pointed to MapGallery)
color	Application text color
theme	Title bar background color
panelTheme	Color for closable drawer title
sharinghost	Portal URL
title	Application title.  If none is specified, the webmap’s title is used
about	Text to be displayed in the about panel.  If none is specified, the web map description is used
locate	When true, a locate tool is displayed on the map
home	When true, a home button is displayed on the map
search	When true, a geocoding widget is displayed in the application

Config/commonConfig.js -> config
Property	Description
bingMapsKey	Used for authentication with Bing Maps
helperServices	Contains urls for geometry, printTask, elevationSync, and geocode services.
queryForOrg	If true, the application will query AGOL to determine user preferences.

URL Parameters
Property	Description
webmap	Web Map to be loaded
appid	AGOL Application ID

## Time Enabled Template
https://github.com/ArcGIS/WHO-timeaware-template
Based off of the ESRI Time Aware Template (https://github.com/Esri/time-aware-template), but with the following changes:
•	Custom theme and layout for WHO.
•	Time enabled dynamic and feature layers are recreated
o	If dynamic, we iterate over all time enabled layers
o	A new feature layer is created for each layer in SNAPSHOT mode (to enable fast animation)
o	Time slider play interval is set to 750 milliseconds for smooth playback
### Configuration Files
Index.html -> defaults
Property	Description
webmap	Default webmap to be loaded when no parameter is specified
oauthappid	Controls OAuth authentication through ArcGIS Online
title	Application title.  If none is specified, the webmap’s title is used
proxyurl	Proxy URL (currently pointed to MapGallery)
sharingurl	Portal URL

commonConfig.js -> config
Property	Description
bingMapsKey	Used for authentication with Bing Maps
helperServices	Contains urls for geometry, printTask, elevationSync, and geocode services.
queryForOrg	If true, the application will query AGOL to determine user preferences.

URL Parameters
Property	Description
webmap	Web Map to be loaded
appid	AGOL Application ID

## Map Journal Template
https://github.com/ArcGIS/WHO-MapJournal
Based off of the ESRI Map Journal Storytelling Template (https://github.com/Esri/map-journal-storytelling-template-js), but with the following changes:
•	ESRI logo has been replaced with a WHO banner
•	ESRI map logo has been removed
•	CSS customized and cleaned for WHO specific needs
•	Modified JavaScript to allow public map journals created from AGOL, but with an externally hosted template
•	/MapJournal will search AGOL and redirect to the most recent, publicly available, Ebola Situation Report Map Journal

### Configuration Files

Index.html -> configOptions
Property	Description
authorizedOwners	Only AGOL applications created by a user in this array can be used to create Map Journals.
defaultAppId	If there are currently no public Map Journal Situation Reports available, /MapJournal will be redirected to use this application id.
journalTagName	This tag name will be used to search for the most recent Map Journal Situation Report owned by the er_admin user.

app/commonConfig.js -> config
Property	Description
bingMapsKey	Used for authentication with Bing Maps
helperServices	Contains urls for geometry, printTask, elevationSync, and geocode services.

app/config.js -> app.cfg
Property	Description
MAX_NB_SECTIONS	Maximum number of sections
DOTNAV_GROUPSIZE	Number of navigation dots to be displayed in the panel
TIMEOUT_VIEWER_LOAD	Timeout value in milliseconds for the viewer to load
TIMEOUT_VIEWER_REQUEST	Timout value in milliseconds for the viewer to finish network requests
SECTION_ACTION_ZOOM_MAP_MARKER	Symbol used when zooming in on a point during navigation
HEADER_SOCIAL	Controls sharing links within the builder (Facebook, Twitter, Bitly).  All networks currently set to false.
LAYOUTS	Controls the layouts available within the builder.  Currently configured to default to WHO custom theming.
FONTS	Controls application wide font settings
HELP_URL	Help link from the builder
AUTHORISED_IMPORT_SOURCE	Controls which networks admins can pull from to import pictures or video (Facebook will require registration with facebook.com)
FLICKR_API_KEY	Flickr API Key
FACEBOOK_APP_ID	Facebook API Key (requires registration with facebook.com) 
TPL_APP_NAME	Title to use in Builder View
WEBAPP_TAG	Default tags for new applications
WEBAPP_KEYWORD_GENERIC	Default type keywords for new applications
WEBAPP_KEYWORD_APP	Additional type keywords for new applications
CORS_SERVER	An optional array of server prefixes that will leverage CORS support
DEFAULT_SHARING_URL	Portal URL
DEFAULT_PROXY_URL	Proxy URL (currently pointed to MapGallery)

URL Parameters
Property	Description
appid	AGOL Application ID pointing at the journal to be loaded
edit	If present, the application will launch in builder view instead of viewer

Network Analysis Tool
https://github.com/ArcGIS/WHO-network-analysis
A simple tool to provide drive time analysis:
•	Loads a base web map specified through the url parameter, webmap.
•	Contains a legend, scalebar, and drive times widget.
•	User runs drive time analysis based on a map click and is presented with the option to download the result as a JSON Feature Set.
Configuration Files
Index.html -> window.config
Property	Description
oauthId	Controls OAuth authentication through AGOL
portalUrl	URL for AGOL Organization
webMapId	Webmap to use if no parameters are specified
serviceAreaTaskUrl	URL to use for Service Area Analysis

URL Parameters
Property	Description
webmap	Web Map to be loaded
## Summary Counts (Future: EpiLine Map Template)
https://github.com/ArcGIS/WHO-EpiLine-map-template
Based on an application developed by Richie Carmichael of the Applied Prototypes Lab:
•	Loads a time enabled feature layer for animation with the following statistics grouped by week:
o	Gender
o	Age Bins
•	User can regenerate charts and animation by selecting a country specific view
•	Future Plans: This application will be converted to a template to be used in future epidemic analysis.
Configuration Files
Config/default.js
Property	Description
appid	AGOL Application ID
webmap	Web Map to load by default
oauthappid	Controls OAuth authentication through AGOL
proxyurl	Proxy URL (currently pointed to MapGallery)
theme	Theme Name
bingKey	Key for authentication with Bing Maps
sharinghost	AGOL Organization Sharing API Home
units	Default scalebar units
helperServices	Contains urls for geometry, printTask, elevationSync, and geocode services.

Js/main.js
Property	Description
APPTITLE	Main Application Title
LAYERNAME	Name of the layer to base analysis on
VILLAGES	Information on the villages sublayer including:
•	SUBLAYERID
•	FIELDS
o	DATE
o	TOTAL
o	MALE
o	FEMALE
o	AGES
	AGEBIN OBJECT
o	COUNTRY
DISTRICTS	Information on the districts sublayer including:
•	SUBLAYERID
•	FIELDS
o	DATE
o	TOTAL
o	MALE
o	FEMALE
o	AGES
	AGEBIN OBJECT
o	COUNTRY
LABELS.AGES	Age bin labels (e.g. “60 and over”, “45 to 60”, etc.)
TOOLTIP_TEMPLATE	Text to be displayed when a user hovers over specific items in the primary bar graph.




# Infrastructure
![](https://ago-item-storage.s3.amazonaws.com/03b0cfb1005a455a846469daff2b5f51/WHO_Ebola_IT_Infrastructure.jpg?AWSAccessKeyId=AKIAJS2Y2E72HYCOE7BA&Expires=1416941523&Signature=3vOFNntcAVymdspoGFQFMCfJHPc%3D)