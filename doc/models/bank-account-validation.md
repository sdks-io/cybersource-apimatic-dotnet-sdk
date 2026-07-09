
# Bank Account Validation

*This model accepts additional fields of type object.*

## Structure

`BankAccountValidation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RawValidationCode` | `int?` | Optional | Raw Validation Codes for routing number and account number<br><br>    Possible values:<br>    • -1: Unable to perform validation/Unknown error<br>    • -2: Service Unavailable<br>    • 12 to 16: Validation results |
| `ResultCode` | `int?` | Optional | Result codes for account number and routing number<br><br>    Possible values: 00, 04, 98, 99 |
| `ResultMessage` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BankAccountValidation bankAccountValidation = new BankAccountValidation
{
    RawValidationCode = 124,
    ResultCode = 46,
    ResultMessage = "resultMessage2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

