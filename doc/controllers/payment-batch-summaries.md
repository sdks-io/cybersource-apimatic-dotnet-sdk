# Payment Batch Summaries

```csharp
PaymentBatchSummariesController paymentBatchSummariesController = client.PaymentBatchSummariesController;
```

## Class Name

`PaymentBatchSummariesController`


# Get Payment Batch Summary

Scope can be either account/merchant or reseller.

```csharp
GetPaymentBatchSummaryAsync(
    DateTime startTime,
    DateTime endTime,
    string organizationId = null,
    string rollUp = null,
    string breakdown = null,
    int? startDayOfWeek = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startTime` | `DateTime` | Query, Required | Valid report Start Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |
| `endTime` | `DateTime` | Query, Required | Valid report End Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZ (e.g. 2018-01-01T00:00:00.000Z) |
| `organizationId` | `string` | Query, Optional | Valid Organization Id<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32`, *Pattern*: `[a-zA-Z0-9-_]+` |
| `rollUp` | `string` | Query, Optional | Conditional - RollUp for data for day/week/month. Required while getting breakdown data for a Merchant |
| `breakdown` | `string` | Query, Optional | Conditional - Breakdown on account_rollup/all_merchant/selected_merchant. Required while getting breakdown data for a Merchant. |
| `startDayOfWeek` | `int?` | Query, Optional | Optional - Start day of week to breakdown data for weeks in a month<br><br>**Constraints**: `>= 1`, `<= 7` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReportingV3PaymentBatchSummariesGet200Response](../../doc/models/reporting-v3-payment-batch-summaries-get-200-response.md).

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
    ApiResponse<ReportingV3PaymentBatchSummariesGet200Response> result = await paymentBatchSummariesController.GetPaymentBatchSummaryAsync(
        startTime,
        endTime
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReportingV3PaymentBatchSummariesGet200Response1Exception)
    {
       // TODO: Handle ReportingV3PaymentBatchSummariesGet200Response1Exception exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request | [`ReportingV3PaymentBatchSummariesGet200Response1Exception`](../../doc/models/reporting-v3-payment-batch-summaries-get-200-response-1-exception.md) |
| 404 | Payment Batch Summary not found | `ApiException` |

