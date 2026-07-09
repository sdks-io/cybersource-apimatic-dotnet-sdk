
# Avs 3

Address Verification Service

*This model accepts additional fields of type object.*

## Structure

`Avs3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Value returned for address verification from the Payments Authorization response.<br><br>**Constraints**: *Maximum Length*: `3` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Avs3 avs3 = new Avs3
{
    Code = "code0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

