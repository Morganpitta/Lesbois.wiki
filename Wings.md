[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Gives the player wings

Type ID: `lesbois:wings`

### Fields

Field | Type | Default | Description
---|---|---|---
`acceleration` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.15` | The vertical acceleration of the wings
`max_speed` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The max vertical speed of the wings
`boost` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.035` | The horizontal boost of the wings
`texture` | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | | The namespace and ID of the texture to use

### Example

```json
{
  "type": "lesbois:wings",
  "acceleration": 0.15,
  "max_speed": 1.0,
  "boost": 0.035,
  "texture": "lesbois:textures/entity/wings.png"
}
```