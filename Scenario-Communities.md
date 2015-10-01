By selecting the "Demo (Communities)" scenario when building a new Demo configuration, your environment will be setup for fully fledged Communities demo, with sample sites and content.

## Recommended setup
In order to demonstrate the latest features, proceed as follows:
- From the Demo Machine GUI, install the required infrastructure (MySQL and FFMEG)
- From the Demo Machine GUI, download the latest Feature Packs
- From the Demo Machine GUI, if using 6.1, set the "demo.communities.featurepack" property to "aem61-fp2"
- From the Demo Machine GUI, set the "demo.communities.enablement" property to "true"
- Run the Demo (Communities) scenario selecting TarMK / JSRP / Publish

## Demonstrating MSRP
In order to demonstrate the local Mongo storage option (MSRP), proceed as follows:
- From the Demo Machine GUI, install the required infrastructure (MongoDB and SOLR)
- Run the Demo (Communities) scenario selecting TarMK / MSRP / Publish

### MySQL
If you already are using MySQL, you can point at an existing instance:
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

### AEM 6.1 + FP2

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