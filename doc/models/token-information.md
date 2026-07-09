
# Token Information

*This model accepts additional fields of type object.*

## Structure

`TokenInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Jti` | `string` | Optional | TMS Transient Token, 64 hexadecimal id value representing captured payment credentials (including Sensitive Authentication Data, e.g. CVV).<br><br>**Constraints**: *Maximum Length*: `64` |
| `TransientTokenJwt` | `string` | Optional | Flex API Transient Token encoded as JWT (JSON Web Token), e.g. Flex microform or Unified Payment checkout result. |
| `PaymentInstrument` | [`PaymentInstrument1`](../../doc/models/payment-instrument-1.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress1`](../../doc/models/shipping-address-1.md) | Optional | - |
| `NetworkTokenOption` | `string` | Optional | Indicates whether a payment network token associated with a TMS token should be used for authorization. This field can contain one of following values:<br><br>- `ignore`: Use a tokenized card number for an authorization, even if the TMS token has an associated payment network token.<br>- `prefer`: (Default) Use an associated payment network token for an authorization if the TMS token has one; otherwise, use the tokenized card number. |
| `TokenProvisioningInformation` | [`TokenProvisioningInformation`](../../doc/models/token-provisioning-information.md) | Optional | - |
| `ClientCorrelationId` | `string` | Optional | Client-generated unique identifier for correlating token operations across API calls.<br>This value helps track and associate token-related transactions.<br><br>**Constraints**: *Maximum Length*: `36` |
| `TokenAuthenticationInformation` | [`TokenAuthenticationInformation`](../../doc/models/token-authentication-information.md) | Optional | Contains authentication information associated with the token, including details about authenticated identities. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenInformation tokenInformation = new TokenInformation
{
    Jti = "jti6",
    TransientTokenJwt = "transientTokenJwt4",
    PaymentInstrument = new PaymentInstrument1
    {
        MDefault = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShippingAddress = new ShippingAddress1
    {
        MDefault = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    NetworkTokenOption = "networkTokenOption0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

