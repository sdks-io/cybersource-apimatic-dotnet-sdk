
# Tax Details 13

Contains all of the tax-related fields for the order.

*This model accepts additional fields of type object.*

## Structure

`TaxDetails13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Indicates the type of tax data for the _taxDetails_ object.<br><br>Possible values:<br><br>- `alternate`<br>- `local`<br>- `national`<br>- `vat`<br>- `other`<br>- `green` |
| `Amount` | `string` | Optional | Indicates the amount of tax based on the `type` field as described in the table below:<br><br>\| type      \| type description \|<br>\| ------------- \|:-------------:\|<br>\| `alternate` \| Total amount of alternate tax for the order. \|<br>\| `local`     \| Sales tax for the order. \|<br>\| `national`  \| National tax for the order. \|<br>\| `vat`       \| Total amount of value added tax (VAT) included in the order. \|<br>\| `other`     \| Other tax. \|<br>\| `green`     \| Green tax amount for Korean Processing. \|<br><br>**Constraints**: *Maximum Length*: `13` |
| `Rate` | `string` | Optional | Rate of VAT or other tax for the order.<br><br>Example 0.040 (=4%)<br><br>Valid range: 0.01 to 0.99 (1% to 99%, with only whole percentage values accepted; values with additional<br>decimal places will be truncated)<br><br>**Constraints**: *Maximum Length*: `6` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TaxDetails13 taxDetails13 = new TaxDetails13
{
    Type = "type6",
    Amount = "amount8",
    Rate = "rate6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

