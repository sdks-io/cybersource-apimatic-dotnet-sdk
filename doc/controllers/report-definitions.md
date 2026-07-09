# Report Definitions

```csharp
ReportDefinitionsController reportDefinitionsController = client.ReportDefinitionsController;
```

## Class Name

`ReportDefinitionsController`

## Methods

* [Get Resource Info by Report Definition](../../doc/controllers/report-definitions.md#get-resource-info-by-report-definition)
* [Get Resource V2 Info](../../doc/controllers/report-definitions.md#get-resource-v2-info)


# Get Resource Info by Report Definition

View the attributes of an individual report type. For a list of values for reportDefinitionName, see the [Reporting Developer Guide](https://www.cybersource.com/developers/documentation/reporting_and_reconciliation/)

```csharp
GetResourceInfoByReportDefinitionAsync(
    string reportDefinitionName,
    string subscriptionType = null,
    string reportMimeType = null,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportDefinitionName` | `string` | Template, Required | Name of the Report definition to retrieve |
| `subscriptionType` | `string` | Query, Optional | The subscription type for which report definition is required. By default the type will be CUSTOM.<br>Valid Values:<br><br>- CLASSIC<br>- CUSTOM<br>- STANDARD |
| `reportMimeType` | `string` | Query, Optional | The format for which the report definition is required. By default the value will be CSV.<br>Valid Values:<br><br>- application/xml<br>- text/csv |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3ReportDefinitionsNameGet200Response](../../doc/models/reporting-v3-report-definitions-name-get-200-response.md).

## Example Usage

```csharp
string reportDefinitionName = "reportDefinitionName8";
try
{
    ApiResponse<ReportingV3ReportDefinitionsNameGet200Response> result = await reportDefinitionsController.GetResourceInfoByReportDefinitionAsync(reportDefinitionName);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3ReportDefinitionsNameGet400ResponseException)
    {
       // TODO: Handle ReportingV3ReportDefinitionsNameGet400ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3ReportDefinitionsNameGet400ResponseException`](../../doc/models/reporting-v3-report-definitions-name-get-400-response-exception.md) |
| 404 | Report not found | `ApiException` |


# Get Resource V2 Info

View a list of supported reports and their attributes before subscribing to them.

```csharp
GetResourceV2InfoAsync(
    string subscriptionType = null,
    string organizationId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `subscriptionType` | `string` | Query, Optional | Valid Values:<br><br>- CLASSIC<br>- CUSTOM<br>- STANDARD |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3ReportDefinitionsGet200Response](../../doc/models/reporting-v3-report-definitions-get-200-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<ReportingV3ReportDefinitionsGet200Response> result = await reportDefinitionsController.GetResourceV2InfoAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3ReportDefinitionsGet400ResponseException)
    {
       // TODO: Handle ReportingV3ReportDefinitionsGet400ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3ReportDefinitionsGet400ResponseException`](../../doc/models/reporting-v3-report-definitions-get-400-response-exception.md) |
| 404 | Report not found | `ApiException` |

