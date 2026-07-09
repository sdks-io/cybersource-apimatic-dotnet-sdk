
# Bank 11

*This model accepts additional fields of type object.*

## Structure

`Bank11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SwiftCode` | `string` | Optional | Bank’s SWIFT code. You can use this field only when scoring a direct debit transaction.<br>Required only for crossborder transactions. |
| `Account` | [`Account12`](../../doc/models/account-12.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Bank11 bank11 = new Bank11
{
    SwiftCode = "swiftCode4",
    Account = new Account12
    {
        Number = "number8",
        Iban = "iban4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

