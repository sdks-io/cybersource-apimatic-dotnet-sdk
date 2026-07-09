
# Reversal Information

*This model accepts additional fields of type object.*

## Structure

`ReversalInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails5`](../../doc/models/amount-details-5.md) | Optional | - |
| `Reason` | `string` | Optional | Reason for the authorization reversal. Possible value:<br><br>- `34`: Suspected fraud<br><br>This field is ignored for processors that do not support this value.<br><br>Returned by authorization reversal. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ReversalInformation reversalInformation = new ReversalInformation
{
    AmountDetails = new AmountDetails5
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Reason = "reason4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

