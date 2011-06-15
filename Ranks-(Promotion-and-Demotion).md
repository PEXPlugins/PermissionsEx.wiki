The promotion system is based on group ranks. A higher rank equals a lower rank number.

Use _/pex promote <user>_ and _/pex demote <user>_ to quickly modify your user's permissions.

Example:

    groups:
        guest:
            default: true
            options:
                rank: '4'
        player:
            options:
                rank: '3'
        moderator:
            options:
                rank: '2'
        admin:
            options:
                rank: '1'