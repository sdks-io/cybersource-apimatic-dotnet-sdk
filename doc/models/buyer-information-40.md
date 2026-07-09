
# Buyer Information 40

*This model accepts additional fields of type object.*

## Structure

`BuyerInformation40`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantCustomerId` | `string` | Optional | Optional customer’s account ID, tracking number, reward number, or other unique number<br>that you assign to the customer for the purpose that you choose<br><br>**Constraints**: *Maximum Length*: `100` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BuyerInformation40 buyerInformation40 = new BuyerInformation40
{
    MerchantCustomerId = "merchantCustomerId4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

