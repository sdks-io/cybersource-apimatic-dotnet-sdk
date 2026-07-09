# Payouts

A payout enables an originator to send funds on behalf of itself, merchants, or customers to credit card
accounts using an Original Credit Transaction (OCT). An originator is a merchant, government entity, or
corporation with a merchant account from an acquiring bank.

```csharp
PayoutsController payoutsController = client.PayoutsController;
```

## Class Name

`PayoutsController`


# Oct Create Payment

Send funds from a selected funding source to a designated credit/debit card account or a prepaid card using an Original Credit Transaction (OCT).
The availability of API features for a merchant can depend on the portfolio configuration and may need to be enabled at the portfolio level before they can be added to merchant accounts.

```csharp
OctCreatePaymentAsync(
    Models.OctCreatePaymentRequest octCreatePaymentRequest)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `octCreatePaymentRequest` | [`OctCreatePaymentRequest`](../../doc/models/oct-create-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PtsV2PayoutsPost201Response](../../doc/models/pts-v2-payouts-post-201-response.md).

## Example Usage

```csharp
OctCreatePaymentRequest octCreatePaymentRequest = new OctCreatePaymentRequest
{
    ClientReferenceInformation = new ClientReferenceInformation62
    {
        Code = "33557799",
    },
    OrderInformation = new OrderInformation43
    {
        AmountDetails = new AmountDetails41
        {
            TotalAmount = "100.00",
            Currency = "USD",
        },
    },
    MerchantInformation = new MerchantInformation21
    {
        MerchantDescriptor = new MerchantDescriptor36
        {
            Name = "Thomas",
            Locality = "FC",
            Country = "US",
            AdministrativeArea = "CA",
            PostalCode = "94440",
        },
        ["merchantCategoryCode"] = ApiHelper.JsonDeserialize<object>("1234"),
    },
    RecipientInformation = new RecipientInformation3
    {
        FirstName = "John",
        LastName = "Doe",
        Address1 = "Paseo Padre Boulevard",
        Locality = "Foster City",
        AdministrativeArea = "CA",
        Country = "US",
        PostalCode = "94400",
        PhoneNumber = "6504320556",
        AliasName = "John My Friend",
        Nationality = "GB",
        CountryOfBirth = "GB",
        Occupation = "freelancer",
        Email = "joe@visa.com",
        ["dateOfBirth"] = ApiHelper.JsonDeserialize<object>("\"19801009\""),
    },
    SenderInformation = new SenderInformation3
    {
        ReferenceNumber = "1234567890",
        Account = new Account16
        {
            FundsSource = "01",
            Number = "1234567890123456789012345678901234",
        },
        Name = "Thomas Jefferson",
        Address1 = "900 Metro Center Blvd.900",
        Locality = "Foster City",
        AdministrativeArea = "CA",
        CountryCode = "US",
        AliasName = "Thomas my friend",
    },
    ProcessingInformation = new ProcessingInformation61
    {
        BusinessApplicationId = "FD",
        NetworkRoutingOrder = "ECG",
        CommerceIndicator = "internet",
        LanguageCode = "US",
        PurchaseOptions = new PurchaseOptions3
        {
            BenefitAmount = "10.00",
            BenefitType = "5T",
        },
    },
    PaymentInformation = new PaymentInformation37
    {
        Card = new Card125
        {
            Type = "001",
            Number = "4111111111111111",
            ExpirationMonth = "12",
            ExpirationYear = "2035",
            SourceAccountType = "CH",
        },
    },
    AggregatorInformation = new AggregatorInformation7
    {
        StreetAddress = "202 S. Division St.",
        City = "Phoenix",
        State = "Arizona",
        PostalCode = "560048",
        Country = "USA",
    },
    ["payoutsOptions"] = ApiHelper.JsonDeserialize<object>("{\"retrievalReferenceNumber\":\"123456789012\",\"acquirerBin\":\"567890124\"}"),
    ["reconciliationId"] = ApiHelper.JsonDeserialize<object>("\"1087488702VIAQNSPQ\""),
};

try
{
    ApiResponse<PtsV2PayoutsPost201Response> result = await payoutsController.OctCreatePaymentAsync(octCreatePaymentRequest);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is PtsV2PayoutsPost400ResponseException)
    {
       // TODO: Handle PtsV2PayoutsPost400ResponseException exception here
    }
    if (e is PtsV2PayoutsPost502ResponseException)
    {
       // TODO: Handle PtsV2PayoutsPost502ResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PayoutsPost400ResponseException`](../../doc/models/pts-v2-payouts-post-400-response-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PayoutsPost502ResponseException`](../../doc/models/pts-v2-payouts-post-502-response-exception.md) |

