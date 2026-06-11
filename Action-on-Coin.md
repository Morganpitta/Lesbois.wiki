# Action on Coin

[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Executes an [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) when the player successfully hits a coin

Type ID: `lesbois:action_on_coin`

### Fields

Field | Type | Default | Description
---|---|---|---
`entity_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | | The action to be executed on the entity.

### Example

```json
{
    "type": "lesbois:action_on_coin",
    "entity_action": {
        "type": "origins:strike_lightning"
    }
}
```