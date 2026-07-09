
# Program Indicators

Contains program-specific indicators for transaction processing.

*This model accepts additional fields of type object.*

## Structure

`ProgramIndicators`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `QuickPayment` | `bool?` | Optional | Indicator for when a Quick Payment transaction. A Quick Payment Service (QPS) Transaction is a magnetic stripe-based or contact chip-based face-to-face Mastercard POS transaction that occurs at a Peruvian merchant in an eligible merchant category and for an amount equal or less to the CVM limit.<br><br>This field is supported for Mastercard transactions in Peru.<br><br>Possible values:<br><br>- `true`: This is a Quick Payment Service transaction<br>- `false`: This is not a Quick Payment Service transaction<br><br>Default: null |
| `QrInitiated` | `bool?` | Optional | Indicator that the transaction was made via QR Payment.<br><br>This field is supported for Mastercard QR e-commerce payment programs in Peru.<br><br>Possible values:<br><br>- `true`: Transaction was initiated via QR code<br>- `false`: Transaction was not initiated via QR code<br><br>Default: null |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProgramIndicators programIndicators = new ProgramIndicators
{
    QuickPayment = false,
    QrInitiated = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

