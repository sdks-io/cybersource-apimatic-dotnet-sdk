
# Surcharge 3

*This model accepts additional fields of type object.*

## Structure

`Surcharge3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `string` | Optional | Surcharge amount that you are charging the customer for this subscription. The surcharge amount will be added to the billing amount.<br>The issuer can provide information about the surcharge amount to the customer.<br><br>**NOTE**: This field is supported only for CyberSource through VisaNet (CtV) for Payouts. For CtV, the maximum string length is 8.<br><br>**Constraints**: *Maximum Length*: `15` |
| `Description` | `string` | Optional | Description of the surcharge.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Surcharge3 surcharge3 = new Surcharge3
{
    Amount = "amount2",
    Description = "description0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

