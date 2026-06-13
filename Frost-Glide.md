[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Places a frost block under the players feet to allow them to glide through the air.

Type ID: `lesbois:frost_glide`

### Fields

Field | Type | Default | Description
---|---|---|---
`key` | [Keybinding Information](https://origins.readthedocs.io/en/latest/types/data_types/keybinding_information/) | `"key.origins.primary_active"` | The key that triggers the glide.
`entity_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | *optional* | If specified, this action will be executed on the player when a frost block is placed.

### Example

```json
{
  "type": "lesbois:frost_glide",
  "key": {
    "key": "key.origins.secondary_active",
    "continuous": true
  },
  "entity_action": {
    "type": "origins:execute_command",
    "command": "say block placed"
  }
}
```