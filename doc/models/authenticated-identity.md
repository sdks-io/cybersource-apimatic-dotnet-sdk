
# Authenticated Identity

*This model accepts additional fields of type object.*

## Structure

`AuthenticatedIdentity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | `string` | Optional | Data related to the authenticated identity. Contains verification payload from the identity provider.<br><br>**Constraints**: *Maximum Length*: `22000` |
| `Provider` | [`Provider?`](../../doc/models/provider.md) | Optional | Provider of the authenticated identity. Identifies the authentication service or identity provider. |
| `Id` | `string` | Optional | Unique identifier for the authenticated identity. A distinctive and non-transparent identifier for correlation purposes.<br><br>**Constraints**: *Maximum Length*: `50` |
| `RelyingPartyId` | `string` | Optional | Identifier of the relying party that requested the authentication.<br><br>**Constraints**: *Maximum Length*: `2000` |
| `UserAuthenticationMethod` | [`UserAuthenticationMethod?`](../../doc/models/user-authentication-method.md) | Optional | The method used to authenticate the user. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AuthenticatedIdentity authenticatedIdentity = new AuthenticatedIdentity
{
    Data = "data8",
    Provider = Provider.ClientDeviceCertJws,
    Id = "id8",
    RelyingPartyId = "relyingPartyId2",
    UserAuthenticationMethod = UserAuthenticationMethod.KnowledgeBasedAuthentication,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

