# Invoices

Offer your customers a simple, convenient, and fast way to pay with the new online invoicing tool.

```csharp
InvoicesController invoicesController = client.InvoicesController;
```

## Class Name

`InvoicesController`

## Methods

* [Create Invoice](../../doc/controllers/invoices.md#create-invoice)
* [Get All Invoices](../../doc/controllers/invoices.md#get-all-invoices)
* [Get Invoice](../../doc/controllers/invoices.md#get-invoice)
* [Update Invoice](../../doc/controllers/invoices.md#update-invoice)
* [Perform Send Action](../../doc/controllers/invoices.md#perform-send-action)
* [Perform Cancel Action](../../doc/controllers/invoices.md#perform-cancel-action)
* [Perform Publish Action](../../doc/controllers/invoices.md#perform-publish-action)


# Create Invoice

The invoicing product enables you to bill any customer with an email address and accept digital payments securely from any connected device. You can either use the system generated email or use the invoice payment link in your own communication. You can add discounts and taxes for the entire invoice or for each line item. To customize the invoice to match your brand see [Invoice Settings](https://developer.cybersource.com/api-reference-assets/index.html#invoicing_invoice-settings_update-invoice-settings). The invoice payment page uses Unified Checkout to process the payments.
The availability of API features for a merchant can depend on the portfolio configuration and may need to be enabled at the portfolio level before they can be added to merchant accounts.

```csharp
CreateInvoiceAsync(
    Models.CreateInvoiceRequest createInvoiceRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createInvoiceRequest` | [`CreateInvoiceRequest`](../../doc/models/create-invoice-request.md) | Body, Required | - |

## Response Type

**202**: Invoice created but failed to send an email. Send the invoice separately.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvoicingV2InvoicesPost202Response](../../doc/models/invoicing-v2-invoices-post-202-response.md).

## Example Usage

```csharp
CreateInvoiceRequest createInvoiceRequest = new CreateInvoiceRequest
{
    InvoiceInformation = new InvoiceInformation
    {
        Description = "This is a test invoice",
        DueDate = DateTime.Parse("2019-07-11"),
        InvoiceNumber = "98753",
        ExpirationDate = DateTime.Parse("2028-08-11"),
        SendImmediately = true,
        AllowPartialPayments = true,
        DeliveryMode = "email",
    },
    OrderInformation = new OrderInformation60
    {
        AmountDetails = new AmountDetails60
        {
            TotalAmount = "2623.64",
            Currency = "USD",
            DiscountAmount = "126.08",
            DiscountPercent = "5.0",
            SubAmount = "2749.72",
            MinimumPartialAmount = "20",
            TaxDetails = new TaxDetails13
            {
                Type = "State Tax",
                Amount = "208.04",
                Rate = "8.25",
            },
            Freight = new Freight
            {
                Amount = "20.00",
                Taxable = true,
                TaxRate = "10",
            },
        },
        LineItems = new List<LineItem17>
        {
            new LineItem17
            {
                ProductSku = "P653727383",
                ProductName = "First line item's name",
                Quantity = 20,
                UnitPrice = "12.05",
                DiscountAmount = "13.04",
                DiscountPercent = "5.0",
                TaxAmount = "0.0",
                TaxRate = "0.0",
                TotalAmount = "247.86",
            },
        },
    },
    ClientReferenceInformation = new ClientReferenceInformation78
    {
        Partner = new Partner38
        {
            DeveloperId = "3435",
            SolutionId = "83745",
        },
    },
    CustomerInformation = new CustomerInformation
    {
        Name = "Tanya Lee",
        Email = "tanya.lee@my-email.world",
        MerchantCustomerId = "1234",
        Company = new Company6
        {
            Name = "ABC",
        },
        ["firstName"] = ApiHelper.JsonDeserialize<object>("\"Tanya\""),
        ["lastName"] = ApiHelper.JsonDeserialize<object>("\"Lee\""),
    },
    ProcessingInformation = new ProcessingInformation72
    {
        RequestPhone = false,
        RequestShipping = false,
    },
    MerchantDefinedFieldValues = new List<MerchantDefinedFieldValue>
    {
        new MerchantDefinedFieldValue
        {
            DefinitionId = 123L,
            MValue = "Some value",
        },
        new MerchantDefinedFieldValue
        {
            DefinitionId = 456L,
            MValue = "Another value",
        },
    },
};

try
{
    ApiResponse<InvoicingV2InvoicesPost202Response> result = await invoicesController.CreateInvoiceAsync(createInvoiceRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is InvoicingV2InvoicesPost400ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesPost400ResponseException exception here
    }
    if (e is InvoicingV2InvoicesPost404ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesPost404ResponseException exception here
    }
    if (e is InvoicingV2InvoicesPost502ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`InvoicingV2InvoicesPost400ResponseException`](../../doc/models/invoicing-v2-invoices-post-400-response-exception.md) |
| 404 | The specified resource is not found. | [`InvoicingV2InvoicesPost404ResponseException`](../../doc/models/invoicing-v2-invoices-post-404-response-exception.md) |
| 502 | Unexpected error. | [`InvoicingV2InvoicesPost502ResponseException`](../../doc/models/invoicing-v2-invoices-post-502-response-exception.md) |


# Get All Invoices

Provides a (filtered) list of invoices that have been created in your account. You can filter the list based on Invoice Status by setting the status query parameter to one of DRAFT, CREATED, SENT, PARTIAL, PAID or CANCELED.

```csharp
GetAllInvoicesAsync(
    int offset,
    int limit,
    string status = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `offset` | `int` | Query, Required | Page offset number. |
| `limit` | `int` | Query, Required | Maximum number of items you would like returned.<br><br>**Constraints**: `<= 1000` |
| `status` | `string` | Query, Optional | The status of the invoice.<br><br>Possible values:<br><br>- DRAFT<br>- CREATED<br>- SENT<br>- PARTIAL<br>- PAID<br>- CANCELED |

## Response Type

**200**: OK.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvoicingV2InvoicesAllGet200Response](../../doc/models/invoicing-v2-invoices-all-get-200-response.md).

## Example Usage

```csharp
int offset = 12;
int limit = 172;
try
{
    ApiResponse<InvoicingV2InvoicesAllGet200Response> result = await invoicesController.GetAllInvoicesAsync(
        offset,
        limit
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is InvoicingV2InvoicesAllGet400ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesAllGet400ResponseException exception here
    }
    if (e is InvoicingV2InvoicesAllGet404ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesAllGet404ResponseException exception here
    }
    if (e is InvoicingV2InvoicesAllGet502ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesAllGet502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid invoice status. The status should be one of: `DRAFT`, `CREATED`, `SENT`, `PARTIAL`, `PAID`, or `CANCELED`. | [`InvoicingV2InvoicesAllGet400ResponseException`](../../doc/models/invoicing-v2-invoices-all-get-400-response-exception.md) |
| 404 | No invoices found. | [`InvoicingV2InvoicesAllGet404ResponseException`](../../doc/models/invoicing-v2-invoices-all-get-404-response-exception.md) |
| 502 | Unexpected error. | [`InvoicingV2InvoicesAllGet502ResponseException`](../../doc/models/invoicing-v2-invoices-all-get-502-response-exception.md) |


# Get Invoice

You can retrieve details of a specific invoice. This can be used to check the Invoice status and get a list of invoice payments in the invoice history section of the response. For each payment transaction you can use the Transaction Details API to get more details on the payment transaction.

```csharp
GetInvoiceAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The invoice number. |

## Response Type

**200**: OK.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvoicingV2InvoicesGet200Response](../../doc/models/invoicing-v2-invoices-get-200-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<InvoicingV2InvoicesGet200Response> result = await invoicesController.GetInvoiceAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is InvoicingV2InvoicesGet400ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesGet400ResponseException exception here
    }
    if (e is InvoicingV2InvoicesGet404ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesGet404ResponseException exception here
    }
    if (e is InvoicingV2InvoicesGet502ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesGet502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invoicing service is not enabled. | [`InvoicingV2InvoicesGet400ResponseException`](../../doc/models/invoicing-v2-invoices-get-400-response-exception.md) |
| 404 | Invoice does not exist. | [`InvoicingV2InvoicesGet404ResponseException`](../../doc/models/invoicing-v2-invoices-get-404-response-exception.md) |
| 502 | Unexpected error. | [`InvoicingV2InvoicesGet502ResponseException`](../../doc/models/invoicing-v2-invoices-get-502-response-exception.md) |


# Update Invoice

You can update all information except the invoice number till any payment is received for an invoice. Invoices that are partially or fully paid or cancelled cannot be updated.

```csharp
UpdateInvoiceAsync(
    string id,
    Models.UpdateInvoiceRequest updateInvoiceRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The invoice number. |
| `updateInvoiceRequest` | [`UpdateInvoiceRequest`](../../doc/models/update-invoice-request.md) | Body, Required | Updating the invoice does not resend the invoice automatically. You must resend the invoice separately. |

## Response Type

**200**: OK.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvoicingV2InvoicesPut200Response](../../doc/models/invoicing-v2-invoices-put-200-response.md).

## Example Usage

```csharp
string id = "id0";
UpdateInvoiceRequest updateInvoiceRequest = new UpdateInvoiceRequest
{
    InvoiceInformation = new InvoiceInformation4
    {
        Description = "This is a test invoice",
        DueDate = DateTime.Parse("2019-07-11"),
        ExpirationDate = DateTime.Parse("2028-08-11"),
        SendImmediately = true,
        AllowPartialPayments = true,
        DeliveryMode = "email",
    },
    OrderInformation = new OrderInformation60
    {
        AmountDetails = new AmountDetails60
        {
            TotalAmount = "2623.64",
            Currency = "USD",
            DiscountAmount = "126.08",
            DiscountPercent = "5.0",
            SubAmount = "2749.72",
            MinimumPartialAmount = "20.00",
            TaxDetails = new TaxDetails13
            {
                Type = "State Tax",
                Amount = "208.04",
                Rate = "8.25",
            },
            Freight = new Freight
            {
                Amount = "20.00",
                Taxable = false,
            },
        },
        LineItems = new List<LineItem17>
        {
            new LineItem17
            {
                ProductSku = "P653727383",
                ProductName = "First line item's name",
                Quantity = 20,
                UnitPrice = "12.05",
                DiscountAmount = "13.04",
                DiscountPercent = "5.0",
                TaxAmount = "0.0",
                TaxRate = "0.0",
                TotalAmount = "247.86",
            },
        },
    },
    CustomerInformation = new CustomerInformation
    {
        Name = "Tanya Lee",
        Email = "tanya.lee@my-email.world",
        MerchantCustomerId = "1234",
        Company = new Company6
        {
            Name = "ABC",
        },
        ["firstName"] = ApiHelper.JsonDeserialize<object>("\"Tanya\""),
        ["lastName"] = ApiHelper.JsonDeserialize<object>("\"Lee\""),
    },
    ProcessingInformation = new ProcessingInformation72
    {
        RequestPhone = false,
        RequestShipping = false,
    },
    MerchantDefinedFieldValues = new List<MerchantDefinedFieldValue>
    {
        new MerchantDefinedFieldValue
        {
            DefinitionId = 123L,
            MValue = "Some new Value",
        },
        new MerchantDefinedFieldValue
        {
            DefinitionId = 456L,
            MValue = "Another brand new value",
        },
    },
};

try
{
    ApiResponse<InvoicingV2InvoicesPut200Response> result = await invoicesController.UpdateInvoiceAsync(
        id,
        updateInvoiceRequest
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is InvoicingV2InvoicesPut400ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesPut400ResponseException exception here
    }
    if (e is InvoicingV2InvoicesPut404ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesPut404ResponseException exception here
    }
    if (e is InvoicingV2InvoicesPut502ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesPut502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Field validation errors. | [`InvoicingV2InvoicesPut400ResponseException`](../../doc/models/invoicing-v2-invoices-put-400-response-exception.md) |
| 404 | Invoice does not exist. | [`InvoicingV2InvoicesPut404ResponseException`](../../doc/models/invoicing-v2-invoices-put-404-response-exception.md) |
| 502 | Unexpected error. | [`InvoicingV2InvoicesPut502ResponseException`](../../doc/models/invoicing-v2-invoices-put-502-response-exception.md) |


# Perform Send Action

You can send an invoice in draft or created state or resend a sent or partially paid invoice. Fully paid or canceled invoices cannot be resent.

```csharp
PerformSendActionAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The invoice number. |

## Response Type

**200**: OK.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvoicingV2InvoicesSend200Response](../../doc/models/invoicing-v2-invoices-send-200-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<InvoicingV2InvoicesSend200Response> result = await invoicesController.PerformSendActionAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is InvoicingV2InvoicesSend400ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesSend400ResponseException exception here
    }
    if (e is InvoicingV2InvoicesSend404ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesSend404ResponseException exception here
    }
    if (e is InvoicingV2InvoicesSend502ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesSend502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Requested action is not allowed. | [`InvoicingV2InvoicesSend400ResponseException`](../../doc/models/invoicing-v2-invoices-send-400-response-exception.md) |
| 404 | Invoice does not exist. | [`InvoicingV2InvoicesSend404ResponseException`](../../doc/models/invoicing-v2-invoices-send-404-response-exception.md) |
| 502 | Unexpected error. | [`InvoicingV2InvoicesSend502ResponseException`](../../doc/models/invoicing-v2-invoices-send-502-response-exception.md) |


# Perform Cancel Action

You can cancel an invoice if no payment is made to it. You cannot cancel partially or fully paid invoices.

```csharp
PerformCancelActionAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The invoice number. |

## Response Type

**200**: OK.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvoicingV2InvoicesCancel200Response](../../doc/models/invoicing-v2-invoices-cancel-200-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<InvoicingV2InvoicesCancel200Response> result = await invoicesController.PerformCancelActionAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is InvoicingV2InvoicesCancel400ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesCancel400ResponseException exception here
    }
    if (e is InvoicingV2InvoicesCancel404ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesCancel404ResponseException exception here
    }
    if (e is InvoicingV2InvoicesCancel502ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesCancel502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Requested action is not allowed. | [`InvoicingV2InvoicesCancel400ResponseException`](../../doc/models/invoicing-v2-invoices-cancel-400-response-exception.md) |
| 404 | Invoice does not exist. | [`InvoicingV2InvoicesCancel404ResponseException`](../../doc/models/invoicing-v2-invoices-cancel-404-response-exception.md) |
| 502 | Unexpected error. | [`InvoicingV2InvoicesCancel502ResponseException`](../../doc/models/invoicing-v2-invoices-cancel-502-response-exception.md) |


# Perform Publish Action

You can publish an invoice in DRAFT status. After invoking this method, the invoice status is changed to CREATED.

```csharp
PerformPublishActionAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The invoice number. |

## Response Type

**200**: OK.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvoicingV2InvoicesPublish200Response](../../doc/models/invoicing-v2-invoices-publish-200-response.md).

## Example Usage

```csharp
string id = "id0";
try
{
    ApiResponse<InvoicingV2InvoicesPublish200Response> result = await invoicesController.PerformPublishActionAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is InvoicingV2InvoicesPublish400ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesPublish400ResponseException exception here
    }
    if (e is InvoicingV2InvoicesPublish404ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesPublish404ResponseException exception here
    }
    if (e is InvoicingV2InvoicesPublish502ResponseException)
    {
       // TODO: Handle InvoicingV2InvoicesPublish502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Requested action is not allowed. | [`InvoicingV2InvoicesPublish400ResponseException`](../../doc/models/invoicing-v2-invoices-publish-400-response-exception.md) |
| 404 | Invoice does not exist. | [`InvoicingV2InvoicesPublish404ResponseException`](../../doc/models/invoicing-v2-invoices-publish-404-response-exception.md) |
| 502 | Unexpected error. | [`InvoicingV2InvoicesPublish502ResponseException`](../../doc/models/invoicing-v2-invoices-publish-502-response-exception.md) |

