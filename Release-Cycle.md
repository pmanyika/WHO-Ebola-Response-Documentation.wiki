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