
# Amount Details 45

*This model accepts additional fields of type object.*

## Structure

`AmountDetails45`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Required | Length: <=12. Up to 3 decimal places.  <br>Type: String, with a non-negative double format.<br><br>The total amount of the AFT reversal including all fees.  <br>a. an amount that is <= the totalAmount of the original AFT  <br>b. The amount of the transaction, inclusive of all fees assessed for the transaction, including currency conversion fees.  <br>Minimum Value: Field must be greater than zero: minimum value is the smallest amount in any given currency.  <br>c. Multiple successful reversals & refunds of the original AFT transaction are allowed but the sum of the transaction amounts must not total more than the original AFT totalAmount.<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails45 amountDetails45 = new AmountDetails45
{
    TotalAmount = "totalAmount6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

