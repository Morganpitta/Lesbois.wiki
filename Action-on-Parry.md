[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Executes an [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) when the player successfully parries an attack. This can be filtered to only trigger on specific types of damage.

Type ID: `lesbois:action_on_parry`

### Fields

Field | Type | Default | Description
---|---|---|---
`entity_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | | The action to be executed on the player entity upon parrying.
`damage_condition` | [Damage Condition Type](https://origins.readthedocs.io/en/latest/types/damage_condition_types/) | *Optional* | If specified, the power will only trigger if the parried damage matches this condition.

### Example

```json
{
    "type": "lesbois:action_on_parry",
    "damage_condition": {
        "type": "origins:projectile"
    },
    "entity_action": {
        "type": "origins:apply_effect",
        "effect": {
            "effect": "minecraft:strength",
            "duration": 100,
            "amplifier": 0
        }
    }
}
```