The promotion system is based on group ranks.  The higher the number assigned to <code>rank:</code>, the lower the group.

Use _/pex promote \<user\>_ and _/pex demote \<user\>_ to quickly modify your user's permissions.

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

## Ranking ladders
Ranking ladders are kind of ranking spaces. This allow you to have separate communities.

For example, pretend you have two communities called CityA and CityB.

Cities have own leader (Mayor), own officials (Sheriff), regular members (Citizen) and recruits (Recruit, the lowest rank).  Only Mayors should have the ability to promote or demote members.  For that we need two identical ladders "CityA" and "CityB".

Ladders require a group for each rank.  For example: CityA-Mayor, CityA-Sheriff, CityA-Member, and CityA-Recruit.  Same thing for CityB.

You can assign the ranks using the <code>pex group <group> rank <rank> <ladder></code> commands.  Example:  
<code>pex group CityA-Major rank 100 CityA</code>  
<code>pex group CityA-Sheriff rank 200 CityA</code>

Same thing for CityB.

Now CityA and CityB can't interfere with each other or any other ladders you might want.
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
See [[Basic Permissions Setup]] or [[Advanced Permissions Setup (Inheritance)]] for more details.

<table width="100%"><tr><td>Previous: [[Commands]], Next: [[Chat-Manager]]</td></tr></table>