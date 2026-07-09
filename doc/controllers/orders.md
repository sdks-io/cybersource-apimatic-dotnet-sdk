# Orders

An order is a service that is used for initiating a transaction with itemized details, shipping, billing and buyer information.

```csharp
OrdersController ordersController = client.OrdersController;
```

## Class Name

`OrdersController`

## Methods

* [Create Order](../../doc/controllers/orders.md#create-order)
* [Update Order](../../doc/controllers/orders.md#update-order)


# Create Order

A create order request enables you to send the itemized details along with the order. This API can be used by merchants initiating their transactions with the create order API.

```csharp
CreateOrderAsync(
    Models.CreateOrderRequest createOrderRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createOrderRequest` | [`CreateOrderRequest`](../../doc/models/create-order-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2CreateOrderPost201Response](../../doc/models/pts-v2-create-order-post-201-response.md).

## Example Usage

```csharp
CreateOrderRequest createOrderRequest = new CreateOrderRequest
{
};

try
{
    ApiResponse<PtsV2CreateOrderPost201Response> result = await ordersController.CreateOrderAsync(createOrderRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2CreateOrderPost400ResponseException)
    {
       // TODO: Handle PtsV2CreateOrderPost400ResponseException exception here
    }
    if (e is PtsV2CreateOrderPost502ResponseException)
    {
       // TODO: Handle PtsV2CreateOrderPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CreateOrderPost400ResponseException`](../../doc/models/pts-v2-create-order-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreateOrderPost502ResponseException`](../../doc/models/pts-v2-create-order-post-502-response-exception.md) |


# Update Order

This API can be used in two flavours - for updating the order as well as saving the order.

```csharp
UpdateOrderAsync(
    string id,
    Models.UpdateOrderRequest updateOrderRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The ID returned from the original create order response. |
| `updateOrderRequest` | [`UpdateOrderRequest`](../../doc/models/update-order-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2UpdateOrderPatch201Response](../../doc/models/pts-v2-update-order-patch-201-response.md).

## Example Usage

```csharp
string id = "id0";
UpdateOrderRequest updateOrderRequest = new UpdateOrderRequest
{
    OrderInformation = new OrderInformation31
    {
        AmountDetails = new AmountDetails32
        {
            TotalAmount = "102.21",
            Currency = "USD",
        },
        ShipTo = new ShipTo11
        {
            FirstName = "RTS",
            LastName = "VDP",
            Address1 = "201 S. Division St.",
            Locality = "Ann Arbor",
            AdministrativeArea = "MI",
            PostalCode = "48104-2201",
            Country = "US",
        },
        ["invoiceDescription"] = ApiHelper.JsonDeserialize<object>("{\"productDescription\":\"Description of the product invoice\"}"),
    },
    MerchantInformation = new MerchantInformation18
    {
        MerchantDescriptor = new MerchantDescriptor11
        {
            Name = "Merchant1",
            Email = "merchant1@gmail.com",
        },
    },
    PaymentInformation = new PaymentInformation28
    {
        PaymentType = new PaymentType19
        {
            Name = "ewallet",
            Method = new Method19
            {
                Name = "payPal",
            },
        },
    },
};

try
{
    ApiResponse<PtsV2UpdateOrderPatch201Response> result = await ordersController.UpdateOrderAsync(
        id,
        updateOrderRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2UpdateOrderPatch400ResponseException)
    {
       // TODO: Handle PtsV2UpdateOrderPatch400ResponseException exception here
    }
    if (e is PtsV2UpdateOrderPatch502ResponseException)
    {
       // TODO: Handle PtsV2UpdateOrderPatch502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2UpdateOrderPatch400ResponseException`](../../doc/models/pts-v2-update-order-patch-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2UpdateOrderPatch502ResponseException`](../../doc/models/pts-v2-update-order-patch-502-response-exception.md) |

