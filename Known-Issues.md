## General

- AEM instances might not start if you have a ulimit setting in your .bash_profile like so: "ulimit -n 1024". This setting is recommended when you have issues with a large number of files open in IntelliJ. However, this causes an issue with AEM which requires the ulimit to be 8192. Change the setting in the .bash_profile file to now become "ulimit -n 8192", restart Terminal and demomachine works like a charm.

## Sites
## Communities
## Assets

- The use of demo.dynamicmedia=true is currently incompatible with the installation of the Forms demo add-ons (results in high CPU usage, non responsive AEM instance on author)