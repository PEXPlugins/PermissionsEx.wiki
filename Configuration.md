After server restart there are two files in plugins/PermissionsEx
config.yml - Main PEX config.

[code]
permissions:
    backends:
        file:
            file: permissions.yml
    backend: file
    basedir: plugins/PermissionsEx
[/code]

and

permissions.yml - File backend permissions storage file.

Currently PEX provides two backends: file and sql.
File backend is used by default.

You can switch the backend using "permissions.backend" configuration node:
backend: "file"
or
backend: "sql"