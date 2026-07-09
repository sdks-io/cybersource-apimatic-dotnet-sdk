
# Reporting V3 Chargeback Summaries Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3ChargebackSummariesGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrganizationId` | `string` | Optional | Organization Id |
| `StartTime` | `DateTime?` | Optional | Report Start Date |
| `EndTime` | `string` | Optional | Report Start Date |
| `ChargebackSummaries` | [`List<ChargebackSummary>`](../../doc/models/chargeback-summary.md) | Optional | List of Summary values |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ReportingV3ChargebackSummariesGet200Response reportingV3ChargebackSummariesGet200Response = new ReportingV3ChargebackSummariesGet200Response
{
    OrganizationId = "organizationId4",
    StartTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    EndTime = "endTime6",
    ChargebackSummaries = new List<ChargebackSummary>
    {
        new ChargebackSummary
        {
            Count = 5.16,
            Time = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            AccountId = "accountId0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

