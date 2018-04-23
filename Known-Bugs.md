

<table style="width:100%">
  <tr>
    <th>Name</th>
    <th>Description</th> 
    <th>Status</th>
  </tr>
  <tr>
    <td>URL Security Measures</td>
    <td>There is a known issue where Jenkins will prevent styling sheets and JS from being implemented in HTML file linked to from within its workspace.  There is an untested <a href="https://github.com/concordion/concordion/issues/151" target="_blank">workaround</a>, but a fix has not been officially published.</td>
    <td bgcolor>not fixed</td>
  </tr>
  <tr>
    <td>Environmental Variables</td>
    <td>The $WORKSPACE env variable in Jenkins is an absolute path of the workspace.  This var is needed for being able to dynamically access a workspace and create the Weekly Report HTML file.  For some reason, $WORKSPACE is initializing to null and we cannot figure out why. We have implemented a workaround where the workspace path is configured in Messages.properties as the parameter MailSender.reportFilePath.  This needs to be set by a user for the plugin to work properly.</td>
    <td>not fixed - workaround currently being used</td>
  </tr>
  <tr>
    <td>JUnit UI Target Threshold Input</td>
    <td>empty</td>
    <td>empty</td>
  </tr>
</table>