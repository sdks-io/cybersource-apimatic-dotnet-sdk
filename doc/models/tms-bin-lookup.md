
# Tms Bin Lookup

Bin Information of the PAN provided by BinLookUp Service. This is only retrieved when retrieveBinDetails=true is passed as a query parameter.

*This model accepts additional fields of type object.*

## Structure

`TmsBinLookup`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentAccountInformation` | [`PaymentAccountInformation2`](../../doc/models/payment-account-information-2.md) | Optional | - |
| `IssuerInformation` | [`IssuerInformation6`](../../doc/models/issuer-information-6.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TmsBinLookup tmsBinLookup = new TmsBinLookup
{
    PaymentAccountInformation = new PaymentAccountInformation2
    {
        Card = new Card16
        {
            Type = "type4",
            BrandName = "brandName8",
            Currency = "currency6",
            MaxLength = "maxLength4",
            CredentialType = "credentialType4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Features = new Features
        {
            AccountFundingSource = "accountFundingSource0",
            AccountFundingSourceSubType = "accountFundingSourceSubType6",
            CardProduct = "cardProduct8",
            MessageType = "messageType6",
            AcceptanceLevel = "acceptanceLevel8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Network = new Network17
        {
            Id = "id4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IssuerInformation = new IssuerInformation6
    {
        Name = "name8",
        Country = "country2",
        BinLength = "binLength8",
        AccountPrefix = "accountPrefix6",
        PhoneNumber = "phoneNumber2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

