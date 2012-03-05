# Contents <a name="wiki-index"></a>
* <a href="#preparations">Preparation</a>
  * <a href="#goals">Example Goals</a>
      * <a href="#basic-setup">Setup a basic and simple permissions infrastructure</a>
      * <a href="#additional-groups">Create additional groups</a>
      * <a href="#set-rank-order">Setup rank order</a>
      * <a href="#prefixes">Add fancy prefixes!</a>
      * <a href="#group-permissions">Add permissions to each group</a>
      * <a href="#environment-testing">Testing your environment</a>
* <a href="#file-backend-example">File Backend Example</a>

## Preparations <a name="preparations"></a> <a href="#index">(top)</a>
*   Install ([[Installation]]) and configure ([[Plugin Configuration]]) PermissionsEx (**Make sure to read the section about permission order in the [[Plugin Configuration]] section**)
*   **OPTIONAL**: Activate [[ModifyWorld]] by editing _plugins/Modifyworld/config.yml_ (set <code>enable: true</code>)
*   Start your server instance
*   Via the console, create a group called "Admins".  Add yourself to "Admins" group and add "permissions.&#42;" permission (see [[Commands]] section))
*   Start your Minecraft client and connect to your server
*   Open up the [[Commands]] section in a separate window
*   Read the "Basic PermissionsEx Setup example"

## Goals <a name="goals"></a> <a href="#index">(top)</a>
*   Setup a basic and simple permissions infrastructure
*   Create additional groups: Member, VIP, Moderator
*   "Default" is able to chat but cannot modify anything and doesn't have a prefix
*   "Member" is Trusted group.  Those players can modify the world and have a colored prefix "&0(&8M&7ember&0)&7 "
*   "VIP" inherits "Member".  Those players will have a prefix "&0(&eVIP&0)&7 ".  You can add special attributes or permissions to this Group if you like.
*   "Moderator" is a separate group.  This group has its own permissions and does not inherit any group.  This prevents you from doing stuff like "Members" shouldn't be able to use or have happen, but "Moderators" should.  (e.g. <code>-modifyworld.mobtarget.monster.creeper</code>)
*   "Admins" are Superusers.  They get a fancy prefix like "&0(&4Admins&0)&7 ".
*   **OPTIONAL**: Remove <code>modifyworld.&#42;</code> permission from "default" group
*   **OPTIONAL**: Add <code>modifyworld.chat</code> permission to "default" group
*   Testing your environment

### Setup a basic and simple permissions infrastructure <a name="basic-setup"></a> <a href="#index">(top)</a>
Create the "Admins" group via the console with <code>pex group Admins create</code>, then add "permissions.&#42;" permission to this group with <code>pex group Admins add "permissions.&#42;"</code>.  Add yourself to this group with <code>pex user YourPlayerName group set Admins</code> as well.

Now connect to your server and create groups Member, VIP and Moderator.

Note:  The following assumes that you are entering the commands from in-game.  All these commands can also be used from the console, just remove the / at the beginning of the line.

### Create additional groups: Member, VIP, Moderator <a name="additional-groups"></a> <a href="#index">(top)</a>
<code>/pex group Member create</code>  
<code>/pex group VIP create Member</code>  
<code>/pex group Moderator create</code>  

Now we are setting ranks ([[Ranks (Promotion and Demotion)]]) to those groups to set the Rank order to  
Member -> VIP -> Moderator -> Admins  

### Set rank order <a name="set-rank-order"></a> <a href="#index">(top)</a>
<code>/pex group default set rank 1000</code>  
<code>/pex group Member set rank 900</code>  
<code>/pex group VIP set rank 800</code>  
<code>/pex group Moderator set rank 100</code>  
<code>/pex group Admins set rank 0</code>  

Rank 100 is now the highest promotion status.  Be aware that you can't promote a user to your own group (in this example, Admins, rank 0).  This will prevent you from accidentally promoting a user to Admins. If you wish to set his/her group to Admins then set it directly through command <code>/pex user PlayerName group set Admins</code>.  

### Add fancy prefixes! <a name="prefixes"></a> <a href="#index">(top)</a>
<code>/pex group Member prefix "&0(&8M&7ember&0)&7 "</code>  
<code>/pex group VIP prefix "&0(&eVIP&0)&7 "</code>  
<code>/pex group Moderator prefix "&0(&1Moderator&0)&7 "</code>  
<code>/pex group Admins prefix "&0(&4Admins&0)&7 "</code>  
  
### Add permissions to each group <a name="group-permissions"></a> <a href="#index">(top)</a>
If you not already have done so remove defaults modifyworld.&#42; permission.  If you have not enabled [[ModifyWorld]], the `modifyworld.&#42;` lines can be skipped.

<code>/pex group default remove modifyworld.&#42;</code>  
<code>/pex group default add modifyworld.chat</code>  
<code>/pex group Member add modifyworld.&#42;</code>  
<code>/pex group VIP add modifyworld.&#42;</code>  
<code>/pex group VIP add "-modifyworld.mobtarget.monster.creeper"</code>  
<code>/pex group Moderator add "modifyworld.&#42;"</code>  
<code>/pex group Moderator add "-modifyworld.mobtarget.&#42;"</code>  
<code>/pex group Admins add "permissions.&#42;"</code>  
<code>/pex group Admins add "-modifyworld.mobtarget.&#42;"</code>  

Now test your environment and switch to your server console

### Testing your environment (Checklist) <a name="environment-testing"></a> <a href="#index">(top)</a>
<code>/pex user YourPlayerName group set default</code>
<ul>
   <li>Check if you can chat</li>
   <li>Check if the right prefix is shown in the chat window</li>
   <li>Try to destroy a block</li>
   <li>Run into a creeper! (Don't be afraid, it will not be able to target you, nor can you harm it)</li>
</ul>

<code>/pex user YourPlayerName group set Member</code>
<ul>
  <li>Check if you can chat</li>
  <li>Check if the right prefix is shown in chat window</li>
  <li>Check if you can modify the world like breaking a block (outside your spawn area ^^)</li>
</ul>

<code>/pex user YourPlayerName group set VIP</code>
<ul>
  <li>Check if you can chat</li>
  <li>Check if the right prefix is shown in chat window</li>
  <li>Check if you can modify the world like breaking a block (outside your spawn area ^^)</li>
  <li>Run into a creeper! (Don't be afraid, it will not be able to target you, but you are able to damage them.  How unfair! :3)</li>
  <li>Time to "pay-back" those creepers for destroying your house countless times! ;)</li>
</ul>

<code>/pex user YourPlayerName group set Admins</code>
<ul>
  <li>Check if you can chat</li>
  <li>Check if the right prefix is shown in chat window</li>
  <li>Check if you can modify the world like breaking a block (outside your spawn area ^^)</li>
  <li>Check if you are now able to do everything</li>
  <li>Check if you will be targeted by any mobs (shouldn't work ^^)</li>
</ul>

Note: For this step, you will be creating a "virtual" user.  Or have a friend join the server and use them as the test subject (It's for Science!)

<code>/pex user AnotherPlayer group set default</code>
<ul>
  <li>Check if the promotion/demotion queue is working</li>
  <li>Execute in-game <code>/pex promote AnotherPlayer</code> as long as pex tells you "cannot promote AnotherPlayer" (you shouldn't be able to promote em to your group Admins), check rankorder</li>
  <li>Execute in-game <code>/pex demote AnotherPlayer</code> until they are in the default group, check rankorder</li>
  <li>If the player was virtual, remove them afterwards with <code>/pex user AnotherPlayer delete</li> if you so desire.
  <li>If the player was real, check every group to verify that it is working as it should (see the Goals list)</li>
</ul>

### File Backend Example<a name="file-backend-example"></a> <a href="#index">(top)</a>
For reference, following the example above will result in the following permissions.yml file.  If you use this as an example for making your permissions file, make note of the indenting and capitalization of the various header names:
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
        - permissions.&#42;
        options:
            rank: '0'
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
    "default": {
      "default": true, 
      "options": {
        "rank": "1000"
      }, 
      "permissions": [
        "modifyworld.chat"
      ]
    }, 
    "Member": {
      "prefix": "&0(&8M&7ember&0)&7 ", 
      "options": {
        "rank": "900"
      }, 
      "permissions": [
        "modifyworld.*"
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
        "permissions.*"
      ]
    }
  }
}</pre>

This concludes this tutorial. You may want to continue now with the [[Advanced Permissions Setup (Inheritance)]] example where you will learn how to subgroup your groups.  

If you have any further questions that isn't included in the next section feel free to ask in #permissionsex on esper.net

<table width="100%"><tr><td>Previous: [[Plugin Configuration]], Next: [[Advanced Permissions Setup (Inheritance)]]</td></tr></table>