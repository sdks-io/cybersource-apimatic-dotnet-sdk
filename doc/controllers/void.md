# Void

A void cancels a payment or capture. A transaction can be voided only when CyberSource has not already
submitted the capture to your processor. You cannot undo a void.

```csharp
VoidController voidController = client.VoidController;
```

## Class Name

`VoidController`

## Methods

* [Void Payment](../../doc/controllers/void.md#void-payment)
* [Void Capture](../../doc/controllers/void.md#void-capture)
* [Void Refund](../../doc/controllers/void.md#void-refund)
* [Void Credit](../../doc/controllers/void.md#void-credit)
* [Mit Void](../../doc/controllers/void.md#mit-void)


# Void Payment

Void a Payment API is only used, if you have requested Authorization and Capture together in [/pts/v2/payments](https://developer.cybersource.com/api-reference-assets/index.html#payments_payments) API call. Include the payment ID in the POST request to cancel the payment.

```csharp
VoidPaymentAsync(
    Models.VoidPaymentRequest voidPaymentRequest,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `voidPaymentRequest` | [`VoidPaymentRequest`](../../doc/models/void-payment-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The payment ID returned from a previous payment request. |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PaymentsVoidsPost201Response](../../doc/models/pts-v2-payments-voids-post-201-response.md).

## Example Usage

```csharp
VoidPaymentRequest voidPaymentRequest = new VoidPaymentRequest
{
    ClientReferenceInformation = new ClientReferenceInformation4
    {
        TransactionId = "",
    },
};

string id = "id0";
try
{
    ApiResponse<PtsV2PaymentsVoidsPost201Response> result = await voidController.VoidPaymentAsync(
        voidPaymentRequest,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PaymentsVoidsPost400ResponseException)
    {
       // TODO: Handle PtsV2PaymentsVoidsPost400ResponseException exception here
    }
    if (e is PtsV2PaymentsVoidsPost502ResponseException)
    {
       // TODO: Handle PtsV2PaymentsVoidsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsVoidsPost400ResponseException`](../../doc/models/pts-v2-payments-voids-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsVoidsPost502ResponseException`](../../doc/models/pts-v2-payments-voids-post-502-response-exception.md) |


# Void Capture

Refund a capture API is only used, if you have requested Capture independenlty using [/pts/v2/payments/{id}/captures](https://developer.cybersource.com/api-reference-assets/index.html#payments_capture) API call. Include the capture ID in the POST request to cancel the capture.

```csharp
VoidCaptureAsync(
    Models.VoidCaptureRequest voidCaptureRequest,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `voidCaptureRequest` | [`VoidCaptureRequest`](../../doc/models/void-capture-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The capture ID returned from a previous capture request. |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2CapturesVoidsPost201Response](../../doc/models/pts-v2-captures-voids-post-201-response.md).

## Example Usage

```csharp
VoidCaptureRequest voidCaptureRequest = new VoidCaptureRequest
{
    ClientReferenceInformation = new ClientReferenceInformation4
    {
        TransactionId = "",
    },
};

string id = "id0";
try
{
    ApiResponse<PtsV2CapturesVoidsPost201Response> result = await voidController.VoidCaptureAsync(
        voidCaptureRequest,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2CapturesVoidsPost400ResponseException)
    {
       // TODO: Handle PtsV2CapturesVoidsPost400ResponseException exception here
    }
    if (e is PtsV2CapturesVoidsPost502ResponseException)
    {
       // TODO: Handle PtsV2CapturesVoidsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CapturesVoidsPost400ResponseException`](../../doc/models/pts-v2-captures-voids-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CapturesVoidsPost502ResponseException`](../../doc/models/pts-v2-captures-voids-post-502-response-exception.md) |


# Void Refund

Include the refund ID in the POST request to cancel the refund.

```csharp
VoidRefundAsync(
    Models.VoidRefundRequest voidRefundRequest,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `voidRefundRequest` | [`VoidRefundRequest`](../../doc/models/void-refund-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The refund ID returned from a previous refund request. |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2RefundsVoidsPost201Response](../../doc/models/pts-v2-refunds-voids-post-201-response.md).

## Example Usage

```csharp
VoidRefundRequest voidRefundRequest = new VoidRefundRequest
{
    ClientReferenceInformation = new ClientReferenceInformation4
    {
        TransactionId = "",
    },
};

string id = "id0";
try
{
    ApiResponse<PtsV2RefundsVoidsPost201Response> result = await voidController.VoidRefundAsync(
        voidRefundRequest,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2RefundsVoidsPost400ResponseException)
    {
       // TODO: Handle PtsV2RefundsVoidsPost400ResponseException exception here
    }
    if (e is PtsV2RefundsVoidsPost502ResponseException)
    {
       // TODO: Handle PtsV2RefundsVoidsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2RefundsVoidsPost400ResponseException`](../../doc/models/pts-v2-refunds-voids-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2RefundsVoidsPost502ResponseException`](../../doc/models/pts-v2-refunds-voids-post-502-response-exception.md) |


# Void Credit

Include the credit ID in the POST request to cancel the credit.

```csharp
VoidCreditAsync(
    Models.VoidCreditRequest voidCreditRequest,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `voidCreditRequest` | [`VoidCreditRequest`](../../doc/models/void-credit-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The credit ID returned from a previous credit request. |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2CreditsVoidsPost201Response](../../doc/models/pts-v2-credits-voids-post-201-response.md).

## Example Usage

```csharp
VoidCreditRequest voidCreditRequest = new VoidCreditRequest
{
    ClientReferenceInformation = new ClientReferenceInformation4
    {
        TransactionId = "",
    },
};

string id = "id0";
try
{
    ApiResponse<PtsV2CreditsVoidsPost201Response> result = await voidController.VoidCreditAsync(
        voidCreditRequest,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2CreditsVoidsPost400ResponseException)
    {
       // TODO: Handle PtsV2CreditsVoidsPost400ResponseException exception here
    }
    if (e is PtsV2CreditsVoidsPost502ResponseException)
    {
       // TODO: Handle PtsV2CreditsVoidsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CreditsVoidsPost400ResponseException`](../../doc/models/pts-v2-credits-voids-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreditsVoidsPost502ResponseException`](../../doc/models/pts-v2-credits-voids-post-502-response-exception.md) |


# Mit Void

This is to void a previous payment, capture, refund, or credit that merchant does not receive a reply(Mostly due to timeout). To use this feature/API, make sure to pass unique value to field - clientReferenceInformation -> transactionId in your payment, capture, refund, or credit API call and use same transactionId in this API request payload to reverse the payment.

```csharp
MitVoidAsync(
    Models.MitVoidRequest mitVoidRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mitVoidRequest` | [`MitVoidRequest`](../../doc/models/mit-void-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2VoidsPost200Response](../../doc/models/pts-v2-voids-post-200-response.md).

## Example Usage

```csharp
MitVoidRequest mitVoidRequest = new MitVoidRequest
{
    ClientReferenceInformation = new ClientReferenceInformation
    {
        TransactionId = "",
    },
};

try
{
    ApiResponse<PtsV2VoidsPost200Response> result = await voidController.MitVoidAsync(mitVoidRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2VoidsPost400ResponseException)
    {
       // TODO: Handle PtsV2VoidsPost400ResponseException exception here
    }
    if (e is PtsV2VoidsPost502ResponseException)
    {
       // TODO: Handle PtsV2VoidsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2VoidsPost400ResponseException`](../../doc/models/pts-v2-voids-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2VoidsPost502ResponseException`](../../doc/models/pts-v2-voids-post-502-response-exception.md) |

