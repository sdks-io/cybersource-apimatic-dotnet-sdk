
# Create Session Request

*This model accepts additional fields of type object.*

## Structure

`CreateSessionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation26`](../../doc/models/client-reference-information-26.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation23`](../../doc/models/processing-information-23.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation22`](../../doc/models/payment-information-22.md) | Optional | - |
| `OrderInformation` | [`OrderInformation26`](../../doc/models/order-information-26.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation9`](../../doc/models/buyer-information-9.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation9`](../../doc/models/device-information-9.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation15`](../../doc/models/merchant-information-15.md) | Optional | - |
| `UserInterface` | [`UserInterface`](../../doc/models/user-interface.md) | Optional | - |
| `MerchantDefinedInformation` | [`List<MerchantDefinedInformation>`](../../doc/models/merchant-defined-information.md) | Optional | The object containing the custom data that the merchant defines. |
| `AgreementInformation` | [`AgreementInformation10`](../../doc/models/agreement-information-10.md) | Optional | - |
| `TravelInformation` | [`TravelInformation6`](../../doc/models/travel-information-6.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

CreateSessionRequest createSessionRequest = new CreateSessionRequest
{
    ClientReferenceInformation = new ClientReferenceInformation26
    {
        Code = "code4",
        ReconciliationId = "reconciliationId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation23
    {
        SessionType = "sessionType2",
        PaymentFlowMode = "paymentFlowMode6",
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation22
    {
        Card = new Card11
        {
            Number = "number6",
            ExpirationMonth = "expirationMonth4",
            ExpirationYear = "expirationYear0",
            Type = "type4",
            SecurityCode = "securityCode2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Bank = new Bank11
        {
            SwiftCode = "swiftCode0",
            Account = new Account12
            {
                Number = "number8",
                Iban = "iban4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        EWallet = new EWallet9
        {
            FundingSource = "fundingSource2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Options = new Options1
        {
            Id = "id2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PaymentType = new PaymentType
        {
            Name = "name6",
            SubTypeName = "subTypeName0",
            Method = new Method
            {
                Name = "name6",
                Type = "type4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation26
    {
        BillTo = new BillTo12
        {
            Name = "name8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ShipTo = new ShipTo9
        {
            Email = "email2",
            Title = "title0",
            FirstName = "firstName0",
            MiddleName = "middleName2",
            LastName = "lastName8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        AmountDetails = new AmountDetails28
        {
            TotalAmount = "totalAmount4",
            Currency = "currency0",
            DiscountAmount = "discountAmount2",
            TaxAmount = "taxAmount8",
            DutyAmount = "dutyAmount2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        LineItems = new List<LineItem7>
        {
            new LineItem7
            {
                ProductSku = "productSku8",
                ProductName = "productName8",
                Quantity = 132,
                UnitPrice = "unitPrice8",
                DiscountAmount = "discountAmount4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        InvoiceDetails = new InvoiceDetails15
        {
            CostCenter = "costCenter6",
            ProductDescription = "productDescription6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BuyerInformation = new BuyerInformation9
    {
        DateOfBirth = "dateOfBirth2",
        Gender = "gender6",
        Language = "language2",
        NoteToSeller = "noteToSeller4",
        PersonalIdentification = new List<PersonalIdentification2>
        {
            new PersonalIdentification2
            {
                Id = "id8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new PersonalIdentification2
            {
                Id = "id8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            new PersonalIdentification2
            {
                Id = "id8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

