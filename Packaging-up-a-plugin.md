# Introduction
To install a plugin in Jenkins it must be in the form of a single .hpi file.  Maven is used to package up your source code into this form, and the steps are outlined below.
# Steps
1. From the command line, navigate to your plugin directory.  The level you need to be at is that one with the pom.xml in it.
2.  Run ```mvn install```.  Depending on your system this can take a few minutes to complete.
3.  Within Jenkins navigate to ```Jenkins -> Manage Jenkins -> Manage Plugins -> Advanced -> Upload Plugin``` and upload the .hpi file.

NOTE: Jenkins may need to restart for the plugin to appear, but sometimes it won't restart automatically.  If need be, you can navigate to ```<jenkins url>/restart``` to manually force a restart.
