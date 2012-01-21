# Contents <a name="wiki-index"></a>
* <a href="#migrate-from-p2-3">Migrate from Permissions 2.x/3.x</a>
  * <a href="#migrate-from-p2-3-steps">Migration Steps</a>
      * <a href="#migrate-from-p2-3-file-backend">Migration to a file backend</a>
      * <a href="#migrate-from-p2-3-sql-backend">Migration to a SQL backend</a>
* <a href="#migration-error-troubleshooting">Migration Error Troubleshooting</a>
* <a href="#migrating-between-backends">Migrating Between Backends</a>

## Migrate from Permissions 2.x/3.x <a name="migrate-from-p2-3"></a> <a href="#index">(top)</a>
**Backup your current permissions files before proceeding just in case you run into problems!**

**In all cases, it is strongly recommended to check if everything was correctly imported/migrated using the ```pex hierarchy``` command.**

While the migration process is designed to make migration as easy as possible, there are too many variations in permissions files to make it perfectly seamless.  Some manual adjustment will be needed and some lines will need to be removed or converted over, such as ```Build:``` entries (anti-build functionality is not built into the core PEX plugin, look at [[Modifyworld]] for this).

### Permissions 3.x Notes
To migrate from Permissions 3.x to PEX you will need to convert your configs to a Permissions 2.x file format.  Basically, You should merge your users.yml and groups.yml file for each world you have into a single file named after the world you are importing and save it into plugins/Permissions/ directory.

### Migration Steps <a name="migrate-from-p2-3-steps"></a> <a href="#index">(top)</a>
Run the following commands in the console:

1. ```pex config permissions.backends.p2compat.directory plugins/Permissions``` (Or wherever your OLD Permissions plugin lives, not PermissionsEx).
2. ```pex backend p2compat```

What these commands did:

1. Set the 'compatability directory' to the plugins/Permissions directory
2. Set PEX to use the permissions 2 compatibility backend and read the YAML files found there.

The next steps taken depends on what backend you wish to use.

#### Migration to a file backend <a name="migrate-from-p2-3-file-backend"></a> <a href="#index">(top)</a>
3. ```pex dump file permissions.yml```
4. ```pex backend file```

What these commands did:
3. Dump the permissions hierarchy in memory into the PEX file backend format
4. Switch the backend from the permissions 2 compatibility to the native PEX file backend

#### Migration to a SQL backend  <a name="migrate-from-p2-3-sql-backend"></a> <a href="#index">(top)</a>
(This section assumes that you have a working MySQL or SQLite server and have followed the [[Plugin-Configuration]] page for configuring PEX to use a SQL backend.)

3. ```pex dump sql "permissions.sql"```
4. Shut down your server.
5. Import the permissions.sql file into your SQL server
6. If PEX is already configured to use a SQL backend, restart your server.

Or if you have not configured PEX to use the SQL backend yet *and have the proper entries in the config.yml for a SQL backend*, run ```pex backend sql``` from the console to have PEX switch backends.

**Recommended:** Use the ```pex config "permissions.backend" sql``` command to verify that the backend is using the SQL server.

If you don't have the required permissions set up please migrate manually by changing the config node ```permissions.backend``` in config.yml to ```sql```.  Again, see the SQL Backend configuration' section of the [[Plugin Configuration]] page for more information.

## Migration Error Troubleshooting <a name="migration-error-troubleshooting"></a> <a href="#index">(top)</a>
If you run the ```pex backend p2compat``` command and receive an error like this:

    [INFO] [PermissionsEx] Initializing p2compat backend
    [INFO] Error during backend initialization.
    [SEVERE] java.lang.RuntimeException: Specified directory doesn't exist. Check "permissions.backends.p2compat.directory" param.

Check the directory that PEX is looking for by running the PEX config command:
    pex config permissions.backends.p2compat.directory

This will show the directory that PEX is looking for.  If it is listed as null or the wrong directory for where the old config files are, you can set the directory it looks for by adding the path to the end of the line.

For example, ```pex config permissions.backends.p2compat.directory plugins/Permissions``` will tell the p2compat backend to look for a directory named Permissions in your plugin directory.

## Migrating Between Backends <a name="migrating-between-backends"></a> <a href="#index">(top)</a>
Using the same ```pex dump``` commands used for the migration from Permissions 2 and 3, one can migrate from the file backend to the SQL backend and back.  Just skip the ```pex backend p2compat``` command and follow the steps listed in the <a href="#migrate-from-p2-3-file-backend">Migration to a file backend</a> or <a href="#migrate-from-p2-3-sql-backend">Migration to a SQL backend</a> sections.

If you get ugly looking errors when you try to dump the permissions into the sql file, make sure that the rank numbers or any users that start with numbers (or are all numbers) are in single quotes.  Other things to check are lines under options that are a true or false setting.  The true/false needs to be in single quotes as well.

<table width="100%"><tr><td>Previous: [[Advanced Permissions Setup (Inheritance)]], Next: [[Commands]]</td></tr></table>