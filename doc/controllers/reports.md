# Reports

API for creation and retrieval of Reports

```csharp
ReportsController reportsController = client.ReportsController;
```

## Class Name

`ReportsController`

## Methods

* [Search Reports](../../doc/controllers/reports.md#search-reports)
* [Create Report](../../doc/controllers/reports.md#create-report)
* [Get Report by Report Id](../../doc/controllers/reports.md#get-report-by-report-id)


# Search Reports

Retrieve a list of the available reports to which you are subscribed. This will also give you the reportId value, which you can also use to download a report.

```csharp
SearchReportsAsync(
    DateTime startTime,
    DateTime endTime,
    string timeQueryType,
    string organizationId = null,
    string reportMimeType = null,
    string reportFrequency = null,
    string reportName = null,
    int? reportDefinitionId = null,
    string reportStatus = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startTime` | `DateTime` | Query, Required | Valid report Start Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |
| `endTime` | `DateTime` | Query, Required | Valid report End Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |
| `timeQueryType` | `string` | Query, Required | Specify time you would like to search<br><br>Valid values:<br><br>- reportTimeFrame<br>- executedTime |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |
| `reportMimeType` | `string` | Query, Optional | Valid Report Format<br><br>Valid values:<br><br>- application/xml<br>- text/csv |
| `reportFrequency` | `string` | Query, Optional | Valid Report Frequency<br><br>Valid values:<br><br>- DAILY<br>- WEEKLY<br>- MONTHLY<br>- USER_DEFINED<br>- ADHOC |
| `reportName` | `string` | Query, Optional | Valid Report Name |
| `reportDefinitionId` | `int?` | Query, Optional | Valid Report Definition Id |
| `reportStatus` | `string` | Query, Optional | Valid Report Status<br><br>Valid values:<br><br>- COMPLETED<br>- PENDING<br>- QUEUED<br>- RUNNING<br>- ERROR<br>- NO_DATA |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3ReportsGet200Response](../../doc/models/reporting-v3-reports-get-200-response.md).

## Example Usage

```csharp
DateTime startTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind);
DateTime endTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind);
string timeQueryType = "timeQueryType8";
try
{
    ApiResponse<ReportingV3ReportsGet200Response> result = await reportsController.SearchReportsAsync(
        startTime,
        endTime,
        timeQueryType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3ReportsGet400ResponseException)
    {
       // TODO: Handle ReportingV3ReportsGet400ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid Request | [`ReportingV3ReportsGet400ResponseException`](../../doc/models/reporting-v3-reports-get-400-response-exception.md) |
| 404 | No Reports Found | `ApiException` |


# Create Report

Create a one-time report. You must specify the type of report in reportDefinitionName. For a list of values for reportDefinitionName, see the [Reporting Developer Guide](https://www.cybersource.com/developers/documentation/reporting_and_reconciliation)

```csharp
CreateReportAsync(
    Models.CreateAdhocReportRequest createAdhocReportRequest,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createAdhocReportRequest` | [`CreateAdhocReportRequest`](../../doc/models/create-adhoc-report-request.md) | Body, Required | Report subscription request payload |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**201**: Created

`Task`

## Example Usage

```csharp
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
    ReportStartTime = DateTime.ParseExact("10/01/2017 05:10:10", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ReportEndTime = DateTime.ParseExact("10/02/2017 05:10:10", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    GroupName = "myGroup",
};

try
{
    await reportsController.CreateReportAsync(createAdhocReportRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3ReportsPost400ResponseException)
    {
       // TODO: Handle ReportingV3ReportsPost400ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3ReportsPost400ResponseException`](../../doc/models/reporting-v3-reports-post-400-response-exception.md) |


# Get Report by Report Id

Download a report using the reportId value. If you don’t already know this value, you can obtain it using the Retrieve available reports call.

```csharp
GetReportByReportIdAsync(
    string reportId,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportId` | `string` | Template, Required | Valid Report Id |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3ReportsIdGet200Response](../../doc/models/reporting-v3-reports-id-get-200-response.md).

## Example Usage

```csharp
string reportId = "reportId6";
try
{
    ApiResponse<ReportingV3ReportsIdGet200Response> result = await reportsController.GetReportByReportIdAsync(reportId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3ReportsIdPost400ResponseException)
    {
       // TODO: Handle ReportingV3ReportsIdPost400ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid Request | [`ReportingV3ReportsIdPost400ResponseException`](../../doc/models/reporting-v3-reports-id-post-400-response-exception.md) |
| 404 | No Reports Found | `ApiException` |

