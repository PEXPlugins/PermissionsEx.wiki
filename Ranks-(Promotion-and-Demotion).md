The promotion system is based on group ranks. A higher rank equals a lower rank number.

Use _/pex promote \<user\>_ and _/pex demote \<user\>_ to quickly modify your user's permissions.

Example permissions.yml output:

    groups:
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
                rank: '0'

## Ranking ladders
Ranking ladders are kind of ranking spaces. This allow you to have separate communities.  
For example you have two communities, lets call them "City": CityA and CityB.
Cities have own leader (Major), own officials (Sheriff), regular members (Citizen) and recruits (Recruit), lowest rank. Only Major have ability to promote or demote members. For that we need two identical ladders "CityA" and "CityB".

To setup ladders at first you need to create for each rank own group: CityA-Major, CityA-Sheriff, CityA-Member, CityA-Recruit. Same for CityB.

Thank you should assign rank using <code>pex group <group> rank <rank> <ladder></code> command, example:  
<code>pex group CityA-Major rank 100 CityA</code>  
<code>pex group CityA-Sheriff rank 200 CityA</code>

Same for CityB.

Now CityA and CityB can't interfere.

See [[Basic Setup example]] or [[Advanced Setup example]] for more details.

<table width="100%"><tr><td>Previous: [[Commands]], Next: [[ModifyWorld-Feature]]</td></tr></table>