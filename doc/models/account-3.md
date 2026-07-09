
# Account 3

*This model accepts additional fields of type object.*

## Structure

`Account3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Account type.<br><br>Possible values:<br><br>- **C**: Checking.<br>- **G**: General ledger. This value is supported only on Wells Fargo ACH.<br>- **S**: Savings (U.S. dollars only).<br>- **X**: Corporate checking (U.S. dollars only).<br><br>**Constraints**: *Maximum Length*: `1` |
| `Number` | `string` | Optional | Account number.<br><br>When processing encoded account numbers, use this field for the encoded account number.<br><br>**Constraints**: *Maximum Length*: `30` |
| `EncoderId` | `string` | Optional | Identifier for the bank that provided the customer’s encoded account number.<br><br>To obtain the bank identifier, contact your processor.<br><br>**Constraints**: *Maximum Length*: `3` |
| `CheckNumber` | `string` | Optional | Check number.<br><br>Chase Paymentech Solutions - Optional.<br>CyberSource ACH Service - Not used.<br>RBS WorldPay Atlanta - Optional on debits. Required on credits.<br>TeleCheck - Strongly recommended on debit requests. Optional on credits.<br><br>**Constraints**: *Maximum Length*: `8` |
| `CheckImageReferenceNumber` | `string` | Optional | Image reference number associated with the check. You cannot include any special characters.<br><br>**Constraints**: *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Account3 account3 = new Account3
{
    Type = "type0",
    Number = "number2",
    EncoderId = "encoderId6",
    CheckNumber = "checkNumber6",
    CheckImageReferenceNumber = "checkImageReferenceNumber2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

