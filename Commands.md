<pre>
PEX provides a rich command system, which gives you the ability to control almost every aspect of PEX.
Also Help plugin support is implemented. Just type /help PermissionsEx.

Please note all commands you use like "user &lt;user&gt; prefix [newprefix]" [newprefix] value has to be covered
in double quotes if you intend to use spaces.</code>

* Arguments surrounded with &lt;&gt; are required
* Arguments surrounded with [] are optional
</pre>
<h3><a name="index">Index</a></h3>
* <a href="#utility-commands">Utility commands</a>
* <a href="#user-commands">User commands</a>
* <a href="#users-permission-management">User's permission management</a>
* <a href="#users-group-management">User's group management</a>
* <a href="#group-commands">Group commands</a>
* <a href="#groups-user-management">Group's user management</a>

<h3><hr /></h3>
<h3><a name="utility-commands">Utility commands</a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="30%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>pex</code></td>
    <td><code>permission.manage</code></td>
    <td><code>Display help</code></td>
</tr>
<tr>
    <td><code>pex reload</code></td>
    <td><code>permission.manage.reload</code></td>
    <td><code>Reload pex environment</code></td>
</tr>
<tr>
    <td><code>pex config &lt;node&gt; [value]</code></td>
    <td><code>permission.manage.config</code></td>
    <td><code>Print &lt;node&gt; value from plugin configuration. Specify [value] to set new value</code></td>
</tr>
<tr>
    <td><code>pex backend</code></td>
    <td><code>permission.manage.backend</code></td>
    <td><code>Print currently used backend</code></td>
</tr>
<tr>
    <td><code>pex backend &lt;backend&gt;</code></td>
    <td><code>permission.manage.reload</code></td>
    <td><code>Change permission backend on the fly (Use with caution!)</code></td>
</tr>
<tr>
    <td><code>pex hierarchy</code></td>
    <td><code>permission.manage.users</code></td>
    <td><code>Print complete user/group hierarchy</code></td>
</tr>
<tr>
    <td><code>pex dump &lt;backend&gt; &lt;filename&gt;</code></td>
    <td><code>permission.manage.dump</code></td>
    <td><code>Dump users/groups to selected <backend> format</code></td>
</tr>
</table>
  
<h3><hr /></h3>
<h3><a name="user-commands">User commands</a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="30%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>pex users list</code></td>
    <td><code>permission.manage.users</code></td>
    <td><code>List all registered users</code></td>
</tr>
<tr>
    <td><code>pex users</code></td>
    <td><code>permission.manage.users</code></td>
    <td><code>List all registered users (users list alias)</code></td>
</tr>
<tr>
    <td><code>pex user</code></td>
    <td><code>permission.manage.users</code></td>
    <td><code>List all registered users (users alias)</code></td>
</tr>
</table>

<h3><a name="users-permission-management">User's permission management</a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="35%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt;</code></td>
    <td><code>permission.manage.users.permissions</code></td>
    <td><code>List &lt;user&gt; permissions (user &lt;user&gt; list alias)</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; list [world]</code></td>
    <td><code>permission.manage.users.permissions</code></td>
    <td><code>List &lt;user&gt; permissions. Specify [world] to list users permission in world</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; prefix [newprefix]</code></td>
    <td><code>permission.manage.users</code></td>
    <td><code>Get or set &lt;user&gt; prefix</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; suffix [newsuffix]</code></td>
    <td><code>permission.manage.users</code></td>
    <td><code>Get or set &lt;user&gt; suffix</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; delete</code></td>
    <td><code>permission.manage.users</code></td>
    <td><code>Remove a &lt;user&gt; from pex</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; add &lt;permission&gt; [world]</code></td>
    <td><code>permission.manage.users.permissions</code></td>
    <td><code>Add permission to &lt;user&gt;. Specify [world] to grant/deny permission only in [world]</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; set &lt;option&gt; &lt;value&gt; [world]</code></td>
    <td><code>permission.manage.users.permissions</code></td>
    <td><code>Set &lt;option&gt; to &lt;value&gt;. Set value to "" (two double-quotes) if you want to remove the &lt;option&gt;. Specify [world] to set &lt;option&gt; only in [world]</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; remove &lt;permission&gt; [world]</code></td>
    <td><code>permission.manage.users.permissions</code></td>
    <td><code>Remove permission from user. Specify [world] to remove permission only from [world]</code></td>
</tr>
</table>

<h3><a name="users-group-management">User's group management</a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="35%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; group list</code></td>
    <td><code>permission.manage.users.membership</code></td>
    <td><code>List all groups the &lt;user&gt; is currently in</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; group add &lt;group&gt;</code></td>
    <td><code>permission.manage.users.membership</code></td>
    <td><code>Add &lt;user&gt; to &lt;group&gt;</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; group set &lt;group&gt;</code></td>
    <td><code>permission.manage.users.membership</code></td>
    <td><code>Set &lt;user&gt; group to &lt;group&gt;. Note: This can be used to set user's membership only to &lt;group&gt;</code></td>
</tr>
<tr>
    <td><code>pex user &lt;user&gt; group remove &lt;group&gt;</code></td>
    <td><code>permission.manage.users.membership</code></td>
    <td><code>Remove &lt;user&gt; from &lt;group&gt;</code></td>
</tr>
</table>
  
<h3><hr /></h3>
<h3><a name="group-commands">Group commands</a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="35%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>pex group list</code></td>
    <td><code>permission.manage.groups</code></td>
    <td><code>List all registered groups</code></td>
</tr>
<tr>
    <td><code>pex groups</code></td>
    <td><code>permission.manage.groups</code></td>
    <td><code>List all registered groups (group list alias)</code></td>
</tr>
<tr>
    <td><code>pex group</code></td>
    <td><code>permission.manage.groups</code></td>
    <td><code>List all registered groups (group list alias)</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; prefix [newprefix]</code></td>
    <td><code>permission.manage.groups</code></td>
    <td><code>Get or set &lt;group&gt; prefix</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; suffix [newsuffix]</code></td>
    <td><code>permission.manage.groups</code></td>
    <td><code>Get or set &lt;group&gt; suffix</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; create [parents]</code></td>
    <td><code>permission.manage.groups.create</code></td>
    <td><code>Create &lt;group&gt;. Specify [parents] to set inheriting groups</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; delete</code></td>
    <td><code>permission.manage.groups.remove</code></td>
    <td><code>Removes &lt;group&gt;</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; parents list</code></td>
    <td><code>permission.manage.groups.inheritance</code></td>
    <td><code>List parents for &lt;group&gt;</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; parents set &lt;parents&gt;</code></td>
    <td><code>permission.manage.groups.inheritance</code></td>
    <td><code>Set parents for &lt;group&gt; (single or comma-separated list)</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt;</code></td>
    <td><code>permission.manage.groups.permissions</code></td>
    <td><code>List all &lt;group&gt; permissions (group &lt;group&gt; list alias)</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; list [world]</code></td>
    <td><code>permission.manage.groups.permissions</code></td>
    <td><code>List all &lt;group&gt; permissions. Specify [world] to list group's permissions for [world]</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; add &lt;permission&gt; [world]</code></td>
    <td><code>permission.manage.groups.permissions</code></td>
    <td><code>Add permission to &lt;group&gt;</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; set &lt;option&gt; &lt;value&gt; [world]</code></td>
    <td><code>permission.manage.groups.permissions</code></td>
    <td><code>Set &lt;option&gt; &lt;value&gt; for &lt;group&gt;. Specify [world] if the option should be set only in [world]</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; remove &lt;permission&gt; [world]</code></td>
    <td><code>permission.manage.groups.permissions</code></td>
    <td><code>Remove permission from &lt;group&gt;. Specify [world] if this permission should be removed only in [world]</code></td>
</tr>
</table>

<h3><a name="groups-user-management">Group's user management</a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="35%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; users</code></td>
    <td><code>permission.manage.groups.memebership</code></td>
    <td><code>List all users in &lt;group&gt;</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; user add &lt;user&gt;</code></td>
    <td><code>permission.manage.groups.memebership</code></td>
    <td><code>Add &lt;user&gt; to &lt;group&gt; (single or comma-separated list)</code></td>
</tr>
<tr>
    <td><code>pex group &lt;group&gt; user remove &lt;user&gt;</code></td>
    <td><code>permission.manage.groups.memebership</code></td>
    <td><code>Remove &lt;user&gt; from &lt;group&gt; (single or comma-separated list)</code></td>
</tr>
</table>