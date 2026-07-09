
# Account History

*This model accepts additional fields of type object.*

## Structure

`AccountHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstUseOfShippingAddress` | `bool?` | Optional | Applicable when this is not a guest account. |
| `ShippingAddressUsageDate` | `string` | Optional | Date when the shipping address for this transaction was first used.<br>Recommended for Discover ProtectBuy.<br>If `firstUseOfShippingAddress` is false and not a guest account, then this date is entered.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AccountHistory accountHistory = new AccountHistory
{
    FirstUseOfShippingAddress = false,
    ShippingAddressUsageDate = "shippingAddressUsageDate0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

