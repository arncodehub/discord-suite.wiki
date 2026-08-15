The active member role is a feature of the [Suite bot](https://github.com/arncodehub/discord-suite/wiki/Discord-Suite-Bot).

The definition of active member is to have at least X messages in the last Y days.

Both X and Y are configurable with the `activity_config_set` command.

Every so often, the bot re-scans the server and revokes the role from those who are no longer active, and grants it to those who are now active.

This is good because it lets you know who the active members of your community are.