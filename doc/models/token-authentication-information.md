
# Token Authentication Information

Contains authentication information associated with the token, including details about authenticated identities.

*This model accepts additional fields of type object.*

## Structure

`TokenAuthenticationInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthenticatedIdentities` | [`List<AuthenticatedIdentity>`](../../doc/models/authenticated-identity.md) | Optional | An array of authenticated identity objects containing verification data from identity providers. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

TokenAuthenticationInformation tokenAuthenticationInformation = new TokenAuthenticationInformation
{
    AuthenticatedIdentities = new List<AuthenticatedIdentity>
    {
        new AuthenticatedIdentity
        {
            Data = "data6",
            Provider = Provider.ClientDeviceCertJws,
            Id = "id6",
            RelyingPartyId = "relyingPartyId0",
            UserAuthenticationMethod = UserAuthenticationMethod.Pattern,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new AuthenticatedIdentity
        {
            Data = "data6",
            Provider = Provider.ClientDeviceCertJws,
            Id = "id6",
            RelyingPartyId = "relyingPartyId0",
            UserAuthenticationMethod = UserAuthenticationMethod.Pattern,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

