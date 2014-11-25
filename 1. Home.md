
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