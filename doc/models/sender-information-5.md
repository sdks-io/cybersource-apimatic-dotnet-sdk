
# Sender Information 5

*This model accepts additional fields of type object.*

## Structure

`SenderInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReferenceNumber` | `string` | Optional | This field is applicable for AFT transactions.<br><br>Contains a transaction reference number provided by the Merchant. Only alpha numeric values are supported.<br><br>**Constraints**: *Maximum Length*: `19` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SenderInformation5 senderInformation5 = new SenderInformation5
{
    ReferenceNumber = "referenceNumber4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

