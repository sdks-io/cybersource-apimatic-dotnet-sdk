
# Bank 15

*This model accepts additional fields of type object.*

## Structure

`Bank15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RoutingNumber` | `string` | Optional | Bank routing number. This is also called the transit number. |
| `BranchCode` | `string` | Optional | Code used to identify the branch of the customer’s bank.<br>Required for some countries if you do not or are not<br>allowed to provide the IBAN. Use this field only when<br>scoring a direct debit transaction. |
| `SwiftCode` | `string` | Optional | Bank’s SWIFT code. You can use this field only when scoring a direct debit transaction.<br>Required only for crossborder transactions. |
| `BankCode` | `string` | Optional | Country-specific code used to identify the customer’s<br>bank. Required for some countries if you do not or are not<br>allowed to provide the IBAN instead. You can use this field<br>only when scoring a direct debit transaction. |
| `Iban` | `string` | Optional | International Bank Account Number (IBAN) for the bank account. For some countries you can provide this number instead of the traditional bank account information. You can use this field only when scoring a direct debit transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `Account` | [`Account18`](../../doc/models/account-18.md) | Optional | - |
| `Mandate` | [`Mandate1`](../../doc/models/mandate-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Bank15 bank15 = new Bank15
{
    RoutingNumber = "routingNumber6",
    BranchCode = "branchCode4",
    SwiftCode = "swiftCode4",
    BankCode = "bankCode4",
    Iban = "iban8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

