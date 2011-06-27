### Migrate from Permissions 3.x
You should merge <world>/users.yml and <world>/groups.yml into one file <world>.yml
And place it into plugins/Permissions/ directory.

After that you can migrate as if you have Permissions 2.x.

### Migrate from Permissions 2.x

type in console:  
<code>pex backend p2compat</code>  
<code>pex dump file permissions.yml</code>  
<code>pex backend file</code>

Thats all.

### Migrate to sql backend execute the following in console:
<code>pex backend p2compat</code>  
<code>pex dump sql "permissions.sql"</code>  

Upload this file to sql server manually, configure sql backend. After import execute  
<code>pex backend sql</code>  

There are still some limitations. Multiworld mirroring aren't working for now, for example.  

If you dont have that much permissions set up please migrate manually.  

<table width="100%"><tr><td>Previous: [[Installation]], Next: [[Commands]]</td></tr></table>