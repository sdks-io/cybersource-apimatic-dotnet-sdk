
# Merchant Descriptor 1

*This model accepts additional fields of type object.*

## Structure

`MerchantDescriptor1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StoreId` | `string` | Optional | The identifier of the store.<br><br>**Constraints**: *Maximum Length*: `50` |
| `StoreName` | `string` | Optional | The name of the store.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDescriptor1 merchantDescriptor1 = new MerchantDescriptor1
{
    StoreId = "storeId8",
    StoreName = "storeName6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

