
# Processing Information 72

Contains processing information, such as collection details.

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation72`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestPhone` | `bool?` | Optional | Collect the payers phone number during the payment.<br><br>**Default**: `false` |
| `RequestShipping` | `bool?` | Optional | Collect the payers shipping address during the payment.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation72 processingInformation72 = new ProcessingInformation72
{
    RequestPhone = false,
    RequestShipping = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

