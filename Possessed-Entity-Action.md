[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Executes an action on the mob currently being possessed by the player.

Type ID: `lesbois:possessed_entity_action`

### Fields

Field | Type | Default | Description
---|---|---|---
`entity_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | | The action to be executed on the possessed entity.

### Example

```json
"entity_action": {
    "type": "lesbois:possessed_entity_action",
    "entity_action": {
        "type": "origins:damage",
        "amount": 4.0,
        "source": {
            "name": "magic"
        }
    }
}
```