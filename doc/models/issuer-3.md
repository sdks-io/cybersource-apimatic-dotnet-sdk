
# Issuer 3

Issuer associated with the tokenized card.

*This model accepts additional fields of type object.*

## Structure

`Issuer3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional, Read-only | Issuer name. |
| `ShortDescription` | `string` | Optional, Read-only | Short description of the card. |
| `LongDescription` | `string` | Optional, Read-only | Long description of the card. |
| `Email` | `string` | Optional, Read-only | Issuer customer service email address. |
| `PhoneNumber` | `string` | Optional, Read-only | Issuer customer service phone number. |
| `Url` | `string` | Optional, Read-only | Issuer customer service url. |
| `PrivacyPolicyUrl` | `string` | Optional, Read-only | Issuer privacy policy url. |
| `Capabilities` | [`Capabilities`](../../doc/models/capabilities.md) | Optional, Read-only | Flags indicating what authentication, binding, and trusted-beneficiary enrollment capabilities the issuer supports.<br>Supported only for VTS Tokens. |
| `BankApplications` | [`List<BankApplication>`](../../doc/models/bank-application.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Issuer3 issuer3 = new Issuer3
{
    Name = "name6",
    ShortDescription = "shortDescription8",
    LongDescription = "longDescription6",
    Email = "email0",
    PhoneNumber = "phoneNumber4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

