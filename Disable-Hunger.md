[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Disables the hunger for the player while the power is active.

Type ID: `lebois:disable_hunger`

### Fields

*None.*

### Example

```json
{
    "type": "lebois:disable_hunger",
    "condition": {
        "type": "origins:submerged_in",
        "fluid": "minecraft:water"
    }
}
```