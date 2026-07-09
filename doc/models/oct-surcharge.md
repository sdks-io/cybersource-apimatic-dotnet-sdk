
# Oct Surcharge

*This model accepts additional fields of type object.*

## Structure

`OctSurcharge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `string` | Optional | The surcharge amount is included in the total transaction amount but is passed in a separate field to the issuer and acquirer for tracking.<br>The issuer can provide information about the surcharge amount to the customer.<br><br>If the amount is positive, then it is a debit for the customer.<br><br>If the amount is negative, then it is a credit for the customer.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OctSurcharge octSurcharge = new OctSurcharge
{
    Amount = "amount8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

