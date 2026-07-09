
# Notification of Change

Notification Of Change

*This model accepts additional fields of type object.*

## Structure

`NotificationOfChange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantReferenceNumber` | `string` | Optional | Merchant Reference Number |
| `TransactionReferenceNumber` | `string` | Optional | Transaction Reference Number |
| `Time` | `DateTime?` | Optional | Notification Of Change Date(ISO 8601 Extended) |
| `Code` | `string` | Optional | Merchant Reference Number |
| `AccountType` | `string` | Optional | Account Type |
| `RoutingNumber` | `string` | Optional | Routing Number |
| `AccountNumber` | `string` | Optional | Account Number |
| `ConsumerName` | `string` | Optional | Consumer Name |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

NotificationOfChange notificationOfChange = new NotificationOfChange
{
    MerchantReferenceNumber = "TC30877-10",
    TransactionReferenceNumber = "55563",
    Time = DateTime.ParseExact("2017-10-01T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Code = "TC30877-10",
    AccountType = "Checking Account",
    RoutingNumber = "123456789",
    AccountNumber = "############1234",
    ConsumerName = "Consumer Name",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

