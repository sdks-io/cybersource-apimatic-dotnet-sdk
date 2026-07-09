
# Payment Instrument 25

Payment instrument used during Follow-On Transaction.

*This model accepts additional fields of type object.*

## Structure

`PaymentInstrument25`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The Id of the Payment Instrument Token.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `BankAccount` | [`BankAccount46`](../../doc/models/bank-account-46.md) | Optional | - |
| `Card` | [`Card128`](../../doc/models/card-128.md) | Optional | The masked number (PAN), expirationMonth, expirationYear and type of the card used during transaction. |
| `BillTo` | [`BillTo15`](../../doc/models/bill-to-15.md) | Optional | - |
| `BuyerInformation` | [`FollowOnTransactionBuyerInformation`](../../doc/models/follow-on-transaction-buyer-information.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

PaymentInstrument25 paymentInstrument25 = new PaymentInstrument25
{
    Id = "id2",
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
};
```

