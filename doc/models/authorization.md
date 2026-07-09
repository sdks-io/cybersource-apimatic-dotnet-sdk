
# Authorization

Authorization Info Values

*This model accepts additional fields of type object.*

## Structure

`Authorization`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestId` | `string` | Optional | An unique identification number assigned by CyberSource to identify the submitted request. |
| `TransactionReferenceNumber` | `string` | Optional | Authorization Transaction Reference Number |
| `Time` | `DateTime?` | Optional | Authorization Date |
| `AuthorizationRequestId` | `string` | Optional | Authorization Request Id |
| `Amount` | `string` | Optional | Authorization Amount |
| `CurrencyCode` | `string` | Optional | Valid ISO 4217 ALPHA-3 currency code |
| `Code` | `string` | Optional | Authorization Code |
| `Rcode` | `string` | Optional | Authorization RCode |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

Authorization authorization = new Authorization
{
    RequestId = "12345678901234567890123456",
    TransactionReferenceNumber = "RZ3J9WCS9J27",
    Time = DateTime.ParseExact("2017-10-01T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    AuthorizationRequestId = "12345678901234567890123459",
    Amount = "2.50",
    CurrencyCode = "USD",
    Code = "160780",
    Rcode = "1",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

