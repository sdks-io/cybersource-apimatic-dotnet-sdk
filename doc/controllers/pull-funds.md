# Pull Funds

```csharp
PullFundsController pullFundsController = client.PullFundsController;
```

## Class Name

`PullFundsController`

## Methods

* [Create Pull Funds Transfer](../../doc/controllers/pull-funds.md#create-pull-funds-transfer)
* [Create Pull Funds Reversal](../../doc/controllers/pull-funds.md#create-pull-funds-reversal)
* [Create Pull Funds Refund](../../doc/controllers/pull-funds.md#create-pull-funds-refund)


# Create Pull Funds Transfer

Receive funds using an Account Funding Transaction (AFT).

```csharp
CreatePullFundsTransferAsync(
    Models.PullFundsRequest pullFundsRequest,
    string contentType,
    string xRequestid,
    string vCMerchantId,
    string vCPermissions,
    string vCCorrelationId,
    string vCOrganizationId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pullFundsRequest` | [`PullFundsRequest`](../../doc/models/pull-funds-request.md) | Body, Required | - |
| `contentType` | `string` | Header, Required | - |
| `xRequestid` | `string` | Header, Required | - |
| `vCMerchantId` | `string` | Header, Required | - |
| `vCPermissions` | `string` | Header, Required | - |
| `vCCorrelationId` | `string` | Header, Required | - |
| `vCOrganizationId` | `string` | Header, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PullFunds201Response](../../doc/models/pull-funds-201-response.md).

## Example Usage

```csharp
PullFundsRequest pullFundsRequest = new PullFundsRequest
{
    ClientReferenceInformation = new ClientReferenceInformation64
    {
        Code = "33557799",
        ApplicationName = "EXAMPLE API",
        ApplicationVersion = "V1",
        ApplicationUser = "example_user",
    },
    OrderInformation = new OrderInformation45
    {
        AmountDetails = new AmountDetails43
        {
            TotalAmount = "53.00",
            Currency = "USD",
        },
    },
    ProcessingInformation = new ProcessingInformation63
    {
        BusinessApplicationId = "WT",
        CommerceIndicator = "INTERNET",
        PurposeOfPayment = "example",
    },
    RecipientInformation = new RecipientInformation5
    {
        AdministrativeArea = "TX",
        Country = "US",
        FirstName = "Jennifer",
        MiddleInitial = "M",
        LastName = "Doe",
        Address1 = "123 Main St",
        Address2 = "Suite 4000",
        IdentificationNumber = "1234567890",
        Type = "I",
        Descriptor = "Jennifer1234",
    },
    SenderInformation = new SenderInformation4
    {
        PostalCode = "94440",
        FirstName = "John",
        MiddleInitial = "A",
        LastName = "Doe",
        Address1 = "567 Paseo Padre Boulevard",
        Address2 = "Apt 4",
        Locality = "Foster City",
        AdministrativeArea = "CA",
        Country = "US",
        PaymentInformation = new PaymentInformation38
        {
            Card = new Card127
            {
                Type = "001",
                SecurityCode = "123",
                Number = "4111111111111111",
                ExpirationMonth = "12",
                ExpirationYear = "2035",
            },
            AccountType = "30",
        },
        PersonalIdentification = new PersonalIdentification32
        {
            IssuingCountry = "US",
            Id = "123abc",
            Type = "TXIN",
            PersonalIdType = "I",
        },
        ReferenceNumber = "123456",
    },
};

string contentType = "Content-Type2";
string xRequestid = "x-requestid8";
string vcMerchantId = "v-c-merchant-id8";
string vcPermissions = "v-c-permissions0";
string vcCorrelationId = "v-c-correlation-id6";
string vcOrganizationId = "v-c-organization-id6";
try
{
    ApiResponse<PullFunds201Response> result = await pullFundsController.CreatePullFundsTransferAsync(
        pullFundsRequest,
        contentType,
        xRequestid,
        vCMerchantId,
        vCPermissions,
        vCCorrelationId,
        vCOrganizationId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PullFunds400ResponseException)
    {
       // TODO: Handle PullFunds400ResponseException exception here
    }
    if (e is PullFunds401ResponseException)
    {
       // TODO: Handle PullFunds401ResponseException exception here
    }
    if (e is PullFunds404ResponseException)
    {
       // TODO: Handle PullFunds404ResponseException exception here
    }
    if (e is PullFunds502ResponseException)
    {
       // TODO: Handle PullFunds502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PullFunds400ResponseException`](../../doc/models/pull-funds-400-response-exception.md) |
| 401 | Unauthorized. | [`PullFunds401ResponseException`](../../doc/models/pull-funds-401-response-exception.md) |
| 404 | Not Found. | [`PullFunds404ResponseException`](../../doc/models/pull-funds-404-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PullFunds502ResponseException`](../../doc/models/pull-funds-502-response-exception.md) |


# Create Pull Funds Reversal

Reverse an Account Funding Transaction (AFT).

```csharp
CreatePullFundsReversalAsync(
    Models.PullFundsReversalRequest pullFundsReversalRequest,
    string id,
    string contentType,
    string xRequestid,
    string vCMerchantId,
    string vCPermissions,
    string vCCorrelationId,
    string vCOrganizationId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pullFundsReversalRequest` | [`PullFundsReversalRequest`](../../doc/models/pull-funds-reversal-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The transaction id of a previous Account Funding Transaction. |
| `contentType` | `string` | Header, Required | - |
| `xRequestid` | `string` | Header, Required | - |
| `vCMerchantId` | `string` | Header, Required | - |
| `vCPermissions` | `string` | Header, Required | - |
| `vCCorrelationId` | `string` | Header, Required | - |
| `vCOrganizationId` | `string` | Header, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PullFundsReversal201Response](../../doc/models/pull-funds-reversal-201-response.md).

## Example Usage

```csharp
PullFundsReversalRequest pullFundsReversalRequest = new PullFundsReversalRequest
{
    ReversalInformation = new ReversalInformation2
    {
        AmountDetails = new AmountDetails45
        {
            TotalAmount = "53.00",
        },
    },
};

string id = "id0";
string contentType = "Content-Type2";
string xRequestid = "x-requestid8";
string vcMerchantId = "v-c-merchant-id8";
string vcPermissions = "v-c-permissions0";
string vcCorrelationId = "v-c-correlation-id6";
string vcOrganizationId = "v-c-organization-id6";
try
{
    ApiResponse<PullFundsReversal201Response> result = await pullFundsController.CreatePullFundsReversalAsync(
        pullFundsReversalRequest,
        id,
        contentType,
        xRequestid,
        vCMerchantId,
        vCPermissions,
        vCCorrelationId,
        vCOrganizationId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PullFundsReversal400ResponseException)
    {
       // TODO: Handle PullFundsReversal400ResponseException exception here
    }
    if (e is PullFundsReversal401ResponseException)
    {
       // TODO: Handle PullFundsReversal401ResponseException exception here
    }
    if (e is PullFundsReversal404ResponseException)
    {
       // TODO: Handle PullFundsReversal404ResponseException exception here
    }
    if (e is PullFundsReversal502ResponseException)
    {
       // TODO: Handle PullFundsReversal502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PullFundsReversal400ResponseException`](../../doc/models/pull-funds-reversal-400-response-exception.md) |
| 401 | Unauthorized. | [`PullFundsReversal401ResponseException`](../../doc/models/pull-funds-reversal-401-response-exception.md) |
| 404 | Not Found. | [`PullFundsReversal404ResponseException`](../../doc/models/pull-funds-reversal-404-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PullFundsReversal502ResponseException`](../../doc/models/pull-funds-reversal-502-response-exception.md) |


# Create Pull Funds Refund

Refund an Account Funding Transaction (AFT).

```csharp
CreatePullFundsRefundAsync(
    Models.PullFundsRefundRequest pullFundsRefundRequest,
    string id,
    string contentType,
    string xRequestid,
    string vCMerchantId,
    string vCPermissions,
    string vCCorrelationId,
    string vCOrganizationId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pullFundsRefundRequest` | [`PullFundsRefundRequest`](../../doc/models/pull-funds-refund-request.md) | Body, Required | - |
| `id` | `string` | Template, Required | The transaction id of a previous Account Funding Transaction. |
| `contentType` | `string` | Header, Required | - |
| `xRequestid` | `string` | Header, Required | - |
| `vCMerchantId` | `string` | Header, Required | - |
| `vCPermissions` | `string` | Header, Required | - |
| `vCCorrelationId` | `string` | Header, Required | - |
| `vCOrganizationId` | `string` | Header, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PullFundsRefund201Response](../../doc/models/pull-funds-refund-201-response.md).

## Example Usage

```csharp
PullFundsRefundRequest pullFundsRefundRequest = new PullFundsRefundRequest
{
    OrderInformation = new OrderInformation47
    {
        AmountDetails = new AmountDetails46
        {
            TotalAmount = "53.00",
        },
    },
};

string id = "id0";
string contentType = "Content-Type2";
string xRequestid = "x-requestid8";
string vcMerchantId = "v-c-merchant-id8";
string vcPermissions = "v-c-permissions0";
string vcCorrelationId = "v-c-correlation-id6";
string vcOrganizationId = "v-c-organization-id6";
try
{
    ApiResponse<PullFundsRefund201Response> result = await pullFundsController.CreatePullFundsRefundAsync(
        pullFundsRefundRequest,
        id,
        contentType,
        xRequestid,
        vCMerchantId,
        vCPermissions,
        vCCorrelationId,
        vCOrganizationId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PullFundsRefund400ResponseException)
    {
       // TODO: Handle PullFundsRefund400ResponseException exception here
    }
    if (e is PullFundsRefund401ResponseException)
    {
       // TODO: Handle PullFundsRefund401ResponseException exception here
    }
    if (e is PullFundsRefund404ResponseException)
    {
       // TODO: Handle PullFundsRefund404ResponseException exception here
    }
    if (e is PullFundsRefund502ResponseException)
    {
       // TODO: Handle PullFundsRefund502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PullFundsRefund400ResponseException`](../../doc/models/pull-funds-refund-400-response-exception.md) |
| 401 | Unauthorized. | [`PullFundsRefund401ResponseException`](../../doc/models/pull-funds-refund-401-response-exception.md) |
| 404 | Not Found. | [`PullFundsRefund404ResponseException`](../../doc/models/pull-funds-refund-404-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PullFundsRefund502ResponseException`](../../doc/models/pull-funds-refund-502-response-exception.md) |

