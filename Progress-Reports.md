# Date: 3/30/18
### Meeting minutes: 
Discussed possible implementations for future iterations and progress made so far
Looked at possible plugins on GitHub that have implementation similar to ours
We'll need a create simple Java test file in order to run tests for error percentage and code coverage
### Attributions:
Stephen investigated the existing mailer wiki and figured out how to manipulate the front-end to create new mailing options and new fields. We still need to figure out how the front end ties in to the back end.
Stephen suggested we could use gcov and shell commands in the terminal to make an IO file from which to capture the code coverage of the code
### Discussion:
There's currently a plugin that tells you the percentage of errors within the code. We can combine facets of that with the mailer plugin to implement some of the ideas we had for the previous iteration

# Date: 3/9/18
### Meeting minutes:
Completed all user stories for the project
Completed a gameplan for all iterations and which user stories go with each
Dr. Yu suggested that we scope out a plugin for Jenkins which is similar to ours and see how they implemented some of the emailability functions
Dr. Yu said that the scope of our project was feasible 
### Attributions:
Grace suggested the user story "as a customer, I would like to select a target percentage at which to be notified if my code has errors greater than that percentage."
Atanas suggested the user story on projects to be notified for and which to put on mute.
Joshua suggested the user story that "as a customer, I would like to be notified which lines of code are causing the error."
Joshua completed the splitting of the longer user story into three separate subsections.
### Discussion:
Now that our iterations are laid out, we're ready to code!

# Date: 3/5/18
### Meeting minutes:
Confirmed that we'll be making an email-sending plugin for Jenkins
Decided that we would all be using our own Jenkins instead of a group one, because they're all the same version
Confirmed that everyone has access to the Google Drive, GitHub, and GroupMe
Confirmed that weekly meetings would be on Tuesday afternoons
### Attributions:
Stephen suggested that possible tweaks would be sending diagnostic emails every week for how many tests had been run and what percentage of tests failed weekly
### Artifacts:
Link to assignment: https://uk.instructure.com/courses/1908570/pages/iteration-1
### Discussion:
We'll start by creating user stories for more ideas for our plugin so we have a clear direction of what needs to be done.

# Date: 4/13/18
### Meeting minutes:
* Worked on Iteration 3 requirements
* _**Note**: current Github progress is under the 'Stephen' branch pending approval and testing before it's merged into 'master'_
### Attributions:
* Stephen created a 'dummy' Java project with 10 hard-coded JUnit tests.  This project has support for Maven, and can be used within a Jenkins build to test our email logic.
* Stephen created a [Wiki Page](https://github.com/stephen-ritchie/CS498_FinalProject/wiki/Setting-up-the-Dummy-JUnit-Jenkins-Build) to help team members configure their instance of Jenkins correctly, and to setup the dummy Java project as a build.
* Stephen created a [Wiki Page](https://github.com/stephen-ritchie/CS498_FinalProject/wiki/Packaging-up-a-plugin) tutorial on how to use Maven to package Jenkins plugin source code into an .hpi file, which is the file format required to upload a plugin into Jenkins.
### Discussion:
* **Problem:** Github integration with Jenkins appears to not work, but hasn't been formally confirmed.  This may be due to the fact that the repo is private.  We believe there is an authentication configuration within Jenkins that needs to be setup to allow it access to the repo
* **Improvement:** It may be worth it to set up a shared Jenkins instance on a VM.  Jenkins is a pain in the butt when it does not work, and this has slowed down progress significantly.
* **Requirement:** Eventually our plugin will need to be able to tell Jenkins the dependency plugins that are required.  This may be done through pom.xml?