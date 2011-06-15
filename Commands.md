PEX provides a rich command system, which gives you the ability to control almost every aspect of PEX.
Also Help plugin support is implemented. Just type /help PermissionsEx.

Here is the overview of available commands:
***
Command: `/pex`  
Permission: `permissions.manage`  
_Display help._

Command: `/pex reload`  
Permission: `permissions.manage.reload`  
_Reload configuration._

Command: `/pex hierarchy`  
Permission: `permissions.manage.users`  
_Print complete user/group hierarchy._

Command: `/pex backend`  
Permission: `permissions.manage.backend`  
_Print currently using backend._

Command: `/pex backend <backend>`  
Permission: `permissions.manage.backend`  
_Change permission backend on the fly. Use with caution!_

Command: `/pex dump <backend> <file>`  
Permission: `permissions.dump`  
_Dump users/groups to selected <backend> format_

*** Users listing

Command: `/pex users`  
Permission: `permissions.manage.users`  
_Print registred user list (alias)_

Command: `/pex users list`  
Permission: `permissions.manage.users`  
_Print registred user list._

*** Groups listing

Command: `/pex groups`  
`permissions.manage.groups`  
_Print registered group list (alias)_

Command: `/pex groups list`  
Permission: `permissions.manage.groups`  
_Print registered group list_

*** User management commands

Command: `/pex user <user>`  
Permission: `permissions.manage.users.permissions`  
_List all user permissions._

Command: `/pex user <user> list`  
Permission: `permissions.manage.users.permissions`  
_List all user permissions._

Command: `/pex user <user> group list`  
Permission: `permissions.manage.membership`  
_List all user groups._

Command: `/pex user <user> prefix [newprefix]`  
Permission: `permissions.manage.users`  
_Print current user's prefix. Specify newprefix to set prefix._

Command: `/pex user <user> suffix [newsuffix]`  
Permission: `permissions.manage.users`  
_Print current user's suffix. Specify newsuffix to set suffix._

Command: `/pex user <user> add <permission> [world]`  
Permission: `permissions.manage.users.permissions`  
_Add permission to user._

Command: `/pex user <user> set <permission> <value> [world]`  
Permission: `permissions.manage.users.permissions`  
_Set option to given value._


Command: `/pex user <user> remove <permission> [world]`  
Permission: `permissions.manage.users.permissions`  
_Remove permission from user._

Command: `/pex user <user> group add <group>`  
Permission: `permissions.manage.membership`  
_Add user to specified group._

Command: `/pex user <user> group set <group>`  
Permission: `permissions.manage.membership`  
_Set only group for user (remove from others)._

Command: `/pex user <user> group remove <group>`  
Permission: `permissions.manage.membership`  
_Remove user from specified group._

*** Group management commands

Command: `/pex group <group>`  
Permission: `permissions.manage.groups`  
_List all group permissions (alias)._

Command: `/pex group <group> list`  
Permission: `permissions.manage.groups`  
_List all group permissions._

Command: `/pex group <group> users`  
Permission: `permissions.manage.membership`  
_List all group user permissions._

Command: `/pex group <group> prefix [newprefix]`  
Permission: `permissions.manage.groups`  
_Print current group's prefix. Specify newprefix to set prefix._

Command: `/pex group <group> suffix [newsuffix]`  
Permission: `permissions.manage.groups`  
_Print current group's suffix. Specify newsuffix to set suffix._

Command: `/pex group <group> create [parents]`  
Permission: `permissions.manage.groups.create`  
_Create group, optionally set parent groups by comma-separated list._

Command: `/pex group <group> delete`  
Permission: `permissions.manage.groups.remove`  
_Removes group._

Command: `/pex group <group> parents`  
`permissions.manage.groups.inheritance`  
_List all group parents (alias)._

Command: `/pex group <group> parents list`  
Permission: `permissions.manage.groups.inheritance`  
_List all group parents._

Command: `/pex group <group> parents set <parents>`  
Permission: `permissions.manage.groups.inheritance`  
_Set parents by comma-separated list._

Command: `/pex group <group> add <permission> [world]`  
Permission: `permissions.manage.groups.permissions`  
_Add permission to group._

Command: `/pex group <group> set <permission> <value> [world]`  
Permission: `permissions.manage.groups.permissions`  
_Add permission for group._

Command: `/pex group <group> remove <permission> [world]`  
Permission: `permissions.manage.groups.permissions`  
_Remove permission from group._

Command: `/pex group <group> user add <users>`  
Permission: `permissions.manage.membership`  
_Add users (one or comma-separated list) to specified group._

Command: `/pex group <group> user remove <users>`  
Permission: `permissions.manage.membership`  
_Add users (one or comma-separated list) to specified group._