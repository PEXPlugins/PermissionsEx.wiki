You want to use the native API of PermissionsEx? Grab the example code from below and start using PEX.

<pre>
if(Bukkit.getServer().getPluginManager().isPluginEnabled("PermissionsEx")){
    PermissionManager permissions = PermissionsEx.getPermissionManager();

    // Permission check
    if(permissions.has(player, "yourplugin.permission")){
    // yay!
    } else {
    // houston, we have a problem :)
    }
} else {
   Logger.getLogger("Minecraft").warning("PermissionsEx plugin are not found.");
} //Written by: t3hk0d3
</pre>  


Want to edit Permissions of Users/Groups?
Here is a Method that can do both add/remove for both users/groups:

<pre>
public void SetPermission(String Permission, String Name, String world, boolean Allow, boolean isUser){
  		PermissionManager pex = PermissionsEx.getPermissionManager();
  		PermissionsEntity entity = isUser ? pex.getUser(Name) : pex.getGroup(Name);
    
		if(Allow && !pex.getUser(Name).has(Permission, world)){
			entity.addPermission(Permission, world);
		} else if (!Allow) {
			entity.removePermission(Permission, world);
		}

} //Written by: Killie01, refactoring by t3hk0d3
</pre>
  
<table width="100%"><tr><td>Previous: [[Modifyworld]], Next: [[Troubleshooting and FAQ]]</td></tr></table>

Update by Lord_Ralex coming