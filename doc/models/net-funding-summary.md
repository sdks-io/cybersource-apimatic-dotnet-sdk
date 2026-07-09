
# Net Funding Summary

*This model accepts additional fields of type object.*

## Structure

`NetFundingSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Valid values:<br><br>- PURCHASES<br>- REFUNDS<br>- FEES<br>- CHARGEBACKS |
| `PaymentSubType` | `string` | Optional | - |
| `ConveyedCount` | `int?` | Optional | - |
| `ConveyedAmount` | `string` | Optional | - |
| `SettledCount` | `int?` | Optional | - |
| `FundedCount` | `int?` | Optional | - |
| `FundedAmount` | `string` | Optional | - |
| `CurrencyCode` | `string` | Optional | Valid ISO 4217 ALPHA-3 currency code |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

NetFundingSummary netFundingSummary = new NetFundingSummary
{
    Type = "type4",
    PaymentSubType = "paymentSubType2",
    ConveyedCount = 208,
    ConveyedAmount = "conveyedAmount0",
    SettledCount = 100,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

