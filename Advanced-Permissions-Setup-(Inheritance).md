In this tutorial you'll learn "How to subgroup with PermissionsEx"

This tutorial requires that you have successfully completed the [[Basic Permissions Setup]] tutorial.  If you haven't done this yet and you want to start directly with this tutorial, it is not guaranteed that you will understand each step here because this tutorial does not explain the basic PermissionsEx setup.

### Goals
* Setup an Advanced PermissionsEx environment
* Make use of subgrouping

### What is subgrouping, AKA inheritance?
In the [[Basic Permissions Setup]] we have learned how to setup simple groups. Now we want to have multiple main groups that will contain all needed permissions (PermissionHolders). All children (subgroups) will have additional rights depending on their needs.

### What do we need?
We make use of the [[Ranks (Promotion and Demotion)]]-System and [[Commands]] section.  The purpose of setting three digit rank numbers was because we can now apply higher rank numbers to the parents children (highest rank number means lowest rank)

### Get it done

<strong>Create additional groups:</strong> VIPArea, VIPAreaOwner, VIPAreaMod, VIPAreaBuilder, VIPAreaCitizen
<code>/pex group VIPArea create VIP</code>  
<code>/pex group VIPAreaCitizen create VIP</code>  
<code>/pex group VIPAreaBuilder create VIP</code>  
<code>/pex group VIPAreaMod create VIP</code>  
<code>/pex group VIPAreaOwner create VIP</code>  

<strong>Define permissions for groups:</strong> VIPArea, VIPAreaOwner, VIPAreaMod, VIPAreaBuilder, VIPAreaCitizen  
You can make the group names anything you want, but it's strongly suggested to make the names meaningful.

E.g. VIPAreaCitiziens wouldn't be able to modify the world only visit the VIPArea.  

Hint: You may want to use the WorldGuard plugin for this detailed prea protection example.  

You may have noticed that "VIPArea" inherits VIP. VIP is the PermissionHolder group (main group). If you want to separate VIP and VIPArea then remove "create VIP" from the first code-line and replace the following "create VIP" with "create VIPArea" and add permissions. VIPArea would be the PermissionsHolder for the following subgroups (VIP&#42; as defined)

Another approach is inheriting each follower with its predecessor. Inheritance-structure would be  
<code>/pex group VIPArea create VIP</code>  
<code>/pex group VIPAreaCitizen create VIPArea</code>  
<code>/pex group VIPAreaBuilder create VIPAreaCitizen</code>  
<code>/pex group VIPAreaMod create VIPAreaBuilder</code>  
<code>/pex group VIPAreaOwner create VIPMod</code>  

Technically both methods are almost the same but with one difference: Internally, each inheritance-queue will be checked more often than using the first one because the first only inherits its PermissionHolder VIP or VIPArea.  Large subgroups will be slower in the previous example.

<pre>
<strong>Set rankorder</strong>: Remember VIP rank is 800
<code>/pex group VIPArea set rank 810</code>  
<code>/pex group VIPAreaOwner set rank 820</code>  
<code>/pex group VIPAreaMod set rank 830</code>  
<code>/pex group VIPAreaBuilder set rank 840</code>  
<code>/pex group VIPAreaCitizen set rank 850</code>  
</pre>

Now that you have a group called "VIPArea" with rank 810, the promotion queue will be default -> Member -> VIPAreaCitizen -> VIPAreaBuilder -> VIPAreaMod -> VIPAreaOwner -> VIPArea -> VIP -> Moderator -> Admins

This is easy to use with <code>/pex promote VIPPlayerName</code> or <code>/pex demote VIPPlayerName</code>

### Important Note When Using a File Backend Configuration
When PEX evaluates permissions, it will evaluate the current group permissions first before permissions that have been inherited from parent groups.  For example, consider this group setting:
<pre>    Moderator:
        prefix: '&0(&1Moderator&0)&7 '
        permissions:
        - -modifyworld.mobtarget.*
        - modifyworld.*
        options:
            rank: '100'
    Admins:
        prefix: '&0(&4Admins&0)&7 '
        inheritance:
        - Moderator
        permissions:
        - '*'</pre>
Place a player in the admins group and have a creeper attempt to target them (modifyworld.mobtarget.monster.creeper).  PEX and modifyworld will check for the node and find * first as the player is a member of the admins group, which has the * node (match everything).  Per the file backend notes on the [[Plugin Configuration]] page, PEX will find the first matching node (*) and stop there, never finding the -modifyworld.mobtarget.* node.

This concludes the Advanced PermissionsEx Setup (Inheritance) tutorial.  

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
            rank: '1'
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
And this is how the file looks to PEX after being parsed.  **Use an on-line YAML checker to verify your permissions file looks similar.  If it does not, PEX will not work as expected and may throw all kinds of exception errors!**
<pre>{
  "users": {
    "AnotherPlayer": {
      "group": [
        "default"
      ]
    }, 
    "YourPlayerName": {
      "group": [
        "Admins"
      ]
    }
  }, 
  "groups": {
    "Member": {
      "prefix": "&0(&8M&7ember&0)&7 ", 
      "options": {
        "rank": "900"
      }, 
      "permissions": [
        "modifyworld.*"
      ]
    }, 
    "VIPAreaCitizen": {
      "options": {
        "rank": "850"
      }, 
      "inheritance": [
        "VIP"
      ]
    }, 
    "VIPAreaOwner": {
      "options": {
        "rank": "820"
      }, 
      "inheritance": [
        "VIP"
      ]
    }, 
    "default": {
      "default": true, 
      "options": {
        "rank": "1000"
      }, 
      "permissions": [
        "modifyworld.chat"
      ]
    }, 
    "VIP": {
      "prefix": "&0(&eVIP&0)&7 ", 
      "options": {
        "rank": "800"
      }, 
      "permissions": [
        "-modifyworld.mobtarget.monster.creeper", 
        "modifyworld.*"
      ]
    }, 
    "Moderator": {
      "prefix": "&0(&1Moderator&0)&7 ", 
      "options": {
        "rank": "100"
      }, 
      "permissions": [
        "-modifyworld.mobtarget.*", 
        "modifyworld.*"
      ]
    }, 
    "Admins": {
      "prefix": "&0(&4Admins&0)&7 ", 
      "options": {
        "rank": "0"
      }, 
      "permissions": [
        "-modifyworld.mobtarget.*", 
        "*"
      ]
    }, 
    "VIPAreaBuilder": {
      "options": {
        "rank": "840"
      }, 
      "inheritance": [
        "VIP"
      ]
    }, 
    "VIPAreaMod": {
      "options": {
        "rank": "830"
      }, 
      "inheritance": [
        "VIP"
      ]
    }, 
    "VIPArea": {
      "options": {
        "rank": "810"
      }, 
      "inheritance": [
        "VIP"
      ]
    }
  }
}</pre>

If you have any further questions that isn't included in the next section, feel free to ask in #permissionsex on esper.net

<table width="100%"><tr><td>Previous: [[Basic Permissions Setup]], Next: [[Migrate-from-Permissions]]</td></tr></table>