
# Token Information 10

*This model accepts additional fields of type object.*

## Structure

`TokenInformation10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Jti` | `string` | Optional | TMS Transient Token, 64 hexadecimal id value representing captured payment credentials (including Sensitive Authentication Data, e.g. CVV).<br><br>**Constraints**: *Maximum Length*: `64` |
| `TransientTokenJwt` | `string` | Optional | Flex API Transient Token encoded as JWT (JSON Web Token), e.g. Flex microform or Unified Payment checkout result. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenInformation10 tokenInformation10 = new TokenInformation10
{
    Jti = "jti0",
    TransientTokenJwt = "transientTokenJwt8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

