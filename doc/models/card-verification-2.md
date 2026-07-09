
# Card Verification 2

*This model accepts additional fields of type object.*

## Structure

`CardVerification2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResultCode` | `string` | Optional | CVN result code.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CardVerification2 cardVerification2 = new CardVerification2
{
    ResultCode = "resultCode2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

