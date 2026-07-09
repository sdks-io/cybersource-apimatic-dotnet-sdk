
# Bank 2

*This model accepts additional fields of type object.*

## Structure

`Bank2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`Account3`](../../doc/models/account-3.md) | Optional | - |
| `RoutingNumber` | `string` | Optional | Bank routing number. This is also called the _transit number_.<br><br>**Constraints**: *Maximum Length*: `9` |
| `Iban` | `string` | Optional | International Bank Account Number (IBAN) for the bank account. For some countries you can provide this number instead of the traditional bank account information. You can use this field only when scoring a direct debit transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `SwiftCode` | `string` | Optional | Bank’s SWIFT code. You can use this field only when scoring a direct debit transaction.<br>Required only for crossborder transactions. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Bank2 bank2 = new Bank2
{
    Account = new Account3
    {
        Type = "type0",
        Number = "number8",
        EncoderId = "encoderId4",
        CheckNumber = "checkNumber6",
        CheckImageReferenceNumber = "checkImageReferenceNumber2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    RoutingNumber = "routingNumber0",
    Iban = "iban2",
    SwiftCode = "swiftCode0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

