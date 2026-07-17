[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Saves a snapshot of an entity

Type ID: `lebois:save_snapshot`

### Fields

Field | Type | Default | Description
---|---|---|---
`name` | [String](https://origins.readthedocs.io/en/latest/types/data_types/string/) | | The name of the snapshot

### Example

```json
"entity_action": {
    "type": "lebois:save_snapshot",
    "name": "test"
}
```