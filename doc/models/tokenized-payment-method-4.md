
# Tokenized Payment Method 4

*This model accepts additional fields of type object.*

## Structure

`TokenizedPaymentMethod4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The PayPal-generated ID for the token.<br><br>**Constraints**: *Maximum Length*: `255` |
| `UsageType` | `string` | Optional | Indicates the type of vaulting relationship. Valid values:<br><br>- “MERCHANT”: Single merchant relationship.<br>- “PLATFORM”: Platform hosting multiple merchants.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenizedPaymentMethod4 tokenizedPaymentMethod4 = new TokenizedPaymentMethod4
{
    Id = "id6",
    UsageType = "usageType4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

