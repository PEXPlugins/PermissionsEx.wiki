The promotion system is based on group ranks.  The higher the number assigned to <code>rank:</code>, the lower the group.

Use ```/pex promote <user> [ladder]``` and ```/pex demote <user> [ladder]``` to quickly modify your user's permissions.

Ranks are a special option; they cannot be less than 1. A rank can be cleared by setting it to 0.

Example permissions.yml output:

<pre>groups:
        guest:
            default: true
            options:
                rank: '1000'
        player:
            options:
                rank: '900'
        moderator:
            options:
                rank: '100'
        admin:
            options:
                rank: '1'</pre>

When there is only a single ladder that is not specifically named (more below), PEX will internally name it "default".  Permission nodes dealing with promotion and demotion must refer to the name default.

## Ranking ladders
Ranking ladders are kind of ranking spaces. This allow you to have separate communities.

For example, pretend you have two communities called CityA and CityB.

Cities have own leader (Mayor), own officials (Sheriff), regular members (Citizen) and recruits (Recruit, the lowest rank).  Only Mayors should have the ability to promote or demote members.  For that we need two identical ladders "CityA" and "CityB".

Ladders require a group for each rank.  For example: CityA-Mayor, CityA-Sheriff, CityA-Member, and CityA-Recruit.  Same thing for CityB.

You can assign the ranks using the <code>pex group <group> rank <rank> <ladder></code> commands.  Example:  
```pex group CityA-Major rank 100 CityA```
```pex group CityA-Sheriff rank 200 CityA```

Same thing for CityB.

Now CityA and CityB can't interfere with each other or any other ladders you might want.  Permission nodes and commands for promotion and demotion will need to refer to the ladder by name.
<pre>
groups:
    CityA-Major:
        options:
            rank: '100'
            rank-ladder: CityA
    CityB-Major:
        options:
            rank: '100'
            rank-ladder: CityB
    CityA-Sheriff:
        options:
            rank: '200'
            rank-ladder: CityA
    CityB-Sheriff:
        options:
            rank: '200'
            rank-ladder: CityB</pre>

**Note:** If a ranking ladder is named, even if it is the only ladder defined, any promotion and demotion commands *must* use the name of the ladder.  So if you have a single ladder but you have given it a name (call it promotion), the command would be ```/pex promote <user> promotion```.

See [[Basic Permissions Setup]] or [[Advanced Permissions Setup (Inheritance)]] for more details.

<table width="100%"><tr><td>Previous: [[Commands]], Next: [[Chat-Manager]]</td></tr></table>