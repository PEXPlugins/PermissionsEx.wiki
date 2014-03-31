**Version Information**
* As of the Bukkit for Minecraft 1.4.6 beta build 3 and up, PEX 1.19.5 and later must be used!
* Earlier versions of Bukkit (including the custom build for Tekkit), 1.19.4 and earlier must be used

1. Download the PEX archive from http://webbukkit.org/jenkins/packages/PermissionsEx/.  Current and previous versions are available.
 * **WARNING**: PermissionsEx-latest-package.zip is the latest development version.  It might not be stable or even work!
1. Extract the archive into <code>plugins/</code> directory.
 * PermissionsEx.jar is the PEX plugin iteself,
 * Permissions.jar is the compatibility layer to TheYeti's Permissions 2.7 (Discontinued as of PEX 1.19.1.  If you really need it, the one included in PEX 1.18 will work)
 * Modifyworld.jar is the <a href="Modifyworld">Modifyworld</a> feature plugin, it's necessary if you are planning to use Modifyworld.
 * ChatManager.jar is the <a href="ChatManager">ChatManager</a> feature plugin, it's necessary if you are planning to use ChatManager.

PEX will automatically create the default configuration files when you start your server.  You don't have to edit those generated config files unless you want to use the MySQL connector or you want to configure everything by hand.  See [[Plugin Configuration]] for further details.

**Please make sure that no other permission plugins are present or you will run into problems.**

<table width="100%"><tr><td>Previous: [[PEX Basics]], Next: [[Migration and UUIDs]]</td></tr></table>