Modifyworld is a very powerful PermissionsEx feature.  When enabled, it allows you very fine grained control over what players can do in your world, what will affect them, what items and blocks they are allowed to have, and what items or blocks they can use on other blocks and items (don't want them using a stone pickaxe on wood?  You can block it with modifyworld!).

For example, a new player joins your server and you didn't notice it because you where AFK.  With the right permissions configuration for ModifyWorld, they will be unable to do anything unless you promote or change their group!

## Contents<a name="Index">
* <a href="#mw-notes">Modifyworld Notes</a>
    * <a href="#mw-important-notes">**IMPORTANT NOTICES**</a>
* <a href="#mw-configuration">Configuration</a>
    * <a href="#mw-configuration-props">Configuration Properties</a>
* <a href="#metadata_notes">Metadata Notes</a>
* <a href="#Generic">Generic Nodes</a>
* <a href="#Blocks">Block Nodes</a>
* <a href="#Items">Item Nodes</a>
* <a href="#Entities">Entity Nodes</a>
    * <a href="#Entities-values">Possible &lt;entityName&gt; Values</a>
* <a href="#Vehicles">Vehicle Nodes</a>

## Modifyworld Notes<a name="mw-notes"></a> <a href="#Index">(top)</a>

This section **requires** that you have **at least read the [[Basic Permissions Setup]]**, which includes a basic structured group layout that allows the default group to only chat. 

By default, PEX doesn't restrict the default group.  This is by design.  You should change the default group according to your needs before using it to get used to the command layout.

* <b>Modifyworld is disabled by default.</b>  To enable it, check _plugins/Modifyworld/config.yml_ (look Configuration section below)
* To negate a node (-) to disallow a feature to a user/group. Use the wildcard symbol * to include all subnodes.
* Per the [[Regex section on the Advanced Permissions Setup page|Advanced-permissions-setup#wiki-pex-regex]], you can specify multiple items within a single line.  To do this, put the item codes/names in parentheses, separated by a pipe character (a shift-backslash on most US keyboard layouts).  For example, <code>(260|296|297)</code> will match apples, wheat, and bread)

### IMPORTANT NOTICES<a name="mw-important-notes"></a> <a href="#Index">(top)</a>
* Thanks to Bukkit user @Tang we were notified about one issue with `modifyworld.blocks.place.<blockid>`:  If you remove `modifyworld.*` from a group, for the group to place blocks, you will need to specify what blocks the group is allowed to place other blocks on using the `modifyworld.blocks.interact.<blockid>` (alternately you can use a wildcard for the block ID with ``modifyworld.blocks.interact.*`) in addition to the `modifyworld.blocks.place.<blockid>` for the blocks the group is allowed to place.  This is because Bukkit checks first for onPlayerInteract() then for onBlockPlace().
    * For example, when trying to place a sand block (12) on a grass block (2), the permission node checks are `"modifyworld.blocks.interact.2` then `modifyworld.blocks.place.12`
* In some situations where you are allowing only certain interactions, placements, etc, the allow nodes need to have the item id **AND** the item name for it to work.  Example:  <code>- modifyworld.blocks.interact.54</code> will not work, but  <code>- modifyworld.blocks.interact.(54|chest)</code> will (or you can use two separate lines, one for 54 and one for chest).

## Configuration<a name="mw-configuration"></a> <a href="#Index">(top)</a>
Modifyworld configuration are stored in plugins/Modifyworld/config.yml 
 
An example ModifyWorld config file:  
<pre>enable: false
informPlayers: true
itemRestrictions: true
whitelist: false
messages:
    prohibitedItem: You have prohibited item "%s".
    whitelist: You are not allowed to join this server. Goodbye!
    permissionDenied: Sorry, you don't have enough permissions
use-material-names: true
drop-restricted-item: false
item-use-check: false
</pre>

### Configuration Properties<a name="mw-configuration-props"></a> <a href="#Index">(top)</a>
<table width="100%">
<thead>
<tr>
  <th width="20%">Property</th><th>Default Value</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td>informPlayers</td>
  <td>false</td>
  <td>Informs players if/when their permissions change</td>
</tr>
<tr>
  <td>enable</td>
  <td>false</td>
  <td>Enables or disables ModifyWorld</td>
</tr>
<tr>
  <td>itemRestrictions</td>
  <td>false</td>
  <td>Enable/disable item restrictions.  If this is enabled, items not configured to be allowed will be removed from the players inventory as soon as they attempt to hold it</td>
</tr>
<tr>
  <td>messages.prohibitedItem</td>
  <td>You have prohibited item "%s".</td>
  <td>Message sent to players who have disallowed item(s)</td>
</tr>
<tr>
  <td>messages.whitelist</td>
  <td>You are not allowed to join this server. Goodbye!</td>
  <td>Message sent to clients not on the whitelist</td>
</tr>
<tr>
  <td>messages.permissionDenied</td>
  <td>Sorry, you don't have enough permissions</td>
  <td>What is sent to players trying to do something they are not allowed to</td>
</tr>
<tr>
  <td>whitelist</td>
  <td>false</td>
  <td>Enable/disable the whitelisting feature</td>
</tr>
<tr>
  <td>drop-restricted-item</td>
  <td>false</td>
  <td>If true, restricted items will be "ejected" from the player as if they dropped the items.  If false, the items will just dissappear.</td>
</tr>
<tr>
  <td>use-material-names</td>
  <td>true</td>
  <td>If true, modifyworld will use item names (dirt) instead of item numbers (3) when checking the permission nodes</td>
</tr>
<tr>
  <td>check-metadata (REMOVED AS OF VERSION 1.19.1)</td>
  <td>false</td>
  <td>If true, modifyworld will use the meta-data for blocks and items in the permissions checks.  <b>This means that your nodes may need a <code>:*</code> or <code>.*</code> added to the end of them!</b></td>
</tr>
<tr>
    <td>item-use-check</td>
    <td>false</td>
    <td>If true, modifyworld will enable the modifyworld.item.use.&lt;itemid&gt;.on.block.&lt;blockid&gt; node and check for rights to use &lt;itemid&gt; on &lt;blockid&gt;.  Note that this basically replaces the modifyworld.interact.&lt;entityName&gt; checks.</td>
</tbody>
</table>

## Metadata Notes<a name="metadata_notes"></a> <a href="#Index">(top)</a>
Starting with release 1.19.1, metadata handling has been changed a bit.

There is no longer a need to specifically turn on metadata handling for modifyworld.  However, a lot of blocks and items have metadata that one might not expect, or now has metadata due to changes in minecraft and bukkit.

A few examples are leaf blocks (each type has it's own value), planks (for the different colours), and sandstone (the different designs).

For item ID's that have metadata, using `:*` will cover all possible values for the metadata.  For nodes that cover multiple items/blocks where some have metadata and others do not, the regex value of `:?*` will cover ID's that have metadata and ID's that do not.

If in doubt, [[turning on debug|Troubleshooting-and-FAQ#wiki-pex-debug]] will show what is being looked for.

## Generic Nodes<a name="Generic"></a> <a href="#Index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">Permission node</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>modifyworld.login</code></td>
    <td>Allow/disallow a user/group to join your server. You need <code>whitelist: true</code> to make it work.</td>
</tr>
<tr>
    <td><code>modifyworld.chat</code></td>
    <td>Allow a player to write messages in public chat</td>
</tr>
<tr>
    <td><code>modifyworld.sneak</code></td>
    <td>Player can crouch (check your Minecraft client config for the key) <b><i>NOTE: Per https://github.com/PEXPlugins/PermissionsEx/issues/78, the node is here but it doesn't work due to a lack of support in Bukkit</b></i></td>
</tr>
<tr>
    <td><code>modifyworld.sprint</code></td>
    <td>Player can sprint (double tap your forward key) <b><i>NOTE: Per http://github.com/t3hk0d3/PermissionsEx/issues/78, the node is here but it doesn't work due to a lack of support in Bukkit</b></i></td>
</tr>
<tr>
    <td><code>modifyworld.chat.private</code></td>
    <td>Player can send private messages (using /tell)</td>
</tr>
<tr>
    <td><code>modifyworld.usebeds</code></td>
    <td>Player can use beds</td>
</tr>
<tr>
    <td><code>modifyworld.bucket.empty.&lt;fluid&gt;</code></td>
    <td>Player can empty buckets.<br/>
    <code>&lt;fluid&gt;</code> can be <code>water</code> or <code>lava</code></td>
</tr>
<tr>
    <td><code>modifyworld.bucket.fill.&lt;fluid&gt;</code></td>
    <td>Player can fill buckets<br/>
<code>&lt;fluid&gt;</code> could be: <code>water</code>, <code>lava</code> or <code>air</code> (air = milk)</td>
</tr>
<tr>
    <td><code>modifyworld.digestion</code></td>
    <td>Allows players' energy bar to deplete. A popular application of this would be to do    -modifyworld.digestion to disable energy consumption whilst still enabling modifyworld.*</td>
</tr>
</table>

## Block Nodes <a name="Blocks"></a> <a href="#Index">(top)</a>
**See &lt;blockid&gt; values:** http://www.minecraftwiki.net/wiki/Data_values#Block_IDs_.28Minecraft_Beta.29

<table width="100%">
<tr>
    <th width="35%">Permission node</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>modifyworld.blocks.destroy.&lt;blockid&gt;</code></td>
    <td>Player can break <code>&lt;blockid&gt;</code>. It's also possible to specify <code>&lt;blockid&gt;</code> by name.  Example: <code>modifyworld.blocks.destroy.stone</code></td>
</tr>
<tr>
    <td><code>modifyworld.blocks.place.&lt;blockid&gt;</code></td>
    <td>Player can place <code>&lt;blockid&gt;</code>.  <b>NOTICE:</b> This permission requires <code>modifyworld.blocks.interact.&lt;blockid&gt;</code> to work properly.</td>
</tr>
<tr>
    <td><code>modifyworld.blocks.interact.&lt;blockid&gt;</code></td>
    <td>Player can interact with <code>&lt;blockid&gt;</code> (use levers, press buttons, etc.)</td>
</tr>
</table>

## Item Nodes <a name="Items"></a> <a href="#Index">(top)</a>
**See &lt;itemid&gt; values:** http://www.minecraftwiki.net/wiki/Data_values#Item_IDs

<table width="100%">
<tr>
    <th width="35%">Permission node</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>modifyworld.items.craft.&lt;itemid&gt;</code></td>
    <td>Player can craft <code>&lt;itemid&gt;</code>.</td>
</tr>
<tr>
    <td><code>modifyworld.items.drop.&lt;itemid&gt;</code></td>
    <td>Player can drop <code>&lt;itemid&gt;</code>.</td>
</tr>
<tr>
    <td><code>modifyworld.items.enchant.&lt;itemid&gt;</code></td>
    <td>Player can enchant <code>&lt;itemid&gt;</code>.</td>
</tr>
<tr>
    <td><code>modifyworld.items.have.&lt;itemid&gt;</code></td>
    <td>Player can hold <code>&lt;itemid&gt;</code> in hand.  <code>itemRestrictions: true</code> need to be set for this to work.</td>
</tr>
<tr>
    <td><code>modifyworld.items.pickup.&lt;itemid&gt;</code></td>
    <td>Player can pickup <code>&lt;itemid&gt;</code>. Also it's possible to specify <code>&lt;itemid&gt;</code> by name, example: <code>modifyworld.items.pickup.diamondpickaxe</code></td>
</tr>
<tr>
    <td><code>modifyworld.item.use.&lt;itemid&gt;.on.block.&lt;blockid&gt;</code></td>
    <td>Player can use &lt;itemid&gt; on block &lt;blockid&gt;.  <code>item-use-check: true</code> need to be set for this to work and is check in addition to the modifyworld.interact.&lt;entityName&gt; checks</td>
</tr>
</table>

## Entity Nodes<a name="Entities"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">Permission node</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>modifyworld.damage.deal.&lt;entityName&gt;</code></td>
    <td>Player can deal damage to <code>&lt;entityName&gt;</code> (e.g. skeleton, spider, creeper, cow, pig, minecart, etc)</td>
</tr>
<tr>
    <td><code>modifyworld.damage.take.&lt;entityName&gt;</code></td>
    <td>Player can take damage from <code>&lt;entityName&gt;</code></td>
</tr>
<tr>
    <td><code>modifyworld.mobtarget.&lt;entityName&gt;</code></td>
    <td>Player can be targeted by <code>&lt;entityName&gt;</code></td>
</tr>
<tr>
    <td><code>modifyworld.interact.&lt;entityName&gt;</code></td>
    <td>Player can interact with <code>&lt;entityName&gt;</code></td>
</tr>
<tr>
    <td><code>modifyworld.tame.&lt;entityName&gt;</code></td>
    <td>Player can tame <code>&lt;entityName&gt;</code>. This permission won't give you ability to tame animals or mobs that are not normally tameable (no pet creepers).  Currently, this means only <code>animal.wolf</code> has any effect.</td>
</tr>
</table>

### Possible &lt;entityName&gt; values<a name="Entities-values"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">entityName</td>
    <th>Description</td>
</tr>
<tr>
    <td colspan="2"><strong>Players and Wolves</strong></td>
</tr>
<tr>
    <td><code>player.&lt;playerName&gt;</code></td>
    <td>Player called <code>&lt;playerName&gt;</code>. (Example: <code>player.t3hk0d3</code>)</td>
</tr>
<tr>
    <td><code>group.&lt;groupName&gt;</code></td>
    <td>Any member of <code>&lt;groupName&gt;</code> group. (Example: <code>group.admins</code>)</td>
</tr>
<tr>
    <td><code>animal.wolf</code></td>
    <td>Wild wolf</td>
</tr>

<tr>
    <td><code>animal.wolf.&lt;playerName&gt;</code></td>
    <td>Wolf tamed by <code>&lt;playerName&gt;</code> (Example: <code>wolf.t3hk0d3</code>)</td>
</tr>
<tr>
    <td><code>animal.ocelot</code></td>
    <td>Wild ocelot (cat)</td>
</tr>
<tr>
    <td><code>animal.ocelot.&lt;playerName&gt;</code> </td>
    <td>Tamed cat (ocelot)<br/>Example: <code>animal.ocelot.t3hk0d3</code></td>
</tr>
<tr>
    <td><code>npc.villager</code></td>
    <td>Not related to Bert</td>
</tr>
<tr>
    <td><code>snowman</code></td>
    <td>Not related Frosty</td>
</tr>
<tr>
    <td><code>irongolem</code></td>
    <td>Defenders of the Villagers</td>
</tr>
<tr>
    <td colspan="2"><strong>Animals</strong></td>
</tr>
<tr>
    <td><code>animal.chicken</code></td>
    <td>cluck-cluck</td>
</tr>
<tr>
    <td><code>animal.cow</code></td>
    <td>Mooo</td>
</tr>
<tr>
    <td><code>animal.mushroomcow</code></td>
    <td>Mooshroom</td>
</tr>


<tr>
    <td><code>animal.pig</code></td>
    <td>Pig</td>
</tr>
<tr>
    <td><code>animal.sheep</code></td>
    <td>Sheep</td>
</tr>
<tr>
    <td><code>animal.squid</code></td>
    <td>Squid</td>
</tr>
<tr>
    <td colspan="2"><strong>Monsters</strong></td>
</tr>
<tr>
    <td><code>monster.blaze</code></td>
    <td>Pyros, every one...</td>
</tr>
<tr>
    <td><code>monster.cavespider</code></td>
    <td>Worse than spiders</td>
</tr>
<tr>
    <td><code>monster.creeper</code></td>
    <td>SssssSSSssss</td>
</tr>
<tr>
    <td><code>monster.enderman</code></td>
    <td>Don't look at them directly</td>
<tr>
    <td><code>monster.ghast</code></td>
    <td>AWWWWWWW</td>
</tr>
<tr>
    <td><code>monster.giant</code></td>
    <td>Giant Zombie</td>
</tr>
<tr>
    <td><code>monster.pigzombie</code></td>
    <td>Pig Zombie, omg</td>
</tr>
<tr>
    <td><code>monster.silverfish</code></td>
    <td>Beware the horde</td>
</tr>
<tr>
    <td><code>monster.skeleton</code></td>
    <td>Them bones, them dry bones...</td>
</tr>
<tr>
    <td><code>monster.slime</code></td>
    <td>Covers regular slimes and magma cubes</td>
</tr>
<tr>
    <td><code>monster.spider</code></td>
    <td>Yep, this is Spider, he is annoying.</td>
</tr>
<tr>
    <td><code>monster.zombie</code></td>
    <td>Brainzzzz...</td>
</tr>
<tr>
    <td colspan="2"><strong>Environment</strong></td>
</tr>
<tr>
    <td><code>starvation</code></td>
    <td>Num nums, or lack there of</td>
</tr>
<tr>
    <td><code>fire</code></td>
    <td>Initial fire damage</td>
</tr>
<tr>
    <td><code>lava</code></td>
    <td>Lava damage. Add firetick too for full protection.</td>
</tr>
<tr>
    <td><code>firetick</code></td>
    <td>Damage from touching fire (or after stepping into lava) over time.</td>
</tr>
<tr>
    <td><code>blockexplosion</code></td>
    <td>Damage from TNT explosion.</td>
</tr>
<tr>
    <td><code>projectile.arrow</code></td>
    <td>Arrows shot at player</td>
</tr>
<tr>
    <td><code>drowning</code></td>
    <td>Failing to grab a breath of fresh air</td>
</tr>
<tr>
    <td><code>fall</code></td>
    <td>Jumping without a parachute</td>
</tr>
<tr>
    <td><code>suicide</td>
    <td>Committing Seppuku</td>
</tr>
<tr>
    <td><code>poison</td>
    <td>Poison potions</td>
</tr>
</table>


## Vehicle Nodes<a name="Vehicles"></a> <a href="#Index">(top)</a>
**NOTE: If you want to have permission to enter or exit a vehicle, you will also need modifyworld.interact.***
<table width="100%">
<tr>
    <th width="35%">Permission node</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>modifyworld.vehicle.destroy</code></td>
    <td>Player can damage vehicles (minecarts for example)</td>
</tr>
<tr>
    <td><code>modifyworld.vehicle.enter</code></td>
    <td>Player can enter vehicles</td>
</tr>
<tr>
    <td><code>modifyworld.vehicle.collide</code></td>
    <td>Player can collide with a vehicle</td>
</tr>
</table>

<table width="100%"><tr><td>Previous: [[ChatManager]], Next: [[Native-API-example]]</td></tr></table>