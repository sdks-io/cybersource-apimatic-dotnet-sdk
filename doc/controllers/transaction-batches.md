# Transaction Batches

Get a list of batch files or details of Individual file processed through the Offline Transaction Submission Services.

```csharp
TransactionBatchesController transactionBatchesController = client.TransactionBatchesController;
```

## Class Name

`TransactionBatchesController`

## Methods

* [Get Transaction Batches](../../doc/controllers/transaction-batches.md#get-transaction-batches)
* [Get Transaction Batch Id](../../doc/controllers/transaction-batches.md#get-transaction-batch-id)
* [Get Transaction Batch Details](../../doc/controllers/transaction-batches.md#get-transaction-batch-details)


# Get Transaction Batches

Provide the date and time search range to get a list of Batch Files ready for settlement

```csharp
GetTransactionBatchesAsync(
    DateTime startTime,
    DateTime endTime)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startTime` | `DateTime` | Query, Required | Valid report Start Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZZ |
| `endTime` | `DateTime` | Query, Required | Valid report End Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZZ |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV1TransactionBatchesGet200Response](../../doc/models/pts-v1-transaction-batches-get-200-response.md).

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
    ApiResponse<PtsV1TransactionBatchesGet200Response> result = await transactionBatchesController.GetTransactionBatchesAsync(
        startTime,
        endTime
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV1TransactionBatchesGet400ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet400ResponseException exception here
    }
    if (e is PtsV1TransactionBatchesGet401ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet401ResponseException exception here
    }
    if (e is PtsV1TransactionBatchesGet403ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet403ResponseException exception here
    }
    if (e is PtsV1TransactionBatchesGet404ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet404ResponseException exception here
    }
    if (e is PtsV1TransactionBatchesGet500ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet500ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`PtsV1TransactionBatchesGet400ResponseException`](../../doc/models/pts-v1-transaction-batches-get-400-response-exception.md) |
| 401 | Not Authorized | [`PtsV1TransactionBatchesGet401ResponseException`](../../doc/models/pts-v1-transaction-batches-get-401-response-exception.md) |
| 403 | No Authenticated | [`PtsV1TransactionBatchesGet403ResponseException`](../../doc/models/pts-v1-transaction-batches-get-403-response-exception.md) |
| 404 | No Reports Found | [`PtsV1TransactionBatchesGet404ResponseException`](../../doc/models/pts-v1-transaction-batches-get-404-response-exception.md) |
| 500 | Bad Gateway | [`PtsV1TransactionBatchesGet500ResponseException`](../../doc/models/pts-v1-transaction-batches-get-500-response-exception.md) |


# Get Transaction Batch Id

This API provides details like upload date, completion date, transaction count and accepted and rejected transaction count of the individual batch file using the batch id

```csharp
GetTransactionBatchIdAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The batch id assigned for the template. |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV1TransactionBatchesIdGet200Response](../../doc/models/pts-v1-transaction-batches-id-get-200-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<PtsV1TransactionBatchesIdGet200Response> result = await transactionBatchesController.GetTransactionBatchIdAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV1TransactionBatchesGet400ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet400ResponseException exception here
    }
    if (e is PtsV1TransactionBatchesGet401ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet401ResponseException exception here
    }
    if (e is PtsV1TransactionBatchesGet403ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet403ResponseException exception here
    }
    if (e is PtsV1TransactionBatchesGet404ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet404ResponseException exception here
    }
    if (e is PtsV1TransactionBatchesGet502ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchesGet502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`PtsV1TransactionBatchesGet400ResponseException`](../../doc/models/pts-v1-transaction-batches-get-400-response-exception.md) |
| 401 | Not Authorized | [`PtsV1TransactionBatchesGet401ResponseException`](../../doc/models/pts-v1-transaction-batches-get-401-response-exception.md) |
| 403 | No Authenticated | [`PtsV1TransactionBatchesGet403ResponseException`](../../doc/models/pts-v1-transaction-batches-get-403-response-exception.md) |
| 404 | No Reports Found | [`PtsV1TransactionBatchesGet404ResponseException`](../../doc/models/pts-v1-transaction-batches-get-404-response-exception.md) |
| 502 | Bad Gateway | [`PtsV1TransactionBatchesGet502ResponseException`](../../doc/models/pts-v1-transaction-batches-get-502-response-exception.md) |


# Get Transaction Batch Details

Provides real-time detailed status information about the transactions that you previously uploaded in the Business Center or processed with the Offline Transaction File Submission service.

```csharp
GetTransactionBatchDetailsAsync(
    string id,
    DateTime? uploadDate = null,
    string status = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The batch id assigned for the template. |
| `uploadDate` | `DateTime?` | Query, Optional | Date in which the original batch file was uploaded. Date must be in ISO-8601 format.<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br>**Example date format:**<br><br>- yyyy-MM-dd |
| `status` | `string` | Query, Optional | Allows you to filter by rejected response.<br><br>Valid values:<br><br>- Rejected |

## Response Type

**200**: OK

`Task`

## Example Usage

```csharp
string id = "id0";
try
{
    await transactionBatchesController.GetTransactionBatchDetailsAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV1TransactionBatchDetailsGet400ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchDetailsGet400ResponseException exception here
    }
    if (e is PtsV1TransactionBatchDetailsGet401ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchDetailsGet401ResponseException exception here
    }
    if (e is PtsV1TransactionBatchDetailsGet403ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchDetailsGet403ResponseException exception here
    }
    if (e is PtsV1TransactionBatchDetailsGet404ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchDetailsGet404ResponseException exception here
    }
    if (e is PtsV1TransactionBatchDetailsGet502ResponseException)
    {
       // TODO: Handle PtsV1TransactionBatchDetailsGet502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`PtsV1TransactionBatchDetailsGet400ResponseException`](../../doc/models/pts-v1-transaction-batch-details-get-400-response-exception.md) |
| 401 | Not Authorized | [`PtsV1TransactionBatchDetailsGet401ResponseException`](../../doc/models/pts-v1-transaction-batch-details-get-401-response-exception.md) |
| 403 | No Authenticated | [`PtsV1TransactionBatchDetailsGet403ResponseException`](../../doc/models/pts-v1-transaction-batch-details-get-403-response-exception.md) |
| 404 | No Reports Found | [`PtsV1TransactionBatchDetailsGet404ResponseException`](../../doc/models/pts-v1-transaction-batch-details-get-404-response-exception.md) |
| 502 | Bad Gateway | [`PtsV1TransactionBatchDetailsGet502ResponseException`](../../doc/models/pts-v1-transaction-batch-details-get-502-response-exception.md) |

