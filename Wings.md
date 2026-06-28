[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Gives the player wings

Type ID: `lesbois:wings`

### Fields

Field | Type | Default | Description
---|---|---|---
`speed` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.15` | The vertical speed of the wings
`boost` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.025` | The horizontal boost of the wings
`texture` | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | | The namespace and ID of the texture to use
	
### Example

```json
{
  "type": "lesbois:wings",
  "texture": "lesbois:textures/entity/wings.png"
}
```