### Features as of v1.15
<ul>
<li>Native SuperPermission support with no bridge needed!</li>
<li>Multiple types of backends supported. Currently included backends: File (YAML) and SQL (MySQL, SQLite).  It's also possible to add your own.</li>
<li>YAML backend, with a new config scheme design.  Now all user, groups and their permissions are stored in one file - permission.yml.  The file name used can be changed as well. (see [[Plugin Configuration]])</li>
<li>SQL backend, most delicious.  Currently MySQL and SQLite is supported, but other DB-Servers (like Postgres) are possible.  PEX deploys the DB scheme (tables and initial data) automatically.  This means that you only need to provide data on how to connect to the database, everything else will PEX handle by itself.</li>
<li>Flexible architecture and API - you can change a lot programmatically. (see [[Native API example]])</li>
<li>Compatibility layer with TheYeti's Permissions (2.7.4) (implemented as a separate plugin).  Most plugins that use Permissions 2.x will also work with the PEX Compatibility Layer plugin. (see [[Migrate from Permissions]])</li>
<li>Rich chat/console command interface.  You can do almost everything ingame or from the server console. (See [[Commands]] section)</li>
<li>A restrictions mechanism (we call it "modifyworld" and implemented as a separate plugin) provides a very fine grained control over the players abilities.  Actions such as destroying/placing blocks, riding carts/boats or even getting spotted by mobs (and much more) can be enabled or disabled (think of it as anti-build plus!).  Disabled by default. (see [[ModifyWorld]])</li>
<li>Multigroup inheritance.  Users can be a member of several groups, and inherit their permissions, options and prefix/suffix. (see [[Basic Permissions Setup]] and [[Advanced Permissions Setup (Inheritance)]])</li>
<li>Permissions based upon regular expressions.  This mean you can use regular expressions.  Example: modifyworld.blocks.(destroy|place).(3|12) - this permission allow place or destroy only sand (12) or dirt (3) blocks. Note that there is still limitation on dot usage in your regexps - dots are escaped by default.</li>
<li>Multi-World permissions. Just don't specify the world and permissions will work in any world (global permissions).</li>
<li>Easy migration from Permissions 2.x (Permissions 3 requires manually converting the file back to a Permissions 2.x format)! Converter for both YAML and SQL are embedded into PermissionsCompat. Just use simple instructions as described in [[Migrate from Permissions]].</li>
<li>Perfomance friendly.  Low-level caching helps a lot when you have 100+ online users :)</li>
<li>Promotion/Demotion system.  You can assign ranks to groups and promote/demote users to higher/lower ranked group.</li>
<li>More to come ... stay tuned</li>
</ul>


<table width="100%"><tr><td>Previous: [[Home]], Next: [[Installation]]</td></tr></table>