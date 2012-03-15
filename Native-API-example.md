You want to have a hook for PermissionsEx? Then just read what methods do what, check out the example, and start getting hooked.

## Contents <a name="index"></a>
* <a href="#pex-api-example">Code Example</a>
* <a href="#pex-native-api">The Native API Classes</a>
    * <a href="#pex-api-classes">PermissionsEx Classes</a>
        * <a href="#pex-api-getPermissionManager">getPermissionManager()</a>
        * <a href="#pex-api-getUser">getUser()</a>
        * <a href="#pex-api-has">has()</a>
    * <a href="#pex-api-pm-classes">PermissionManager Classes</a>
        * <a href="#pex-api-pm-has">has()</a>
        * <a href="#pex-api-pm-getuser">getUser()</a>
        * <a href="#pex-api-pm-getusers">getUsers()</a>
        * <a href="#pex-api-pm-getgroup">getGroup()</a>
        * <a href="#pex-api-pm-getgroups">getGroups()</a>
    * <a href="#pex-api-pu-classes">PermissionUser Classes</a>
        * <a href="#pex-api-pu-getownprefix">getOwnPrefix()</a>
        * <a href="#pex-api-pu-getownsuffix">getOwnSuffix()</a>
        * <a href="#pex-api-pu-getgroups">getGroups()</a>
        * <a href="#pex-api-pu-setgroups">setGroups()</a>
        * <a href="#pex-api-pu-addgroup">addGroup()</a>
        * <a href="#pex-api-pu-removegroup">removeGroup()</a>
        * <a href="#pex-api-pu-ingroup">inGroup()</a>
        * <a href="#pex-api-pu-getpermissions">getPermissions()</a>
        * <a href="#pex-api-pu-addpermissions">addPermissions()</a>
        * <a href="#pex-api-pu-removepermissions">removePermissions()</a>
        * <a href="#pex-api-pu-addtimedpermission">addTimedPermission()</a>
        * <a href="#pex-api-pu-removetimedpermission">removeTimedPermission()</a>
        * <a href="#pex-api-pu-getprefix">getPrefix()</a>
        * <a href="#pex-api-pu-getsuffix">getSuffix()</a>

### <a name="pex-api-example">Code Example<a href="#index">(top)</a>

```java
	PermissionUser user = PermissionsEx.getUser(player);
		
	// Check permission in specific world
	user.has(permission, world); // we recommend to use player.has(permission) in common cases
		
	// Get player permissions
	String[] permissions = user.getPermissions(world);
		
	// Returns player's groups in particular world
	String[] groups = user.getGroupsNames(world);
		
	// Set player groups for specific world, use world = null for all worlds
	user.setGroups(groups, world);
		
	// Add player group in all worlds
	user.addGroup(groupName);
		
	// returns player prefix in specific world
	String prefix = user.getPrefix(world);
			
	// Returns player option (setting) in specific world
	String playerOption = user.getOption("player-option", world);
```

### The Native API Classes<a name="pex-native-api"> <a href="#index">(top)</a>
#### PermissionsEx Classes<a name="pex-api-classes"> <a href="#index">(top)</a>
##### <a name="pex-api-getPermissionManager">getPermissionManager()</a> <a href="#index">(top)</a>
* **Args**: None
* **Returns**: PermissionManager
* **Example**:  
```java
PermissionManager pex = PermissionsEx.getPermissionManager();
```
* **Purpose**: To get the PermissionManager for PermissionsEx, use in your code for getting the PermissionsEx connector which has more functionality than just getting the PermissionEx class

##### <a name="pex-api-getUser">getUser()</a> <a href="#index">(top)</a>
* **Args 1**: Player player
* **Args 2**: String name
* **Returns**: PermissionUser
* **Example**:  
```java
PermissionUser user  = PermissionsEx.getUser(player);
```
* **Purpose**: To get the user, which can be further used to see a particular player's group, permissions, prefix, suffix, rank, and ladder and modify that information

##### <a name="pex-api-has">has()</a> <a href="#index">(top)</a>
* **Args 1**: Player player, String permission
* **Args 2**: Player player, String permission, World world
* **Returns**: boolean
* **Example**:  
```java
boolean hasPerm = PermissionEx.has(player, "example.permission");
```
* **Purpose**: To see if a player has the permission node and will check world-specific permission if the world is also passed

#### PermissionManager Classes<a name="pex-api-pm-classes"> <a href="#index">(top)</a>
##### <a name="pex-api-pm-has">has()</a> <a href="#index">(top)</a>

* **Args 1**: Player player, String permission
* **Args 2**: Player player, String permission, World world
* **Args 3**: String name, String permission
* **Args 4**: String name, String permission, World world
* **Returns**: boolean
* **Example**:  
```java
boolean hasPerm = pex.hasPerm(player, "example.permission", world);
```
* **Purpose**: To see if a player has the permission node and will check world-specific permission if the world is also passed

##### <a name="pex-api-pm-getuser">getUser()</a> <a href="#index">(top)</a>
* **Args 1**: Player player
* **Args 2**: String name
* **Returns**: PermissionUser
* **Example**:  
```java
PermissionUser user = pex.getUser("bacon_avenger");
```
* **Purpose**: To get the user, which can be further used to see a particular player's group, permissions, prefix, suffix, rank, and ladder and modify that information

##### <a name="pex-api-pm-getusers">getUsers()</a> <a href="#index">(top)</a>
* **Args 1**: String groupName
* **Args 2**: String groupName, String worldName
* **Args 1**: String groupName, boolean inheritance
* **Args 2**: String groupName, String worldName, boolean inheritance
* **Returns**: PermissionUser[]
* **Example**:  
```java
PermissionUser members = pex.getUsers("Member");
```
* **Purpose**: To get all the users in the group that is passed in the world that is specified if passed. If the inheritance flag is passed, then it will, if passed as true, also return the users of descendant groups of the group passed in

##### <a name="pex-api-pm-getgroup">getGroup()</a> <a href="#index">(top)</a>
* **Args**: String groupName
* **Returns**: PermissionGroup
* **Example**:  
```java
PermissionGroup group = pex.getGroup("Admin");
```
* **Purpose**: Like the PermissionUser, this has the permission information about the particular group, like the permissions, inheritance, prefix, suffix, rank, and ladder

##### <a name="pex-api-pm-getgroups">getGroups()</a> <a href="#index">(top)</a>
* **Args 1**: None
* **Args 2**: String groupName
* **Args 3**: String groupName, String worldName
* **Args 4**: String groupName, boolean inheritance
* **Args 5**: String groupName, String worldName, boolean inheritance
* **Returns**: PermissionGroup[]
* **Example**
```java
PermissionGroup[] groups = pex.getGroups();
```
* **Purpose**: This will return all the groups that fit the flags also passed. If the world flag is passed, then it will return the groups for that world, if the inheritance flag is passed, it will return the direct descentants of that group. If no world is specified, it will get the groups for all the worlds.

#### PermissionUser Classes<a name="pex-api-pu-classes"> <a href="#index">(top)</a>
##### <a name="pex-api-pu-getownprefix">getOwnPrefix()</a> <a href="#index">(top)</a>
* **Args 1**: None
* **Args 2**: String worldName
* **Returns**: String
* **Example**:
```java
String prefix = user.getOwnPrefix();
```
* **Purpose**: To get the user's very own prefix, if he has does not have one, then it will return "" or null. If the world is specified, then it will get it for that world

##### <a name="pex-api-pu-getownsuffix">getOwnSuffix()</a> <a href="#index">(top)</a>
* **Args 1**: None
* **Args 2**: String worldName
* **Returns**: String
* **Example**:
```java
String suffix = user.getOwnSuffix();
```
* **Purpose**: To get the user's very own suffix, if he has does not have one, then it will return "" or null. If the world is specified, then it will get it for that world

##### <a name="pex-api-pu-getgroups">getGroups()</a> <a href="#index">(top)</a>
* **Args 1**: None
* **Args 2**: String worldName
* **Returns**: PermissionGroup[]
* **Example**:
```java
PermissionGroup[] userGroups = user.getGroups();
```
* **Purpose**: To get the groups that the user is a part of, and will get the world-specific groups if passed

##### <a name="pex-api-pu-setgroups">setGroups()</a> <a href="#index">(top)</a>
* **Args 1**: String[] groups
* **Args 2**: String[] groups, String world
* **Returns**: Nothing
* **Example**:
```java
String[] groups = {"Member"};
user.getGroups(groups);
```
* **Purpose**: To set the parent groups for the player, and will set world-specific groups if those are passed

##### <a name="pex-api-pu-addgroup">addGroup()</a> <a href="#index">(top)</a>
* **Args 1**: String group
* **Args 2**: String group, String world, long time
* **Args 3**: PermissionGroup group
* **Args 4**: PermissionGroup group, String world
* **Returns**: Nothing
* **Example**:
```java
user.addGroup("Admin");
```
* **Purpose**: To add a single group to a player, and will also set the world-specific group if passed, and will add a timer for how long the group will remain on the player if that is passed as well

##### <a name="pex-api-pu-removegroup">removeGroup()</a> <a href="#index">(top)</a>
* **Args 1**: String group
* **Args 2**: String group, String world
* **Args 3**: PermissionGroup group
* **Args 4**: PermissionGroup group, String world
* **Returns**: Nothing
* **Example**:
```java
user.removeGroup("Mod");
```
* **Purpose**: To remove a group from a player, will also remove world specific groups if passed

##### <a name="pex-api-pu-ingroup">inGroup()</a> <a href="#index">(top)</a>
* **Args 1**: String group
* **Args 2**: String group, String world
* **Args 3**: String group, String world, boolean checkInheritance
* **Args 4**: PermissionGroup group
* **Args 5**: PermissionGroup group, String world
* **Args 6**: PermissionGroup group, String world, boolean checkInheritance
* **Returns**: boolean
* **Example**:
```java
boolean isInGroup = user.inGroup("Admin", world, true);
```
* **Purpose**: To see if a player is in a specific group, if a world is passed, it will check to see if they are a member of that group in that world. If the checkInheritance is true, then it will also check inherited groups as well

##### <a name="pex-api-pu-getpermissions">getPermissions()</a> <a href="#index">(top)</a>
* **Args**: String worldName
* **Returns**: String[]
* **Example**:
```java
String[] perms = user.getPermissions("world");
```
* **Purpose**: This will return all the permission nodes the player has in the world specified

##### <a name="pex-api-pu-addpermissions">addPermissions()</a> <a href="#index">(top)</a>
* **Args**: String permission, String world
* **Returns**: Nothing
* **Example**:
```java
user.addPermissions("example.permission", "world");
```
* **Purpose**: To add a permission node to the player for that world

##### <a name="pex-api-pu-removepermissions">removePermissions()</a> <a href="#index">(top)</a>
* **Args**: String permission, String world
* **Returns**: Nothing
* **Example**:
```java
user.removePermissions("example.perm", "world");
```
* **Purpose**: To remove a permission node to the player for that world

##### <a name="pex-api-pu-addtimedpermission">addTimedPermission()</a> <a href="#index">(top)</a>
* **Args**: String permission, String world, int lifetime
* **Returns**: Nothing
* **Example**:
```java
user.addTimedPermission("example.perm", "world", 120);
```
* **Purpose**: To add a timed permission node to the player for that world

##### <a name="pex-api-pu-removetimedpermission">removeTimedPermission()</a> <a href="#index">(top)</a>
* **Args**: String permission, String world
* **Returns**: Nothing
* **Example**:
```java
user.removeTimedPermission("example.perm", "world");
```
* **Purpose**: To remove a timed permission node to the player for that world

##### <a name="pex-api-pu-getprefix">getPrefix()</a> <a href="#index">(top)</a>
* **Args**: String world
* **Returns**: String
* **Example**:
```java
String prefix = user.getPrefix("world");
```
* **Purpose**: To get the player's prefix for that world

##### <a name="pex-api-pu-getsuffix">getSuffix()</a> <a href="#index">(top)</a>
* **Args**: String world
* **Returns**: String
* **Example**:
```java
String suffix = user.getSuffix("world");
```
* **Purpose**: To get the player's suffix for that world

<table width="100%"><tr><td>Previous: [[Modifyworld]], Next: [[Troubleshooting and FAQ]]</td></tr></table>