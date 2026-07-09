
# Account Alias

*This model accepts additional fields of type object.*

## Structure

`AccountAlias`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Alias value (phone, email, account number, business number, or organization ID)<br><br>**Constraints**: *Maximum Length*: `255` |
| `Type` | [`Type?`](../../doc/models/type.md) | Optional | Indicates the kind of alias (phone, email, account number, business number, or account ID) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AccountAlias accountAlias = new AccountAlias
{
    Id = "id4",
    Type = CyberSourceMergedSpec.Standard.Models.Type.Email,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

