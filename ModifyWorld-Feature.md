<pre>
The ModifyWorld-Feature is the most powerfull PermissionsEx feature. If you set
<code>permissions.modifyworld.enable</code> to <code>true</code> you decide what a user or group  
can modify in your world!  

If you enable <code>itemRestrictions</code> as well in your configuration  
you have full controll over the players abilities.

E.g. a new player joins your server and you didn't noticed it cause you where afk  
he cannot do anything unless you decide it.  

This requires that you have at least read the [[Basic PermissionsEx-Setup example]]  
which includes a basic structured group layout that only allows the default group  
to chat. 

Per default PEX doesn't restrict the default group. This is by intention you should  
define it to your needs before just using it and get used to the command layout.  

That said take a look to the INDEX of the configureable modifyworld restriction nodes table.  
This requires that you have read the [[Commands]] and [[Configuration]] section.
</pre>

_Hint: Negate a node to disallow a feature to a user/group. Use the wildcard symbol * for variables to allow all subnodes_  

<a name="Index">INDEX</a>
<ul>
  <li><a href="#BlockProtection">BlockProtection</a></li>
  <li><a href="#PlayerProtection">PlayerProtection</a></li>
  <li><a href="#EntityProtection">EntityProtection</a></li>
  <li><a href="#VehicleProtection">VehicleProtection</a></li>
</ul>

<h3><hr /></h3>
<h3><a name="BlockProtection">BlockProtection</a> <a href="#Index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="35%">NodeName</td>
    <th width="28%">EventListener</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>modifyworld.blocks.destroy.&lt;blockid&gt;</code></td>
    <td><code>onBlockBreak()</code></td>
    <td><code>Player can break &lt;blockid&gt;</code></td>
</tr>
<tr>
    <td><code>modifyworld.blocks.place.&lt;blockid&gt;</code></td>
    <td><code>onBlockPlace()</code></td>
    <td><code>Player can place &lt;blockid&gt;</code></td>
</tr>
<tr>
    <td><code>modifyworld.blocks.place.&lt;blockid&gt;</code></td>
    <td><code>onBlockPlace()</code></td>
    <td><code>Player can place &lt;blockid&gt;</code></td>
</tr>
</table>

<h3><a name="PlayerProtection">PlayerProtection</a> <a href="#Index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="35%">NodeName</td>
    <th width="28%">EventListener</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>modifyworld.login</code></td>
    <td><code>onPlayerPreLogin()</code></td>
    <td><code>can be used to disallow a user/group to join your server</code></td>
</tr>
<tr>
    <td><code>modifyworld.usebeds</code></td>
    <td><code>onPlayerBedEnter()</code></td>
    <td><code>Player can use beds</code></td>
</tr>
<tr>
    <td><code>modifyworld.bucket.empty</code></td>
    <td><code>onPlayerBucketEmpty()</code></td>
    <td><code>Player can empty buckets</code></td>
</tr>
<tr>
    <td><code>modifyworld.bucket.fill</code></td>
    <td><code>onPlayerBucketFill()</code></td>
    <td><code>Player can fill buckets</code></td>
</tr>
<tr>
    <td><code>modifyworld.chat.private</code></td>
    <td><code>onPlayerCommandPreprocess()</code></td>
    <td><code>Player can send private messages</code></td>
</tr>
<tr>
    <td><code>modifyworld.chat</code></td>
    <td><code>onPlayerChat()</code></td>
    <td><code>Player can chat</code></td>
</tr>
<tr>
    <td><code>modifyworld.items.drop.&lt;itemid&gt;</code></td>
    <td><code>onPlayerDropItem()</code></td>
    <td><code>Player can drop &lt;itemid&gt;</code></td>
</tr>
<tr>
    <td><code>modifyworld.items.pickup.&lt;itemid&gt;</code></td>
    <td><code>onPlayerPickupItem()</code></td>
    <td><code>Player can pickup &lt;itemid&gt;</code></td>
</tr>
<tr>
    <td><code>modifyworld.entity.interact.&lt;entityName&gt;</code></td>
    <td><code>onPlayerInteractEntity()</code></td>
    <td><code>Player can interact with EntityName (e.g. skeleton, spider, creeper)</code></td>
</tr>
<tr>
    <td><code>modifyworld.blocks.interact.&lt;blockid&gt;</code></td>
    <td><code>onPlayerInteract()</code></td>
    <td><code>Player can interact with &lt;blockid&gt;</code></td>
</tr>
<tr>
    <td><code>modifyworld.items.have.&lt;itemid&gt;</code></td>
    <td><code>onItemHeldChange()</code></td>
    <td><code>Player can held &lt;itemid&gt; in hand</code></td>
</tr>
</table>

<h3><a name="EntityProtection">EntityProtection</a> <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="35%">NodeName</td>
    <th width="28%">EventListener</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>modifyworld.entity.damage.deal.&lt;entityName&gt;</code></td>
    <td><code>onEntityDamage()</code></td>
    <td><code>Player can deal damage to &lt;entityName&gt; (e.g. skeleton, spider, creeper)</code></td>
</tr>
<tr>
    <td><code>modifyworld.entity.damage.take.&lt;entityName&gt;</code></td>
    <td><code>onEntityDamage()</code></td>
    <td><code>Player can take damage from &lt;entityName&gt; (e.g. skeleton, spider, creeper)</code></td>
</tr>
<tr>
    <td><code>modifyworld.entity.mobtarget.&lt;entityName&gt;</code></td>
    <td><code>onEntityTarget()</code></td>
    <td><code>Player can be targeted by &lt;entityName&gt; (e.g. skeleton, spider, creeper)</code></td>
</tr>
</table>

<h3><a name="VehicleProtection">VehicleProtection</a> <a href="#Index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="35%">NodeName</td>
    <th width="28%">EventListener</td>
    <th>Description</td>
</tr>
<tr>
    <td><code>modifyworld.vehicle.destroy</code></td>
    <td><code>onVehicleDamage()</code></td>
    <td><code>Player can damage vehicles</code></td>
</tr>
<tr>
    <td><code>modifyworld.vehicle.enter</code></td>
    <td><code>onVehicleEnter()</code></td>
    <td><code>Player can enter vehicles</code></td>
</tr>
<tr>
    <td><code>modifyworld.vehicle.collide</code></td>
    <td><code>onVehicleEntityCollision()</code></td>
    <td><code>Player can collide with a vehicle</code></td>
</tr>
</table>

<table width="100%"><tr><td>Previous: [[Ranks (Promotion and Demotion)]], Next: [[Basic PermissionsEx-Setup example]]</td></tr></table>