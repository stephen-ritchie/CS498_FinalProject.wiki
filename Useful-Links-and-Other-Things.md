## [Email-Ext Plugin](https://wiki.jenkins.io/display/JENKINS/Email-ext+plugin)
This looks like maybe what we want to use as a foundation for our plugin.  I haven't combed through it, but it looks like this plugin already has a lot of the back-end for sending emails, and we would just need to tailor it to our specific needs.

[Github Repo](https://github.com/jenkinsci/emailext-template-plugin)
## [Official Jenkins Plugin Tutorial](https://wiki.jenkins.io/display/JENKINS/Plugin+tutorial)
Here's the official tutorial from Jenkins on how to make a plugin.  I haven't read through the whole thing, but the beginning is useful for making sure you have your environment set up correctly.

At the end of the day our plugin will need to produce a single .hpi file.  This is type of file that anyone can upload into Jenkins through the web interface to 'install' our plugin.  We'll use Maven to actually create that .hpi file from our project.