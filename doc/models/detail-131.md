
# Detail 131

Provides failed validation input field detail

*This model accepts additional fields of type object.*

## Structure

`Detail131`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Field` | `string` | Optional | Field in request that caused an error |
| `Reason` | `string` | Optional | Documented reason code |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Detail131 detail131 = new Detail131
{
    Field = "field6",
    Reason = "reason2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

