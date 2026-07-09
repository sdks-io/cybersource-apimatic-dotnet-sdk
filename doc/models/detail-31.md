
# Detail 31

*This model accepts additional fields of type object.*

## Structure

`Detail31`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Field` | `string` | Optional | This is the flattened JSON object field name/path that is either missing or invalid. |
| `Message` | `string` | Optional | The detailed message related to the status and reason listed above. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Detail31 detail31 = new Detail31
{
    Field = "field8",
    Message = "message4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

