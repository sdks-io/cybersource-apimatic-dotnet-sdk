
# Risk Information 7

*This model accepts additional fields of type object.*

## Structure

`RiskInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BuyerHistory` | [`BuyerHistory`](../../doc/models/buyer-history.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RiskInformation7 riskInformation7 = new RiskInformation7
{
    BuyerHistory = new BuyerHistory
    {
        CustomerAccount = new CustomerAccount
        {
            LastChangeDate = "lastChangeDate8",
            CreationHistory = "creationHistory6",
            ModificationHistory = "modificationHistory0",
            PasswordHistory = "passwordHistory6",
            CreateDate = "createDate2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        AccountHistory = new AccountHistory
        {
            FirstUseOfShippingAddress = false,
            ShippingAddressUsageDate = "shippingAddressUsageDate0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        AccountPurchases = 26,
        AddCardAttempts = 170,
        PriorSuspiciousActivity = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

