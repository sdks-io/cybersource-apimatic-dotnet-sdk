
# Detail 103

*This model accepts additional fields of type object.*

## Structure

`Detail103`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Field` | `string` | Optional | This is the flattened JSON object field name/path that is either missing or invalid. |
| `Reason` | `string` | Optional | Possible reasons for the error.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Detail103 detail103 = new Detail103
{
    Field = "field2",
    Reason = "reason6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

