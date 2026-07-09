
# Settlement Status

Settlement Status Section Values.

*This model accepts additional fields of type object.*

## Structure

`SettlementStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestId` | `string` | Optional | An unique identification number assigned by CyberSource to identify the submitted request.<br><br>**Constraints**: *Maximum Length*: `26` |
| `Status` | `string` | Optional | Settlement Status |
| `SettlementTime` | `DateTime?` | Optional | Settlement Date |
| `ReasonCode` | `string` | Optional | ReasonCode |
| `ErrorText` | `string` | Optional | errorText |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

SettlementStatus settlementStatus = new SettlementStatus
{
    RequestId = "12345678901234567890123456",
    Status = "Settlement Status",
    SettlementTime = DateTime.ParseExact("2017-10-01T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ReasonCode = "reasonCode",
    ErrorText = "errorText",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

