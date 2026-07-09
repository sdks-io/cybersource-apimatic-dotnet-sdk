# Net Fundings

```csharp
NetFundingsController netFundingsController = client.NetFundingsController;
```

## Class Name

`NetFundingsController`


# Get Net Funding Details

Get Netfunding information for an account or a merchant.

```csharp
GetNetFundingDetailsAsync(
    DateTime startTime,
    DateTime endTime,
    string organizationId = null,
    string groupName = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startTime` | `DateTime` | Query, Required | Valid report Start Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |
| `endTime` | `DateTime` | Query, Required | Valid report End Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |
| `groupName` | `string` | Query, Optional | Valid CyberSource Group Name. |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3NetFundingsGet200Response](../../doc/models/reporting-v3-net-fundings-get-200-response.md).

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
    ApiResponse<ReportingV3NetFundingsGet200Response> result = await netFundingsController.GetNetFundingDetailsAsync(
        startTime,
        endTime
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3NetFundingsGet400ResponseException)
    {
       // TODO: Handle ReportingV3NetFundingsGet400ResponseException exception here
    }
    if (e is ReportingV3NetFundingsGet500ResponseException)
    {
       // TODO: Handle ReportingV3NetFundingsGet500ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3NetFundingsGet400ResponseException`](../../doc/models/reporting-v3-net-fundings-get-400-response-exception.md) |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | `ApiException` |
| 404 | Report not found | `ApiException` |
| 500 | Internal Server Error | [`ReportingV3NetFundingsGet500ResponseException`](../../doc/models/reporting-v3-net-fundings-get-500-response-exception.md) |

