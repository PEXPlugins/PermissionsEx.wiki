You want to use the native API of PermissionsEx? Grab the example code from below and start using PEX.

<pre>
if(Bukkit.getServer().getPluginManager().isPluginEnabled("PermissionsEx")){
    PermissionManager permissions = PermissionsEx.getPermissionManager();

    // Permission check
    if(permissions.has(player, "yourplugin.permission")){
    // yay!
    } else {
    // houston, we have a problems :)
    }
} else {
   Logger.getLogger("Minecraft").warning("PermissionsEx plugin are not found.");
} //Written by: t3hk0d3
</pre>  


Want to edit Permissions of Users/Groups?
Here is a Method that can do both add/remove for both users/groups:

<pre>
public void SetPermission(String Permission, String Name, String world, boolean Allow, boolean isUser)
	{
		if(isUser)
		{
			if(Allow)
			{
				if(!pex.getUser(Name).has(Permission, world))
				{
					pex.getUser(Name).addPermission(Permission, world);
				}
			}
			else
			{
				if(pex.getUser(Name).has(Permission, world))
				{
					pex.getUser(Name).removePermission(Permission, world);
				}
			}
	        }
		else
		{
			if(Allow)
			{
				if(!pex.getGroup(Name).has(Permission, world))
				{
					pex.getGroup(Name).addPermission(Permission, world);
				}
			}
			else
			{
				if(pex.getGroup(Name).has(Permission, world))
				{
					pex.getGroup(Name).removePermission(Permission, world);
				}
			}
		}
	} //Written by: Killie01
</pre>
  
<table width="100%"><tr><td>Previous: [[Advanced Setup example]]</td></tr></table>