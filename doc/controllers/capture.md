# Capture

When you are ready to fulfill a customer’s order and transfer funds from the customer’s
bank to your bank, capture the payment for that order.

```csharp
CaptureController captureController = client.CaptureController;
```

## Class Name

`CaptureController`


# Capture Payment

Include the payment ID in the POST request to capture the payment amount.

```csharp
CapturePaymentAsync(
    Models.CapturePaymentRequest capturePaymentRequest,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `capturePaymentRequest` | [`CapturePaymentRequest`](../../doc/models/capture-payment-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The payment ID returned from a previous payment request. This ID links the capture to the payment. |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PaymentsCapturesPost201Response](../../doc/models/pts-v2-payments-captures-post-201-response.md).

## Example Usage

```csharp
CapturePaymentRequest capturePaymentRequest = new CapturePaymentRequest
{
    ClientReferenceInformation = new ClientReferenceInformation
    {
        Code = "TC50171_3",
    },
    OrderInformation = new OrderInformation6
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
    ApiResponse<PtsV2PaymentsCapturesPost201Response> result = await captureController.CapturePaymentAsync(
        capturePaymentRequest,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PaymentsCapturesPost400ResponseException)
    {
       // TODO: Handle PtsV2PaymentsCapturesPost400ResponseException exception here
    }
    if (e is PtsV2PaymentsCapturesPost502ResponseException)
    {
       // TODO: Handle PtsV2PaymentsCapturesPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsCapturesPost400ResponseException`](../../doc/models/pts-v2-payments-captures-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsCapturesPost502ResponseException`](../../doc/models/pts-v2-payments-captures-post-502-response-exception.md) |

