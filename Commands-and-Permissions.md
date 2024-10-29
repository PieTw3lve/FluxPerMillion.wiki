## Command List

| Command                                  | Description                       | Permission |
| ---------------------------------------- | --------------------------------- | ---------- |
| `/fpm inspect <player>`                  | Examine a player's Flux value.    | default    |
| `/fpm toggle`                            | Toggle the Flux meter visibility. | default    |
| `/fpm status`                            | View the Flux meter status.       | default    |
| `/fpm lookup <player> <duration> <page>` | Lookup a player's Flux activity.  | fpm.lookup |
| `/fpm reload`                            | Reload configuration.             | fpm.reload |

## Permissions
- `fpm.lookup`: Access historical Flux data for a specified player.
- `fpm.reload`: Allows user to reload the plugin’s configuration.