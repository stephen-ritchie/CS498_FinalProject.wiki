###### Written by Stephen Ritchie
# Introduction
This page describes how to install a plugin from an .hpi file.  It is a fairly straightforward process, but has been documented for completeness.
# Steps
1. Make sure you know where your .hpi file is on your computer
2. From Jenkins home navigate to *Manage Jenkins -> Manage Plugins -> Advanced*.  Scroll down to Upload Plugin, and you will be prompted for the location of the .hpi file. 
3. Allow the plugin to install and then restart Jenkins.  This can be done by appending ```/restart``` to your Jenkins URL.
4. To verify the plugin has been installed, from Jenkins home navigate to *Manage Jenkins -> Manage Plugins -> Installed*.  You should see your plugin in the list along with the version number of it.
## _Note_
If you are having issues with this step you can refer to the [Jenkins Plugin Tutorial](https://wiki.jenkins.io/display/JENKINS/Plugin+tutorial) for more information.