### Migrate from Permissions 2.x to PermissionsEx  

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

Note: You should use PermissionsEx >= v1.12 for migration as v1.11 has a bug where dumping to sql backend procudes an invalid sql dump.  

If you want to stay on v1.11 you have to modify the dump before importing to sql  

REPLACE  
"INSERT INTO permissions ( name, type, permission, world )" with "INSERT INTO permissions ( name, type, permission, world, \`value\` )"  

REPLACE for permissions tables  
", '');" with ", '', '');"  

<table width="100%"><tr><td>Previous: [[Installation]], Next: [[Commands]]</td></tr></table>