
# Other

Other Merchant Details Values.

*This model accepts additional fields of type object.*

## Structure

`Other`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestId` | `string` | Optional | An unique identification number assigned by CyberSource to identify the submitted request.<br><br>**Constraints**: *Maximum Length*: `26` |
| `MerchantData1` | `string` | Optional | Merchant Defined Data |
| `MerchantData2` | `string` | Optional | Merchant Defined Data |
| `MerchantData3` | `string` | Optional | Merchant Defined Data |
| `MerchantData4` | `string` | Optional | Merchant Defined Data |
| `FirstName` | `string` | Optional | First Name |
| `LastName` | `string` | Optional | Last Name |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Other other = new Other
{
    RequestId = "12345678901234567890123456",
    MerchantData1 = "Merchant Defined Data",
    MerchantData2 = "Merchant Defined Data",
    MerchantData3 = "Merchant Defined Data",
    MerchantData4 = "Merchant Defined Data",
    FirstName = "First Name",
    LastName = "Last Name",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

