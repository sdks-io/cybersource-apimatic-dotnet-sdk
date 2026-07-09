
# Buyer Information 12

*This model accepts additional fields of type object.*

## Structure

`BuyerInformation12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantCustomerId` | `string` | Optional | Your identifier for the customer.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Email` | `string` | Optional | Customer's primary email address, including the full domain name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BuyerInformation12 buyerInformation12 = new BuyerInformation12
{
    MerchantCustomerId = "merchantCustomerID2",
    Email = "email0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

