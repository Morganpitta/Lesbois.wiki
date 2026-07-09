[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Gives the player wings

Type ID: `lebois:wings`

### Fields

Field | Type | Default | Description
---|---|---|---
`acceleration` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.15` | The vertical acceleration of the wings
`max_speed` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The max vertical speed of the wings
`max_use_time` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `-1` | The max use time of the wings (in ticks)
`boost` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.035` | The horizontal boost of the wings
`texture` | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | | The namespace and ID of the texture to use
`width` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | | The width of one wing on the texture (in pixels)
`height` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | | The height of one wing on the texture (in pixels)
`scale` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The scale of the wings
`offset` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.0` | The vertical offset on the character (in pixels)

### Example

```json
{
  "type": "lebois:wings",
  "acceleration": 0.15,
  "max_speed": 1.0,
  "boost": 0.035,
  "texture": "lebois:textures/entity/wings.png",
  "width": 20,
  "height": 25,
  "scale": 0.75,
  "offset": -3
}
```