# Search Transactions

```csharp
SearchTransactionsController searchTransactionsController = client.SearchTransactionsController;
```

## Class Name

`SearchTransactionsController`

## Methods

* [Create Search](../../doc/controllers/search-transactions.md#create-search)
* [Get Search](../../doc/controllers/search-transactions.md#get-search)


# Create Search

Create a search request.

```csharp
CreateSearchAsync(
    Models.CreateSearchRequest createSearchRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createSearchRequest` | [`CreateSearchRequest`](../../doc/models/create-search-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TssV2TransactionsPost201Response](../../doc/models/tss-v2-transactions-post-201-response.md).

## Example Usage

```csharp
CreateSearchRequest createSearchRequest = new CreateSearchRequest
{
    Save = false,
    Name = "Search By Code",
    Timezone = "America/Chicago",
    Query = "clientReferenceInformation.code:123456 AND submitTimeUtc:[NOW/DAY-7DAYS TO NOW/DAY+1DAY}",
    Offset = 0,
    Limit = 100,
    Sort = "id:asc, submitTimeUtc:asc",
};

try
{
    ApiResponse<TssV2TransactionsPost201Response> result = await searchTransactionsController.CreateSearchAsync(createSearchRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is TssV2TransactionsPost400ResponseException)
    {
       // TODO: Handle TssV2TransactionsPost400ResponseException exception here
    }
    if (e is TssV2TransactionsPost502ResponseException)
    {
       // TODO: Handle TssV2TransactionsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`TssV2TransactionsPost400ResponseException`](../../doc/models/tss-v2-transactions-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`TssV2TransactionsPost502ResponseException`](../../doc/models/tss-v2-transactions-post-502-response-exception.md) |


# Get Search

Include the Search ID in the GET request to retrieve the search results.

```csharp
GetSearchAsync(
    string searchId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `searchId` | `string` | Template, Required | Search ID. |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TssV2TransactionsPost201Response](../../doc/models/tss-v2-transactions-post-201-response.md).

## Example Usage

```csharp
string searchId = "searchId4";
try
{
    ApiResponse<TssV2TransactionsPost201Response> result = await searchTransactionsController.GetSearchAsync(searchId);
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
| 500 | Unexpected server error. | `ApiException` |

