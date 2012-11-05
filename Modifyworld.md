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
    * <a href="#Vehicle-values">Possible &lt;vehicleName&gt; Values</a>
* <a href="#Materials">Material Names</a>

## Modifyworld Notes<a name="mw-notes"></a> <a href="#Index">(top)</a>

This section **requires** that you have **at least read the [[Basic Permissions Setup]]**, which includes a basic structured group layout that allows the default group to only chat. 

By default, PEX doesn't restrict the default group.  This is by design.  You should change the default group according to your needs before using it to get used to the command layout.

* <b>Modifyworld is disabled by default.</b>  To enable it, check _plugins/Modifyworld/config.yml_ (look Configuration section below)
* To negate a node (-) to disallow a feature to a user/group. Use the wildcard symbol * to include all subnodes.
* `use-material-names` defaults to `true`, meaning any numerical item ID will not be checked until it is set to `false`.
* Per the [[Regex section on the Advanced Permissions Setup page|Advanced-permissions-setup#wiki-pex-regex]], you can specify multiple items within a single line.  To do this, put the item codes/names in parentheses, separated by a pipe character (a shift-backslash on most US keyboard layouts).  For example, <code>(260|296|297)</code> will match apples, wheat, and bread if `use-material-names` is `false`.

### IMPORTANT NOTICES<a name="mw-important-notes"></a> <a href="#Index">(top)</a>
* Thanks to Bukkit user @Tang we were notified about one issue with `modifyworld.blocks.place.<blockid>`:  If you remove `modifyworld.*` from a group, for the group to place blocks, you will need to specify what blocks the group is allowed to place other blocks on using the `modifyworld.blocks.interact.<blockid>` (alternately you can use a wildcard for the block ID with ``modifyworld.blocks.interact.*`) in addition to the `modifyworld.blocks.place.<blockid>` for the blocks the group is allowed to place.  This is because Bukkit checks first for onPlayerInteract() then for onBlockPlace().
    * For example, when trying to place a sand block on a grass block, the permission node checks are `modifyworld.blocks.interact.grass` then `modifyworld.blocks.place.sand`. Consider the block being targeted with this action - the `interact` permission is required for the block that is targeted with right-click, and thus could be to the side or above the placed block.
* **Metadata can appear on a lot of blocks and items that you might not expect, please make sure you read [[the section on Metadata|modifyworld#wiki-metadata_notes]] and check the debug output before posting in the forums!**

## Configuration<a name="mw-configuration"></a> <a href="#Index">(top)</a>
Modifyworld configuration are stored in plugins/Modifyworld/config.yml 
 
An example ModifyWorld config file:  
<pre>informPlayers: true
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
  <td>itemRestrictions</td>
  <td>false</td>
  <td>Enable/disable item restrictions. If this is enabled, items not configured to be allowed will be removed from the player's inventory if it's found.</td>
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

**Many blocks that you might not expect can have metadata, such as chests and doors that are freshly placed but have not been opened yet.  When in doubt and you can't get a permission node, [[turning on debug|Troubleshooting-and-FAQ#wiki-pex-debug]] will show what is being looked for.  Please do this before posting in the forums, I can't stress this enough.  Metadata is a very large stumbling block for many new users to PEX.**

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
**See <a href="#Materials">Materials</a> for &lt;blockid&gt; values.**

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
**See <a href="#Materials">Materials</a> for &lt;itemid&gt; values.**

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
    <td>Player can have <code>&lt;itemid&gt;</code> in their inventory.  <code>itemRestrictions: true</code> need to be set for this to work.</td>
</tr>
<tr>
    <td><code>modifyworld.items.hold.&lt;itemid&gt;</code></td>
    <td>Player can have <code>&lt;itemid&gt;</code> in their hand.  <code>itemRestrictions: true</code> need to be set for this to work.</td>
</tr>
<tr>
    <td><code>modifyworld.items.pickup.&lt;itemid&gt;</code></td>
    <td>Player can pickup <code>&lt;itemid&gt;</code>. Also it's possible to specify <code>&lt;itemid&gt;</code> by name, example: <code>modifyworld.items.pickup.diamondpickaxe</code></td>
</tr>
<tr>
    <td><code>modifyworld.item.use.&lt;itemid&gt;.on.block.&lt;blockid&gt;</code></td>
    <td>Player can use &lt;itemid&gt; on block &lt;blockid&gt;.  <code>item-use-check: true</code> need to be set for this to work and is check in addition to the modifyworld.interact.&lt;entityName&gt; checks</td>
</tr>
<tr>
    <th colspan="2">As of 1.19.3</th>
</tr>
<tr>
    <td><code>modifyworld.items.use.&lt;itemid&gt;.on.block.&lt;blockid&gt;</code></td>
    <td>Player can use &lt;itemid&gt; on block &lt;blockid&gt;.  <code>item-use-check: true</code> need to be set for this to work and is check in addition to the modifyworld.interact.&lt;entityName&gt; checks</td>
</tr>
<tr>
    <td><code>modifyworld.items.throw.&lt;itemid&gt;</code></td>
    <td>Player may throw eggs, snowballs, splash potions or experience bottles. Potion metadata excludes splash flag: <code>potion:34</code> will match a Splash Potion of Swiftness II.</td>
</tr>
<tr>
    <th colspan="2">As of 1.19.4</th>
</tr>
<tr>
    <td><code>modifyworld.items.take.&lt;itemid&gt;.of.&lt;container&gt;</code></td>
    <td>Player may take items from containers, such as chests.</td>
</tr>
<tr>
    <td><code>modifyworld.items.put.&lt;itemid&gt;.of.&lt;container&gt;</code></td>
    <td>Player may take put items in containers, such as chests.</td>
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
    <td>Player can tame <code>&lt;entityName&gt;</code>. This permission won't give you ability to tame animals or mobs that are not normally tameable (no pet creepers).  Currently, only <code>animal.wolf</code> and <code>animal.ocelot</code> are applicable.</td>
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
    <td><code>modifyworld.vehicle.destroy.&lt;vehicleName&gt;</code></td>
    <td>Player can damage vehicles (minecarts for example)</td>
</tr>
<tr>
    <td><code>modifyworld.vehicle.enter.&lt;vehicleName&gt;</code></td>
    <td>Player can enter vehicles</td>
</tr>
<tr>
    <td><code>modifyworld.vehicle.collide.&lt;vehicleName&gt;</code></td>
    <td>Player can collide with a vehicle</td>
</tr>
</table>
### Possible &lt;vehicleName&gt; values<a name="Vehicle-values"></a> <a href="#index">(top)</a>
<table width="100%">
<tr>
    <th width="35%">vehicleName</td>
    <th>Description</td>
</tr>
<tr>
    <td colspan="2"><strong>Boat</strong></td>
</tr>
<tr>
    <td><code>boat</code></td>
    <td>Not related to the Love Boat</code></td>
</tr>
<tr>
    <td colspan="2"><strong>Minecart</strong></td>
</tr>
<tr>
    <td><code>minecart</code></td>
    <td>Indiana Jones rides in one of these</code></td>
</tr>
</table>

##Material Names<a id="Materials"> </a><a href="#Index">(top)</a>
**If `use-material-names` is `false` use the ID column value. Otherwise use the Name value.**

You can find more detail, including metadata information, at <a href="http://www.minecraftwiki.net/wiki/Data_values">Minecraft Wiki</a>.
<table width="100%">
	<tr>
		<th>Material ID</th>
		<th>Material Name</th>

		<th>Material ID</th>
		<th>Material Name</th>

		<th>Material ID</th>
		<th>Material Name</th>
	</tr>
	<tr>
		<td>
			<code>0</code>
		</td>
		<td>
			<code>air</code>
		</td>

		<td>
			<code>1</code>
		</td>
		<td>
			<code>stone</code>
		</td>

		<td>
			<code>2</code>
		</td>
		<td>
			<code>grass</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>3</code>
		</td>
		<td>
			<code>dirt</code>
		</td>

		<td>
			<code>4</code>
		</td>
		<td>
			<code>cobblestone</code>
		</td>

		<td>
			<code>5</code>
		</td>
		<td>
			<code>wood</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>6</code>
		</td>
		<td>
			<code>sapling</code>
		</td>

		<td>
			<code>7</code>
		</td>
		<td>
			<code>bedrock</code>
		</td>

		<td>
			<code>8</code>
		</td>
		<td>
			<code>water</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>9</code>
		</td>
		<td>
			<code>stationary_water</code>
		</td>

		<td>
			<code>10</code>
		</td>
		<td>
			<code>lava</code>
		</td>

		<td>
			<code>11</code>
		</td>
		<td>
			<code>stationary_lava</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>12</code>
		</td>
		<td>
			<code>sand</code>
		</td>

		<td>
			<code>13</code>
		</td>
		<td>
			<code>gravel</code>
		</td>

		<td>
			<code>14</code>
		</td>
		<td>
			<code>gold_ore</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>15</code>
		</td>
		<td>
			<code>iron_ore</code>
		</td>

		<td>
			<code>16</code>
		</td>
		<td>
			<code>coal_ore</code>
		</td>

		<td>
			<code>17</code>
		</td>
		<td>
			<code>log</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>18</code>
		</td>
		<td>
			<code>leaves</code>
		</td>

		<td>
			<code>19</code>
		</td>
		<td>
			<code>sponge</code>
		</td>

		<td>
			<code>20</code>
		</td>
		<td>
			<code>glass</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>21</code>
		</td>
		<td>
			<code>lapis_ore</code>
		</td>

		<td>
			<code>22</code>
		</td>
		<td>
			<code>lapis_block</code>
		</td>

		<td>
			<code>23</code>
		</td>
		<td>
			<code>dispenser</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>24</code>
		</td>
		<td>
			<code>sandstone</code>
		</td>

		<td>
			<code>25</code>
		</td>
		<td>
			<code>note_block</code>
		</td>

		<td>
			<code>26</code>
		</td>
		<td>
			<code>bed_block</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>27</code>
		</td>
		<td>
			<code>powered_rail</code>
		</td>

		<td>
			<code>28</code>
		</td>
		<td>
			<code>detector_rail</code>
		</td>

		<td>
			<code>29</code>
		</td>
		<td>
			<code>piston_sticky_base</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>30</code>
		</td>
		<td>
			<code>web</code>
		</td>

		<td>
			<code>31</code>
		</td>
		<td>
			<code>long_grass</code>
		</td>

		<td>
			<code>32</code>
		</td>
		<td>
			<code>dead_bush</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>33</code>
		</td>
		<td>
			<code>piston_base</code>
		</td>

		<td>
			<code>34</code>
		</td>
		<td>
			<code>piston_extension</code>
		</td>

		<td>
			<code>35</code>
		</td>
		<td>
			<code>wool</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>36</code>
		</td>
		<td>
			<code>piston_moving_piece</code>
		</td>

		<td>
			<code>37</code>
		</td>
		<td>
			<code>yellow_flower</code>
		</td>

		<td>
			<code>38</code>
		</td>
		<td>
			<code>red_rose</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>39</code>
		</td>
		<td>
			<code>brown_mushroom</code>
		</td>

		<td>
			<code>40</code>
		</td>
		<td>
			<code>red_mushroom</code>
		</td>

		<td>
			<code>41</code>
		</td>
		<td>
			<code>gold_block</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>42</code>
		</td>
		<td>
			<code>iron_block</code>
		</td>

		<td>
			<code>43</code>
		</td>
		<td>
			<code>double_step</code>
		</td>

		<td>
			<code>44</code>
		</td>
		<td>
			<code>step</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>45</code>
		</td>
		<td>
			<code>brick</code>
		</td>

		<td>
			<code>46</code>
		</td>
		<td>
			<code>tnt</code>
		</td>

		<td>
			<code>47</code>
		</td>
		<td>
			<code>bookshelf</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>48</code>
		</td>
		<td>
			<code>mossy_cobblestone</code>
		</td>

		<td>
			<code>49</code>
		</td>
		<td>
			<code>obsidian</code>
		</td>

		<td>
			<code>50</code>
		</td>
		<td>
			<code>torch</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>51</code>
		</td>
		<td>
			<code>fire</code>
		</td>

		<td>
			<code>52</code>
		</td>
		<td>
			<code>mob_spawner</code>
		</td>

		<td>
			<code>53</code>
		</td>
		<td>
			<code>wood_stairs</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>54</code>
		</td>
		<td>
			<code>chest</code>
		</td>

		<td>
			<code>55</code>
		</td>
		<td>
			<code>redstone_wire</code>
		</td>

		<td>
			<code>56</code>
		</td>
		<td>
			<code>diamond_ore</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>57</code>
		</td>
		<td>
			<code>diamond_block</code>
		</td>

		<td>
			<code>58</code>
		</td>
		<td>
			<code>workbench</code>
		</td>

		<td>
			<code>59</code>
		</td>
		<td>
			<code>crops</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>60</code>
		</td>
		<td>
			<code>soil</code>
		</td>

		<td>
			<code>61</code>
		</td>
		<td>
			<code>furnace</code>
		</td>

		<td>
			<code>62</code>
		</td>
		<td>
			<code>burning_furnace</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>63</code>
		</td>
		<td>
			<code>sign_post</code>
		</td>

		<td>
			<code>64</code>
		</td>
		<td>
			<code>wooden_door</code>
		</td>

		<td>
			<code>65</code>
		</td>
		<td>
			<code>ladder</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>66</code>
		</td>
		<td>
			<code>rails</code>
		</td>

		<td>
			<code>67</code>
		</td>
		<td>
			<code>cobblestone_stairs</code>
		</td>

		<td>
			<code>68</code>
		</td>
		<td>
			<code>wall_sign</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>69</code>
		</td>
		<td>
			<code>lever</code>
		</td>

		<td>
			<code>70</code>
		</td>
		<td>
			<code>stone_plate</code>
		</td>

		<td>
			<code>71</code>
		</td>
		<td>
			<code>iron_door_block</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>72</code>
		</td>
		<td>
			<code>wood_plate</code>
		</td>

		<td>
			<code>73</code>
		</td>
		<td>
			<code>redstone_ore</code>
		</td>

		<td>
			<code>74</code>
		</td>
		<td>
			<code>glowing_redstone_ore</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>75</code>
		</td>
		<td>
			<code>redstone_torch_off</code>
		</td>

		<td>
			<code>76</code>
		</td>
		<td>
			<code>redstone_torch_on</code>
		</td>

		<td>
			<code>77</code>
		</td>
		<td>
			<code>stone_button</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>78</code>
		</td>
		<td>
			<code>snow</code>
		</td>

		<td>
			<code>79</code>
		</td>
		<td>
			<code>ice</code>
		</td>

		<td>
			<code>80</code>
		</td>
		<td>
			<code>snow_block</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>81</code>
		</td>
		<td>
			<code>cactus</code>
		</td>

		<td>
			<code>82</code>
		</td>
		<td>
			<code>clay</code>
		</td>

		<td>
			<code>83</code>
		</td>
		<td>
			<code>sugar_cane_block</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>84</code>
		</td>
		<td>
			<code>jukebox</code>
		</td>

		<td>
			<code>85</code>
		</td>
		<td>
			<code>fence</code>
		</td>

		<td>
			<code>86</code>
		</td>
		<td>
			<code>pumpkin</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>87</code>
		</td>
		<td>
			<code>netherrack</code>
		</td>

		<td>
			<code>88</code>
		</td>
		<td>
			<code>soul_sand</code>
		</td>

		<td>
			<code>89</code>
		</td>
		<td>
			<code>glowstone</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>90</code>
		</td>
		<td>
			<code>portal</code>
		</td>

		<td>
			<code>91</code>
		</td>
		<td>
			<code>jack_o_lantern</code>
		</td>

		<td>
			<code>92</code>
		</td>
		<td>
			<code>cake_block</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>93</code>
		</td>
		<td>
			<code>diode_block_off</code>
		</td>

		<td>
			<code>94</code>
		</td>
		<td>
			<code>diode_block_on</code>
		</td>

		<td>
			<code>95</code>
		</td>
		<td>
			<code>locked_chest</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>96</code>
		</td>
		<td>
			<code>trap_door</code>
		</td>

		<td>
			<code>97</code>
		</td>
		<td>
			<code>monster_eggs</code>
		</td>

		<td>
			<code>98</code>
		</td>
		<td>
			<code>smooth_brick</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>99</code>
		</td>
		<td>
			<code>huge_mushroom_1</code>
		</td>

		<td>
			<code>100</code>
		</td>
		<td>
			<code>huge_mushroom_2</code>
		</td>

		<td>
			<code>101</code>
		</td>
		<td>
			<code>iron_fence</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>102</code>
		</td>
		<td>
			<code>thin_glass</code>
		</td>

		<td>
			<code>103</code>
		</td>
		<td>
			<code>melon_block</code>
		</td>

		<td>
			<code>104</code>
		</td>
		<td>
			<code>pumpkin_stem</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>105</code>
		</td>
		<td>
			<code>melon_stem</code>
		</td>

		<td>
			<code>106</code>
		</td>
		<td>
			<code>vine</code>
		</td>

		<td>
			<code>107</code>
		</td>
		<td>
			<code>fence_gate</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>108</code>
		</td>
		<td>
			<code>brick_stairs</code>
		</td>

		<td>
			<code>109</code>
		</td>
		<td>
			<code>smooth_stairs</code>
		</td>

		<td>
			<code>110</code>
		</td>
		<td>
			<code>mycel</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>111</code>
		</td>
		<td>
			<code>water_lily</code>
		</td>

		<td>
			<code>112</code>
		</td>
		<td>
			<code>nether_brick</code>
		</td>

		<td>
			<code>113</code>
		</td>
		<td>
			<code>nether_fence</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>114</code>
		</td>
		<td>
			<code>nether_brick_stairs</code>
		</td>

		<td>
			<code>115</code>
		</td>
		<td>
			<code>nether_warts</code>
		</td>

		<td>
			<code>116</code>
		</td>
		<td>
			<code>enchantment_table</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>117</code>
		</td>
		<td>
			<code>brewing_stand</code>
		</td>

		<td>
			<code>118</code>
		</td>
		<td>
			<code>cauldron</code>
		</td>

		<td>
			<code>119</code>
		</td>
		<td>
			<code>ender_portal</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>120</code>
		</td>
		<td>
			<code>ender_portal_frame</code>
		</td>

		<td>
			<code>121</code>
		</td>
		<td>
			<code>ender_stone</code>
		</td>

		<td>
			<code>122</code>
		</td>
		<td>
			<code>dragon_egg</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>123</code>
		</td>
		<td>
			<code>redstone_lamp_off</code>
		</td>

		<td>
			<code>124</code>
		</td>
		<td>
			<code>redstone_lamp_on</code>
		</td>

		<td>
			<code>256</code>
		</td>
		<td>
			<code>iron_spade</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>257</code>
		</td>
		<td>
			<code>iron_pickaxe</code>
		</td>

		<td>
			<code>258</code>
		</td>
		<td>
			<code>iron_axe</code>
		</td>

		<td>
			<code>259</code>
		</td>
		<td>
			<code>flint_and_steel</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>260</code>
		</td>
		<td>
			<code>apple</code>
		</td>

		<td>
			<code>261</code>
		</td>
		<td>
			<code>bow</code>
		</td>

		<td>
			<code>262</code>
		</td>
		<td>
			<code>arrow</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>263</code>
		</td>
		<td>
			<code>coal</code>
		</td>

		<td>
			<code>264</code>
		</td>
		<td>
			<code>diamond</code>
		</td>

		<td>
			<code>265</code>
		</td>
		<td>
			<code>iron_ingot</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>266</code>
		</td>
		<td>
			<code>gold_ingot</code>
		</td>

		<td>
			<code>267</code>
		</td>
		<td>
			<code>iron_sword</code>
		</td>

		<td>
			<code>268</code>
		</td>
		<td>
			<code>wood_sword</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>269</code>
		</td>
		<td>
			<code>wood_spade</code>
		</td>

		<td>
			<code>270</code>
		</td>
		<td>
			<code>wood_pickaxe</code>
		</td>

		<td>
			<code>271</code>
		</td>
		<td>
			<code>wood_axe</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>272</code>
		</td>
		<td>
			<code>stone_sword</code>
		</td>

		<td>
			<code>273</code>
		</td>
		<td>
			<code>stone_spade</code>
		</td>

		<td>
			<code>274</code>
		</td>
		<td>
			<code>stone_pickaxe</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>275</code>
		</td>
		<td>
			<code>stone_axe</code>
		</td>

		<td>
			<code>276</code>
		</td>
		<td>
			<code>diamond_sword</code>
		</td>

		<td>
			<code>277</code>
		</td>
		<td>
			<code>diamond_spade</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>278</code>
		</td>
		<td>
			<code>diamond_pickaxe</code>
		</td>

		<td>
			<code>279</code>
		</td>
		<td>
			<code>diamond_axe</code>
		</td>

		<td>
			<code>280</code>
		</td>
		<td>
			<code>stick</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>281</code>
		</td>
		<td>
			<code>bowl</code>
		</td>

		<td>
			<code>282</code>
		</td>
		<td>
			<code>mushroom_soup</code>
		</td>

		<td>
			<code>283</code>
		</td>
		<td>
			<code>gold_sword</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>284</code>
		</td>
		<td>
			<code>gold_spade</code>
		</td>

		<td>
			<code>285</code>
		</td>
		<td>
			<code>gold_pickaxe</code>
		</td>

		<td>
			<code>286</code>
		</td>
		<td>
			<code>gold_axe</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>287</code>
		</td>
		<td>
			<code>string</code>
		</td>

		<td>
			<code>288</code>
		</td>
		<td>
			<code>feather</code>
		</td>

		<td>
			<code>289</code>
		</td>
		<td>
			<code>sulphur</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>290</code>
		</td>
		<td>
			<code>wood_hoe</code>
		</td>

		<td>
			<code>291</code>
		</td>
		<td>
			<code>stone_hoe</code>
		</td>

		<td>
			<code>292</code>
		</td>
		<td>
			<code>iron_hoe</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>293</code>
		</td>
		<td>
			<code>diamond_hoe</code>
		</td>

		<td>
			<code>294</code>
		</td>
		<td>
			<code>gold_hoe</code>
		</td>

		<td>
			<code>295</code>
		</td>
		<td>
			<code>seeds</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>296</code>
		</td>
		<td>
			<code>wheat</code>
		</td>

		<td>
			<code>297</code>
		</td>
		<td>
			<code>bread</code>
		</td>

		<td>
			<code>298</code>
		</td>
		<td>
			<code>leather_helmet</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>299</code>
		</td>
		<td>
			<code>leather_chestplate</code>
		</td>

		<td>
			<code>300</code>
		</td>
		<td>
			<code>leather_leggings</code>
		</td>

		<td>
			<code>301</code>
		</td>
		<td>
			<code>leather_boots</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>302</code>
		</td>
		<td>
			<code>chainmail_helmet</code>
		</td>

		<td>
			<code>303</code>
		</td>
		<td>
			<code>chainmail_chestplate</code>
		</td>

		<td>
			<code>304</code>
		</td>
		<td>
			<code>chainmail_leggings</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>305</code>
		</td>
		<td>
			<code>chainmail_boots</code>
		</td>

		<td>
			<code>306</code>
		</td>
		<td>
			<code>iron_helmet</code>
		</td>

		<td>
			<code>307</code>
		</td>
		<td>
			<code>iron_chestplate</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>308</code>
		</td>
		<td>
			<code>iron_leggings</code>
		</td>

		<td>
			<code>309</code>
		</td>
		<td>
			<code>iron_boots</code>
		</td>

		<td>
			<code>310</code>
		</td>
		<td>
			<code>diamond_helmet</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>311</code>
		</td>
		<td>
			<code>diamond_chestplate</code>
		</td>

		<td>
			<code>312</code>
		</td>
		<td>
			<code>diamond_leggings</code>
		</td>

		<td>
			<code>313</code>
		</td>
		<td>
			<code>diamond_boots</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>314</code>
		</td>
		<td>
			<code>gold_helmet</code>
		</td>

		<td>
			<code>315</code>
		</td>
		<td>
			<code>gold_chestplate</code>
		</td>

		<td>
			<code>316</code>
		</td>
		<td>
			<code>gold_leggings</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>317</code>
		</td>
		<td>
			<code>gold_boots</code>
		</td>

		<td>
			<code>318</code>
		</td>
		<td>
			<code>flint</code>
		</td>

		<td>
			<code>319</code>
		</td>
		<td>
			<code>pork</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>320</code>
		</td>
		<td>
			<code>grilled_pork</code>
		</td>

		<td>
			<code>321</code>
		</td>
		<td>
			<code>painting</code>
		</td>

		<td>
			<code>322</code>
		</td>
		<td>
			<code>golden_apple</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>323</code>
		</td>
		<td>
			<code>sign</code>
		</td>

		<td>
			<code>324</code>
		</td>
		<td>
			<code>wood_door</code>
		</td>

		<td>
			<code>325</code>
		</td>
		<td>
			<code>bucket</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>326</code>
		</td>
		<td>
			<code>water_bucket</code>
		</td>

		<td>
			<code>327</code>
		</td>
		<td>
			<code>lava_bucket</code>
		</td>

		<td>
			<code>328</code>
		</td>
		<td>
			<code>minecart</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>329</code>
		</td>
		<td>
			<code>saddle</code>
		</td>

		<td>
			<code>330</code>
		</td>
		<td>
			<code>iron_door</code>
		</td>

		<td>
			<code>331</code>
		</td>
		<td>
			<code>redstone</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>332</code>
		</td>
		<td>
			<code>snow_ball</code>
		</td>

		<td>
			<code>333</code>
		</td>
		<td>
			<code>boat</code>
		</td>

		<td>
			<code>334</code>
		</td>
		<td>
			<code>leather</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>335</code>
		</td>
		<td>
			<code>milk_bucket</code>
		</td>

		<td>
			<code>336</code>
		</td>
		<td>
			<code>clay_brick</code>
		</td>

		<td>
			<code>337</code>
		</td>
		<td>
			<code>clay_ball</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>338</code>
		</td>
		<td>
			<code>sugar_cane</code>
		</td>

		<td>
			<code>339</code>
		</td>
		<td>
			<code>paper</code>
		</td>

		<td>
			<code>340</code>
		</td>
		<td>
			<code>book</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>341</code>
		</td>
		<td>
			<code>slime_ball</code>
		</td>

		<td>
			<code>342</code>
		</td>
		<td>
			<code>storage_minecart</code>
		</td>

		<td>
			<code>343</code>
		</td>
		<td>
			<code>powered_minecart</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>344</code>
		</td>
		<td>
			<code>egg</code>
		</td>

		<td>
			<code>345</code>
		</td>
		<td>
			<code>compass</code>
		</td>

		<td>
			<code>346</code>
		</td>
		<td>
			<code>fishing_rod</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>347</code>
		</td>
		<td>
			<code>watch</code>
		</td>

		<td>
			<code>348</code>
		</td>
		<td>
			<code>glowstone_dust</code>
		</td>

		<td>
			<code>349</code>
		</td>
		<td>
			<code>raw_fish</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>350</code>
		</td>
		<td>
			<code>cooked_fish</code>
		</td>

		<td>
			<code>351</code>
		</td>
		<td>
			<code>ink_sack</code>
		</td>

		<td>
			<code>352</code>
		</td>
		<td>
			<code>bone</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>353</code>
		</td>
		<td>
			<code>sugar</code>
		</td>

		<td>
			<code>354</code>
		</td>
		<td>
			<code>cake</code>
		</td>

		<td>
			<code>355</code>
		</td>
		<td>
			<code>bed</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>356</code>
		</td>
		<td>
			<code>diode</code>
		</td>

		<td>
			<code>357</code>
		</td>
		<td>
			<code>cookie</code>
		</td>

		<td>
			<code>358</code>
		</td>
		<td>
			<code>map</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>359</code>
		</td>
		<td>
			<code>shears</code>
		</td>

		<td>
			<code>360</code>
		</td>
		<td>
			<code>melon</code>
		</td>

		<td>
			<code>361</code>
		</td>
		<td>
			<code>pumpkin_seeds</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>362</code>
		</td>
		<td>
			<code>melon_seeds</code>
		</td>

		<td>
			<code>363</code>
		</td>
		<td>
			<code>raw_beef</code>
		</td>

		<td>
			<code>364</code>
		</td>
		<td>
			<code>cooked_beef</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>365</code>
		</td>
		<td>
			<code>raw_chicken</code>
		</td>

		<td>
			<code>366</code>
		</td>
		<td>
			<code>cooked_chicken</code>
		</td>

		<td>
			<code>367</code>
		</td>
		<td>
			<code>rotten_flesh</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>368</code>
		</td>
		<td>
			<code>ender_pearl</code>
		</td>

		<td>
			<code>369</code>
		</td>
		<td>
			<code>blaze_rod</code>
		</td>

		<td>
			<code>370</code>
		</td>
		<td>
			<code>ghast_tear</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>371</code>
		</td>
		<td>
			<code>gold_nugget</code>
		</td>

		<td>
			<code>372</code>
		</td>
		<td>
			<code>nether_stalk</code>
		</td>

		<td>
			<code>373</code>
		</td>
		<td>
			<code>potion</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>374</code>
		</td>
		<td>
			<code>glass_bottle</code>
		</td>

		<td>
			<code>375</code>
		</td>
		<td>
			<code>spider_eye</code>
		</td>

		<td>
			<code>376</code>
		</td>
		<td>
			<code>fermented_spider_eye</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>377</code>
		</td>
		<td>
			<code>blaze_powder</code>
		</td>

		<td>
			<code>378</code>
		</td>
		<td>
			<code>magma_cream</code>
		</td>

		<td>
			<code>379</code>
		</td>
		<td>
			<code>brewing_stand_item</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>380</code>
		</td>
		<td>
			<code>cauldron_item</code>
		</td>

		<td>
			<code>381</code>
		</td>
		<td>
			<code>eye_of_ender</code>
		</td>

		<td>
			<code>382</code>
		</td>
		<td>
			<code>speckled_melon</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>383</code>
		</td>
		<td>
			<code>monster_egg</code>
		</td>

		<td>
			<code>384</code>
		</td>
		<td>
			<code>exp_bottle</code>
		</td>

		<td>
			<code>385</code>
		</td>
		<td>
			<code>fireball</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>2256</code>
		</td>
		<td>
			<code>gold_record</code>
		</td>

		<td>
			<code>2257</code>
		</td>
		<td>
			<code>green_record</code>
		</td>

		<td>
			<code>2258</code>
		</td>
		<td>
			<code>record_3</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>2259</code>
		</td>
		<td>
			<code>record_4</code>
		</td>

		<td>
			<code>2260</code>
		</td>
		<td>
			<code>record_5</code>
		</td>

		<td>
			<code>2261</code>
		</td>
		<td>
			<code>record_6</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>2262</code>
		</td>
		<td>
			<code>record_7</code>
		</td>

		<td>
			<code>2263</code>
		</td>
		<td>
			<code>record_8</code>
		</td>

		<td>
			<code>2264</code>
		</td>
		<td>
			<code>record_9</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>2265</code>
		</td>
		<td>
			<code>record_10</code>
		</td>
		<td>
			<code>2266</code>
		</td>
		<td>
			<code>record_11</code>
		</td>
	</tr>
</table>
<table width="100%"><tr><td>Previous: [[ChatManager]], Next: [[Native-API-example]]</td></tr></table>