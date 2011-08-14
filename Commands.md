<pre>
PEX provides a rich command system, which gives you the ability to control almost every aspect of PEX.
Also Help plugin support is implemented. Just type /help PermissionsEx.

Please note all commands you use like "user &lt;user&gt; prefix [newprefix]" [newprefix] value has to be covered
in double quotes if you intend to use spaces.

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
    <th width="35%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex</td>
    <td>permissions.manage</td>
    <td>Display help</td>
</tr>
<tr>
    <td>pex reload</td>
    <td>permissions.manage.reload</td>
    <td>Reload pex environment</td>
</tr>
<tr>
    <td>pex config &lt;node&gt; [value]</td>
    <td>permissions.manage.config</td>
    <td>Print &lt;node&gt; value from plugin configuration. Specify [value] to set new value</td>
</tr>
<tr>
    <td>pex backend</td>
    <td>permissions.manage.backend</td>
    <td>Print currently used backend</td>
</tr>
<tr>
    <td>pex backend &lt;backend&gt;</td>
    <td>permissions.manage.backend</td>
    <td>Change permission backend on the fly (Use with caution! Note: this will only swap backend on-the-fly without saving to config or converting anything. This is for testing only.)</td>
</tr>
<tr>
    <td>pex hierarchy</td>
    <td>permissions.manage.users</td>
    <td>Print complete user/group hierarchy</td>
</tr>
<tr>
    <td>pex dump &lt;backend&gt; &lt;filename&gt;</td>
    <td>permissions.manage.dump</td>
    <td>Dump users/groups to selected <backend> format</td>
</tr>
<tr>
    <td>pex toggle debug</td>
    <td>permissions.manage</td>
    <td>Enable/disable debug mode (Caution: This will produce many log entries in your server.log file. Use this only for debugging!)</td>
</tr>
</table>
  
## World Inheritance Management <a name="wiki-world-management"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex worlds</td>
    <td>permissions.manage.worlds</td>
    <td>Print server worlds</td>
</tr>
<tr>
    <td>pex world &lt;world&gt;</td>
    <td>permissions.manage.worlds</td>
    <td>Print &lt;world&gt; inheritance info</td>
</tr>
<tr>
    <td>pex world &lt;world&gt; inherit &lt;parentWorlds&gt;</td>
    <td>permissions.manage.worlds.inheritance</td>
    <td>Set parent worlds for &lt;world&gt;. &lt;parentWorlds&gt; can be just one world, or comma-separated list of worlds.</td>
</tr>
</table>

## User commands <a name="wiki-user-commands"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex users list</td>
    <td>permissions.manage.users</td>
    <td>List all registered users</td>
</tr>
<tr>
    <td>pex users</td>
    <td>permissions.manage.users</td>
    <td>List all registered users (users list alias)</td>
</tr>
<tr>
    <td>pex user</td>
    <td>permissions.manage.users</td>
    <td>List all registered users (users alias)</td>
</tr>
</table>

## User's permission management <a name="wiki-users-permission-management"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex user &lt;user&gt;</td>
    <td>permissions.manage.users.permissions</td>
    <td>List &lt;user&gt; permissions (user &lt;user&gt; list alias)</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; list [world]</td>
    <td>permissions.manage.users.permissions</td>
    <td>List &lt;user&gt; permissions. Specify [world] to list users permission in world</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; prefix [newprefix]</td>
    <td>permissions.manage.users</td>
    <td>Get or set &lt;user&gt; prefix</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; suffix [newsuffix]</td>
    <td>permissions.manage.users</td>
    <td>Get or set &lt;user&gt; suffix</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; delete</td>
    <td>permissions.manage.users</td>
    <td>Remove the &lt;user&gt; from pex</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; add &lt;permission&gt; [world]</td>
    <td>permissions.manage.users.permissions</td>
    <td>Add permission to &lt;user&gt;. Specify [world] to grant/deny permission only in [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; remove &lt;permission&gt; [world]</td>
    <td>permissions.manage.users.permissions</td>
    <td>Remove permission from user. Specify [world] to remove permission only from [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; timed add &lt;permission&gt; [lifetime] [world]</td>
    <td>permissions.manage.users.permissions.timed</td>
    <td>Add timed <permissions> to <user> with [lifetime] in [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; timed remove &lt;permission&gt; [lifetime] [world]</td>
    <td>permissions.manage.users.permissions.timed</td>
    <td>Remove timed <permissions> from <user> in [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; set &lt;option&gt; &lt;value&gt; [world]</td>
    <td>permissions.manage.users.permissions</td>
    <td>Set &lt;option&gt; to &lt;value&gt;. Set value to "" (two double-quotes) if you want to remove the &lt;option&gt;. Specify [world] to set &lt;option&gt; only in [world]</td>
</tr>
</table>

## User's group management <a name="wiki-users-group-management"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group list</td>
    <td>permissions.manage.membership</td>
    <td>List all groups the &lt;user&gt; is currently in</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group add &lt;group&gt;</td>
    <td>permissions.manage.membership</td>
    <td>Add &lt;user&gt; to &lt;group&gt;</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group set &lt;group&gt;</td>
    <td>permissions.manage.membership</td>
    <td>Set &lt;user&gt; group to &lt;group&gt;. Note: This can be used to set user's membership only to &lt;group&gt;</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group remove &lt;group&gt;</td>
    <td>permissions.manage.membership</td>
    <td>Remove &lt;user&gt; from &lt;group&gt;</td>
</tr>
</table>

## Default groups management <a name="wiki-default-groups-commands"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex default group [world]</td>
    <td>permissions.manage.groups.inheritance</td>
    <td>Print default group for specified world</td>
</tr>
<tr>
    <td>pex set default group &lt;group&gt; [world]</td>
    <td>permissions.manage.groups.inheritance</td>
    <td>Set default group for specified world</td>
</tr>
</table>

## Group commands <a name="wiki-group-commands"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex groups list</td>
    <td>permissions.manage.groups</td>
    <td>List all registered groups</td>
</tr>
<tr>
    <td>pex groups</td>
    <td>permissions.manage.groups</td>
    <td>List all registered groups (groups list alias)</td>
</tr>
<tr>
    <td>pex group</td>
    <td>permissions.manage.groups</td>
    <td>List all registered groups (groups list alias)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; prefix [newprefix]</td>
    <td>permissions.manage.groups</td>
    <td>Get or set &lt;group&gt; prefix</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; suffix [newsuffix]</td>
    <td>permissions.manage.groups</td>
    <td>Get or set &lt;group&gt; suffix</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; create [parents]</td>
    <td>permissions.manage.groups.create</td>
    <td>Create &lt;group&gt;. Specify [parents] to set inheriting groups</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; delete</td>
    <td>permissions.manage.groups.remove</td>
    <td>Remove &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; parents list</td>
    <td>permissions.manage.groups.inheritance</td>
    <td>List parents for &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; parents set &lt;parents&gt;</td>
    <td>permissions.manage.groups.inheritance</td>
    <td>Set parent(s) for &lt;group&gt; (single or comma-separated list)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt;</td>
    <td>permissions.manage.groups.permissions</td>
    <td>List all &lt;group&gt; permissions (group &lt;group&gt; list alias)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; list [world]</td>
    <td>permissions.manage.groups.permissions</td>
    <td>List all &lt;group&gt; permissions. Specify [world] to list group's permissions for [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; add &lt;permission&gt; [world]</td>
    <td>permissions.manage.groups.permissions</td>
    <td>Add permission to &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; remove &lt;permission&gt; [world]</td>
    <td>permissions.manage.groups.permissions</td>
    <td>Remove permission from &lt;group&gt;. Specify [world] if this permission should be removed only in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; timed add &lt;permission&gt; [lifetime] [world]</td>
    <td>permissions.manage.groups.permissions.timed</td>
    <td>Add timed &lt;permission&gt; to &lt;group&gt; with [lifetime] in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; timed remove &lt;permission&gt; [world]</td>
    <td>permissions.manage.groups.permissions.timed</td>
    <td>Remove timed &lt;permission&gt; for &lt;group&gt; in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; set &lt;option&gt; &lt;value&gt; [world]</td>
    <td>permissions.manage.groups.permissions</td>
    <td>Set &lt;option&gt; &lt;value&gt; for &lt;group&gt;. Specify [world] if the option should be set only in [world]</td>
</tr>
</table>

## Group's user management <a name="wiki-groups-user-management"></a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; users</td>
    <td>permissions.manage.memebership</td>
    <td>List all users in &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; user add &lt;user&gt;</td>
    <td>permissions.manage.memebership</td>
    <td>Add &lt;user&gt; to &lt;group&gt; (single or comma-separated list)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; user remove &lt;user&gt;</td>
    <td>permissions.manage.memebership</td>
    <td>Remove &lt;user&gt; from &lt;group&gt; (single or comma-separated list)</td>
</tr>
<tr>
    <td>pex promote &lt;user&gt; [ladder]</td>
    <td>permissions.user.promote.&lt;ladder&gt;</td>
    <td>Promote &lt;user&gt; on [ladder]. If [ladder] is not specified <code>default</code> would be used.</td>
</tr>
<tr>
    <td>pex demote &lt;user&gt; [ladder]</td>
    <td>permissions.user.demote.&lt;ladder&gt;</td>
    <td>Promote &lt;user&gt; on [ladder]. If [ladder] is not specified <code>default</code> would be used.</td>
</tr>
</table>

<table width="100%"><tr><td>Previous: [[Migrate from Permissions]], Next: [[Ranks (Promotion and Demotion)]]</td></tr></table>