As stated in the [[Installation]] section, PEX will automatically create the directory and file structure if they do not exist when the server is started.

You don't have to edit anything further if you don't want to use [Modifyworld](/PEXPlugins/Modifyworld/wiki), the SQL backend, or want to set the permissions file up by hand.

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
```yaml
permissions:
    backends:                            <- Backend Definition Section
        file:                            <- File Based Backend Section
            file: permissions.yml        <- File Name To Use
    backend: file                        <- Backend To Use On Start
    superperms:                          <- Settings For SuperPerm Support
        enable-wildcards: true
        disable-unmatched: false
        enable: true
        debug: false
        compatibility-mode: false
    createUserRecords: false             <- Other Settings
    allowOps: false
    debug: false
    basedir: plugins/PermissionsEx       <- Directory Name To Use
```

**_Your config.yml may not look the same, and in fact, might be missing some of the above lines.  This is normal, and you do not need to add them unless you want to change one of the settings (listed below) from the default._**

### Configuration file description table <a name="configuration-description"></a> <a href="#index">(top)</a>
Unless specified, possible values are <code>true</code> or <code>false</code>.

**Make sure, if you add configuration directives that are not already included, that the proper formatting is used!  See [[PEX Basics, PEX File Format (YAML) Section|Pex-basics#wiki-pex-yaml-notes]] for details!**

| Node                                          | Description
| --------------------------------------------- | -----------
| ```permissions.backends```                    | Contains information for the permissions backend settings (see the [[backends|Plugin Configuration#backends]] section for more)
| ```permissions.backend```                     | Default backend. Possible values depend on what is defined in ```permissions.backends```.
| ```permissions.backends.p2compat.directory``` | Directory to check for old Permissions files when migrating.  Used only when p2compat is enabled/installed during conversion.  See [[Migration, Migrate from Permissions 2.x/3.x|Migration#wiki-migrate-from-p2-3]] for more details.
| ```permissions.allowOps```                    | Gives all permissions to ops as defined in the ```ops.txt``` file in the minecraft server directory.
| ```permissions.debug```                       | Enables or disables PEX permissions debug mode at startup.  See the [[Commands, Utility Commands|Commands#wiki-utility-commands]] and [[Troubleshooting and FAQ, Debug Mode|Troubleshooting-and-FAQ#wiki-pex-debug]] sections for more.
| ```permissions.user-add-groups-last```        | When set to true, ```/pex user <user> group add <group``` will add ```<group>``` to the end of a user's permissions list (lowest priority unless group weight is used). Defaults to false, meaning groups are added to users in the highest priority, at the front of the list.
| ```permissions.basedir```                     | Plugin's base directory. Leave this one alone unless you know what are you doing.

## Backends <a name="backends"></a> <a href="#index">(top)</a>
PEX provides two backends: file or sql.  The file backend is used by default.

The active backend can be switched "on-the-fly" without a server restart by using the <code>pex backend</code> command and specifying the backend to use, as defined in the backends section of the config.yml file.  See [[Commands]] for further details and the permissions node.

### File backend configuration <a name="file-backend-configuration"></a> <a href="#index">(top)</a>
All permissions info is stored in the filename specified in the file backend section of the config file.

### SQL backend configuration <a name="sql-backend-configuration"></a> <a href="#index">(top)</a>
**WARNING**: The SQL backend has one limitation at the time of this writing (1/2/2013).  The max length of a node is 200 characters long by default.  Anything longer will be truncated in the database and will not generate an error.  To work around this limitation, you can:
* Edit the SQL database to allow for longer strings (**not recommended**)
* Split longer lines into separate ones that are under 200 characters

(Thanks goes to Bukkit forum member [s32ialx](http://forums.bukkit.org/members/s32ialx.90585775/) for finding this limitation and reporting it)

SQL backend configuration nodes are inside the ```permissions.backend.sql``` node

| Node           | Description
| -------------- | -----------
| ```uri```      | Database connection string, AKA the DSN.  Please note that the DSN is driver specific.  For example, MySQL would be like this: ```mysql://<hostname>/<database>```
| ```user```     | Database user name.  If the database doesn't require a username, this can be removed.
| ```password``` | Database password for specified user. If database doesn't require a password, this is optional
| ```deploy```   | The SQL export file (created by ```pex dump sql <filename>```, relative to the PEX plugin folder. This option is only read when initially creating the PEX database structure (from a database without PEX tables), and is unset after the data is successfully deployed. This should not be present if starting a new configuration.

#### MySQL <a name="mysql-backend-configuration"></a> <a href="#index">(top)</a>
SQL Backend configuration example using MySQL:

```yaml
permissions:
    basedir: plugins/PermissionsEx
    backend: sql
    backends:
        sql:
            uri: mysql://localhost/databasename
            user: username
            password: password
            deploy: export.sql
```
Change the hostname, database name, database username and password as needed to match your configuration.  In many cases, the hostname is "localhost", assuming that the database server is on the same machine as the minecraft server.  Check with your server host or network/systems admin for confirmation.

PEX will automatically create the database tables and initial groups and permissions on startup if they are not already present. If the ```deploy``` option is set, PEX will read the SQL dump from that file and import the contents of the specified file into the database instead of default data.

**Do not delete the initial data if you are not 100% sure of what you are doing.**

Additionally one can change the default table names with `alias`. Example:
```yaml
permissions:
    backends:
        sql:
            uri: mysql://192.168.5.4/demo
            password: password
            user: demo
            aliases:
                permissions: pex_permissions
                permissions_inheritance: pex_inheritance
                permissions_entity: pex_entity
```

#### SQLite Backend Configuration <a name="sqlite-backend-configuration"></a> <a href="#index">(top)</a>
SQLite configuration is almost the same as the SQL section, with a few differences:

You need to set <code>permissions.backends.sql.driver</code> to <code>sqlite</code> and <code>permissions.backends.sql.uri</code> to something like <code>sqlite:databasename</code>.

```yaml
permissions:
    basedir: plugins/PermissionsEx
    backend: sql
    backends:
        sql:
            uri: sqlite:databasename
            user: username
            password: password
```

After server restart/reload, a file named ```<databasename>.db``` will be created in your minecraft server directory (or where your CraftBukkit jar is located). **Do not remove this file, it is the database file.**

<table width="100%"><tr><td>Previous: [[Migration]], Next: [[Basic Permissions Setup]]</td></tr></table>