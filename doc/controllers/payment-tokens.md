# Payment-Tokens

A payment-tokens is a service that is used for retrieving vault details or deleting vault id/payment method.

```csharp
PaymentTokensController paymentTokensController = client.PaymentTokensController;
```

## Class Name

`PaymentTokensController`


# Retrieve or Delete Payment Token

This API can be used in two flavours - for retrieval or deletion of vault id.

```csharp
RetrieveOrDeletePaymentTokenAsync(
    Models.Request request)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `request` | [`Request`](../../doc/models/request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RetrieveOrDeletePaymentTokenResponse](../../doc/models/retrieve-or-delete-payment-token-response.md).

## Example Usage

```csharp
Request request = new Request
{
};

try
{
    ApiResponse<RetrieveOrDeletePaymentTokenResponse> result = await paymentTokensController.RetrieveOrDeletePaymentTokenAsync(request);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2RetrievePaymentTokenGet400ResponseException)
    {
       // TODO: Handle PtsV2RetrievePaymentTokenGet400ResponseException exception here
    }
    if (e is PtsV2RetrievePaymentTokenGet502ResponseException)
    {
       // TODO: Handle PtsV2RetrievePaymentTokenGet502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2RetrievePaymentTokenGet400ResponseException`](../../doc/models/pts-v2-retrieve-payment-token-get-400-response-exception.md) |
| 502 | Internal server error. | [`PtsV2RetrievePaymentTokenGet502ResponseException`](../../doc/models/pts-v2-retrieve-payment-token-get-502-response-exception.md) |

