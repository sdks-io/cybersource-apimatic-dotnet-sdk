
# Merchant Information 27

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | **Constraints**: *Maximum Length*: `100` |
| `Phone` | `string` | Optional | - |
| `AddressDetails` | [`AddressDetails`](../../doc/models/address-details.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation27 merchantInformation27 = new MerchantInformation27
{
    Name = "name2",
    Phone = "phone2",
    AddressDetails = new AddressDetails
    {
        Address1 = "address18",
        Address2 = "address22",
        City = "city0",
        State = "state4",
        Country = "country4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

