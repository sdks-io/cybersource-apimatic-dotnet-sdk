
# Intimate Billing Agreement

*This model accepts additional fields of type object.*

## Structure

`IntimateBillingAgreement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation`](../../doc/models/client-reference-information.md) | Optional | - |
| `InstallmentInformation` | [`InstallmentInformation4`](../../doc/models/installment-information-4.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation12`](../../doc/models/merchant-information-12.md) | Optional | - |
| `OrderInformation` | [`OrderInformation20`](../../doc/models/order-information-20.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation16`](../../doc/models/payment-information-16.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IntimateBillingAgreement intimateBillingAgreement = new IntimateBillingAgreement
{
    ClientReferenceInformation = new ClientReferenceInformation
    {
        Code = "code4",
        ReconciliationId = "reconciliationId2",
        PausedRequestId = "pausedRequestId2",
        TransactionId = "transactionId6",
        Comments = "comments2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InstallmentInformation = new InstallmentInformation4
    {
        AlertPreference = "SMS",
        FirstInstallmentDate = "2111",
        Identifier = "1000000000",
        LastInstallmentDate = "3110",
        MaxAmount = "1000",
        MinAmount = "100",
        PaymentType = "1",
        PreferredDay = "1",
        Sequence = 2,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantInformation = new MerchantInformation12
    {
        MerchantDescriptor = new MerchantDescriptor6
        {
            PostalCode = "postalCode4",
            Contact = "contact0",
            Locality = "locality2",
            Name = "name2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        CategoryCode = 8999,
        AdministrativeArea = "administrativeArea0",
        TransactionLocalDateTime = "20211216124549",
        CancelUrl = "cancelUrl8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation20
    {
        AmountDetails = new AmountDetails23
        {
            TotalAmount = "00",
            Currency = "INR",
            TotalMaxAmount = "totalMaxAmount8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        InvoiceDetails = new InvoiceDetails12
        {
            ProductDescription = "productDescription6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillTo = new BillTo7
        {
            Address1 = "address16",
            Address2 = "address20",
            AdministrativeArea = "administrativeArea4",
            BuildingNumber = "buildingNumber8",
            Company = "company8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation16
    {
        Card = new Card8
        {
            ExpirationMonth = "12",
            ExpirationYear = "2031",
            Number = "5082302886091",
            SecurityCode = "123",
            Type = "061",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedCard = new TokenizedCard6
        {
            Cryptogram = "cryptogram0",
            ExpirationMonth = "expirationMonth0",
            ExpirationYear = "expirationYear4",
            Number = "number2",
            TransactionType = "transactionType4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PaymentType = new PaymentType13
        {
            Method = new Method13
            {
                Name = "name6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Name = "name6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Bank = new Bank7
        {
            Account = new Account9
            {
                Number = "number8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Iban = "iban2",
            SwiftCode = "swiftCode0",
            Scheme = "scheme8",
            AccountAlias = new AccountAlias1
            {
                Id = "id4",
                Type = Type2.Email,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

