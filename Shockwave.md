[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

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
`key` | [Keybinding Information](https://origins.readthedocs.io/en/latest/types/data_types/keybinding_information/) | `"key.origins.primary_active"` | The keybinding that triggers this power when released.

### Example

```json
{
  "type": "lesbois:shockwave",
  "min_speed": 2.4,
  "distance": 10,
  "damage": 0.5,
  "knockback": 1,
  "key": {
    "key": "key.origins.ternary_active"
  }
}
```