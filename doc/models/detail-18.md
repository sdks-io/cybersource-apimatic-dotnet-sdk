
# Detail 18

*This model accepts additional fields of type object.*

## Structure

`Detail18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | Possible reasons for the error.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Detail18 detail18 = new Detail18
{
    Reason = "reason4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

