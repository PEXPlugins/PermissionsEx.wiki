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
}
</pre>  
  
<table width="100%"><tr><td>Previous: [[Advanced Setup example]]</td></tr></table>