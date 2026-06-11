Markdown
# Action on Key Release

[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Executes an [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) when the player releases a specified active keybinding.

Type ID: `lesbois:action_on_key_release`

### Fields

Field | Type | Default | Description
---|---|---|---
`entity_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | | The action to be executed on the entity upon releasing the key.
`key` | [Keybinding Information](https://origins.readthedocs.io/en/latest/types/data_types/keybinding_information/) | `"key.origins.primary_active"` | The keybinding that triggers this power when released.

### Example

```json
{
    "type": "lesbois:action_on_key_release",
    "key": {
        "key": "key.origins.primary_active"
    },
    "entity_action": {
        "type": "origins:apply_effect",
        "effect": {
            "effect": "minecraft:speed",
            "duration": 60,
            "amplifier": 1
        }
    }
}
```