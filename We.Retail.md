# WeRetail
The AEM Demo Machine makes it easy to download and to install all elements of the We.Retail demonstration site, including AEM Sites, Communities and Assets.

In order to get We.Retail installed automatically:

1. Download the We.Retail package
  1. From the menu (Add-ons / We.Retail / Download Demo Add-on)
  2. Or you can do it via the download_weretail ANT target (ant download_weretail)
2. Install a new demo environment - all scenarios will now include We.Retail

The following properties control:

* demo.weretail.install : Controls whether to install We.Retail when building a new demo environment
* demo.communities.samples.weretail=false : Controls whether to automatically create the Community site for We.retail when building a new demo environment.

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/gui-download-weretail.png)

## Home Page

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/weretail-home.png)

## Communities

![](https://github.com/Adobe-Marketing-Cloud/aem-demo-machine/blob/master/doc/screenshots/communities-weretail.png)