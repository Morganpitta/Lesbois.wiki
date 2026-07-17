[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Loads a snapshot of an entity

Type ID: `lebois:load_snapshot`

### Fields

Field | Type | Default | Description
---|---|---|---
`name` | [String](https://origins.readthedocs.io/en/latest/types/data_types/string/) | | The name of the snapshot

### Example

```json
"entity_action": {
    "type": "lebois:load_snapshot",
    "name": "test"
}
```