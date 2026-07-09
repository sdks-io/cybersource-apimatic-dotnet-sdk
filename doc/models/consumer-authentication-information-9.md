
# Consumer Authentication Information 9

*This model accepts additional fields of type object.*

## Structure

`ConsumerAuthenticationInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthenticationTransactionId` | `string` | Required | Payer authentication transaction identifier passed to link the check enrollment<br>and validate authentication messages.For Rupay,this is passed only in Re-Send OTP usecase.<br>**Note**: Required for Standard integration, Rupay Seamless server to server integration for enroll service.<br>Required for Hybrid integration for validate service.<br><br>**Constraints**: *Maximum Length*: `26` |
| `AuthenticationTransactionContext` | `string` | Optional | Authentication transaction context is used as a unique identifier to link enroll and validate call.<br><br>**Constraints**: *Maximum Length*: `256` |
| `OtpToken` | `string` | Optional | OTP entered by the card holder.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ResponseAccessToken` | `string` | Optional | JWT returned by the 3D Secure provider when the authentication is complete. Required for Hybrid integration if you use the Cybersource-generated access token. Note: Max. length of this field is 2048 characters. |
| `SignedParesStatusReason` | `string` | Optional | Provides additional information as to why the PAResStatus has a specific value.<br><br>**Constraints**: *Maximum Length*: `2` |
| `SignedPares` | `string` | Optional | Payer authentication result (PARes) message returned by the card-issuing bank.<br>If you need to show proof of enrollment checking, you may need to<br>decrypt and parse the string for the information required by the payment card company.<br>For more information, see "Storing Payer Authentication Data," page 160.<br>Important The value is in base64. You must remove all carriage returns and line feeds before<br>adding the PARes to the request. |
| `WhiteListStatus` | `string` | Optional | Enables the communication of trusted beneficiary/whitelist status between the ACS, the DS and the 3DS Requestor.<br><br>Possible Values:<br><br>Y - 3DS Requestor is whitelisted by cardholder<br><br>N - 3DS Requestor is not whitelisted by cardholder<br><br>**Constraints**: *Maximum Length*: `1` |
| `CredentialEncrypted` | `string` | Optional | A flag to indicate if the passed credential has been encrypted by the Merchant.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ConsumerAuthenticationInformation9 consumerAuthenticationInformation9 = new ConsumerAuthenticationInformation9
{
    AuthenticationTransactionId = "authenticationTransactionId8",
    AuthenticationTransactionContext = "authenticationTransactionContext0",
    OtpToken = "otpToken6",
    ResponseAccessToken = "responseAccessToken6",
    SignedParesStatusReason = "signedParesStatusReason4",
    SignedPares = "signedPares2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

