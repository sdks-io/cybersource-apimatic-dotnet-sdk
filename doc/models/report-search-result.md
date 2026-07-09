
# Report Search Result

Report Search Result Bean

*This model accepts additional fields of type object.*

## Structure

`ReportSearchResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Link` | [`Link`](../../doc/models/link.md) | Optional | - |
| `ReportDefinitionId` | `string` | Optional | Unique Report Identifier of each report type |
| `ReportName` | `string` | Optional | Name of the report specified by merchant while creating the report |
| `ReportMimeType` | `string` | Optional | Format of the report to get generated<br>Valid Values:<br><br>- application/xml<br>- text/csv |
| `ReportFrequency` | `string` | Optional | Frequency of the report to get generated<br>Valid Values:<br><br>- DAILY<br>- WEEKLY<br>- MONTHLY<br>- ADHOC |
| `Status` | `string` | Optional | Status of the report<br>Valid Values:<br><br>- COMPLETED<br>- PENDING<br>- QUEUED<br>- RUNNING<br>- ERROR<br>- NO_DATA |
| `ReportStartTime` | `DateTime?` | Optional | Specifies the report start time in ISO 8601 format |
| `ReportEndTime` | `DateTime?` | Optional | Specifies the report end time in ISO 8601 format |
| `Timezone` | `string` | Optional | Time Zone |
| `ReportId` | `string` | Optional | Unique identifier generated for every reports |
| `OrganizationId` | `string` | Optional | CyberSource Merchant Id |
| `QueuedTime` | `DateTime?` | Optional | Specifies the time of the report in queued  in ISO 8601 format |
| `ReportGeneratingTime` | `DateTime?` | Optional | Specifies the time of the report started to generate  in ISO 8601 format |
| `ReportCompletedTime` | `DateTime?` | Optional | Specifies the time of the report completed the generation  in ISO 8601 format |
| `SubscriptionType` | `string` | Optional | Specifies whether the subscription created is either Custom, Standard or Classic |
| `GroupId` | `string` | Optional | Id for selected group. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

ReportSearchResult reportSearchResult = new ReportSearchResult
{
    Link = new Link
    {
        ReportDownload = new ReportDownload
        {
            Href = "href4",
            Method = "method4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ReportDefinitionId = "210",
    ReportName = "MyTransactionRequestDetailReport",
    ReportMimeType = "application/xml",
    ReportFrequency = "DAILY",
    ReportStartTime = DateTime.ParseExact("2017-10-01T05:00:00+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ReportEndTime = DateTime.ParseExact("2017-10-02T05:00:00+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Timezone = "America/Chicago",
    ReportId = "6d9cb5b6-0e97-2d03-e053-7cb8d30af52e",
    OrganizationId = "Test_MerchantId",
    QueuedTime = DateTime.ParseExact("2017-10-03T05:00:00+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ReportGeneratingTime = DateTime.ParseExact("2017-10-03T05:00:00+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ReportCompletedTime = DateTime.ParseExact("2017-10-03T05:10:00+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    SubscriptionType = "CUSTOM",
    GroupId = "12345",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

