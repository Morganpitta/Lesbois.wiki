[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Launches a grapple hook

Type ID: `lesbois:grapple`

### Fields

Field | Type | Default | Description
---|---|---|---
`max_distance` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `20.0` | The maximum reach distance of the grappling hook.
`min_distance` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `2.0` | The minimum distance the grapple pulls to.
`look_assist` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The speed the player is moved in the direction they are looking.
`pull_speed` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The speed player is pulled towards the hook.
`damping` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.1` | The damping applied to the players velocity.

### Example

```json
"bi_entity_action": {
    "type": "lesbois:grapple",
    "max_distance": 35.0,
    "pull_speed": 1.5,
    "damping": 0.05
}
```