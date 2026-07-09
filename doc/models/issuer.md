
# Issuer

*This model accepts additional fields of type object.*

## Structure

`Issuer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DiscretionaryData` | `string` | Optional | Data defined by the issuer.<br><br>The value for this reply field will probably be the same as the value that you submitted in the authorization request, but it is possible for the processor, issuer, or acquirer to modify the value.<br><br>This field is supported only for Visa transactions on **CyberSource through VisaNet**.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Issuer issuer = new Issuer
{
    DiscretionaryData = "discretionaryData4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

