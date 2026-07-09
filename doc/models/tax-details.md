
# Tax Details

*This model accepts additional fields of type object.*

## Structure

`TaxDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `string` | Optional | Indicates the amount of tax based on the `type` field as described in the table below:<br><br>**Constraints**: *Maximum Length*: `13` |
| `Rate` | `string` | Optional | Rate of VAT or other tax for the order.<br><br>Example 0.040 (=4%)<br><br>Valid range: 0.01 to 0.99 (1% to 99%, with only whole percentage values accepted; values with additional<br>decimal places will be truncated)<br><br>**Constraints**: *Maximum Length*: `6` |
| `Applied` | `bool?` | Optional | Flag that indicates whether the tax amount (`travelInformation.autoRental.taxDetails.amount`) is<br>included in the request.<br><br>Possible values:<br><br>- `false`: tax amount is not included in the request.<br>- `true`:  tax amount is included in the request. |
| `ExemptionCode` | `string` | Optional | Status code for exemption from sales and use tax. This field is a pass-through, which means that<br>CyberSource does not verify the value or modify it in any way before sending it to the processor.<br><br>**Constraints**: *Maximum Length*: `1` |
| `TaxType` | `string` | Optional | Different taxes the rental agency applies to the rental agreement such as tourist tax, airport tax, or rental tax.<br><br>**Constraints**: *Maximum Length*: `10` |
| `TaxSummary` | `string` | Optional | Summary of all tax types<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TaxDetails taxDetails = new TaxDetails
{
    Amount = "amount6",
    Rate = "rate6",
    Applied = false,
    ExemptionCode = "exemptionCode0",
    TaxType = "taxType2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

