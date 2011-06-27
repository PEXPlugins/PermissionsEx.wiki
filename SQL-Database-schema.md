SQL Backend use 3 tables:

## permissions  
This table used to store permissions and option values

name - Entity (User/group) name
type - Indicates what entity is group (0) or user (1)
permission - Permission or option name
world - Permission's or option's world
value - Option value, should be empty for permissions

## permissions_entity  
This table used to store user/group basic information, like prefix/suffix

name - Entity (User/group) name
type - Indicates what entity is group (0) or user (1)
prefix - Entity prefix
suffix - Entity suffix
default - Used for group, 1 indicates what group is default.

## permissions_inheritance  
This table used to store inheritance information
child - child entity name
parent - parent entity name
type - type of inheritance: 0 - group-group link, 1 - user-group link, 2 - world-world link (used in world-inheritance)