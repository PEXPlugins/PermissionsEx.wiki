### Migrate from Permissions 3.x
You should merge &lt;world&gt;/users.yml and &lt;world&gt;/groups.yml into one file &lt;world&gt;.yml  
And place it into plugins/Permissions/ directory.

After that you can migrate as if you have Permissions 2.x.

### Migrate from Permissions 2.x

type in console: 

    pex backend p2compat
    pex dump file permissions.yml
    pex backend file

Thats all.

### Migrate to sql backend execute the following in console:

    pex backend p2compat
    pex dump sql "permissions.sql"

Upload this file to sql server manually, configure sql backend. After import execute  
<code>pex backend sql</code>  

If you dont have that much permissions set up please migrate manually.  

<table width="100%"><tr><td>Previous: [[Installation]], Next: [[Commands]]</td></tr></table>