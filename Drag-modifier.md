[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Modifies the entities drag

Type ID: `lesbois:drag_modifier`

### Fields

Field | Type | Default | Description
---|---|---|---
`air_drag` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.91` | The air drag coefficient when the entity is in mid-air. Clamped between `0.0` and `1.0`.
`friction` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.91` | The friction coefficient applied to the entity's movement on ground. Clamped between `0.0` and `1.0`.
`slide_mode` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `false` | Enables slide mode.
`ignore_block_friction` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `false` | If `true`, the entity will ignore the friction of the block they are standing on.

### Example

```json
{
    "type": "lesbois:drag_modifier",
    "air_drag": 0.98,
    "friction": 0.95,
    "slide_mode": true,
    "ignore_block_friction": true,
    "condition": {
        "type": "origins:sneaking"
    }
}
```