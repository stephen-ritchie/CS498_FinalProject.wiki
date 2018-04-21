author: Stephen Ritchie


## [Mailer Plugin](https://wiki.jenkins.io/display/JENKINS/Mailer)
This is a fairly simple mailer plugin for Jenkins based on the core email functionality.  After looking through this and Email-Ext Plugin, this one seems easier to understand.  The "gui" it creates shows up under the Configuration panel for each item being run.  Theoretically, we should be able to add checkboxes to this gui for each option a customer does/doesn't want, and then implement those options in java.

[Github Repo](https://github.com/jenkinsci/mailer-plugin)  

## [Email-Ext Plugin](https://wiki.jenkins.io/display/JENKINS/Email-ext+plugin)
This plugin I think extends even more on the Mailer Plugin, but seems to be a difficult codebase to get accustomed to.

[Github Repo](https://github.com/jenkinsci/emailext-template-plugin)
## [Official Jenkins Plugin Tutorial](https://wiki.jenkins.io/display/JENKINS/Plugin+tutorial)
Here's the official tutorial from Jenkins on how to make a plugin.  I haven't read through the whole thing, but the beginning is useful for making sure you have your environment set up correctly.

At the end of the day our plugin will need to produce a single .hpi file.  This is type of file that anyone can upload into Jenkins through the web interface to 'install' our plugin.  We'll use Maven to actually create that .hpi file from our project.