
# Payment Batch Summary

*This model accepts additional fields of type object.*

## Structure

`PaymentBatchSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CurrencyCode` | `string` | Optional | - |
| `PaymentSubTypeDescription` | `string` | Optional | - |
| `StartTime` | `DateTime?` | Optional | - |
| `EndTime` | `DateTime?` | Optional | - |
| `SalesCount` | `int?` | Optional | - |
| `SalesAmount` | `string` | Optional | - |
| `CreditCount` | `int?` | Optional | - |
| `CreditAmount` | `string` | Optional | - |
| `AccountName` | `string` | Optional | - |
| `AccountId` | `string` | Optional | - |
| `MerchantId` | `string` | Optional | - |
| `MerchantName` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

PaymentBatchSummary paymentBatchSummary = new PaymentBatchSummary
{
    CurrencyCode = "USD",
    PaymentSubTypeDescription = "Diners Club",
    StartTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    EndTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    SalesCount = 10,
    SalesAmount = "5000.01",
    CreditCount = 10,
    CreditAmount = "5000.01",
    AccountName = "ubmerchant296",
    AccountId = "ubmerchant296_acct",
    MerchantId = "ubmerchant296_3",
    MerchantName = "ubmerchant296_3",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

