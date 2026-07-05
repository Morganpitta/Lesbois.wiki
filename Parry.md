[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Allows the player to parry. See [Action on Parry](Action-on-Parry) for executing an action on a successful parry.

Type ID: `lebois:parry`

### Fields

Field | Type | Default | Description
---|---|---|---
`max_duration_ticks` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `20` | Duration in ticks the user can hold the parry for
`failed_falter_ticks` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `40` | Duration in ticks the user is faltered for if they fail a parry
`success_falter_ticks` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `40` | Duration in ticks the attacker is faltered for on a successful parry

### Example

```json
{
    "type": "lebois:parry",
    "max_duration_ticks": 20,
    "failed_falter_ticks": 40,
    "success_falter_ticks": 60,
    "condition": {
        "type": "origins:equipped_item",
        "equipment_slot": "offhand",
        "item_condition": {
            "type": "origins:ingredient",
            "ingredient": {
                "item": "minecraft:shield"
            }
        },
        "inverted": true
    }
}
```