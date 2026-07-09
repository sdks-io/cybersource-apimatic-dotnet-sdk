
# Token Information 2

*This model accepts additional fields of type object.*

## Structure

`TokenInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Jti` | `string` | Optional | TMS Transient Token, 64 hexadecimal id value representing captured payment credentials (including Sensitive Authentication Data, e.g. CVV).<br><br>**Constraints**: *Maximum Length*: `64` |
| `TransientTokenJwt` | `string` | Optional | Flex API Transient Token encoded as JWT (JSON Web Token), e.g. Flex microform or Unified Payment checkout result. |
| `NetworkTokenOption` | `string` | Optional | Indicates whether a payment network token associated with a TMS token should be used for authorization. This field can contain one of following values:<br><br>- `ignore`: Use a tokenized card number for an authorization, even if the TMS token has an associated payment network token.<br>- `prefer`: (Default) Use an associated payment network token for an authorization if the TMS token has one; otherwise, use the tokenized card number. |
| `TokenProvisioningInformation` | [`TokenProvisioningInformation`](../../doc/models/token-provisioning-information.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenInformation2 tokenInformation2 = new TokenInformation2
{
    Jti = "jti2",
    TransientTokenJwt = "transientTokenJwt6",
    NetworkTokenOption = "networkTokenOption2",
    TokenProvisioningInformation = new TokenProvisioningInformation
    {
        ConsumerConsentObtained = false,
        MultiFactorAuthenticated = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

