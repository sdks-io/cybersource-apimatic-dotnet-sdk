
# Token Provisioning Information

*This model accepts additional fields of type object.*

## Structure

`TokenProvisioningInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConsumerConsentObtained` | `bool?` | Optional | Flag that indicates whether the user consented to the tokenization of their credentials. Required for card network tokenization in certain markets, such as India.<br>Possible Values:<br><br>- `true`: Consumer has consented to tokenization of their credentials.<br>- `false`: Consumer has not consented to tokenization of their credentials. |
| `MultiFactorAuthenticated` | `bool?` | Optional | Flag that indicates whether AFA (Additional Factor of Authentication) for the PAN was completed. Required for card network tokenization in certain markets, such as India.<br>Possible Values:<br><br>- `true`: Consumer has been authenticated by the issuer.<br>- `false`: Consumer has not been authenticated by the issuer. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenProvisioningInformation tokenProvisioningInformation = new TokenProvisioningInformation
{
    ConsumerConsentObtained = false,
    MultiFactorAuthenticated = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

