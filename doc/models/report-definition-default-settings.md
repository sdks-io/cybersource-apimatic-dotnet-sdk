
# Report Definition Default Settings

*This model accepts additional fields of type object.*

## Structure

`ReportDefinitionDefaultSettings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReportMimeType` | `string` | Optional | Report Format<br>Valid values:<br><br>- application/xml<br>- text/csv |
| `ReportFrequency` | `string` | Optional | Report Frequency Value<br>Valid Values:<br><br>- DAILY<br>- WEEKLY<br>- MONTHLY<br>- ADHOC |
| `ReportName` | `string` | Optional | Report Name |
| `Timezone` | `string` | Optional | Time Zone |
| `StartTime` | `string` | Optional | Start Time |
| `StartDay` | `int?` | Optional | Start Day |
| `ReportFilters` | `object` | Optional | List of filters to apply |
| `ReportPreferences` | [`ReportPreferences`](../../doc/models/report-preferences.md) | Optional | Report Preferences |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ReportDefinitionDefaultSettings reportDefinitionDefaultSettings = new ReportDefinitionDefaultSettings
{
    ReportMimeType = "application/xml",
    ReportFrequency = "DAILY",
    ReportName = "My Transaction Request Detail Report",
    Timezone = "America/Chicago",
    StartTime = "0000",
    StartDay = 1,
    ReportFilters = new Dictionary<string, object>
    {
        ["Application.Name"] = ApiHelper.JsonDeserialize<object>("[\"ics_auth\",\"ics_bill\"]"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

