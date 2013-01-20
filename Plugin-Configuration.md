As stated in the [[Installation]] section, PEX will automatically create the directory and file structure if they do not exist when the server is started.

You don't have to edit anything further if you don't want to use [[ModifyWorld]], [[ChatManager]], the SQL backend, or want to set the permissions file up by hand.

If you do not want to do any of the above or are in a hurry, feel free to continue on to the [[Commands]] section.  It is recommended to read this section at a later time to understand how PEX is organized.

## Contents <a name="wiki-index"></a>
* <a href="#pex-configuration-file">PEX Configuration File</a>
* <a href="#configuration-description">Configuration File Description Table</a>
* <a href="#backends">Backends</a>
    * <a href="#file-backend-configuration">File Backend Configuration</a>
    * <a href="#sql-backend-configuration">SQL Backend Configuration</a>
        * <a href="#mysql-backend-configuration">SQL Backend Configuration</a>
        * <a href="#sqlite-backend-configuration">SQLite Backend Configuration</a>

### PEX Configuration File <a name="pex-configuration-file"></a> <a href="#index">(top)</a>
All configuration options of PEX are stored in **_config.yml_** file.  Here is an example:
<pre>permissions:
    backends:                            &lt;- Backend Definition Section
        file:                            &lt;- File Based Backend Section
            file: permissions.yml        &lt;- File Name To Use
    backend: file                        &lt;- Backend To Use On Start
    superperms:                          &lt;- Settings For SuperPerm Support
        enable-wildcards: true
        disable-unmatched: false
        enable: true
        debug: false
        compatibility-mode: false
    createUserRecords: false             &lt;- Other Settings
    allowOps: false
    debug: false
    basedir: plugins/PermissionsEx       &lt;- Directory Name To Use</pre>

**_Your config.yml may not look the same, and in fact, might be missing some of the above lines.  This is normal, and you do not need to add them unless you want to change one of the settings (listed below) from the default._**

### Configuration file description table <a name="configuration-description"></a> <a href="#index">(top)</a>
Unless specified, possible values are <code>true</code> or <code>false</code>.

**Make sure, if you add configuration directives that are not already included, that the proper formatting is used!  See [[PEX Basics, PEX File Format (YAML) Section|Pex-basics#wiki-pex-yaml-notes]] for details!**
<table width="100%">
<tr>
    <th width="40%">Node</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>permissions.backends</code></td>
    <td>Contains information for the permissions backend settings (see the [[backends|Plugin Configuration#backends]] section for more)</td>
</tr>
<tr>
    <td><code>permissions.backend</code></td>
    <td>Default backend. Possible values depend on what is defined in <code>permissions.backends</code>.
</tr>
<tr>
    <td><code>permissions.backends.p2compat.directory</code></td>
    <td>Directory to check for old Permissions files when migrating.  Used only when p2compat is enabled/installed during conversion.  See [[Migration, Migrate from Permissions 2.x/3.x|Migration#wiki-migrate-from-p2-3]] for more details.</td>
</tr>
<tr>
    <td><code>permissions.superperms</code></td>
    <td>Contains information for the super permissions support settings.</td>
</tr>
<tr>
    <td><code>permissions.superperms.enable</code></td>
    <td>Enable/disable SuperPermissions support.</td>
</tr>
<tr>
    <td><code>permissions.superperms.strict-mode</code></td>
    <td>Enable/disable strict mode. This mean all permission checks would be done only by PEX.  Underlaying SuperPerms permissions would be completely ignored.</td>
</tr>
<tr>
    <td><code>permissions.superperms.parent-nodes</code></td>
    <td>Enable/disable parent node emulation. This will allow to use parent nodes defined by plugins.</td>
</tr>
<tr>
    <td><code>permissions.createUserRecords</code></td>
    <td>Automatically adds users to the permissions hierarchy if they are not already included.</td>
</tr>
<tr>
    <td><code>permissions.allowOps</code></td>
    <td>Gives all permissions to ops as defined in the ops.txt file in the minecraft server directory.</td>
</tr>
<tr>
    <td><code>permissions.debug</code></td>
    <td>Enables or disables PEX permissions debug mode.  See the [[Commands, Utility Commands|Commands#wiki-utility-commands]] and [[Troubleshooting and FAQ, Debug Mode|Troubleshooting-and-FAQ#wiki-pex-debug]] sections for more.</td>
</tr>
<tr>
    <td><code>permissions.basedir</code></td>
    <td>Plugin's base directory. Leave this one alone unless you know what are you doing.</td>
</tr>
</table>

## Backends <a name="backends"></a> <a href="#index">(top)</a>
PEX provides two backends: file or sql.  The file backend is used by default.

The active backend can be switched "on-the-fly" without a server restart by using the <code>pex backend</code> command and specifying the backend to use, as defined in the backends section of the config.yml file.  See [[Commands]] for further details and the permissions node.

### File backend configuration <a name="file-backend-configuration"></a> <a href="#index">(top)</a>
All permissions info is stored in the filename specified in the file backend section of the config file.

### SQL backend configuration <a name="sql-backend-configuration"></a> <a href="#index">(top)</a>
**WARNING**: The SQL backend has one limitation at the time of this writing (1/2/2013).  The max length of a node is 200 characters long by default.  Anything longer will be truncated in the database and will not generate an error.  To work around this limitation, you can:
* Edit the SQL database to allow for longer strings (**not recommended**)
* Split longer lines into separate ones that are under 200 characters

(Thanks goes to bukkit forum member s32ialx for finding this limitation and reporting it)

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
    <td>Database connection string, AKA the DSN.  Please note that the DSN is driver specific.  For example, MySQL would be like this: <code>mysql://&lt;hostname&gt;/&lt;database&gt;</code</td></tr>
<tr>
  <td>user</td><td>Database user name.  If the database doesn't require a username, this can be removed.</td>
</tr>
<tr>
  <td>password</td><td>Database password for specified user. If database doesn't require a password, this can be removed.</td>
</tr>
</table>

#### MySQL <a name="mysql-backend-configuration"></a> <a href="#index">(top)</a>
SQL Backend configuration example using MySQL:

<pre>permissions:
    basedir: plugins/PermissionsEx
    backend: sql
    backends:
        sql:
            driver: mysql
            uri: mysql://localhost/databasename
            user: username
            password: password</pre>

Change the hostname, database name, database username and password as needed to match your configuration.  In many cases, the hostname is "localhost", assuming that the database server is on the same machine as the minecraft server.  Check with your server host or network/systems admin for confirmation.

PEX will automatically create the database tables and initial groups and permissions on startup if they are not already present.

**Do not delete the initial data if you are not 100% sure of what you are doing.**

Additionally one can change the default table names with `alias`. Example:

    permissions:
        backends:
            sql:
                driver: mysql
                password: password
                user: demo
                uri: mysql://192.168.5.4/demo
                aliases:
                     permissions: pex_permissions
                     permissions_inheritance: pex_inheritance
                     permissions_entity: pex_entity

#### SQLite Backend Configuration <a name="sqlite-backend-configuration"></a> <a href="#index">(top)</a>
SQLite configuration is almost the same as the SQL section, with a few differences:

You need to set <code>permissions.backends.sql.driver</code> to <code>sqlite</code> and <code>permissions.backends.sql.uri</code> to something like <code>sqlite:databasename</code>.

<pre>permissions:
    basedir: plugins/PermissionsEx
    backend: sql
    backends:
        sql:
            driver: sqlite
            uri: sqlite:databasename
            user: username
            password: password</pre>

After server restart/reload, a file named "_\<databasename\>.db_" will be created in your minecraft server directory (or where your CraftBukkit jar is located). **Do not remove this file, it is the database file.**

<table width="100%"><tr><td>Previous: [[Migration]], Next: [[Basic Permissions Setup]]</td></tr></table>