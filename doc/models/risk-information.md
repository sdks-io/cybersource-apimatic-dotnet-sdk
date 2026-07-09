
# Risk Information

This object is only needed when you are requesting both payment and DM services at same time.

*This model accepts additional fields of type object.*

## Structure

`RiskInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Profile` | [`Profile`](../../doc/models/profile.md) | Optional | Identifies a risk profile. |
| `EventType` | `string` | Optional | Specifies one of the following types of events:<br><br>- login<br>- account_creation<br>- account_update<br>  For regular payment transactions, do not send this field.<br><br>**Constraints**: *Maximum Length*: `255` |
| `BuyerHistory` | [`BuyerHistory`](../../doc/models/buyer-history.md) | Optional | - |
| `AuxiliaryData` | [`List<AuxiliaryDatum>`](../../doc/models/auxiliary-datum.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

RiskInformation riskInformation = new RiskInformation
{
    Profile = new Profile
    {
        Name = "name0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    EventType = "eventType0",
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
    AuxiliaryData = new List<AuxiliaryDatum>
    {
        new AuxiliaryDatum
        {
            Key = "key6",
            MValue = "value8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new AuxiliaryDatum
        {
            Key = "key6",
            MValue = "value8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new AuxiliaryDatum
        {
            Key = "key6",
            MValue = "value8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

