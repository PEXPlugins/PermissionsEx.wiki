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

See [[Basic PermissionsEx-Setup example]] or [[Adavanced PermissionsEx-Setup example]] for more details.

<table width="100%"><tr><td>Previous: [[Commands]], Next: [[ModifyWorld-Feature]]</td></tr></table>