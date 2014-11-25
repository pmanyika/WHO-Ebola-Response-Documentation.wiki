# System Overview

In order to support the required products, several custom JavaScript applications have been developed.  All info products can be accessed in their most up to date instances through the ArcGIS GitHub team, Ebola Response (https://github.com/orgs/ArcGIS/teams/ebola-response/repositories). 

Any current member of the team can grant access to others in these repositories.

## Release Cycle
**QA Lead:** Patrick Manyika

**Managed Services Lead:** Shridar Karra

### Phase 1 – Daily / Bi-weekly Releases (Current Phase)
1.	Every day or twice a week, release tags are created on any app with an update in GitHub
2.	Releases are emailed to QA, who will test applications in the following browsers

* IE 9+
* Firefox
* Chrome
* Safari

1. Releases are marked as either pass or fail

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

## Production URL Mapping
In production, there will be two endpoints to be maintained:
* **ebolamaps.who.int**: for UNMEER release only
* **maps.who.int**: for release to the general public

When ready for deployment, each application should be deployed to the following URLs:

|Application  	      |GitHub Name                |URLs                                             |
|:--------------------|:--------------------------|:------------------------------------------------|
|Map Gallery          |WHO-MapGallery             |http://maps.who.int/MapGallery                   |
|Simple Template      |WHO-simple-viewer-template |http://maps.who.int/SimpleViewer_WHO             |
|Time Enabled Template|WHO-timeaware-template     |http://ebolamaps.who.int/time-aware-template_WHO |
|Map Journal Template |WHO-MapJournal             |http://ebolamaps.who.int/MapJournal              |
|Network Analysis Tool|WHO-network-analysis       |http://ebolamaps.who.int/NetworkAnalysis         |
|Summary Counts	      |WHO-EpiLine-map-template   |http://ebolamaps.who.int/SummaryCounts           |