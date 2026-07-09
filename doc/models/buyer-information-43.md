
# Buyer Information 43

Customer information used during Follow-On Transaction.

*This model accepts additional fields of type object.*

## Structure

`BuyerInformation43`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantCustomerId` | `string` | Optional | Merchant identifier for the customer.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Email` | `string` | Optional | Customer's primary email address, including the full domain name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BuyerInformation43 buyerInformation43 = new BuyerInformation43
{
    MerchantCustomerId = "merchantCustomerID0",
    Email = "email2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

