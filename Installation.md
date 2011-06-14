> 1. Download from location http://webbukkit.org/jenkins/public/PermissionsEx/ PermissionsEx.zip latest version *)
> 2. Download from location http://webbukkit.org/jenkins/public/PermissionsCompat/ PermissionsCompat.zip latest version *)
>   Note: both versions used should be the same
>3. Put both extracted jar-Files into your plugins directory
>   Note: - PermissionsEx.jar is the PEX plugin iteself,
>         - Permissions.jar (formally known as PermissionsCompat.jar) is the compatibility layer to TheYeti Permissions
>         - Make shure that there is not other Permissions plugin present or duplicates
>
>PEX will automatically deploy configuration files. You dont have to edit those generated config files unless you know what you >are doing or you want to use the mysql connector. See "Configuration" for further details.

>Please make shure that there is no other Permission-Plugin present or you will probably run into problems. Espacially if there is >PermissionsCompat.jar and Permissions.jar present you have most likely not followed the installation instructions correctly.

>*) - suffix master is the current master branch on github. If you want to use a specific version then download the
>     specific fileset.
>   - suffix experimental represents the current experimental branch on github. This is only for testing.
>     It is recommended to not use this branch in a productional environment.
>   - suffix HEAD represents the latest master branch commit of PermissionsEx/PermissionsCompat
     
>You may want to use a specific version as recommended in bukkit forums because it may happen that HEAD or a higher
>version as posted on bukkit thread 
>http://forums.bukkit.org/threads/admn-dev-permissionsex-pex-v1-11-tomorrow-is-today-733-860.18140/
>is currently under development and not yet released or QA'd