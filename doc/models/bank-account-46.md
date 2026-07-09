
# Bank Account 46

*This model accepts additional fields of type object.*

## Structure

`BankAccount46`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Account type.<br><br>Possible Values:<br><br>- checking : C<br>- general ledger : G This value is supported only on Wells Fargo ACH<br>- savings : S (U.S. dollars only)<br>- corporate checking : X (U.S. dollars only)<br><br>**Constraints**: *Maximum Length*: `18` |
| `Number` | `string` | Optional | Account number.<br><br>When processing encoded account numbers, use this field for the encoded account number.<br><br>**Constraints**: *Maximum Length*: `17` |
| `RoutingNumber` | `string` | Optional | Bank routing number. This is also called the transit number |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BankAccount46 bankAccount46 = new BankAccount46
{
    Type = "type6",
    Number = "number2",
    RoutingNumber = "routingNumber6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

