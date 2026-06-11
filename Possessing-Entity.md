[Entity Condition Type](https://origins.readthedocs.io/en/latest/types/entity_condition_types/)

Checks if the player is currently possessing a mob.

Type ID: `lesbois:possessing_entity`

### Fields

Field | Type | Default | Description
---|---|---|---
`entity_condition` | [Entity Condition Type](https://origins.readthedocs.io/en/latest/types/entity_condition_types/) | *optional* | If specified, this condition type will only evaluate to true if this condition is fulfilled.

### Examples

```json
"condition": {
    "type": "lesbois:possessing_entity"
}
```

```json
"condition": {
    "type": "lesbois:possessing_entity",
    "entity_condition": {
        "type": "origins:entity_type",
        "entity_type": "minecraft:zombie"
    }
}
```