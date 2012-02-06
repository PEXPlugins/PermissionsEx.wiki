# Initial Configuration  

If you have successfully installed PEX you may want to know how to configure PEX.

First of all, some background info.

<ul>
<li>You don't have to edit anything if you don't want to use the [[ModifyWorld]] and/or SQL backend</li>
<li>If the previous argument matches your needs then skip right to the next section [[Commands]]</li>
<li>After server restart, configuration files will be automatically deployed by plugin.
Check <em>plugins/PermissionsEx/</em> directory.</li>
</ul>
</pre>

## Contents <a name="wiki-index"></a>
* <a href="#pex-configuration-file">Configuration File</a>
* <a href="#configuration-description">Configuration File Description Table</a>
* <a href="#backends">Backends</a>
    * <a href="#file-backend-configuration">File Backend Configuration</a>
    * <a href="#sql-backend-configuration">SQL Backend Configuration</a>
        * <a href="#mysql-backend-configuration">SQL Backend Configuration</a>
        * <a href="#sqlite-backend-configuration">SQLite Backend Configuration</a>


### PEX Configuration File <a name="pex-configuration-file"></a> <a href="#index">(top)</a>
All configuration options of PEX stored in **_config.yml_** file.  This is an example structure of a default config:
<pre>permissions:
    backends:
        file:
            file: permissions.yml
    backend: file
    superperms:
        enable-wildcards: true
        disable-unmatched: false
        enable: true
        debug: false
        compatibility-mode: false
    createUserRecords: false
    allowOps: false
    debug: false
    basedir: plugins\PermissionsEx
</pre>

### Configuration file description table <a name="configuration-description"></a> <a href="#index">(top)</a>
Unless specified, possible values are <code>true</code> or <code>false</code>.

**Adding any entries in the default config that are not already in there need to be in the proper format and indentation.**
<table width="100%">
<tr>
    <th width="40%">Node</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>permissions.backends</code></td>
    <td>The backends node holds all the information used in permissions.backend (see the 'SQL backend configuration' or File backend configuration' section)</td>
</tr>
<tr>
    <td><code>permissions.backend</code></td>
    <td>Current selected backend. Possible values: <code>file</code> or <code>sql</code></td>
</tr>
<tr>
    <td><code>permissions.backends.p2compat.directory</code></td>
    <td>Directory to look in for old Permissions files.  Used only when p2compat is enabled/installed during conversion.  See [[Migrate from Permissions]] for more details.</td>
</tr>
<tr>
    <td><code>permissions.superperms</code></td>
    <td>The superperms node holds the settings for the super permissions support</td>
</tr>
<tr>
    <td><code>permissions.superperms.enable</code></td>
    <td>Enable/disable SuperPermissions support</td>
</tr>
<tr>
    <td><code>permissions.superperms.strict-mode</code></td>
    <td>Enable/disable strict mode. This mean all permission checks would be done only by PEX. Underlaying SuperPerms permissions would be completely ignored.</td>
</tr>
<tr>
    <td><code>permissions.superperms.parent-nodes</code></td>
    <td>Enable/disable parent node emulation. This will allow to use parent nodes defined by plugins.</td>
</tr>
<tr>
    <td><code>permissions.createUserRecords</code></td>
    <td>Automatically adds users to the permissions settings if they are not already listed and assigns them to the default group.</td>
</tr>
<tr>
    <td><code>permissions.allowOps</code></td>
    <td>Gives all permissions to ops as defined in the ops.txt file in the minecraft server directory</td>
</tr>
<tr>
    <td><code>permissions.debug</code></td>
    <td>Enables or disables PEX permissions debug mode</td>
</tr>
<tr>
    <td><code>permissions.basedir</code></td>
    <td>Plugin's base directory. Better don't touch this option, unless you know what are you doing.</td>
</tr>
<tr>
    <td><code>permissions.modifyworld.enable</code></td>
    <td>Enable/disable [[ModifyWorld]] false means disabled, true means enabled</td>
</tr>
<tr>
    <td><code>permissions.modifyworld.itemRestrictions</code></td>
    <td>If permissions.modifyworld.enable is set to true you can enable itemRestrictions to restrict item usage for a user/group</td>
</tr>
<tr>
    <td><code>permissions.informplayers.modifyworld</code></td>
    <td>Inform the player about modifyworld restriction. So if user make denied action he would be informed about it.</td>
</tr>
<tr>
    <td><code>permissions.informplayers.changes</code></td>
    <td>This option toggle informing about changing user/group permissions and options. So if you, for example, add permission, or change user group, user would get message "Your permissions has been changed!".</td>
</tr>
</table>

## Backends <a name="backends"></a> <a href="#index">(top)</a>

PEX provides two backends: file or sql.  
File-backend is used by default.

You can switch the backend manually by using "_permissions.backend_" configuration node:  
<code>/pex backend file|sql</code> (see [[Commands]] for further details)

    backend: file
    or  
    backend: sql

### File backend configuration <a name="file-backend-configuration"></a> <a href="#index">(top)</a>
All permissions info is stored in the _**permissions.yml**_ file (filename is also adjustable - _permissions.backends.file.file_ param)

Here is an example permissions.yml:  

<pre>users:
        t3hk0d3:
            group: default
            permissions:
            - permissions.*
            worlds:
                world:
                    permissions:
                    - test.*
                    group:
                    - testers
                    prefix: '&5[YARR]&f'
    groups:
        default:
            default: true
            permissions:
            - -modifyworld.blocks.interact.23
            - modifyworld.*
        admins:
            inheritance:
            - default
            permissions:
            - example.permission
            - -punish.noobs
            options:
                test.test: '100500'
            worlds:
                nether:
                    permissions:
                    - nocheat.fly
                    prefix: '&7[ADMIN FROM HELL]'
        testers:
            inheritance:
            - admins
            options:
                test.test: '9000'
    worlds:
        nether:
            inheritance:
            - world</pre>

This file layout should be self-explanatory if you have ever used the old Permissions 2.x or 3.x plugins.

**PEX reads the file in a 'top to bottom' manner when checking if a user has the correct permission to do something.  Similar to a network firewall, once it finds a node that matches what it is looking for, it stops searching.**

So using the above sample config, if a player tried to open a dispenser (data value 23), the first match would be <code>-modifyworld.blocks.interact.23</code>, which would disallow access.

If the same player tried to open a chest (data value 54), the <code>modifyworld.*</code> would match and the player would be allowed.

However, if the two lines were reversed (<code>modifyworld.*</code> came **before** the <code>-modifyworld.blocks.interact.23</code>), the player would be allowed to open the dispenser as <code>modifyworld.*</code> is the first line to satisfy the permissions search PEX has done.

_**There can only be one default group set to true! All player names and group names are case-sensitive.**_

### SQL backend configuration <a name="sql-backend-configuration"></a> <a href="#index">(top)</a>

SQL backend configuration nodes are inside <code>permissions.backend.sql</code>
<table width="100%">
<tr>
    <th width="40%">Node</td>
    <th>Description</td>
</tr>
<tr>
    <td>driver</td><td>Database driver.  (It can also be driver class name)<br/>Possible values: <code>mysql</code>, <code>sqlite</code>, or <code>org.sqlite.JDBC</code>.<br/>Currently only <code>mysql</code> and <code>sqlite</code>  are fully supported or tested.</td>
</tr>
<tr>
    <td>uri</td>
    <td>Database connection string (the DSN) is very driver specific.  For example, MySQL would be like this: <code>mysql://&lt;hostname&gt;/&lt;database&gt;</code</td></tr>
<tr>
  <td>user</td><td>Database user name.  If database doesn't require a username you can just remove this option.</td>
</tr>
<tr>
  <td>password</td><td>Database password for specified user. If database doesn't require a username you can just remove this option.</td>
</tr>
</table>

#### MySQL <a name="mysql-backend-configuration"></a> <a href="#index">(top)</a>
SQL Backend configuration example using MySQL:

<pre>    permissions:
        basedir: plugins/PermissionsEx
        backend: sql
        backends:
            sql:
                driver: mysql
                uri: mysql://localhost/databasename
                user: username
                password: password</pre>

You may need to change the hostname, database name, database username and password.  In many cases, the hostname is "localhost" (assuming that the database server is on the same machine as the minecraft server.  Check with your server host or network/systems admin for confirmation).  

PEX will automatically create the database tables and initial groups and permissions on startup if they are not already present.

**Do not delete the initial data if you are not 100% sure of what you are doing.**

#### SQLite Backend Configuration <a name="sqlite-backend-configuration"></a> <a href="#index">(top)</a>
SQLite configuration is almost the same as mentioned in the SQL section, but there are a few differences:

You need to set "permissions.backends.sql.driver" to "sqlite"  
and "permissions.backends.sql.uri" to something like "sqlite:databasename".  

<pre>    permissions:
        basedir: plugins/PermissionsEx
        backend: sql
        backends:
            sql:
                driver: sqlite
                uri: sqlite:databasename
                user: username
                password: password</pre>

After server restart/reload in your minecraft server directory (or where your CraftBukkit jar is located), a file named "_\<databasename\>.db_" will be created. **Do not remove this file accidentally, it is the database file.**

#### SQL Aliases ####
Example:
<pre>    permissions:
        basedir: plugins/PermissionsEx
        backend: sql
        backends:
            sql:
                driver: mysql
                uri: mysql://localhost/databasename
                user: username
                password: password
                aliases:
                    table_name: new_table_name
                    field_name: new_field_name</pre>

In short: PEX would use "new_table_name" instead of "table_name" in queries. Same for fields.

<table width="100%"><tr><td>Previous: [[Installation]], Next: [[Basic Permissions Setup]]</td></tr></table>