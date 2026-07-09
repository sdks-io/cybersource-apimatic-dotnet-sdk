
# Payment Account Information 2

*This model accepts additional fields of type object.*

## Structure

`PaymentAccountInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card16`](../../doc/models/card-16.md) | Optional | - |
| `Features` | [`Features`](../../doc/models/features.md) | Optional | - |
| `Network` | [`Network17`](../../doc/models/network-17.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentAccountInformation2 paymentAccountInformation2 = new PaymentAccountInformation2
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
};
```

