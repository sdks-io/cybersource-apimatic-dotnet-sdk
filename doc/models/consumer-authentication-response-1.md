
# Consumer Authentication Response 1

*This model accepts additional fields of type object.*

## Structure

`ConsumerAuthenticationResponse1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Mapped response code for Visa Secure. A code is only returned if a CAVV result code is returned by the processor.<br><br>**Constraints**: *Maximum Length*: `3` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ConsumerAuthenticationResponse1 consumerAuthenticationResponse1 = new ConsumerAuthenticationResponse1
{
    Code = "code8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

