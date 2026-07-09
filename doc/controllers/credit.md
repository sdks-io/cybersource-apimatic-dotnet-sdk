# Credit

A credit is a stand-alone transaction that is not linked to any previous transactions. It takes money from
your merchant bank account and returns it to the customer.

```csharp
CreditController creditController = client.CreditController;
```

## Class Name

`CreditController`


# Create Credit

POST to the credit resource to credit funds to a specified credit card.

```csharp
CreateCreditAsync(
    Models.CreateCreditRequest createCreditRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createCreditRequest` | [`CreateCreditRequest`](../../doc/models/create-credit-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2CreditsPost201Response](../../doc/models/pts-v2-credits-post-201-response.md).

## Example Usage

```csharp
CreateCreditRequest createCreditRequest = new CreateCreditRequest
{
    ClientReferenceInformation = new ClientReferenceInformation
    {
        Code = "12345678",
    },
    PaymentInformation = new PaymentInformation5
    {
        Card = new Card4
        {
            Number = "4111111111111111",
            ExpirationMonth = "03",
            ExpirationYear = "2031",
            Type = "001",
        },
    },
    OrderInformation = new OrderInformation8
    {
        AmountDetails = new AmountDetails9
        {
            TotalAmount = "200",
            Currency = "usd",
        },
        BillTo = new BillTo2
        {
            FirstName = "Test",
            LastName = "test",
            Address1 = "test",
            Locality = "Ann Arbor",
            AdministrativeArea = "MI",
            PostalCode = "48104-2201",
            Country = "US",
            Email = "test@cybs.com",
            PhoneNumber = "9999999999",
        },
    },
};

try
{
    ApiResponse<PtsV2CreditsPost201Response> result = await creditController.CreateCreditAsync(createCreditRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2CreditsPost400ResponseException)
    {
       // TODO: Handle PtsV2CreditsPost400ResponseException exception here
    }
    if (e is PtsV2CreditsPost502ResponseException)
    {
       // TODO: Handle PtsV2CreditsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CreditsPost400ResponseException`](../../doc/models/pts-v2-credits-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreditsPost502ResponseException`](../../doc/models/pts-v2-credits-post-502-response-exception.md) |

