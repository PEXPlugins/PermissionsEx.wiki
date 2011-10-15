### Migrate from Permissions 3.x
To migrate from Permissions 3.x to PEX you should downgrade your configs to Permissions 2.x schema:  

You should merge &lt;world&gt;/users.yml and &lt;world&gt;/groups.yml into one file &lt;world&gt;.yml  
and put into plugins/Permissions/ directory.

After that you can migrate the same way as described in Permissions 2.x section.

### Migrate from Permissions 2.x

type in console: 

    pex backend p2compat
    pex dump file permissions.yml
    pex backend file

Please make sure that everything was imported correctly using the <code>pex hierarchy</code> command.

Thats all.

### Migrate to sql backend execute the following in console:

    pex backend p2compat
    pex dump sql "permissions.sql"

Upload this file to sql server manually, configure sql backend. After a successful import execute  
<code>pex backend sql</code> command.

Check if everything was correctly imported using the <code>pex hierarchy</code> command.

Recommended: Use command <code>pex config "permissions.backend" sql</code>.

If you dont have the required permissions set up please migrate manually by changeing config node <code>permissions.backend</code> in conifg.yml to <code>sql</code>.  

#### Errors
If you run the <code>pex backend p2compat</code> command and receive an error like this:

<code>[INFO] [PermissionsEx] Initializing p2compat backend

[INFO] Error during backend initialization.

[SEVERE] java.lang.RuntimeException: Specified directory doesn't exist. Check "permissions.backends.p2compat.directory" param.</code>

Check the directory that PEX is looking for by running the PEX config command:
<code>pex config permissions.backends.p2compat.directory</code>
This will show the directory that PEX is looking for.  If it is listed as null or the wrong directory for where the old config files are, you can set the directory it looks for by adding the path to the end of the line.

For example, <code>pex config permissions.backends.p2compat.directory plugins/Permissions</code> will tell the p2compat backend to look for a directory named Permissions in your plugin directory.

<table width="100%"><tr><td>Previous: [[Advanced-Setup-example]], Next: [[Commands]]</td></tr></table>