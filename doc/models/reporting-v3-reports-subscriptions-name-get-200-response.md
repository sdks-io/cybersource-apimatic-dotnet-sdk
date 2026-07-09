
# Reporting V3 Reports Subscriptions Name Get 200 Response

Subscription Details

*This model accepts additional fields of type object.*

## Structure

`ReportingV3ReportsSubscriptionsNameGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrganizationId` | `string` | Optional | Selected Organization Id |
| `ReportDefinitionId` | `string` | Optional | Report Definition Id |
| `ReportDefinitionName` | `string` | Optional | Report Definition Class |
| `ReportMimeType` | `string` | Optional | Report Format<br><br>Valid values:<br><br>- application/xml<br>- text/csv |
| `ReportFrequency` | `string` | Optional | 'Report Frequency'<br>**NOTE: Do not document USER_DEFINED Frequency field in developer center**<br><br>Valid values:<br><br>- DAILY<br>- WEEKLY<br>- MONTHLY<br>- USER_DEFINED |
| `ReportInterval` | `string` | Optional | If the reportFrequency is User-defined, reportInterval should be in **ISO 8601 time format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Time Format](https://en.wikipedia.org/wiki/ISO_8601#Durations)<br><br>**Example time format for 2 hours and 30 Mins:**<br><br>- PT2H30M<br>  **NOTE: Do not document reportInterval field in developer center**<br><br>**Constraints**: *Pattern*: `^PT((([1-9]\|1[0-9]\|2[0-3])H(([1-9]\|[1-4][0-9]\|5[0-9])M)?)\|((([1-9]\|1[0-9]\|2[0-3])H)?([1-9]\|[1-4][0-9]\|5[0-9])M))$` |
| `ReportName` | `string` | Optional | Report Name |
| `Timezone` | `string` | Optional | Time Zone |
| `StartTime` | `DateTime?` | Optional | Start Time |
| `StartDay` | `int?` | Optional | Start Day |
| `ReportFields` | `List<string>` | Optional | List of all fields String values |
| `ReportFilters` | `object` | Optional | List of filters to apply |
| `ReportPreferences` | [`ReportPreferences`](../../doc/models/report-preferences.md) | Optional | Report Preferences |
| `GroupId` | `string` | Optional | Id for the selected group. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ReportingV3ReportsSubscriptionsNameGet200Response reportingV3ReportsSubscriptionsNameGet200Response = new ReportingV3ReportsSubscriptionsNameGet200Response
{
    OrganizationId = "Merchant 1",
    ReportDefinitionId = "210",
    ReportDefinitionName = "TransactionRequestDetailClass",
    ReportMimeType = "application/xml",
    ReportFrequency = "DAILY",
    ReportName = "My Transaction Request Detail Report",
    Timezone = "America/Chicago",
    StartTime = DateTime.ParseExact("2017-10-01T05:10:10+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    StartDay = 1,
    ReportFields = new List<string>
    {
        "Request.RequestID",
        "Request.TransactionDate",
        "Request.MerchantID",
    },
    ReportFilters = new Dictionary<string, object>
    {
        ["Application.Name"] = ApiHelper.JsonDeserialize<object>("[\"ics_auth\",\"ics_bill\"]"),
    },
    GroupId = "12345",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

