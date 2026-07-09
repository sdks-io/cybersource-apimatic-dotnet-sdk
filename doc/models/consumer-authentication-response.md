
# Consumer Authentication Response

*This model accepts additional fields of type object.*

## Structure

`ConsumerAuthenticationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Mapped response code for Visa Secure and American Express SafeKey.<br><br>**Constraints**: *Maximum Length*: `3` |
| `CodeRaw` | `string` | Optional | Raw response code sent directly from the processor for Visa Secure and American Express SafeKey:<br><br>**Constraints**: *Maximum Length*: `3` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ConsumerAuthenticationResponse consumerAuthenticationResponse = new ConsumerAuthenticationResponse
{
    Code = "code0",
    CodeRaw = "codeRaw2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

