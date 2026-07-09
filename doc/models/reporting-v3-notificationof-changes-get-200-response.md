
# Reporting V3 Notificationof Changes Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3NotificationofChangesGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `NotificationOfChanges` | [`List<NotificationOfChange>`](../../doc/models/notification-of-change.md) | Optional | List of Notification Of Change Info values |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ReportingV3NotificationofChangesGet200Response reportingV3NotificationofChangesGet200Response = new ReportingV3NotificationofChangesGet200Response
{
    NotificationOfChanges = new List<NotificationOfChange>
    {
        new NotificationOfChange
        {
            MerchantReferenceNumber = "merchantReferenceNumber4",
            TransactionReferenceNumber = "transactionReferenceNumber4",
            Time = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Code = "code2",
            AccountType = "accountType4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new NotificationOfChange
        {
            MerchantReferenceNumber = "merchantReferenceNumber4",
            TransactionReferenceNumber = "transactionReferenceNumber4",
            Time = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Code = "code2",
            AccountType = "accountType4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new NotificationOfChange
        {
            MerchantReferenceNumber = "merchantReferenceNumber4",
            TransactionReferenceNumber = "transactionReferenceNumber4",
            Time = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Code = "code2",
            AccountType = "accountType4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

