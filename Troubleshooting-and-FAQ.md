PermissionsEX allows for a great deal of control over your server, especially with ModifyWorld.  However, this flexibility makes PEX one of the more complicated plugins to configure.

What follows is an attempt to provide troubleshooting tips and a list of Frequently Asked Questions.

## Asking For Help
The people in IRC and the forums are willing to help figure out any problems that you might run into.  However, to be able to do it, you will need to help them out as well.  Posting "it doesn't work" or just the error from the server console doesn't help anyone.  It is strongly suggested that you do the following:

* Be specific in what the problem is.  Good info = 'This error appeared when I tried to run the command pex 'reload'.  Bad info = This error appeared when I try to run any command.

* Link or post to your permissions.yml and config.yml using one of the free services such as pastebin (http://pastebin.com/) or equivalent.

* As with your permissions and config files, link or post your server startup log, starting with the bukkit version line (<code>[INFO] This server is running Craftbukkit version git-Bukkit-1.0.1-R1-b1597jnks (MC: 1.0.1) (Implementing API version 1.0.1-R1)</code>)

* If you don't or can't use pastebin (or equivalent), please oh please, _use code tags so the formatting of the text is preserved!_  Most forum software will remove extra spaces in posts, and the YAML format is _very sensitive_ to spacing!

## Have You Tried it with just bukkit and PEX?
There is nothing special about a minecraft server host.  You can quite easily set up a test server on virtually any machine you have.  Testing with just PEX installed can help quickly narrow down a problem by eliminating the potential of other conflicting plugins that might be blocking PEX or just general incompatibilities (and they do exist).

Start with the page http://wiki.bukkit.org/Setting_up_a_server, or check with your favorite search engine for further instructions.

## Debug mode
One of the best ways to troubleshoot a permissions problem with PEX is to turn on debug mode.  In your PEX config.yml, set the following two options:

* Under the superperms section, set debug: to true

* Under the main permissions section, set debug: to true

When these two options are set, PEX will display all permission node checks as they occur for all players, making it much easier to figure out why a user or group is told they don't have permissions.

When you are done, it is recommended to set the main debug line back to false, but leave the one for superperms turned on.  Don't worry about PEX spamming your console or log, the debug output will not appear with this setting until you run <code>pex toggle debug</code> or `pex user <user> toggle debug` for debug info for a single player.

See [[Plugin-Configuration]] for more on the PEX config.yml file

## PEX denies access to a node that is in the correct group
(Thanks to Sporadisk http://forums.bukkit.org/members/sporadisk.83171/ for pointing this one out)

**This glitch is now fixed in PermissionsEx 1.19+**

When checking for a permission node, PEX converts the permission request string to lowercase, resulting in this problem:
<pre>User Sporadisk checked for "multiverse.access.Kelewan", no permission found
Sporadisk's permissions:
   multiverse.access.Kelewan</pre>

This means that permission configs with uppercase characters that worked in other plugins, or in PEX versions prior to 1.16, are now unable to be matched.  The fix/workaround is to make all the nodes in your permissions settings lowercase.

## Some plugin developer says PEX breaks their plugin
While we can't guarantee no bugs will ever exist in PEX, the issue that's most likely happening is that you have given your user/group the * permission.

Giving users the * permission is not recommended at all. It causes many plugins to break because you're allowing permissions that weren't meant to be allowed with a wildcard.

An example of a plugin that will break when * is given is VanishNoPacket. You will be allowed the "vanish.silentjoin" permission implicitly which means you will always joined Vanished. This is most likely not the situation you intended.

**Instead of using the * wildcard, please try to use specific permissions when possible!**

If you must use a * node, you can negate the nodes by adding a dash at the beginning of the node name.  If you are using a file backend, make sure it comes before the * node, otherwise it will not be found by PEX.

However, if you aren't using the * permission anywhere, please ask on the forum.

## The Stargate plugin gives a rude warning when the server starts up!
This warning is because Stargate is trying to use the ancient Permissions 2.x/3.x player permissions. All modern permission handlers have dropped support for old Permissions bridges and therefore Stargate will be incompatible.

We recommend you try more up-to-date alternatives such as these:

* [Multiverse-Portals](http://dev.bukkit.org/server-mods/multiverse-portals/)

* [Transporter](http://dev.bukkit.org/server-mods/transporter/)

* [World Portal](http://dev.bukkit.org/server-mods/world-portal/)

* [Wormhole X-Treme](http://dev.bukkit.org/server-mods/wormhole_x-treme/)

* [Ancient Gates](http://dev.bukkit.org/server-mods/ancient-gates/)

## Common errors in the server log/console

> [INFO] Server permissions file permissions.yml is empty, ignoring it

* This is not a PEX error.  This is a message from bukkit stating that the permissions.yml _in the server directory, not the PEX directory_, is empty.  This is safe to ignore.

> ERROR: while scanning for the next token found character '\t' that cannot start any token in "<unicode string>", line 3, column 1: default: true ^

* This isn't a PEX error, this is a generic YAML error.  PEX uses the YAML file format for it's config file.  YAML is case sensitive ('A' is not the same as 'a') and tabs are **not allowed**.  This error, with the '\t', is saying that you have a tab in your config file.  PEX will unload itself with an error such as this.  Check your config files for tabs (http://yaml-online-parser.appspot.com/ is a great help for doing this).

> [SEVERE] java.lang.RuntimeException: Permissions manager is not accessable. Is the PermissionsEx plugin enabled?

* This is a somewhat generic error that has appear when PEX either unloads itself due to a file configuration problem or another permissions manager has loaded before PEX and has "blocked" PEX from dealing with permissions.  Check your server logs for errors regarding PEX or other permissions managers loading before PEX.

> [WARNING] Unexpected exception while parsing console command org.bukkit.command.CommandException: Unhandled exception executing command 'pex' in plugin PermissionsEx

* This error can appear when running a PEX command and your permissions file is missing a section, such as trying to set a ranking ladder group when you don't have any groups defined.  Make sure you have at least one group defined before doing anything else.