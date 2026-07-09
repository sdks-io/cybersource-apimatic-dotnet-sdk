
# Predefined Subscription Request Bean

*This model accepts additional fields of type object.*

## Structure

`PredefinedSubscriptionRequestBean`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReportDefinitionName` | `string` | Required | Valid Report Definition Name<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80`, *Pattern*: `[a-zA-Z]+` |
| `SubscriptionType` | `string` | Required | The subscription type for which report definition is required. Valid values are CLASSIC and STANDARD.<br>Valid Values:<br><br>- CLASSIC<br>- STANDARD |
| `ReportName` | `string` | Optional | **Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128`, *Pattern*: `[a-zA-Z0-9-_ ]+` |
| `ReportMimeType` | `string` | Optional | Report Format  <br>Valid Values:<br><br>- application/xml<br>- text/csv |
| `ReportFrequency` | `string` | Optional | 'The frequency for which subscription is created. For Standard we can have DAILY, WEEKLY and MONTHLY. But for Classic we will have only DAILY.'<br>**NOTE: Do not document USER_DEFINED Frequency field in developer center**<br>Valid Values:<br><br>- 'DAILY'<br>- 'WEEKLY'<br>- 'MONTHLY'<br>- 'USER_DEFINED' |
| `ReportInterval` | `string` | Optional | If the reportFrequency is User-defined, reportInterval should be in **ISO 8601 time format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Time Format](https://en.wikipedia.org/wiki/ISO_8601#Durations)<br><br>**Example time format for 2 hours and 30 Mins:**<br><br>- PT2H30M<br>  **NOTE: Do not document reportInterval field in developer center**<br><br>**Constraints**: *Pattern*: `^PT((([1-9]\|1[0-9]\|2[0-3])H(([1-9]\|[1-4][0-9]\|5[0-9])M)?)\|((([1-9]\|1[0-9]\|2[0-3])H)?([1-9]\|[1-4][0-9]\|5[0-9])M))$` |
| `Timezone` | `string` | Optional | By Default the timezone for Standard subscription is PST. And for Classic subscription it will be GMT. If user provides any other time zone apart from PST for Standard subscription api should error out. |
| `StartTime` | `string` | Optional | The hour at which the report generation should start. It should be in hhmm format. By Default it will be 0000. The format is 24 hours format. |
| `StartDay` | `int?` | Optional | This is the start day if the frequency is WEEKLY or MONTHLY. The value varies from 1-7 for WEEKLY and 1-31 for MONTHLY. For WEEKLY 1 means Sunday and 7 means Saturday. By default the value is 1.<br><br>**Constraints**: `>= 1`, `<= 31` |
| `SubscriptionStatus` | `string` | Optional | The status for subscription which is either created or updated. By default it is ACTIVE.<br>Valid Values:<br><br>- ACTIVE<br>- INACTIVE |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PredefinedSubscriptionRequestBean predefinedSubscriptionRequestBean = new PredefinedSubscriptionRequestBean
{
    ReportDefinitionName = "TransactionDetailReportClass",
    SubscriptionType = "subscriptionType0",
    ReportName = "TransactionDetailReport_Daily_Classic",
    ReportMimeType = "application/xml",
    ReportFrequency = "DAILY",
    ReportInterval = "reportInterval0",
    Timezone = "America/Los_Angeles",
    StartTime = "0900",
    SubscriptionStatus = "ACTIVE",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

