
# Installment Information 10

*This model accepts additional fields of type object.*

## Structure

`InstallmentInformation10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `NumberOfInstallments` | `string` | Optional | Number of Installments. |
| `Identifier` | `string` | Optional | Standing Instruction/Installment identifier. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InstallmentInformation10 installmentInformation10 = new InstallmentInformation10
{
    NumberOfInstallments = "numberOfInstallments4",
    Identifier = "identifier8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

