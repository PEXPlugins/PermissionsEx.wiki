SQL Backend use 3 tables:

## permissions  
This table used to store permissions and option values

<table>
<tr><th width="100">Field</th><th width="380">Description</th></tr>
<tr><td>name</td><td>Entity (User/group) name</td></tr>
<tr><td>type</td><td>Indicates what entity is group (0) or user (1)</td></tr>
<tr><td>permission</td><td>Permission or option name</td></tr>
<tr><td>world</td><td>Permission's or option's world</td></tr>
<tr><td>value</td><td>Option value, should be empty for permissions</td></tr>
</table>

## permissions_entity  
This table used to store user/group basic information, like prefix/suffix

<table>
<tr><th width="100">Field</th><th width="380">Description</th></tr>
<tr><td>name</td><td>Entity (User/group) name</td></tr>
<tr><td>type</td><td>Group (0) or Player (1)</td></tr>
<tr><td>prefix</td><td>Entity prefix</td></tr>
<tr><td>suffix</td><td>Entity suffix</td></tr>
<tr><td>default</td><td>Used for group, 1 indicates what group is default.</td></tr>
</table>

## permissions_inheritance  
This table used to store inheritance information
<table>
<tr><th width="100">Field</th><th width="380">Description</th></tr>
<tr><td>child</td><td>child entity name</td></tr>
<tr><td>parent</td><td>parent entity name</td></tr>
<tr><td>type</td><td>type of inheritance, possible values:<br/>
0 - group-group (child = child group, parent = parent group)<br/>
1 - user-group  (child = user, parent = group)<br/>
2 - world-world (child = child world, parent = parent world)</td></tr>
</table>