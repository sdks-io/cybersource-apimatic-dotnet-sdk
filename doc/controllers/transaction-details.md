# Transaction Details

```csharp
TransactionDetailsController transactionDetailsController = client.TransactionDetailsController;
```

## Class Name

`TransactionDetailsController`


# Get Transaction

Include the Request ID in the GET request to retrieve the transaction details.

```csharp
GetTransactionAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Request ID. |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TssV2TransactionsGet200Response](../../doc/models/tss-v2-transactions-get-200-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<TssV2TransactionsGet200Response> result = await transactionDetailsController.GetTransactionAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | The specified resource not found in the system. | `ApiException` |
| 500 | Unexpected server error | `ApiException` |

