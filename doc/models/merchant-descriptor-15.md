
# Merchant Descriptor 15

*This model accepts additional fields of type object.*

## Structure

`MerchantDescriptor15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Merchant's name |
| `Url` | `string` | Optional | Address of company's website provided by merchant |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDescriptor15 merchantDescriptor15 = new MerchantDescriptor15
{
    Name = "TWVyY2hhbnQgVlphRjVYQmo",
    Url = "aHR0cHM6Ly93d3cuTWVyY2hhbnQtVlphRjVYQmouY29t",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

