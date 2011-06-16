### Features as of v1.11
<ul>
<li>Several backend support. Currently bundled backends: File (YAML) and SQL (MySQL, SQLite). Also it's possible to add your own.</li>
<li>YAML backend, with new, fully rethinked, config scheme. Now all user, groups and their permissions are stored in one file - permission.yml. BTW file name is adjustable too. (see [[Configuration]])</li>
<li>SQL backend, most delicious. Currently MySQL and SQLite is supported, but other DB-Servers (like Postgre) is possible too. PEX deploys the DB scheme (tables and initial data) automatically. This means, that you only need to provide data on how to connect to the db, everything else will PEX handle by itself.</li>
<li>Flexible architecture and API - you can change a lot programmatically. (see [[Native API example]])</li>
<li>Compatibility layer with TheYeti's Permissions (2.7.4) (as a separate part of the plugin). In most cases plugins, that use Permissions, will also work with PEX-Compat-Layer. (see [[Migrate from Permissions 2.x]])</li>
<li>Rich chat/console command interface. You can do almost everything ingame. (See [[Commands]] section)</li>
<li>Embedded restrictions mechanism (we call it "modifyworld"), which provides the possibility to control players abilities, such as destroying/placing blocks, riding carts/boats or even getting spotted by mobs and much more. Disabled by default. (see [[ModifyWorld-Feature]])</li>
<li>Multigroup inheritance. User, as well as Group, can be member of several groups. And inherit their permissions, options and prefix/suffix. (see [[Advanced PermissionsEx-Setup example]] and [[Basic PermissionsEx-Setup example]])</li>
<li>Permissions based upon regular expressions. This mean you can use regular expressions. Example: modifyworld.blocks.(destroy|place).(3|12) - this permission allow place or destroy only sand (12) or dirt (3) blocks. There is still limitation on dot usage in your regexps - dots are escaped by default.</li>
<li>Multi-World permissions. Just don't specify world and permission would work in any world (global permission).</li>
<li>Easy migration from Permissions 2.x! Converter for both YAML and SQL are embedded into PermissionsCompat. Just use simple instructions as described in [[Migrate from Permissions 2.x]].</li>
<li>Perfomance friendly. Low-level caching helps alot when you have 100+ online users :)</li>
<li>Promotional/Demotional system. You can assign ranks to groups and promote/demote users to higher/lower ranked group.</li>
<li>More to come ... stay tuned</li>
</ul>


<table width="100%"><tr><td>Previous: [[Home]], Next: [[Installation]]</td></tr></table>