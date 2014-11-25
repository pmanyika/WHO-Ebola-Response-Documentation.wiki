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
