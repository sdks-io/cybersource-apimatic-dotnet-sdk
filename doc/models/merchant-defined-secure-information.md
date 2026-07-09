
# Merchant Defined Secure Information

The object containing the secure data that the merchant defines.

*This model accepts additional fields of type object.*

## Structure

`MerchantDefinedSecureInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Secure1` | `string` | Optional | The value you assign for your merchant-secure data field 1.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `Secure2` | `string` | Optional | The value you assign for your merchant-secure data field 2.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `Secure3` | `string` | Optional | The value you assign for your merchant-secure data field 3.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `Secure4` | `string` | Optional | The value you assign for your merchant-secure data field 4.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDefinedSecureInformation merchantDefinedSecureInformation = new MerchantDefinedSecureInformation
{
    Secure1 = "secure12",
    Secure2 = "secure24",
    Secure3 = "secure30",
    Secure4 = "secure44",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

