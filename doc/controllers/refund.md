# Refund

A refund is a follow-on transaction that uses the ID returned from either a payment or capture request.

```csharp
RefundController refundController = client.RefundController;
```

## Class Name

`RefundController`

## Methods

* [Refund Payment](../../doc/controllers/refund.md#refund-payment)
* [Refund Capture](../../doc/controllers/refund.md#refund-capture)


# Refund Payment

Refund a Payment API is only used, if you have requested Authorization and Capture together in [/pts/v2/payments](https://developer.cybersource.com/api-reference-assets/index.html#payments_payments) API call. Include the payment ID in the POST request to refund the payment amount.

```csharp
RefundPaymentAsync(
    Models.RefundPaymentRequest refundPaymentRequest,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refundPaymentRequest` | [`RefundPaymentRequest`](../../doc/models/refund-payment-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The payment ID. This ID is returned from a previous payment request. |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PaymentsRefundPost201Response](../../doc/models/pts-v2-payments-refund-post-201-response.md).

## Example Usage

```csharp
RefundPaymentRequest refundPaymentRequest = new RefundPaymentRequest
{
    ClientReferenceInformation = new ClientReferenceInformation10
    {
        Code = "Testing-VDP-Payments-Refund",
    },
    OrderInformation = new OrderInformation8
    {
        AmountDetails = new AmountDetails9
        {
            TotalAmount = "102.21",
            Currency = "USD",
        },
    },
};

string id = "id0";
try
{
    ApiResponse<PtsV2PaymentsRefundPost201Response> result = await refundController.RefundPaymentAsync(
        refundPaymentRequest,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PaymentsRefundPost400ResponseException)
    {
       // TODO: Handle PtsV2PaymentsRefundPost400ResponseException exception here
    }
    if (e is PtsV2PaymentsRefundPost502ResponseException)
    {
       // TODO: Handle PtsV2PaymentsRefundPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsRefundPost400ResponseException`](../../doc/models/pts-v2-payments-refund-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsRefundPost502ResponseException`](../../doc/models/pts-v2-payments-refund-post-502-response-exception.md) |


# Refund Capture

Refund a capture API is only used, if you have requested Capture independenlty using [/pts/v2/payments/{id}/captures](https://developer.cybersource.com/api-reference-assets/index.html#payments_capture) API call. Include the capture ID in the POST request to refund the captured amount.

```csharp
RefundCaptureAsync(
    Models.RefundCaptureRequest refundCaptureRequest,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refundCaptureRequest` | [`RefundCaptureRequest`](../../doc/models/refund-capture-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The capture ID. This ID is returned from a previous capture request. |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2CapturesRefundsPost201Response](../../doc/models/pts-v2-captures-refunds-post-201-response.md).

## Example Usage

```csharp
RefundCaptureRequest refundCaptureRequest = new RefundCaptureRequest
{
    ClientReferenceInformation = new ClientReferenceInformation10
    {
        Code = "Testing-VDP-Payments-Refund",
    },
    OrderInformation = new OrderInformation8
    {
        AmountDetails = new AmountDetails9
        {
            TotalAmount = "102.21",
            Currency = "USD",
        },
    },
};

string id = "id0";
try
{
    ApiResponse<PtsV2CapturesRefundsPost201Response> result = await refundController.RefundCaptureAsync(
        refundCaptureRequest,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2CapturesRefundsPost400ResponseException)
    {
       // TODO: Handle PtsV2CapturesRefundsPost400ResponseException exception here
    }
    if (e is PtsV2CapturesRefundsPost502ResponseException)
    {
       // TODO: Handle PtsV2CapturesRefundsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CapturesRefundsPost400ResponseException`](../../doc/models/pts-v2-captures-refunds-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CapturesRefundsPost502ResponseException`](../../doc/models/pts-v2-captures-refunds-post-502-response-exception.md) |

