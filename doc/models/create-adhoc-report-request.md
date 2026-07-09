
# Create Adhoc Report Request

*This model accepts additional fields of type object.*

## Structure

`CreateAdhocReportRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrganizationId` | `string` | Optional | Valid CyberSource Organization Id<br><br>**Constraints**: *Pattern*: `[a-zA-Z0-9-_]+` |
| `ReportDefinitionName` | `string` | Optional | **Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80`, *Pattern*: `[a-zA-Z0-9-]+` |
| `ReportFields` | `List<string>` | Optional | List of fields which needs to get included in a report |
| `ReportMimeType` | `string` | Optional | 'Format of the report'<br><br>Valid values:<br><br>- application/xml<br>- text/csv |
| `ReportName` | `string` | Optional | Name of the report<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128`, *Pattern*: `[a-zA-Z0-9-_ ]+` |
| `Timezone` | `string` | Optional | Timezone of the report |
| `ReportStartTime` | `DateTime?` | Optional | Start time of the report |
| `ReportEndTime` | `DateTime?` | Optional | End time of the report |
| `ReportFilters` | [`ReportFilters`](../../doc/models/report-filters.md) | Optional | - |
| `ReportPreferences` | [`ReportPreferences`](../../doc/models/report-preferences.md) | Optional | Report Preferences |
| `GroupName` | `string` | Optional | Specifies the group name<br><br>**Constraints**: *Pattern*: `[0-9]*` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

CreateAdhocReportRequest createAdhocReportRequest = new CreateAdhocReportRequest
{
    OrganizationId = "Test_Merchatnt_id",
    ReportDefinitionName = "TransactionRequestClass",
    ReportFields = new List<string>
    {
        "Request.RequestID",
        "Request.TransactionDate",
        "Request.MerchantID",
    },
    ReportMimeType = "application/xml",
    ReportName = "My Transaction Request report",
    Timezone = "America/Chicago",
    ReportStartTime = DateTime.ParseExact("2017-10-01T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ReportEndTime = DateTime.ParseExact("2017-10-02T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    GroupName = "myGroup",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

