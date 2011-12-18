### Migrate from Permissions 3.x
To migrate from Permissions 3.x to PEX you will need to convert your configs to a Permissions 2.x schema:  

Basically, You should merge &lt;world&gt;/users.yml and &lt;world&gt;/groups.yml into one file &lt;world&gt;.yml  
and save it into plugins/Permissions/ directory.

After that you can migrate the same way as described in Permissions 2.x section.

### Migrate from Permissions 2.x

Run the following commands in the console:

1. <code>pex config permissions.backends.p2compat.directory plugins/Permissions</code>  (Or wherever your OLD Permissions plugin lives, not PermissionsEx)
1. <code>pex backend p2compat</code>
1. <code>pex dump file permissions.yml</code>
1. <code>pex backend file</code>

Please make sure that everything was imported correctly using the <code>pex hierarchy</code> command.

### Migrate to a SQL backend

Run the following commands in the console:

1. <code>pex backend p2compat</code>
1. <code>pex dump sql "permissions.sql"</code>

Upload this file to your SQL server and configure the SQL backend entries in the config.yml as described in the 'MYSQL/SQL Backend configuration' section of the [[Plugin Configuration]] page.

After a successful import, run from the console:
<code>pex backend sql</code>

Check if everything was correctly imported using the <code>pex hierarchy</code> command.

Recommended: Use the <code>pex config "permissions.backend" sql</code> command to verify that the backend is using the SQL server.

If you don't have the required permissions set up please migrate manually by changing the config node <code>permissions.backend</code> in config.yml to <code>sql</code>.  Again, see the SQL Backend configuration' section of the [[Plugin Configuration]] page for more information.

## Errors
If you run the <code>pex backend p2compat</code> command and receive an error like this:

    [INFO] [PermissionsEx] Initializing p2compat backend
    [INFO] Error during backend initialization.
    [SEVERE] java.lang.RuntimeException: Specified directory doesn't exist. Check "permissions.backends.p2compat.directory" param.

Check the directory that PEX is looking for by running the PEX config command:
    pex config permissions.backends.p2compat.directory

This will show the directory that PEX is looking for.  If it is listed as null or the wrong directory for where the old config files are, you can set the directory it looks for by adding the path to the end of the line.

For example, <code>pex config permissions.backends.p2compat.directory plugins/Permissions</code> will tell the p2compat backend to look for a directory named Permissions in your plugin directory.

<table width="100%"><tr><td>Previous: [[Advanced Permissions Setup (Inheritance)]], Next: [[Commands]]</td></tr></table>