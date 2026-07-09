
# Terms and Conditions

*This model accepts additional fields of type object.*

## Structure

`TermsAndConditions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Url` | `string` | Optional, Read-only | Issuer Card Terms and Conditions url. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TermsAndConditions termsAndConditions = new TermsAndConditions
{
    Url = "url0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

