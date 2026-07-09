
# Payment Information 26

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentType` | [`PaymentType19`](../../doc/models/payment-type-19.md) | Optional | - |
| `TokenizedPaymentMethod` | [`TokenizedPaymentMethod2`](../../doc/models/tokenized-payment-method-2.md) | Optional | - |
| `IndustryType` | `string` | Optional | Indicates the industry type. Possible Values:<br><br>- “Events”<br>- "Ticketing"<br>- "Fuel"<br>- "GAMING"<br>- "DIGITAL GOODS"<br>- "TELCO"<br>- "Token Service Providers"<br>- "Gambling"<br>- "CFDs"<br>- "car rental"<br>- "hotel"<br>- "transportation"<br>- "travel package"<br>- "Cruise Line"<br>- "P2P"<br>- "Retail"<br>- "Food"<br>- "Groceries"<br>- "Ride Sharing"<br>- "Taxi"<br>- "Remittance"<br>- "Crypto"<br>- "Marketplaces" |
| `EWallet` | [`EWallet13`](../../doc/models/e-wallet-13.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation26 paymentInformation26 = new PaymentInformation26
{
    PaymentType = new PaymentType19
    {
        Name = "name6",
        Method = new Method19
        {
            Name = "name6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedPaymentMethod = new TokenizedPaymentMethod2
    {
        Description = "description0",
        UsagePattern = "usagePattern8",
        UsageType = "usageType0",
        AllowMultipleTokens = "allowMultipleTokens4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IndustryType = "industryType8",
    EWallet = new EWallet13
    {
        AccountId = "accountId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

