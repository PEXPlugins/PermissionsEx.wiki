### Migrate from Permissions 3.x
To migrate from Permissions 3.x to PEX you should downgrade your configs to Permissions 2.x schema:  

You should merge &lt;world&gt;/users.yml and &lt;world&gt;/groups.yml into one file &lt;world&gt;.yml  
and put both files into plugins/Permissions/ directory.

After that you can migrate the same way as described in Permissions 2.x section.

### Migrate from Permissions 2.x

type in console: 

    pex backend p2compat
    pex dump file permissions.yml
    pex backend file

Please make shure that everything was imported correctly using the <code>pex hierarchy</code> command.

Thats all.

### Migrate to sql backend execute the following in console:

    pex backend p2compat
    pex dump sql "permissions.sql"

Upload this file to sql server manually, configure sql backend. After a successful import execute  
<code>pex backend sql</code> command.

Check if everything was correctly imported using the <code>pex hierarchy</code> command.

Recommended: Use command <code>pex config "permissions.backend" sql</code>.

If you dont have the required permissions set up please migrate manually by changeing config node <code>permissions.backend</code> in conifg.yml to <code>sql</code>.  

<table width="100%"><tr><td>Previous: [[Installation]], Next: [[Commands]]</td></tr></table>