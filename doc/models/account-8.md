
# Account 8

*This model accepts additional fields of type object.*

## Structure

`Account8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IbanSuffix` | `string` | Optional | The description for this field is not available. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Account8 account8 = new Account8
{
    IbanSuffix = "ibanSuffix0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

