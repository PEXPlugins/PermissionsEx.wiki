In this tutorial you'll learn "How to subgroup with PermissionsEx"

This tutorial requires that you have successfully completed the [[Basic Permissions Setup]] tutorial.  If you haven't done this yet and you want to start directly with this tutorial, it is not guaranteed that you will understand each step here because this tutorial does not explain the basic PermissionsEx setup.

### Goals
* Setup an Advanced PermissionsEx environment
* Make use of subgrouping

### What is subgrouping?
In the [[Basic Permissions Setup]] we have learned how to setup simple groups. Now we want to have multiple main groups that will contain all needed permissions (PermissionHolders). All childrens (subgroups) will have additional rights depending on their needs.

### What do we need?
We make use of the [[Ranks (Promotion and Demotion)]]-System and [[Commands]] section. The purpose of setting three digit rank numbers was because we can now apply higher rank numbers to parents childs (highest rank number means lowest rank)

### Get it done
<pre>
<strong>Create additional groups:</strong> VIPArea, VIPAreaOwner, VIPAreaMod, VIPAreaBuilder, VIPAreaCitizen
<code>/pex group VIPArea create VIP</code>  
<code>/pex group VIPAreaCitizen create VIP</code>  
<code>/pex group VIPAreaBuilder create VIP</code>  
<code>/pex group VIPAreaMod create VIP</code>  
<code>/pex group VIPAreaOwner create VIP</code>  
</pre>

<strong>Define permissions for groups:</strong> VIPArea, VIPAreaOwner, VIPAreaMod, VIPAreaBuilder, VIPAreaCitizen  
This step is free to decide. Each groupName should be easy to understand what it's purpose. 

E.g. VIPAreaCitiziens wouldn't be able to modify the world only visit the VIPArea.  

Hint: You may want to use WorldGuard for this detailed AreaProtection example.  

You may have noticed that "VIPArea" inherits VIP. VIP is the PermissionHolder group (main group). If you want to seperarate VIP and VIPArea then remove "create VIP" from the first code-line and replace the following "create VIP" with "create VIPArea" and add permissions. VIPArea would be the PermissionsHolder for the following subgorups (VIP&#42; as defined)

Another aproach is inheriting each follower with its predecessor. Inheritance-structure would be  
<code>/pex group VIPArea create VIP</code>  
<code>/pex group VIPAreaCitizen create VIPArea</code>  
<code>/pex group VIPAreaBuilder create VIPAreaCitizen</code>  
<code>/pex group VIPAreaMod create VIPAreaBuilder</code>  
<code>/pex group VIPAreaOwner create VIPMod</code>  

Technically both methods are almost the same but with one difference: Internally each inheritance-queue will be checked more often than using the first one because the first only inherits its PermissionHolder VIP or VIPArea. Large subgroups will be slower in the predecessor example. Please be aware of that.  

<pre>
<strong>Set rankorder</strong>: Remember VIP rank is 800
<code>/pex group VIPArea set rank 810</code>  
<code>/pex group VIPAreaOwner set rank 820</code>  
<code>/pex group VIPAreaMod set rank 830</code>  
<code>/pex group VIPAreaBuilder set rank 840</code>  
<code>/pex group VIPAreaCitizen set rank 850</code>  
</pre>

Now that you have a group called "VIPArea" with rank 810 the promotion-queue will be
default -> Member -> VIPAreaCitizen -> VIPAreaBuilder -> VIPAreaMod -> VIPAreaOwner -> VIPArea -> VIP -> Moderator -> Admins

Easy to use with <code>/pex promote VIPPlayerName</code> or <code>/pex demote VIPPlayerName</code>

This concludes the Advanced PermissionsEx Setup tutorial.  

### File Backend
Here is the new version of the permissions.yml after using the above commands.  Again, note the capitalization and indentation of the various headings.
<pre>groups:
    default:
        default: true
        options:
            rank: '1000'
        permissions:
        - modifyworld.chat
    Member:
        prefix: '&0(&8M&7ember&0)&7 '
        permissions:
        - modifyworld.*
        options:
            rank: '900'
    VIP:
        prefix: '&0(&eVIP&0)&7 '
        permissions:
        - -modifyworld.mobtarget.monster.creeper
        - modifyworld.*
        options:
            rank: '800'
    Moderator:
        prefix: '&0(&1Moderator&0)&7 '
        permissions:
        - -modifyworld.mobtarget.*
        - modifyworld.*
        options:
            rank: '100'
    Admins:
        prefix: '&0(&4Admins&0)&7 '
        permissions:
        - -modifyworld.mobtarget.*
        - '*'
        options:
            rank: '0'
    VIPArea:
        inheritance:
        - VIP
        options:
            rank: '810'
    VIPAreaCitizen:
        inheritance:
        - VIP
        options:
            rank: '850'
    VIPAreaBuilder:
        inheritance:
        - VIP
        options:
            rank: '840'
    VIPAreaMod:
        inheritance:
        - VIP
        options:
            rank: '830'
    VIPAreaOwner:
        inheritance:
        - VIP
        options:
            rank: '820'
users:
    AnotherPlayer:
        group:
        - default
    YourPlayerName:
        group:
        - Admins</pre>

If you have any further questions that isn't included in the next section feel free to ask in #permissionsex on esper.net  

<table width="100%"><tr><td>Previous: [[Basic Permissions Setup]], Next: [[Migrate-from-Permissions]]</td></tr></table>