PEX provides a rich command system, which gives you the ability to control almost every aspect of PEX from either the server console or in game.

Help plugin support is also implemented (if installed, of course). Just type /help PermissionsEx.

**Please note that with commands like "user &lt;user&gt; prefix [newprefix]", the [newprefix] value has to be enclosed **
**in double quotes if you intend to use spaces.**

* Arguments surrounded with &lt;&gt; are required
* Arguments surrounded with [] are optional
</pre>

## Contents <a name="wiki-index"></a>

* <a href="#utility-commands">Utility commands</a>
* <a href="#world-management">World-inheritance management</a>
* <a href="#user-commands">User commands</a>
* <a href="#users-permission-management">User's permission management</a>
* <a href="#users-group-management">User's group management</a>
* <a href="#default-groups-commands">Default groups management</a>
* <a href="#group-commands">Group commands</a>
* <a href="#groups-user-management">Group's user management</a>

## Utility commands <a name="wiki-utility-commands"></a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="50%">Command</th>
    <th width="50%">Permission</th>
</tr>
<tr>
    <td>pex</td>
    <td>permissions.manage</td>
</tr>
<tr>
    <td colspan="2">Display help</td>
</tr>
<tr>
    <td>pex toggle debug</td>
    <td>permissions.manage</td>
</tr>
<tr>
    <td colspan="2">Enable/disable debug mode (Caution: This will produce <b>a lot</b> of entries in your server.log file.  Use this only for debugging!)</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; toggle debug</td>
    <td>permissions.manage.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">Enable/disable debug mode on a specific user (Caution: This only enables logging for a single user, but can still generate lots of entries in your server.log file)</td>
</tr>
<tr>
     <td>pex user &lt;user&gt; check &lt;permission&gt;</td>
     <td>permissions.manage.&lt;user&gt;</td>
</tr>
<tr>
     <td colspan="2">Checks 1 specific permission against 1 specific user</td>
</tr>
<tr>
    <td>pex reload</td>
    <td>permissions.manage.reload</td>
</tr>
<tr>
    <td colspan="2">Reload the pex environment</td>
</tr>
<tr>
    <td>pex config &lt;node&gt; [value]</td>
    <td>permissions.manage.config</td>
</tr>
<tr>
    <td colspan="2">Print &lt;node&gt; value from plugin configuration. Specify [value] to set a new value</td>
</tr>
<tr>
    <td>pex backend</td>
    <td>permissions.manage.backend</td>
</tr>
<tr>
    <td colspan="2">Print the currently used backend</td>
</tr>
<tr>
    <td>pex backend &lt;backend&gt;</td>
    <td>permissions.manage.backend</td>
</tr>
<tr>
    <td colspan="2">Change the permissions backend on-the-fly (Use with caution!)  Note that this will only change the backend on-the-fly, it will not save the change in the config file, nor will it convert anything. This is for testing only.)</td>
</tr>
<tr>
    <td>pex hierarchy</td>
    <td>permissions.manage.users</td>
</tr>
<tr>
    <td colspan="2">Print the complete user/group hierarchy</td>
</tr>
<tr>
    <td>pex dump &lt;backend&gt; &lt;filename&gt;</td>
    <td>permissions.manage.dump</td>
</tr>
<tr>
    <td colspan="2">Dump the users/groups list to the selected <backend> format</td>
</tr>
</table>
  
## World Inheritance Management <a name="wiki-world-management"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="50%">Command</th>
    <th width="50%">Permission</th>
</tr>
<tr>
    <td width="50%">pex worlds</td>
    <td>permissions.manage.worlds</td>
</tr>
<tr>
    <td colspan="2">Print the worlds PEX and the server know of</td>
</tr>
<tr>
    <td>pex world &lt;world&gt;</td>
    <td>permissions.manage.worlds</td>
</tr>
<tr>
    <td colspan="2">Print the &lt;world&gt; inheritance info</td>
</tr>
<tr>
    <td>pex world &lt;world&gt; inherit &lt;parentWorlds&gt;</td>
    <td>permissions.manage.worlds.inheritance</td>
</tr>
<tr>
    <td colspan="2">Set the parent worlds for &lt;world&gt;. &lt;parentWorlds&gt; can be just one world, or a comma-separated list of worlds.</td>
</tr>
</table>

## User commands <a name="wiki-user-commands"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="50%">Command</th>
    <th width="50%">Permission</th>
</tr>
<tr>
    <td width="50%">pex users list</td>
    <td>permissions.manage.users</td>
</tr>
<tr>
    <td colspan="2">List all users defined in the permissions file</td>
</tr>
<tr>
    <td>pex users</td>
    <td>permissions.manage.users</td>
</tr>
<tr>
    <td colspan="2">List all users defined in the permissions file (alias to <code>users list</code>)</td>
</tr>
<tr>
    <td>pex user</td>
    <td>permissions.manage.users</td>
</tr>
<tr>
    <td colspan="2">List all users defined in the permissions file (alias to <code>users</code>)</td>
</tr>
</table>

## User's permission management <a name="wiki-users-permission-management"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="50%">Command</th>
    <th width="50%">Permission</th>
</tr>
<tr>
    <td width="50%">pex user</td>
    <td>permissions.manage.users</td>
</tr>
<tr>
    <td colspan="2">List the registered users</td>
</tr>
<tr>
    <td>pex user &lt;user&gt;</td>
    <td>permissions.manage.users.permissions.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">List the permissions for &lt;user&gt;  (alias  to <code>user &lt;user&gt; list</code>)</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; prefix [newprefix]</td>
    <td>permissions.manage.users.prefix.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">Get or set the prefix for &lt;user&gt;</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; suffix [newsuffix]</td>
    <td>permissions.manage.users.suffix.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">Get or set the suffix for &lt;user&gt;</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; delete</td>
    <td>permissions.manage.users.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">Remove &lt;user&gt; from the permissions file</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; list [world]</td>
    <td>permissions.manage.users.permissions.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">List the permissions for &lt;user&gt; .  Shows the permissions assigned to the user directly as well as those assigned via the group the user is a member of.<br>
Specify [world] to list the users permission for a single world</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; add &lt;permission&gt; [world]</td>
    <td>permissions.manage.users.permissions.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">Add &lt;permission&gt; to &lt;user&gt;. Specify [world] to grant/deny permission only in [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; remove &lt;permission&gt; [world]</td>
    <td>permissions.manage.users.permissions.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">Remove &lt;permission&gt; from &lt;user&gt;. Specify [world] to remove permission only from [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; timed add &lt;permission&gt; &lt;lifetime in seconds&gt; [world]</td>
    <td>permissions.manage.users.permissions.timed.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">Add timed &lt;permission&gt; to &lt;user&gt; for &lt;lifetime in seconds&gt; in [world] <code></td>
</tr>
<tr>
    <td>pex user &lt;user&gt; timed remove &lt;permission&gt; &lt;lifetime in seconds&gt; [world]</td>
    <td>permissions.manage.users.permissions.timed.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">Remove timed &lt;permission&gt; from &lt;user&gt; for &lt;lifetime in seconds&gt; in [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; set &lt;option&gt; &lt;value&gt; [world]</td>
    <td>permissions.manage.users.permissions.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">Set &lt;option&gt; to &lt;value&gt;. Set value to "" (two double-quotes) if you want to remove the &lt;option&gt;. Specify [world] to set &lt;option&gt; only in [world]</td>
</tr>
</table>

## User's group management <a name="wiki-users-group-management"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="50%">Command</th>
    <th width="50%">Permission</th>
</tr>
<tr>
    <td width="50%">pex user &lt;user&gt; group list</td>
    <td>permissions.manage.membership.&lt;user&gt;</td>
</tr>
<tr>
    <td colspan="2">List all groups the &lt;user&gt; is currently in</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group add &lt;group&gt; [world] [lifetime]</td>
    <td>permissions.manage.membership.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Add &lt;user&gt; to &lt;group&gt;. Optional param <code>lifetime</code> (in seconds) is used to make timed membership.</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group set &lt;group&gt; [world]</td>
    <td>permissions.manage.membership.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Set &lt;user&gt; group to &lt;group&gt;.  Note that this command removes the user from any other groups they are a member of.</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group remove &lt;group&gt; [world]</td>
    <td>permissions.manage.membership.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Remove &lt;user&gt; from &lt;group&gt;</td>
</tr>
</table>

## Default groups management <a name="wiki-default-groups-commands"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="50%">Command</th>
    <th width="50%">Permission</th>
</tr>
<tr>
    <td width="50%">pex default group [world]</td>
    <td>permissions.manage.groups.inheritance</td>
</tr>
<tr>
    <td colspan="2">Print the default group for specified world.  If [world] is not specified, it will apply to the global config.</td>
</tr>
<tr>
    <td>pex set default group &lt;group&gt; [world]</td>
    <td>permissions.manage.groups.inheritance</td>
</tr>
<tr>
    <td colspan="2">Set the default group for specified world.  If [world] is not specified, it will apply to the global config.</td>
</tr>
</table>

## Group commands <a name="wiki-group-commands"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="50%">Command</th>
    <th width="50%">Permission</th>
</tr>
<tr>
    <td width="50%">pex group</td>
    <td>permissions.manage.groups.list</td>
</tr>
<tr>
    <td colspan="2">List all registered groups (alias to <code>groups list</code>)</td>
</tr>
<tr>
    <td>pex groups</td>
    <td>permissions.manage.groups.list</td>
</tr>
<tr>
    <td colspan="2">List all registered groups (alias to <code>groups list</code>)</td>
</tr>
<tr>
    <td>pex groups list</td>
    <td>permissions.manage.groups.list</td>
</tr>
<tr>
    <td colspan="2">List all registered groups</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; prefix [newprefix]</td>
    <td>permissions.manage.groups.prefix.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Get or set the prefix for &lt;group&gt; </td>
</tr>
<tr>
    <td>pex group &lt;group&gt; suffix [newsuffix]</td>
    <td>permissions.manage.groups.suffix.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Get or set the suffix for &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; create [parents]</td>
    <td>permissions.manage.groups.create.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Create &lt;group&gt;. Specify [parents] to set the groups it inherits from</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; delete</td>
    <td>permissions.manage.groups.remove.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Remove &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; parents list</td>
    <td>permissions.manage.groups.inheritance.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">List the parents for &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; parents set &lt;parents&gt;</td>
    <td>permissions.manage.groups.inheritance.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Set the parent(s) for &lt;group&gt; (single or comma-separated list)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt;</td>
    <td>permissions.manage.groups.permissions.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">List all &lt;group&gt; permissions (alias to <code>group &lt;group&gt; list</code>)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; list [world]</td>
    <td>permissions.manage.groups.permissions.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">List all permissions for &lt;group&gt;. Specify [world] to list the group's permissions for [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; add &lt;permission&gt; [world]</td>
    <td>permissions.manage.groups.permissions.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Add &lt;permission&gt; to &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; remove &lt;permission&gt; [world]</td>
    <td>permissions.manage.groups.permissions.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Remove &lt;permission&gt; from &lt;group&gt;. Specify [world] if this permission should be removed only in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; timed add &lt;permission&gt; [lifetime] [world]</td>
    <td>permissions.manage.groups.permissions.timed.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Add timed &lt;permission&gt; to &lt;group&gt; with [lifetime] in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; timed remove &lt;permission&gt; [world]</td>
    <td>permissions.manage.groups.permissions.timed.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Remove timed &lt;permission&gt; for &lt;group&gt; in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; set &lt;option&gt; &lt;value&gt; [world]</td>
    <td>permissions.manage.groups.permissions.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Set &lt;option&gt; &lt;value&gt; for &lt;group&gt;. Set value to "" (two double-quotes) if you want to remove the &lt;option&gt;. Specify [world] if the option should be set only in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; weight [value]</td>
    <td>permissions.manage.groups.weight.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Set group weight for specified group or print group weight if no [weight] specified. Less weighted groups are always on top of inheritance list, even if they wasn't inherited directly (ex: inherited by parents of parents of player group). By default group weight is 0.</td>
</tr>
</table>

## Group's user management <a name="wiki-groups-user-management"></a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="50%">Command</th>
    <th width="50%">Permission</th>
</tr>
<tr>
    <td width="50%">pex group &lt;group&gt; users</td>
    <td>permissions.manage.memebership.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">List all users in &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; user add &lt;user&gt;</td>
    <td>permissions.manage.memebership.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Add &lt;user&gt; to &lt;group&gt; (single or comma-separated list)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; user remove &lt;user&gt;</td>
    <td>permissions.manage.memebership.&lt;group&gt;</td>
</tr>
<tr>
    <td colspan="2">Remove &lt;user&gt; from &lt;group&gt; (single or comma-separated list)</td>
</tr>
<tr>
    <td>pex promote &lt;user&gt; &lt;ladder&gt;</td>
    <td colspan="2">permissions.user.promote.&lt;ladder&gt;</td>
</tr>
<tr>
    <td colspan="2">Promote &lt;user&gt; on &lt;ladder&gt;. If &lt;ladder&gt; is not specified, the default ladder (named default) will be used.</td>
</tr>
<tr>
    <td>pex demote &lt;user&gt; &lt;ladder&gt; </td>
    <td>permissions.user.demote.&lt;ladder&gt;</td>
</tr>
<tr>
    <td colspan="2">Promote &lt;user&gt; on &lt;ladder&gt;. If &lt;ladder&gt; is not specified, the default ladder (named default) will be used.</td>
</tr>
</table>

<table width="100%"><tr><td>Previous: [[Migrate from Permissions]], Next: [[Ranks (Promotion and Demotion)]]</td></tr></table>