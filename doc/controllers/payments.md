# Payments

A payment authorizes the amount for the transaction. There are a number of supported payment
instruments, such as Credit Card, Debit Card, e-Wallet, and Alternative Payments. A payment
response includes the status of the request. It also includes processor-specific information
when the request is successful and errors if unsuccessful.

```csharp
PaymentsController paymentsController = client.PaymentsController;
```

## Class Name

`PaymentsController`

## Methods

* [Create Payment](../../doc/controllers/payments.md#create-payment)
* [Increment Auth](../../doc/controllers/payments.md#increment-auth)
* [Refresh Payment Status](../../doc/controllers/payments.md#refresh-payment-status)
* [Create Order Request](../../doc/controllers/payments.md#create-order-request)
* [Create Session Request](../../doc/controllers/payments.md#create-session-request)
* [Update Session Request](../../doc/controllers/payments.md#update-session-request)


# Create Payment

A payment authorizes the amount for the transaction. There are a number of supported payment features, such as E-commerce and Card Present - Credit Card/Debit Card, Echeck, e-Wallets, Level II/III Data, etc..

A payment response includes the status of the request. It also includes processor-specific information when the request is successful and errors if unsuccessful. See the [Payments Developer Guides Page](https://developer.cybersource.com/docs/cybs/en-us/payments/developer/ctv/rest/payments/payments-intro.html).

Authorization can be requested with Capture, Decision Manager, Payer Authentication(3ds), and Token Creation.

```csharp
CreatePaymentAsync(
    Models.CreatePaymentRequest createPaymentRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createPaymentRequest` | [`CreatePaymentRequest`](../../doc/models/create-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PaymentsPost201Response](../../doc/models/pts-v2-payments-post-201-response.md).

## Example Usage

```csharp
CreatePaymentRequest createPaymentRequest = new CreatePaymentRequest
{
    ClientReferenceInformation = new ClientReferenceInformation
    {
        Code = "TC50171_3",
    },
    PaymentInformation = new PaymentInformation
    {
        Card = new Card
        {
            Number = "5555555555554444",
            ExpirationMonth = "12",
            ExpirationYear = "2031",
            Type = "002",
            SecurityCode = "123",
        },
    },
    OrderInformation = new OrderInformation
    {
        AmountDetails = new AmountDetails
        {
            TotalAmount = "102.21",
            Currency = "USD",
        },
        BillTo = new BillTo
        {
            FirstName = "RTS",
            LastName = "VDP",
            Address1 = "201 S. Division St.",
            Locality = "Ann Arbor",
            AdministrativeArea = "MI",
            PostalCode = "48104-2201",
            Country = "US",
            District = "MI",
            BuildingNumber = "123",
            Email = "test@cybs.com",
            PhoneNumber = "999999999",
        },
    },
};

try
{
    ApiResponse<PtsV2PaymentsPost201Response> result = await paymentsController.CreatePaymentAsync(createPaymentRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PaymentsPost400ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost400ResponseException exception here
    }
    if (e is PtsV2PaymentsPost502ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsPost400ResponseException`](../../doc/models/pts-v2-payments-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsPost502ResponseException`](../../doc/models/pts-v2-payments-post-502-response-exception.md) |


# Increment Auth

Use this service to authorize additional charges in a lodging or autorental transaction. Include the ID returned from the original authorization in the PATCH request to add additional charges to that authorization.

```csharp
IncrementAuthAsync(
    string id,
    Models.IncrementAuthRequest incrementAuthRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The ID returned from the original authorization request. |
| `incrementAuthRequest` | [`IncrementAuthRequest`](../../doc/models/increment-auth-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2IncrementalAuthorizationPatch201Response](../../doc/models/pts-v2-incremental-authorization-patch-201-response.md).

## Example Usage

```csharp
string id = "id0";
IncrementAuthRequest incrementAuthRequest = new IncrementAuthRequest
{
    ClientReferenceInformation = new ClientReferenceInformation2
    {
        Code = "TC50171_3",
    },
    ProcessingInformation = new ProcessingInformation2
    {
        AuthorizationOptions = new AuthorizationOptions2
        {
            Initiator = new Initiator1
            {
                StoredCredentialUsed = true,
            },
        },
    },
    OrderInformation = new OrderInformation2
    {
        AmountDetails = new AmountDetails3
        {
            AdditionalAmount = "22.49",
            Currency = "USD",
        },
    },
    MerchantInformation = new MerchantInformation2
    {
        TransactionLocalDateTime = "20191002080000",
    },
    TravelInformation = new TravelInformation1
    {
        Duration = "4",
    },
};

try
{
    ApiResponse<PtsV2IncrementalAuthorizationPatch201Response> result = await paymentsController.IncrementAuthAsync(
        id,
        incrementAuthRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2IncrementalAuthorizationPatch400ResponseException)
    {
       // TODO: Handle PtsV2IncrementalAuthorizationPatch400ResponseException exception here
    }
    if (e is PtsV2IncrementalAuthorizationPatch502ResponseException)
    {
       // TODO: Handle PtsV2IncrementalAuthorizationPatch502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2IncrementalAuthorizationPatch400ResponseException`](../../doc/models/pts-v2-incremental-authorization-patch-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2IncrementalAuthorizationPatch502ResponseException`](../../doc/models/pts-v2-incremental-authorization-patch-502-response-exception.md) |


# Refresh Payment Status

Checks and updates the payment status

```csharp
RefreshPaymentStatusAsync(
    string id,
    Models.RefreshPaymentStatusRequest refreshPaymentStatusRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The payment id whose status needs to be checked and updated. |
| `refreshPaymentStatusRequest` | [`RefreshPaymentStatusRequest`](../../doc/models/refresh-payment-status-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PaymentsPost201Response1](../../doc/models/pts-v2-payments-post-201-response-1.md).

## Example Usage

```csharp
string id = "id0";
RefreshPaymentStatusRequest refreshPaymentStatusRequest = new RefreshPaymentStatusRequest
{
};

try
{
    ApiResponse<PtsV2PaymentsPost201Response1> result = await paymentsController.RefreshPaymentStatusAsync(
        id,
        refreshPaymentStatusRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PaymentsPost400ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost400ResponseException exception here
    }
    if (e is PtsV2PaymentsPost502ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsPost400ResponseException`](../../doc/models/pts-v2-payments-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsPost502ResponseException`](../../doc/models/pts-v2-payments-post-502-response-exception.md) |


# Create Order Request

Create a Payment Order Request

```csharp
CreateOrderRequestAsync(
    Models.OrderPaymentRequest orderPaymentRequest,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderPaymentRequest` | [`OrderPaymentRequest`](../../doc/models/order-payment-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | Request identifier number for the order request. |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PaymentsOrderPost201Response](../../doc/models/pts-v2-payments-order-post-201-response.md).

## Example Usage

```csharp
OrderPaymentRequest orderPaymentRequest = new OrderPaymentRequest
{
};

string id = "id0";
try
{
    ApiResponse<PtsV2PaymentsOrderPost201Response> result = await paymentsController.CreateOrderRequestAsync(
        orderPaymentRequest,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PaymentsPost400ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost400ResponseException exception here
    }
    if (e is PtsV2PaymentsPost502ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsPost400ResponseException`](../../doc/models/pts-v2-payments-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsPost502ResponseException`](../../doc/models/pts-v2-payments-post-502-response-exception.md) |


# Create Session Request

Create Alternative Payments Sessions Request

```csharp
CreateSessionRequestAsync(
    Models.CreateSessionReq createSessionReq)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createSessionReq` | [`CreateSessionReq`](../../doc/models/create-session-req.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PaymentsPost201Response2](../../doc/models/pts-v2-payments-post-201-response-2.md).

## Example Usage

```csharp
CreateSessionReq createSessionReq = new CreateSessionReq
{
};

try
{
    ApiResponse<PtsV2PaymentsPost201Response2> result = await paymentsController.CreateSessionRequestAsync(createSessionReq);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PaymentsPost400ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost400ResponseException exception here
    }
    if (e is PtsV2PaymentsPost502ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsPost400ResponseException`](../../doc/models/pts-v2-payments-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsPost502ResponseException`](../../doc/models/pts-v2-payments-post-502-response-exception.md) |


# Update Session Request

Update Alternative Payments Sessions Request

```csharp
UpdateSessionRequestAsync(
    Models.CreateSessionRequest createSessionRequest,
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createSessionRequest` | [`CreateSessionRequest`](../../doc/models/create-session-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The payment ID. This ID is returned from a previous payment request. |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PaymentsPost201Response2](../../doc/models/pts-v2-payments-post-201-response-2.md).

## Example Usage

```csharp
CreateSessionRequest createSessionRequest = new CreateSessionRequest
{
};

string id = "id0";
try
{
    ApiResponse<PtsV2PaymentsPost201Response2> result = await paymentsController.UpdateSessionRequestAsync(
        createSessionRequest,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PaymentsPost400ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost400ResponseException exception here
    }
    if (e is PtsV2PaymentsPost502ResponseException)
    {
       // TODO: Handle PtsV2PaymentsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsPost400ResponseException`](../../doc/models/pts-v2-payments-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsPost502ResponseException`](../../doc/models/pts-v2-payments-post-502-response-exception.md) |

