By selecting the "Demo (Communities)" scenario when building a new Demo configuration, your environment will be setup for fully fledged Communities demo, with sample sites and content.

Four demo sites can be configured according to the following demo.communities.* [Properties](Properties):

Property|Default Value|Description|Package
--------|-------------|-----------|-------
.samples.communities|true|The generic Demo site for AEM Communities, created from a Community Site template leveraging all of the AEM Communities features. Works with AEM 6.1 and beyond|[Link](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/tree/master/dist/community/reference)
.samples.enablement|true|The reference Demo site for AEM Communities "Enablement" features. Works with AEM 6.1 FP1 and beyond. Requires MySQL and SCORM setup|[Link](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/tree/master/dist/community/enablement)
.samples.scoring|false|The reference Demo site for AEM Communities "Gamification" features. Works with AEM 6.2 and beyond. Requires the Advanced Scoring packages (ant download_communities_advanced)|[Link](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/tree/master/dist/community/scoring)
.samples.weretail|false|The generic Demo site for AEM Communities, created as a sub-site for the AEM We.Retail demonstration. Works with AEM 6.2 and beyond. Requires the We.Retail packages. (ant download_weretail)|[Link](https://github.com/Adobe-Marketing-Cloud/aem-sample-we-retail/releases)

Note: If not using the AEM Demo Machine "Communities" scenario, you can also manually upload the respective packages are a regular AEM package, then double-click on the Home page under /content/sites to go through a setup wizard.

## Recommended Setup
In order to demonstrate the AEM Communities features, it is recommended to proceed as follows:
- Install the required [infrastructure](Infrastructure)
  - MongoDB and SOLR for MSRP (Common Store)
  - MySQL and FFMEG for the Enablement features
- Download the latest Feature Packs from the GUI
  - Set the "demo.communities.featurepack" property to the desired Feature Pack, e.g. "aem61-fp4" or "aem62-fp1" as per the files downloaded under /dist/communities/featurepacks
- Set the "demo.communities.enablement" property to "true" if needed

## Demonstrating MSRP
In order to demonstrate the local Mongo storage option (MSRP), proceed as follows:
- From the Demo Machine GUI, install the required (infrastructure)[Infrastructure]: MongoDB and SOLR
- Run the Demo (Communities) scenario selecting TarMK / MSRP / Publish

### MySQL
If you already are using MySQL, you can also point at an existing instance:
- From the Demo Machine GUI, set the "demo.mysql.external" to "true" and verify the credentials

### MongoDB
If you are already using MongoDB, you can point at an existing instance:
- From the Demo Machine GUI, set the "demo.mongo.external" to "true" and verify the credentials

## Demonstration Sites
When running the Demo (Communities) scenario, a "Geometrixx Communities" site gets created and populated with content. The features depend on the version of AEM and associated Feature Packs

### AEM 6.1 GA

Primary forum, activity feeds and file sharing

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-aem61.png)

### AEM 6.1 + FP1

Adds the Enablement features

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-aem61fp1.png)

### AEM 6.1 + FP2 and later

Adds the Catalog, Blog features and Analytics

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-aem61fp2.png)

### Enablement Demo Site

You can also download an another "Enablement centric" demo site. In the Demo Machine GUI, select Add-on/Communities/Download Enablement Demo Site (very large file, 4.5GB as it contains all the AEM 6.1 enablement videos!). Then from the Demo Machine GUI, set the "demo.communities.samples.enablement" property to "true" to see this site and the associated content created when building a new demo configuration.

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-enablement.png)

## Configuring existing AEM instances
If you want to prepare your existing AEM author and publish instances for AEM Communities demo, without having the AEM instances setup by the demo machine:
- From the Demo Machine GUI, set the "demo.external" to "true"
- From the Demo Machine GUI, set the "demo.communities.upload" to "true"
- From the Demo Machine GUI, run the "Add-on / Communities / Install add-on" command

## Detailed Installation Walkthrough
Here's an example of an end to end scenario to get a Demo Machine configured for demonstrating AEM Communities with the Enablement add-on and the sample content

1. Download the [AEM Demo Machine](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine)
  1. It's better if you can clone it using Git, so that any changes or updates are kept in sync
2. If you downloaded from GitHub rather than cloning, then extract the zip file
3. Put an AEM license file under /dist/license folder and make sure it says “license-aem6.properties”.
  1. (VPN) You can obtain the license file from this [internal link](https://wiki.day.com/content/wiki/Dev/Downloads/CQ5Downloads.html), or use one of your previous AEM instances you’re running on your machine to get the license file
4. Run the AEM Demo Machine GUI by double-clicking in “demomachine.jar” in the extracted folder
5. Go to “Infrastructure > All in one setup” and let it finish
  1. This is going to download roughly 500Mb of software, so a good quality Internet access is required
  2. Add the path to FFMPEG binaries {demomachinehome}/ffmpeg to your system PATH variable
  3. [Special instructions](Infrastructure) apply on Windows and Unix for MySQL
6. (VPN) Setup the Marketing Cloud Integrations
  1. Download [build-mac.properties](https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=~lebescon&title=AEM+Demo+Machine)
  2. Go to the section that says “Connecting to the Marketing Cloud”
  3. Get the build-mac.properties file by clicking on step 1’s link “Marketing Cloud demo properties”
  4. In the Demo Machine GUI, go to “New>Demo Properties”
  5. Click on Load in the Demo Machine GUI
  6. Browse and select the downloaded build-mac.properties file to load, once loaded you’ll see various properties checked
7. Now perform the following, to update some additional properties:
  1. set the “AdobeID.user” property to [your Adobe ID username or email address]
  2. set the “AdobeID.password” property to [your Adobe ID password]
  3. set the "demo.communities.featurepack" property to "aem61-fp3" (without the double-quotes!)
  4. set the "demo.communities.enablement" property to "true" (without the double-quotes!)
8. Hit save on the GUI window where properties are loaded and then hit apply
9. Download latest hotfixes, without Step 7 you can't download the hotfixes
  1. Go to "Other > Download Latest Hotfixes (PackageShare)" in the Demo Machine GUI
10. Download latest feature packs, without Step 7, you can’t download the packages 
  1. Go to “Add-ons > Communities>Download Packages (PackageShare)” in the Demo Machine GUI
11. (VPN) Download AEM 6.1 instance by going to “Other>AEM & License files (VPN)>Download AEM 6.1” in the Demo Machine GUI
12. In the Demo Machine GUI, go to New > Demo Environment
  1. demo config: Demo (Communities)
  2. topology: Author and Publish
  3. aem/cq .jar: aem61.jar
  4. micro-kernel: tarmk
  5. communities: jsrp
13. Wait for the build to complete - approximately 10 minutes.
14. Check the main [Communities demo site](http://localhost:4503/content/sites/communities/en/forum.html) on the Publish instance.

(VPN): Make sure you are on the Adobe VPN before starting this download. If you do not have access to the Adobe VPN, replace these steps accordingly.

## Demo Users

The main demo users and credentials are:
- On Publish:
  - aaron.mcdonald@mailinator.com (community moderator)
  - weston.mccall@dodgit.com (community member)
- On Author:
  - rebekah.larsen@trashymail.com (community administrator)
  - jason.werner@dodgit.com (enablement manager)