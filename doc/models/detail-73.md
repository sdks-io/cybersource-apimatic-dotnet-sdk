
# Detail 73

*This model accepts additional fields of type object.*

## Structure

`Detail73`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Location` | `string` | Optional | Field name referred to for validation issues. |
| `Message` | `string` | Optional | Description or code of any error response. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Detail73 detail73 = new Detail73
{
    Location = "location6",
    Message = "message2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

