# Notification of Changes

```csharp
NotificationOfChangesController notificationOfChangesController = client.NotificationOfChangesController;
```

## Class Name

`NotificationOfChangesController`


# Get Notification of Change Report

Download the Notification of Change report. This report shows eCheck-related fields updated as a result of a response to an eCheck settlement transaction.

```csharp
GetNotificationOfChangeReportAsync(
    DateTime startTime,
    DateTime endTime)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startTime` | `DateTime` | Query, Required | Valid report Start Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |
| `endTime` | `DateTime` | Query, Required | Valid report End Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3NotificationofChangesGet200Response](../../doc/models/reporting-v3-notificationof-changes-get-200-response.md).

## Example Usage

```csharp
DateTime startTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind);
DateTime endTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind);
try
{
    ApiResponse<ReportingV3NotificationofChangesGet200Response> result = await notificationOfChangesController.GetNotificationOfChangeReportAsync(
        startTime,
        endTime
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3NotificationofChangesGet400ResponseException)
    {
       // TODO: Handle ReportingV3NotificationofChangesGet400ResponseException exception here
    }
    if (e is ReportingV3NotificationofChangesGet404ResponseException)
    {
       // TODO: Handle ReportingV3NotificationofChangesGet404ResponseException exception here
    }
    if (e is ReportingV3NotificationofChangesGet500ResponseException)
    {
       // TODO: Handle ReportingV3NotificationofChangesGet500ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3NotificationofChangesGet400ResponseException`](../../doc/models/reporting-v3-notificationof-changes-get-400-response-exception.md) |
| 401 | Unauthorized. Token provided is no more valid. | `ApiException` |
| 404 | Report not found | [`ReportingV3NotificationofChangesGet404ResponseException`](../../doc/models/reporting-v3-notificationof-changes-get-404-response-exception.md) |
| 500 | Internal Server Error | [`ReportingV3NotificationofChangesGet500ResponseException`](../../doc/models/reporting-v3-notificationof-changes-get-500-response-exception.md) |

