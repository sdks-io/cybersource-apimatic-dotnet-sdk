
# User Interface

*This model accepts additional fields of type object.*

## Structure

`UserInterface`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BorderRadius` | `string` | Optional | Border Radius, Allowed Values - Number, Chars, SPACE, Percentage(%), DOT(.),<br>Example '25px 10px 25px 10px'; '2em 1em 0.5em 3em'<br><br>**Constraints**: *Maximum Length*: `19` |
| `Theme` | `string` | Optional | UI Theme Name/Design Name - Allowed Chars: Alpha Numeric, Dot (.), Hyphen (-), Underscore (_)<br><br>**Constraints**: *Maximum Length*: `19` |
| `Color` | [`Color`](../../doc/models/color.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

UserInterface userInterface = new UserInterface
{
    BorderRadius = "borderRadius2",
    Theme = "theme0",
    Color = new Color
    {
        Border = "border0",
        BorderSelected = "borderSelected2",
        Button = "button8",
        ButtonText = "buttonText8",
        Checkbox = "checkbox6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

