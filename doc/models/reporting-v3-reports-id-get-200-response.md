
# Reporting V3 Reports Id Get 200 Response

Report Log

*This model accepts additional fields of type object.*

## Structure

`ReportingV3ReportsIdGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrganizationId` | `string` | Optional | CyberSource merchant id |
| `ReportId` | `string` | Optional | Report ID Value |
| `ReportDefinitionId` | `string` | Optional | Report definition Id |
| `ReportName` | `string` | Optional | Report Name |
| `ReportMimeType` | `string` | Optional | Report Format<br><br>Valid values:<br><br>- application/xml<br>- text/csv |
| `ReportFrequency` | `string` | Optional | Report Frequency Value<br><br>Valid values:<br><br>- DAILY<br>- WEEKLY<br>- MONTHLY<br>- ADHOC |
| `ReportFields` | `List<string>` | Optional | List of Integer Values |
| `ReportStatus` | `string` | Optional | Report Status Value<br><br>Valid values:<br><br>- COMPLETED<br>- PENDING<br>- QUEUED<br>- RUNNING<br>- ERROR<br>- NO_DATA<br>- RERUN |
| `ReportStartTime` | `DateTime?` | Optional | Report Start Time Value |
| `ReportEndTime` | `DateTime?` | Optional | Report End Time Value |
| `Timezone` | `string` | Optional | Time Zone Value |
| `ReportFilters` | `object` | Optional | List of filters to apply |
| `ReportPreferences` | [`ReportPreferences`](../../doc/models/report-preferences.md) | Optional | Report Preferences |
| `GroupId` | `string` | Optional | Id for selected group. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ReportingV3ReportsIdGet200Response reportingV3ReportsIdGet200Response = new ReportingV3ReportsIdGet200Response
{
    OrganizationId = "myMerchantId",
    ReportId = "6da01922-bb8e-a1fb-e053-7cb8d30ade29",
    ReportDefinitionId = "210",
    ReportName = "My Transaction Request report",
    ReportMimeType = "application/xml",
    ReportFrequency = "DAILY",
    ReportFields = new List<string>
    {
        "Request.RequestID",
        "Request.TransactionDate",
        "Request.MerchantID",
    },
    ReportStartTime = DateTime.ParseExact("2017-10-01T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ReportEndTime = DateTime.ParseExact("2017-10-02T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Timezone = "America/Chicago",
    ReportFilters = new Dictionary<string, object>
    {
        ["Application.Name"] = ApiHelper.JsonDeserialize<object>("[\"ics_auth\",\"ics_bill\"]"),
    },
    GroupId = "12345",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

