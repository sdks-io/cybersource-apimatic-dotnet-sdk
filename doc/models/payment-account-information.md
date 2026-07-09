
# Payment Account Information

*This model accepts additional fields of type object.*

## Structure

`PaymentAccountInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card1`](../../doc/models/card-1.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard1`](../../doc/models/tokenized-card-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentAccountInformation paymentAccountInformation = new PaymentAccountInformation
{
    Card = new Card1
    {
        Suffix = "suffix4",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Type = "type4",
        Prefix = "prefix4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard1
    {
        Prefix = "prefix8",
        Suffix = "suffix0",
        Type = "type0",
        AssuranceLevel = "assuranceLevel6",
        ExpirationMonth = "expirationMonth0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

