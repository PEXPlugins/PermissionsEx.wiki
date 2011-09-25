1. Download the latest version from http://webbukkit.org/jenkins/packages/PermissionsEx/PermissionsEx-latest-package.zip  
3. Extract the archive into <code>plugins/</code> directory.

*    PermissionsEx.jar is the PEX plugin iteself,
*    Permissions.jar is the compatibility layer to TheYeti's Permissions 2.7
*    Modifyworld.jar is the <a href="Modifyworld">Modifyworld</a> feature plugin, it's necessary if you are planning to use Modifyworld.
*    ChatManager.jar is the <a href="Chat-Manager">ChatManager</a> feature plugin, it's necessary if you are planning to use ChatManager.

PEX will automatically deploy configuration files. You don't have to edit those generated config files unless you  want to use the MySQL connector. See "Configuration" for further details.

Please make sure that no other permission plugins are present or you will probably run into problems.  
In particular, if there are both PermissionsCompat.jar and Permissions.jar present, you have most likely not followed the installation instructions correctly.

<table width="100%"><tr><td>Previous: [[Features]], Next: [[Configuration]]</td></tr></table>