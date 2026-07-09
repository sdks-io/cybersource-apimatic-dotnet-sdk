# Report Downloads

```csharp
ReportDownloadsController reportDownloadsController = client.ReportDownloadsController;
```

## Class Name

`ReportDownloadsController`


# Download Report

Download a report using the unique report name and date.

```csharp
DownloadReportAsync(
    DateTime reportDate,
    string reportName,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportDate` | `DateTime` | Query, Required | Valid date on which to download the report in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br>yyyy-mm-dd<br>For reports that span multiple days, this value would be the end date of the report in the time zone of the report subscription.<br>Example 1: If your report start date is 2020-03-06 and the end date is 2020-03-09, the reportDate passed in the query is 2020-03-09.<br>Example 2: If your report runs from midnight to midnight on 2020-03-09, the reportDate passed in the query is 2020-03-10 |
| `reportName` | `string` | Query, Required | Name of the report to download |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: OK

`Task`

## Example Usage

```csharp
DateTime reportDate = DateTime.Parse("2016-03-13");
string reportName = "reportName0";
try
{
    await reportDownloadsController.DownloadReportAsync(
        reportDate,
        reportName
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is Reportingv3ReportDownloadsGet400ResponseException)
    {
       // TODO: Handle Reportingv3ReportDownloadsGet400ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid Request | [`Reportingv3ReportDownloadsGet400ResponseException`](../../doc/models/reportingv-3-report-downloads-get-400-response-exception.md) |
| 404 | No Reports Found | `ApiException` |

