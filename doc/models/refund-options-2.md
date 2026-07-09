
# Refund Options 2

*This model accepts additional fields of type object.*

## Structure

`RefundOptions2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | Must be set to `pow` for Mastercard Gaming Payment of Winnings tranactions. |
| `ReconciliationIdAlternate` | `string` | Optional | Alternative reference number that can be up to 12 characters in length. If this field is used, it overrides any data added to the ccCaptureService_reconciliationID field. You can use this value to reconcile Cybersource reports with processor reports.<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RefundOptions2 refundOptions2 = new RefundOptions2
{
    Reason = "reason2",
    ReconciliationIdAlternate = "reconciliationIdAlternate8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

