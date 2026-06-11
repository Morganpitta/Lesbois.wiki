[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Allows the player to parry. See [Action on Parry](https://github.com/Morganpitta/Lesbois/wiki/Action-on-Parry) for executing an action on a successful parry.

Type ID: `lesbois:parry`

### Fields

*None.*

### Example

```json
{
    "type": "lesbois:parry",
    "condition": {
        "type": "origins:equipped_item",
        "equipment_slot": "offhand",
        "item_condition": {
            "type": "origins:ingredient",
            "ingredient": {
                "item": "minecraft:shield"
            }
        }
    }
}
```