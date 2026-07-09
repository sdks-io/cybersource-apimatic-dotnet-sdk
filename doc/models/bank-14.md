
# Bank 14

Customer's bank account details

*This model accepts additional fields of type object.*

## Structure

`Bank14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountNumber` | `string` | Optional | Customer's bank account number. You can use this field only when scoring a direct debit transaction. Use this field if you do not or are not allowed to provide the IBAN. Note Do not use the IBAN in this field. Use nly the<br>traditional account number information. For the IBAN, use bank_iban.<br><br>**Constraints**: *Maximum Length*: `30` |
| `Code` | `string` | Optional | Country-specific code used to identify the customer’s bank. Required for some countries if you do not or are not allowed to provide the IBAN instead. You can use this field only when scoring a direct debit transaction. For specific requirements, see "Required Bank Account Information by Country,"<br><br>**Constraints**: *Maximum Length*: `15` |
| `Country` | `string` | Optional | Country where the bank is located. Use the two-character ISO codes. You can use this field only when scoring a direct debit transaction.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Iban` | `string` | Optional | International Bank Account Number (IBAN) for the bank account. For some countries you can provide this number instead of the traditional bank account information. You can use this field only when scoring a direct debit transaction.<br>For specific requirements, see "Required Bank Account Information by Country,"<br><br>**Constraints**: *Maximum Length*: `30` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Bank14 bank14 = new Bank14
{
    AccountNumber = "accountNumber0",
    Code = "code0",
    Country = "country6",
    Iban = "iban6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

