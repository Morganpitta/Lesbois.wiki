[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Releases a shockwave based on the player's current speed. 
Does nothing if their speed is below the minimum threshold.

Type ID: `lesbois:shockwave`

### Fields

Field | Type | Default | Description
---|---|---|---
`min_speed` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The minimum speed required to trigger the shockwave.
`distance` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `10.0` | The range/length of the shockwave.
`damage` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.5` | The damage multiplier.
`knockback` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The knockback multiplier.

### Example

```json
"entity_action": {
    "type": "lesbois:shockwave",
    "min_speed": 1.2,
    "distance": 15.0,
    "damage": 1.0,
    "knockback": 1.5
}
```