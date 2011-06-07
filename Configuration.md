# Initial Configuration  
After server restart configuration files would be automatically deployed by plugin. Check _plugins/PermissionsEx/_ directory.   
### Configuration file
All configuration options of PEX stored in **_config.yml_** file, here is example:

    permissions:
        basedir: plugins\PermissionsEx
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

## Backends

Currently PEX provides two backends: file and sql.  
File backend is used by default.  

You can switch the backend using "_permissions.backend_" configuration node:  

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

I think there is no need for detailed explanation - everything is obvious.

### SQL backend configuration

#### MySQL
Here is an SQL Backend configuration example using MySQL:

    permissions:
        basedir: plugins\PermissionsEx
        backend: sql
        backends:
            sql:
                driver: mysql
                uri: mysql://localhost/databasename
                user: username
                password: password

Everything you need is to change host, database name, database user and password. In most cases host is "localhost".  
PEX will automatically deploy database tables and initial groups and permissions.  
Do not delete initial data if you not 100% sure what you are doing.  

#### SQLite
SQLite configuration are practically same as MySQL one, but there a little difference.
You need set "permissions.backends.sql.driver" to "sqlite",  
and change "permissions.backends.sql.uri" to something like "sqlite:databasename".  

    permissions:
        basedir: plugins\PermissionsEx
        backend: sql
        backends:
            sql:
                driver: sqlite
                uri: sqlite:databasename
                user: username
                password: password

After server restart/reload in your minecraft server directory (or where CraftBukkit jar located) file named "_\<databasename\>.db_" would be created. Do not remove him accidentally. 