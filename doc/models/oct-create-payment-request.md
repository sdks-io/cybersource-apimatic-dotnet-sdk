
# Oct Create Payment Request

*This model accepts additional fields of type object.*

## Structure

`OctCreatePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation62`](../../doc/models/client-reference-information-62.md) | Optional | - |
| `OrderInformation` | [`OrderInformation43`](../../doc/models/order-information-43.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation21`](../../doc/models/merchant-information-21.md) | Optional | - |
| `RecipientInformation` | [`RecipientInformation3`](../../doc/models/recipient-information-3.md) | Optional | - |
| `SenderInformation` | [`SenderInformation3`](../../doc/models/sender-information-3.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation61`](../../doc/models/processing-information-61.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation37`](../../doc/models/payment-information-37.md) | Optional | - |
| `AggregatorInformation` | [`AggregatorInformation7`](../../doc/models/aggregator-information-7.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OctCreatePaymentRequest octCreatePaymentRequest = new OctCreatePaymentRequest
{
    ClientReferenceInformation = new ClientReferenceInformation62
    {
        Code = "33557799",
        ApplicationName = "applicationName2",
        ApplicationVersion = "applicationVersion6",
        ApplicationUser = "applicationUser8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation43
    {
        AmountDetails = new AmountDetails41
        {
            TotalAmount = "100.00",
            Currency = "USD",
            Surcharge = new Surcharge1
            {
                Amount = "amount6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillTo = new BillTo69
        {
            FirstName = "firstName4",
            LastName = "lastName2",
            Address1 = "address16",
            Address2 = "address20",
            Country = "country2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        IsCryptocurrencyPurchase = "isCryptocurrencyPurchase8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantInformation = new MerchantInformation21
    {
        CategoryCode = 8999,
        SubmitLocalDateTime = "submitLocalDateTime2",
        VatRegistrationNumber = "vatRegistrationNumber4",
        MerchantDescriptor = new MerchantDescriptor36
        {
            Name = "Thomas",
            Locality = "FC",
            Country = "US",
            AdministrativeArea = "CA",
            PostalCode = "94440",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["merchantCategoryCode"] = ApiHelper.JsonDeserialize<object>("1234"),
    },
    RecipientInformation = new RecipientInformation3
    {
        FirstName = "John",
        MiddleName = "middleName8",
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
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        FirstName = "firstName2",
        MiddleInitial = "middleInitial4",
        MiddleName = "middleName4",
        Name = "Thomas Jefferson",
        Address1 = "900 Metro Center Blvd.900",
        Locality = "Foster City",
        AdministrativeArea = "CA",
        CountryCode = "US",
        AliasName = "Thomas my friend",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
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
```

