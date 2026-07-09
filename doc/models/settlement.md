
# Settlement

*This model accepts additional fields of type object.*

## Structure

`Settlement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestId` | `string` | Optional | An unique identification number assigned by CyberSource to identify the submitted request. |
| `TransactionType` | `string` | Optional | Transaction Type |
| `SubmissionTime` | `DateTime?` | Optional | Submission Date |
| `Amount` | `string` | Optional | Amount |
| `CurrencyCode` | `string` | Optional | Valid ISO 4217 ALPHA-3 currency code |
| `PaymentMethod` | `string` | Optional | payment method |
| `WalletType` | `string` | Optional | Solution Type (Wallet) |
| `PaymentType` | `string` | Optional | Payment Type |
| `AccountSuffix` | `string` | Optional | Account Suffix |
| `CybersourceBatchTime` | `DateTime?` | Optional | Cybersource Batch Time |
| `CybersourceBatchId` | `string` | Optional | Cybersource Batch Id |
| `CardType` | `string` | Optional | Card Type |
| `DebitNetwork` | `string` | Optional | Debit Network |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

Settlement settlement = new Settlement
{
    RequestId = "12345678901234567890123456",
    TransactionType = "Purchases",
    SubmissionTime = DateTime.ParseExact("2017-10-01T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Amount = "23.00",
    CurrencyCode = "USD",
    PaymentMethod = "VISA",
    WalletType = "V.me",
    PaymentType = "credit card",
    AccountSuffix = "0004",
    CybersourceBatchTime = DateTime.ParseExact("2017-10-01T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    CybersourceBatchId = "123123123123123",
    CardType = "null",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

