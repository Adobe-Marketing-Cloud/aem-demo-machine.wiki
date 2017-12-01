First note that starting with AEM 6.3, it is usually possible to demonstrate most of Communities with a standard QuickStart since the "Community" pages of the We.Retail reference implementation are making use of most features.

However, there are scenarios where more advanced AEM Communities demonstrations are needed, especially:

- When in need of a different SRP (e.g. MSRP, hence requires Mongo/SOLR)
- When in need of demonstrating the "enablement" features with SCORM tracking (hence requires MySQL)

By selecting the "Communities" add-on when building a new Demo configuration, your environment can be setup for there fully fledged Communities demos.

After the environment is setup, there are 4 demo sites that can be installed according to the following demo.communities.* [Properties](Properties). You'll have to clone the associated Git project, build the Maven project, and place the resulting packages in a new /dist/samples/[demo name]/ folder, e.g.
- In /dist/samples/we-retail:
  - we.retail.communities.ui.apps-0.2.2.zip
  - we.retail.communities.ui.content-0.2.2.zip 
- In /dist/samples/reference:
  - aem-communities-reference-0.2.2

The links to the respecting GitHub projects are listed below.

Property|Default Value|Description|Package
--------|-------------|-----------|-------
.samples.weretail|false|Recommended for all demos - A generic Demo site for AEM Communities, created as a sub-site for the AEM We.Retail demonstration site|[Link](https://github.com/Adobe-Marketing-Cloud/aem-sample-we-retail-communities)
.samples.communities|true|A generic Demo site for AEM Communities, created from a Community Site template leveraging all of the AEM Communities features|[Link](https://github.com/Adobe-Marketing-Cloud/aem-communities-samples/tree/master/reference)
.samples.enablement|true|A reference Demo site for AEM Communities "Enablement" features|[Link](https://github.com/Adobe-Marketing-Cloud/aem-communities-samples/tree/master/enablement)
.samples.scoring|false|The reference Demo site for AEM Communities "Advanced gamification" features|[Link](https://github.com/Adobe-Marketing-Cloud/aem-communities-samples/tree/master/scoring)

Note: If not using the AEM Demo Machine "Communities" addon, you can also manually upload the respective packages as regular AEM package, then double-click on the Home page under /content/sites to go through a setup wizard for your own AEM instances.

## Recommended Setup
In order to demonstrate the AEM Communities features, it is recommended to proceed as follows:
- Install the required [infrastructure](Infrastructure)
  - MongoDB and SOLR for MSRP (recommended Common Store)
  - MySQL and FFMEG for the Enablement features
- Download the latest Communities Feature Packs from the GUI (will also download SCORM package)
  - Optional since 6.3: Set the "demo.communities.featurepack" property to the desired Feature Pack, e.g. "aem61-fp4" or "aem62-fp1" as per the files downloaded under /dist/communities/featurepacks
- Set the "demo.communities.enablement" property to "true" if needed

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/gui-download-communities-fp.png)

### MySQL
If you already are using MySQL, you can also point at an existing instance:
- From the Demo Machine GUI, set the "demo.mysql.external" to "true" and verify the credentials

### MongoDB
If you are already using MongoDB, you can point at an existing instance:
- From the Demo Machine GUI, set the "demo.mongo.external" to "true" and verify the credentials

## Demonstration Sites

### Reference Demo Site

Primary forum, activity feeds and file sharing

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-aem61.png)

Enablement features

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-aem61fp1.png)

Calendar, blog and analytics

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-aem61fp2.png)

### Enablement Demo Site

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-enablement.png)

### Scoring Demo Site

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-scoring.png)

### We.Retail Demo Site

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-weretail.png)

## Detailed Installation Walkthrough
Here's an example of an end to end scenario to get a Demo Machine configured for demonstrating AEM Communities with the sample demo sites:

1. Download (or clone) the [AEM Demo Machine](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine)
   1. It's better if you can clone it using GitHub, so that any changes or updates are kept in sync  
   2. Only follow the steps (2a-2e) below to setup GitHub Desktop app to keep updates on AEM Demo Machine in sync, between the GitHub repository and your local computer, otherwise if you are manually downloading AEM Demo Machine, can skip to Step#2 below  
      1. Download GitHub Desktop (https://desktop.github.com), available for Mac and Windows  
      2. Sign into GitHub Desktop app (via Preferences>Accounts) and also sign in on GitHub.com where you download AEM Demo Machine from  
      3. On GitHub.com, where you download AEM Demo Machine, click on the green "close or download" button and click "Open in Desktop"  
      4. This should bring up GitHub desktop app and will ask you where you want to download AEM Demo Machine and then keep it in sync, choose the location on your computer where you want to install AEM Demo Machine and hit "Clone"  
      5. This should install and setup the clone of AEM Demo Machine on your local computer, once done, you should see a "Synch" button in GitHub Desktop app on the top right, which you can use from time to time to ensure AEM Demo Machine updates are synced to your local computer  
2. If you downloaded from GitHub rather than cloning, then extract the zip file
3. Put an AEM license file under /dist/license folder and make sure it says “license-aem6.properties”.
   1. (VPN) You can obtain the license file from this [internal link](https://wiki.day.com/content/wiki/Dev/Downloads/CQ5Downloads.html), or use one of your previous AEM instances you’re running on your machine to get the license file. Partners and system integrators can use their own license obtained as part of the development license or partner program.
4. Run the AEM Demo Machine GUI by double-clicking in “demomachine.jar” in the extracted folder
5. Go to “Infrastructure > All in one setup” and let it finish
   1. This is going to download roughly 500Mb of software, so a good quality Internet access is required
   2. Add the path to FFMPEG binaries {demomachinehome}/ffmpeg to your system PATH variable
   3. [Special instructions](Infrastructure) apply on Windows and Unix for MySQL
6. (VPN) Setup the Marketing Cloud Integrations
   1. In the Demo Machine GUI, go to “New>Demo Properties”
   2. Click on "One Click Setup"
   3. Save your changes
7. Now perform the following, to update some additional properties:
   1. set the “AdobeID.user” property to [your Adobe ID username or email address]
   2. set the “AdobeID.password” property to [your Adobe ID password]
   3. for AEM 6.1 and AEM 6.2: set the "demo.communities.featurepack" property to the desired feature pack, e.g. "aem61-fp7" (without the double-quotes!) or "aem62-fp3"
   4. set the "demo.communities.enablement" property to "true" (without the double-quotes!)
   5. set the "demo.communities.samples.weretail" property to "true"
8. Hit save on the GUI window where properties are loaded and then hit apply
9. for AEM 6.1 and AEM 6.2: download latest hotfixes, without Step 7 you can't download the hotfixes
   1. Go to "Other > Download Latest Hotfixes (PackageShare)" in the Demo Machine GUI
10. Download latest feature packs, without Step 7, you can’t download the packages 
   1. Go to “Add-ons > Communities>Download Packages (PackageShare)” in the Demo Machine GUI
11. (VPN) Download AEM jar file by going to “Other>AEM & License files (VPN)>Download AEM 6.x” in the Demo Machine GUI (6.3 or beyond preferably)
12. Clone and build the We.Retail Communities source packags
   1. Clone the project at https://github.com/Adobe-Marketing-Cloud/aem-sample-we-retail-communities
   2. Run "mvn clean install" to build the project
   3. Move the generated .zip files from the project /target subfolder to a new /dist/samples/we-retail folder
      1. we.retail.communities.ui.apps-0.2.2.zip
      1. we.retail.communities.ui.content-0.2.2.zip 
12. In the Demo Machine GUI, go to New > Demo Environment
   1. Demo Addons: Integrations + Communities + We.Retail, 3 options selected
   2. Topology: 1A + 1P (Standard)
   3. Application: aem63.jar preferably (or aem62.jar or aem63.jar)
   4. Micro-kernel: TarMk
   5. Communities: MSRP
13. Wait for the build to complete - approximately 15 minutes.
14. Check the main [Communities demo site](http://localhost:4503/content/we-retail/us/en.html) on the Publish instance.

(VPN): Make sure you are on the Adobe VPN before starting this download. If you do not have access to the Adobe VPN, replace these steps accordingly.

## Primary Demo Users

The main demo users and credentials are:
- On Publish:
  - aaron.mcdonald@mailinator.com (community moderator)
  - weston.mccall@dodgit.com (community member)
- On Author:
  - rebekah.larsen@trashymail.com (community administrator)
  - jason.werner@dodgit.com (enablement manager)

## Configuring existing AEM instances
If you want to prepare your existing AEM author and publish instances for AEM Communities demo, without having the AEM instances setup by the demo machine:
- From the Demo Machine GUI, set the "demo.external" to "true"
- From the Demo Machine GUI, set the "demo.communities.upload" to "true"
- From the Demo Machine GUI, run the "Add-on / Communities / Install add-on" command