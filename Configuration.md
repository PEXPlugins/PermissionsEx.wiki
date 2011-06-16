# Initial Configuration  
<pre>
If you have successfully installed PEX you may want to know how to configure PEX.
Well, step by step first of all some background info.
<ul>
<li>You dont have to edit anything if you dont want to use the [[ModifyWorld-Feature]] and sql backend</li>
<li>If the previous argument matches your needs then skip right to the next section [[Commands]]</li>
<li>After server restart configuration files would be automatically deployed by plugin.
Check <em>plugins/PermissionsEx/</em> directory.</li>
</ul>
</pre>

### Configuration file
All configuration options of PEX stored in **_config.yml_** file, example structure:

    permissions:
        basedir: plugins/PermissionsEx
        backend: file
        backends:
            file:
                file: permissions.yml
        modifyworld:
            enable: true
            itemRestrictions: false
        informplayers:
            modifyworld: true
            changes: true

### Configuration file description table
<table width="100%">
<tr>
    <th width="40%">NodeName</td>
    <th width="30%">default</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>permissions.basedir</code></td>
    <td><code>plugins/PermissionsEx</code></td>
    <td><code>Plugin's base directory</code></td>
</tr>
<tr>
    <td><code>permissions.backend</code></td>
    <td><code>file</code></td>
    <td><code>current selected backend. Values ( file | sql )</code></td>
</tr>
<tr>
    <td><code>permissions.backends</code></td>
    <td><code>file.file = permissions.yml</code></td>
    <td><code>The backends node helds all information used in permissions.backend (see sql or file backend section)</code></td>
</tr>
<tr>
    <td><code>permissions.modifyworld.enable</code></td>
    <td><code>false</code></td>
    <td><code>Enable/disable the [[ModifyWorld Feature]] false means disabled, true means enabled</code></td>
</tr>
<tr>
    <td><code>permissions.modifyworld.itemRestrictions</code></td>
    <td><code>false</code></td>
    <td><code>If permissions.modifyworld.enable is set to true you can enable itemRestrictions to restrict item usage for a user/group</code></td>
</tr>
<tr>
    <td><code>permissions.informplayers.modifyworld</code></td>
    <td><code>false</code></td>
    <td><code>Inform the player about modifyworld restriction.</code></td>
</tr>
<tr>
    <td><code>permissions.informplayers.changes</code></td>
    <td><code>false</code></td>
    <td><code>If a permission of a user/group has changed inform the affected players</code></td>
</tr>
</table>

## Backends

PEX provides two backends: file or sql.  
File-backend is used by default.

You can switch the backend by hand using "_permissions.backend_" configuration node:  
_Recommended_: use /pex backend file|sql (see [[Commands]] for further details)

    backend: file
    or  
    backend: sql

### File backend configuration
All permissions info are stored in the _**permissions.yml**_ file (filename is also adjustable - _permissions.backends.file.file_ param)

Here is an example:  

    users:
        t3hk0d3:
            group: default
            permissions:
            - permissions.*
            worlds:
                world:
                    permissions:
                    - test.*
    groups:
        default:
            default: true
            permissions:
            - modifyworld.*
        admins:
            inheritance:
            - default
            permissions:
            - example.permission
            - -punish.noobs
            options:
                test.test: '100500'
        testers:
            inheritance:
            - admins
            options:
                test.test: '9000'

This file layout should be self-explanatory. Furthermore you dont have to worry about it as you dont need to edit it by hand normally. (Only if you want to change the Default's group name.)

Hint: there can only be one default group set to true! All playerName's or GroupName's are case-sensitive.

### SQL backend configuration

#### MySQL
SQL Backend configuration example using MySQL:

    permissions:
        basedir: plugins\PermissionsEx
        backend: sql
        backends:
            sql:
                driver: mysql
                uri: mysql://localhost/databasename
                user: username
                password: password

You need is to change host, database name, database user and password. In most cases host is "localhost".  

PEX will automatically deploy database tables and initial groups and permissions on startup.

**Do not delete initial data if you are not 100% sure what you are doing.**

#### SQLite
SQLite configuration is practically the same as mentioned in the SQL section, but there a small difference.

You need to set "permissions.backends.sql.driver" to "sqlite"  
and "permissions.backends.sql.uri" to something like "sqlite:databasename".  

    permissions:
        basedir: plugins\PermissionsEx
        backend: sql
        backends:
            sql:
                driver: sqlite
                uri: sqlite:databasename
                user: username
                password: password

After server restart/reload in your minecraft server directory (or where your CraftBukkit jar is located) a file named "_\<databasename\>.db_" will be created. **Do not remove this file accidentally.**

<table width="100%"><tr><td>Previous: [[Installation]], Next: [[Migrate from Permissions 2.x]]</td></tr></table>