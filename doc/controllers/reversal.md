# Reversal

An authorization reversal releases the hold that the payment placed on the customer’s funds.

```csharp
ReversalController reversalController = client.ReversalController;
```

## Class Name

`ReversalController`

## Methods

* [Auth Reversal](../../doc/controllers/reversal.md#auth-reversal)
* [Mit Reversal](../../doc/controllers/reversal.md#mit-reversal)


# Auth Reversal

Include the payment ID in the POST request to reverse the payment amount.

```csharp
AuthReversalAsync(
    string id,
    Models.AuthReversalRequest authReversalRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The payment ID returned from a previous payment request. |
| `authReversalRequest` | [`AuthReversalRequest`](../../doc/models/auth-reversal-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PaymentsReversalsPost201Response](../../doc/models/pts-v2-payments-reversals-post-201-response.md).

## Example Usage

```csharp
string id = "id0";
AuthReversalRequest authReversalRequest = new AuthReversalRequest
{
    ClientReferenceInformation = new ClientReferenceInformation4
    {
        Code = "TC50171_3",
        TransactionId = "code",
    },
    ReversalInformation = new ReversalInformation
    {
        AmountDetails = new AmountDetails5
        {
            TotalAmount = "102.21",
        },
        Reason = "testing",
    },
};

try
{
    ApiResponse<PtsV2PaymentsReversalsPost201Response> result = await reversalController.AuthReversalAsync(
        id,
        authReversalRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PaymentsReversalsPost400ResponseException)
    {
       // TODO: Handle PtsV2PaymentsReversalsPost400ResponseException exception here
    }
    if (e is PtsV2PaymentsReversalsPost502ResponseException)
    {
       // TODO: Handle PtsV2PaymentsReversalsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsReversalsPost400ResponseException`](../../doc/models/pts-v2-payments-reversals-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsReversalsPost502ResponseException`](../../doc/models/pts-v2-payments-reversals-post-502-response-exception.md) |


# Mit Reversal

This is to reverse a previous payment that merchant does not receive a reply(Mostly due to Timeout). To use this feature/API, make sure to pass unique value to field - clientReferenceInformation -> transactionId in [/pts/v2/payments](https://developer.cybersource.com/api-reference-assets/index.html#payments_payments) API call and use same transactionId in this API request payload to reverse the payment.

```csharp
MitReversalAsync(
    Models.MitReversalRequest mitReversalRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mitReversalRequest` | [`MitReversalRequest`](../../doc/models/mit-reversal-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2ReversalsPost201Response](../../doc/models/pts-v2-reversals-post-201-response.md).

## Example Usage

```csharp
MitReversalRequest mitReversalRequest = new MitReversalRequest
{
    ClientReferenceInformation = new ClientReferenceInformation
    {
        TransactionId = "",
    },
    ReversalInformation = new ReversalInformation
    {
        AmountDetails = new AmountDetails5
        {
            TotalAmount = "102.21",
        },
        Reason = "testing",
    },
};

try
{
    ApiResponse<PtsV2ReversalsPost201Response> result = await reversalController.MitReversalAsync(mitReversalRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2ReversalsPost400ResponseException)
    {
       // TODO: Handle PtsV2ReversalsPost400ResponseException exception here
    }
    if (e is PtsV2ReversalsPost502ResponseException)
    {
       // TODO: Handle PtsV2ReversalsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2ReversalsPost400ResponseException`](../../doc/models/pts-v2-reversals-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2ReversalsPost502ResponseException`](../../doc/models/pts-v2-reversals-post-502-response-exception.md) |

