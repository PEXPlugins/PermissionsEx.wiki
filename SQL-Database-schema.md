SQL Backend use 3 tables:

## permissions  
This table used to store permissions and option values

<table>
<tr><th>Field</th><th>Description</th></tr>
<tr><td>name</td><td>Entity (User/group) name</td></tr>
<tr><td>type</td><td>Indicates what entity is group (0) or user (1)</td></tr>
<tr><td>permission</td><td>Permission or option name</td></tr>
<tr><td>world</td><td>Permission's or option's world</td></tr>
<tr><td>value</td><td>Option value, should be empty for permissions</td></tr>
</table>

## permissions_entity  
This table used to store user/group basic information, like prefix/suffix

<table>
<tr><th>Field</th><th>Description</th></tr>
<tr><td>name</td><td>Entity (User/group) name</td></tr>
<tr><td>prefix</td><td>Entity prefix</td></tr>
<tr><td>suffix</td><td>Entity suffix</td></tr>
<tr><td>default</td><td>Used for group, 1 indicates what group is default.</td></tr>
</table>

## permissions_inheritance  
This table used to store inheritance information
child - child entity name
parent - parent entity name
type - type of inheritance: 0 - group-group link, 1 - user-group link, 2 - world-world link (used in world-inheritance)