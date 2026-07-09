
# Get Subscription Response 1

*This model accepts additional fields of type object.*

## Structure

`GetSubscriptionResponse1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links241`](../../doc/models/links-241.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation43`](../../doc/models/buyer-information-43.md) | Optional | Customer information used during Follow-On Transaction. |
| `PaymentInstrument` | [`PaymentInstrument25`](../../doc/models/payment-instrument-25.md) | Optional | Payment instrument used during Follow-On Transaction. |
| `ShippingAddress` | [`ShippingAddress21`](../../doc/models/shipping-address-21.md) | Optional | Shipping address used during Follow-On Transaction. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

GetSubscriptionResponse1 getSubscriptionResponse1 = new GetSubscriptionResponse1
{
    Links = new Links241
    {
        Self = new Self
        {
            Href = "href0",
            Method = "method8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Create = new Create
        {
            Href = "href0",
            Method = "method8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BuyerInformation = new BuyerInformation43
    {
        MerchantCustomerId = "merchantCustomerID6",
        Email = "email6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInstrument = new PaymentInstrument25
    {
        Id = "id0",
        BankAccount = new BankAccount46
        {
            Type = "type2",
            Number = "number4",
            RoutingNumber = "routingNumber0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Card = new Card128
        {
            Number = "number6",
            ExpirationMonth = "expirationMonth4",
            ExpirationYear = "expirationYear0",
            Type = "type4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillTo = new BillTo15
        {
            FirstName = "firstName4",
            LastName = "lastName2",
            Company = "company8",
            Address1 = "address16",
            Address2 = "address20",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BuyerInformation = new FollowOnTransactionBuyerInformation
        {
            CompanyTaxId = "companyTaxID8",
            Currency = "currency0",
            DateOfBirth = DateTime.Parse("2016-03-13"),
            PersonalIdentification = new List<PersonalIdentification9>
            {
                new PersonalIdentification9
                {
                    Id = "id8",
                    Type = "type2",
                    IssuedBy = new IssuedBy
                    {
                        AdministrativeArea = "administrativeArea4",
                        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                    },
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                new PersonalIdentification9
                {
                    Id = "id8",
                    Type = "type2",
                    IssuedBy = new IssuedBy
                    {
                        AdministrativeArea = "administrativeArea4",
                        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                    },
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                new PersonalIdentification9
                {
                    Id = "id8",
                    Type = "type2",
                    IssuedBy = new IssuedBy
                    {
                        AdministrativeArea = "administrativeArea4",
                        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                    },
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShippingAddress = new ShippingAddress21
    {
        Id = "id8",
        ShipTo = new ShipTo14
        {
            FirstName = "firstName0",
            LastName = "lastName8",
            Company = "company4",
            Address1 = "address12",
            Address2 = "address26",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

