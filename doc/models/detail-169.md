
# Detail 169

*This model accepts additional fields of type object.*

## Structure

`Detail169`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Field` | `string` | Optional | The field that caused the validation error |
| `Reason` | `string` | Optional | The reason for the validation error |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Detail169 detail169 = new Detail169
{
    Field = "field0",
    Reason = "reason2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

