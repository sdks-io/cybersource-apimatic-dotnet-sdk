
# Bank 7

*This model accepts additional fields of type object.*

## Structure

`Bank7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`Account9`](../../doc/models/account-9.md) | Optional | - |
| `Iban` | `string` | Optional | International Bank Account Number (IBAN).<br><br>#### SEPA<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `34` |
| `SwiftCode` | `string` | Optional | Bank’s SWIFT code. You can use this field only when scoring a direct debit transaction.<br><br>#### BACS<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `20` |
| `Scheme` | `string` | Optional | The scheme that sets the rules for the direct<br>debit process. Possible values:<br><br>- SEPA<br>- BACS<br><br>#### SEPA/BACS<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `25` |
| `AccountAlias` | [`AccountAlias1`](../../doc/models/account-alias-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Bank7 bank7 = new Bank7
{
    Account = new Account9
    {
        Number = "number8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Iban = "iban0",
    SwiftCode = "swiftCode2",
    Scheme = "scheme6",
    AccountAlias = new AccountAlias1
    {
        Id = "id4",
        Type = Type2.Email,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

