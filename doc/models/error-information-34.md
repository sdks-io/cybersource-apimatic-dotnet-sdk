
# Error Information 34

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation34`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | Description of why a request failed.<br>Note: This field may not be returned for all transactions. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ErrorInformation34 errorInformation34 = new ErrorInformation34
{
    Reason = "reason4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

