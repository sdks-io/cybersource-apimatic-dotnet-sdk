
# Account Alias 1

*This model accepts additional fields of type object.*

## Structure

`AccountAlias1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The value of the alias, such as a phone number, email address, account number, business number, or organization ID.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Type` | [`Type2?`](../../doc/models/type-2.md) | Optional | Indicates the kind of alias provided (phone, email, account number, business number, or organization ID). |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AccountAlias1 accountAlias1 = new AccountAlias1
{
    Id = "id0",
    Type = Type2.Phone,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

