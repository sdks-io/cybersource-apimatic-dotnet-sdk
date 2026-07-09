# Bin Lookup

```csharp
BinLookupController binLookupController = client.BinLookupController;
```

## Class Name

`BinLookupController`


# Get Account Info

The BIN Lookup Service is a versatile business tool that provides card network agnostic solution designed to ensure frictionless transaction experience by utilizing up-to-date Bank Identification Number (BIN) attributes sourced from multiple global and regional data sources.
This service helps to improve authorization rates by helping to route transactions to the best-suited card network, minimizes fraud through card detail verification and aids in regulatory compliance by identifying card properties. The service is flexible and provides businesses with a flexible choice of inputs such as primary account number (PAN), network token from major networks (such as Visa, American Express, Discover and several regional networks) which includes device PAN (DPAN), and all types of tokens generated via CyberSource Token Management Service (TMS).
Currently, the range of available credentials is contingent on the networks enabled for the business entity. Therefore, the network information specified in this documentation is illustrative and subject to personalized offerings for each reseller or merchant.

```csharp
GetAccountInfoAsync(
    Models.CreateBinLookupRequest createBinLookupRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createBinLookupRequest` | [`CreateBinLookupRequest`](../../doc/models/create-bin-lookup-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAccountInfoResponse](../../doc/models/get-account-info-response.md).

## Example Usage

```csharp
CreateBinLookupRequest createBinLookupRequest = new CreateBinLookupRequest
{
};

try
{
    ApiResponse<GetAccountInfoResponse> result = await binLookupController.GetAccountInfoAsync(createBinLookupRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is BinLookupv400ResponseException)
    {
       // TODO: Handle BinLookupv400ResponseException exception here
    }
    if (e is BinLookup403ResponseException)
    {
       // TODO: Handle BinLookup403ResponseException exception here
    }
    if (e is GetAccountInfoException)
    {
       // TODO: Handle GetAccountInfoException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`BinLookupv400ResponseException`](../../doc/models/bin-lookupv-400-response-exception.md) |
| 403 | Forbidden access. The request was rejected due to access restrictions on the account or resource. | [`BinLookup403ResponseException`](../../doc/models/bin-lookup-403-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`GetAccountInfoException`](../../doc/models/get-account-info-exception.md) |

