
# Create Report Subscription Request

*This model accepts additional fields of type object.*

## Structure

`CreateReportSubscriptionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrganizationId` | `string` | Optional | Valid CyberSource organizationId<br><br>**Constraints**: *Pattern*: `[a-zA-Z0-9-_]+` |
| `ReportDefinitionName` | `string` | Required | Valid Report Definition Name<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80`, *Pattern*: `[a-zA-Z0-9-]+` |
| `ReportFields` | `List<string>` | Required | - |
| `ReportMimeType` | `string` | Required | Valid values:<br><br>- application/xml<br>- text/csv |
| `ReportFrequency` | `string` | Required | 'The frequency for which subscription is created.'<br>**NOTE: Do not document USER_DEFINED Frequency field in developer center**<br>Valid Values:<br><br>- 'DAILY'<br>- 'WEEKLY'<br>- 'MONTHLY'<br>- 'USER_DEFINED' |
| `ReportInterval` | `string` | Optional | If the reportFrequency is User-defined, reportInterval should be in **ISO 8601 time format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Time Format](https://en.wikipedia.org/wiki/ISO_8601#Durations)<br><br>**Example time format for 2 hours and 30 Mins:**<br><br>- PT2H30M<br>  **NOTE: Do not document reportInterval field in developer center**<br><br>**Constraints**: *Pattern*: `^PT((([1-9]\|1[0-9]\|2[0-3])H(([1-9]\|[1-4][0-9]\|5[0-9])M)?)\|((([1-9]\|1[0-9]\|2[0-3])H)?([1-9]\|[1-4][0-9]\|5[0-9])M))$` |
| `ReportName` | `string` | Required | **Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128`, *Pattern*: `[a-zA-Z0-9-_ ]+` |
| `Timezone` | `string` | Required | - |
| `StartTime` | `string` | Required | The hour at which the report generation should start. It should be in hhmm format. |
| `StartDay` | `int?` | Optional | This is the start day if the frequency is WEEKLY or MONTHLY. The value varies from 1-7 for WEEKLY and 1-31 for MONTHLY. For WEEKLY 1 means Sunday and 7 means Saturday. By default the value is 1.<br><br>**Constraints**: `>= 1`, `<= 31` |
| `ReportFilters` | `object` | Optional | List of filters to apply |
| `ReportPreferences` | [`ReportPreferences`](../../doc/models/report-preferences.md) | Optional | Report Preferences |
| `GroupName` | `string` | Optional | Valid GroupName<br><br>**Constraints**: *Pattern*: `[a-zA-Z0-9-_ ]+` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

CreateReportSubscriptionRequest createReportSubscriptionRequest = new CreateReportSubscriptionRequest
{
    ReportDefinitionName = "TransactionDetailReportClass",
    ReportFields = new List<string>
    {
        "Request.RequestID",
        "Request.TransactionDate",
        "Request.MerchantID",
    },
    ReportMimeType = "application/xml",
    ReportFrequency = "DAILY",
    ReportName = "My Daily Subscription",
    Timezone = "America/Chicago",
    StartTime = "0900",
    OrganizationId = "Merchant 1",
    ReportInterval = "reportInterval4",
    StartDay = 31,
    ReportFilters = new Dictionary<string, object>
    {
        ["Application.Name"] = ApiHelper.JsonDeserialize<object>("[\"ics_auth\",\"ics_bill\"]"),
    },
    ReportPreferences = new ReportPreferences
    {
        SignedAmounts = false,
        FieldNameConvention = "fieldNameConvention8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    GroupName = "CEMEA Group",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

