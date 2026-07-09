
# Color

*This model accepts additional fields of type object.*

## Structure

`Color`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Border` | `string` | Optional | Border Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `BorderSelected` | `string` | Optional | Selected Border Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `Button` | `string` | Optional | Button Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `ButtonText` | `string` | Optional | Button Text Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `Checkbox` | `string` | Optional | Checkbox Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `CheckboxCheckMark` | `string` | Optional | Checkbox Checkmark Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `Header` | `string` | Optional | Header Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `Link` | `string` | Optional | Link Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `Text` | `string` | Optional | Text Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Color color = new Color
{
    Border = "border0",
    BorderSelected = "borderSelected2",
    Button = "button8",
    ButtonText = "buttonText8",
    Checkbox = "checkbox6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

