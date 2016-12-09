By selecting the "Assets" add-on when building a new Demo configuration, your environment will be setup for fully fledged Assets demo, with sample sites and content (as you long as you previously downloaded the "Assets demo add-on" also).

Make sure you are downloading the latest Packages and Demo add-ons from the Add-ons / Assets menu. 

The following properties are of specific interest:

Property|Default Value|Description
--------|-------------|-----------
demo.dynamicmedia|false|when set to true automatically starts the image server upon startup
demo.assets.homepage|true|when set to true uses the Assets personalized home page for all users
demo.assets.insights.install|false|when set to true configures the Assets Insights feature
demo.assets.smarttags.install|false|when set to true configures the Assets Smart Tags feature
demo.assets.smarttags.url|replacewithyourown|needs to point at the Smart Tag server [VPN](https://wiki.corp.adobe.com/display/~lebescon/AEM+Demo+Machine)
demo.ffmpeg.transcoding|false|when set to true enables transcoding of videos via FFMPEG (CPU intensive), otherwise the transcoding workflow step is deleted
AdobeScene7.install|false|when set to true configures the [Dynamic Media](Integrations) cloud service
AdobeScene7.registrationID|replaceWithYourOwnValue|registration ID for the Dynamic Media cloud service
AdobeScene7.videoService|replaceWithYourOwnValue|videoService URL for the Dynamic Media cloud service