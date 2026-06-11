[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Tosses a coin.

Type ID: `lesbois:toss_coin`

### Fields

Field | Type | Default | Description
---|---|---|---
`speed` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The horizontal velocity applied to the tossed coin.
`height` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The vertical velocity applied to the tossed coin.

### Example

```json
"entity_action": {
    "type": "lesbois:toss_coin",
    "speed": 1.5,
    "height": 1.2
}