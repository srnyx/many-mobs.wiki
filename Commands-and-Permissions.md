# Commands

| Command         | Description     | Permission         |
|:----------------|:----------------|:-------------------|
| `/manymobs reload`              | Reloads the messages and config files              | `manymobs.command` |
| `/manymobs spawn <type> [amount] [x] [y] [z] [yaw] [pitch]` | Spawns `amount` `type`s at `x`, `y`, `z` with `yaw` and `pitch` | `manymobs.command` |
| `/manymobs spawn <type> [amount] [#world] [x] [y] [z] [yaw] [pitch]` | Spawns `amount` `type`s in `world` at `x`, `y`, `z` with `yaw` and `pitch` | `manymobs.command` |
| `/manymobs spawn <type> [amount] [player]` | Spawns `amount` `type`s at `player`'s location | `manymobs.command` |
| `/manymobs spawn <type> [amount] [!selector]` | Spawns `amount` `type`s at each entity's location that matches the [selector](https://github.com/srnyx/annoying-api/wiki/Commands#entity-selectors-) | `manymobs.command` |

# Permissions

| Permission         | Description                          | Default |
|:-------------------|:-------------------------------------|:--------|
| `manymobs.command` | Allows the player to use `/manymobs` | `op`    |