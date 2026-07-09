
# Authenticated Identity 1

*This model accepts additional fields of type object.*

## Structure

`AuthenticatedIdentity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The id from the authenticated identity.<br>Base64URL encoded string (RFC4648).<br>The encoding is the same as Base64, but uses '-' characters instead of '+' and '_' characters instead of '/'.<br><br>**Constraints**: *Maximum Length*: `50`, *Pattern*: `[A-Za-z0-9=-_]+` |
| `Provider` | `string` | Optional | The provider of the authenticated identity.<br><br>Possible Values:<br><br>- VISA_PAYMENT_PASSKEY<br>- CLIENT_DEVICE_CERT_JWS |
| `Data` | `string` | Optional | The data from the authenticated identity.<br>For Passkey this could be the FIDO Attestation.<br>For Classic Cloud Token Framework (CTF) this could be a JWS containing device authentication information signed by a devices private key.<br>Base64URL encoded string (RFC4648).<br>The encoding is the same as Base64, but uses '-' characters instead of '+' and '_' characters instead of '/'.<br><br>**Constraints**: *Maximum Length*: `17000`, *Pattern*: `[A-Za-z0-9=-_]+` |
| `RelyingPartyId` | `string` | Optional | The id of the Relying Party.<br>Base64URL encoded string (RFC4648).<br>The encoding is the same as Base64, but uses '-' characters instead of '+' and '_' characters instead of '/'.<br><br>**Constraints**: *Maximum Length*: `2000`, *Pattern*: `[A-Za-z0-9=-_]+` |
| `UserAuthenticationMethod` | `string` | Optional | The method used to authenticate the user.<br><br>Possible Values:<br><br>- USERNAME_PASSWORD<br>- PASSCODE_PASSWORD<br>- PASSCODE<br>- PASSWORD<br>- PATTERN<br>- BIOMETRIC_FINGERPRINT<br>- BIOMETRIC_FACIAL<br>- BIOMETRIC_IRIS<br>- BIOMETRIC_VOICE<br>- BIOMETRIC_BEHAVIORAL<br>- DEVICE_UNLOCKED_METHOD_UNKNOWN<br>- OTP_SMS<br>- OTP_EMAIL<br>- OTP_SMS_KNOWLEDGE<br>- KNOWLEDGE_BASED_AUTHENTICATION<br>- USER_UNVERIFIED<br>- BIOMETRIC |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AuthenticatedIdentity1 authenticatedIdentity1 = new AuthenticatedIdentity1
{
    Id = "88662a11a11fa88627e217ab9cb00001",
    Provider = "VISA_PAYMENT_PASSKEY",
    Data = "dj0xJmM9ezAwMX06QUFSTk",
    RelyingPartyId = "dnRzLmF1dGgudmlzYS5jb20=",
    UserAuthenticationMethod = "BIOMETRIC_FINGERPRINT",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

